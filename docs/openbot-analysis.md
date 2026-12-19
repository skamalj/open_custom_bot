# OpenBot analysis for a cloud-backed thin client

Source studied: `CopilotKit/OpenBot` at v1.2.25 (commit `4b74fdd`, 18 Dec 2026), about 11,000 files.
Method: read of the docs, API description and code. Nothing was run. Items marked *unverified* were
inferred from comments or docs because the server source is not public.

## 1. The finding that shapes everything

The repository does **not** contain the backend.

| Part | In the repo? | Licence |
|---|---|---|
| Web app (`app/`), mobile (`mobile/`), desktop (`desktop/`), extension (`extension/`) | Yes | MIT |
| API description (`api/openapi/*.yaml`, `api/asyncapi.yaml`) | Yes | MIT |
| Agent adapters (`agent-*/`, 15 frameworks incl. Strands, LangGraph, Claude SDK, ADK) | Yes | MIT |
| Shared contracts (`shared/`), tenant package examples (`examples/`) | Yes | MIT |
| Server: API, CopilotKit runtime, policy gateway, model gateway, built-in Bots, vault, scheduler | **No.** Image `ghcr.io/copilotkit/openbot` | Not stated |
| Bot "computer" (browser + shell sandbox) and its supervisor | **No.** Same image / `openbot-supervisor` | Not stated |
| CopilotKit Intelligence: threads, realtime gateway, memory, learning | **No.** Separate product | Commercial; server refuses to start without it and a licence or project key |

So today, prompts, skills, tools, guardrails, the model gateway and the built-in agent loop all sit
inside a closed, licence-gated server. The open part is already a set of thin clients plus adapters.

## 2. How a turn flows today

1. The web app calls `copilotkit.runAgent` against `/api/copilotkit` (same origin) with messages,
   its frontend tools, context and `forwardedProps` (`app/src/components/channels/channel-chat.tsx`,
   `app/src/lib/copilot/provider.tsx`).
2. The server resolves the person and the Bot, assembles instructions, skills and the tool offer,
   and sends the run to the Bot's **AG-UI** endpoint (HTTP POST, SSE back).
3. The agent is stateless. It emits text and tool calls, then ends the run with the call unanswered.
4. The server executes the tool: grant check, Cedar policy, approval if required, audit row. It then
   starts a new run with the tool result. Browser-side tools run in the app and call server REST.
5. Events are written to an Intelligence thread and streamed to clients through Intelligence's
   Phoenix-Channels gateway using single-use join tokens.

### What an external agent receives (`docs/agent-frameworks.md`)

- `messages`: full history each run, with the Bot's role as a system message and working rules,
  conversation instructions and tool guidance wrapped into the messages.
- `tools`: OpenBot's tools as AG-UI client tools. A core set is always sent; the rest sit behind
  `search_tools` / `call_found_tool`.
- `context`: person, personal memory, organization and person instructions, learned skills.
- `forwardedProps`: `openbotBotId`, `openbotRun` (signed short-lived run assertion), and optionally
  `openbotModel` / `openbotModelRoute` for the model gateway.
- Skills are not injected; the agent calls `openbot_load_skill`.
- Auth from server to agent is a static `Authorization` header. No request signing, no SigV4.
- An agent that runs its own loop can call OpenBot tools at `POST /api/agent-tools/call` with a
  per-Bot callback token.

## 3. Client thickness

| Client | What runs on the device | Verdict |
|---|---|---|
| Web (`app/`) | UI, generative-UI components, frontend tool handlers that call server REST, per-run tool narrowing (`lib/copilot/bot-offer.ts`), default-Bot routing, tool descriptions and a ~10 KB design guide in the bundle. No keys, no policy, no system prompt. | Already thin. Expects same-origin `/api`; embed mode (`window.__OPENBOT_EMBED__`) allows another origin and a host-issued sign-in. |
| Mobile (`mobile/`, Expo) | UI, OAuth+PKCE, push. Parses AG-UI events by hand. No on-device tools. | Already thin. Server URL set by `EXPO_PUBLIC_SERVER_URL`. |
| Desktop (`desktop/`, Tauri) | Default mode installs and runs the whole backend locally (containers, Postgres, server, local Intelligence, model keys, folder broker). A second "connect to an OpenBot" mode only signs in and shows the remote app. | Thick. Keep only `connected/`; the local mode is most of the Rust code. |
| Extension | Browser recorder for Learning. | Deprecated upstream on 8 Dec 2026. Drop. |

## 4. Existing extension points that suit AWS

| Need | OpenBot seam | AWS fit |
|---|---|---|
| Agents | Any AG-UI endpoint as a Bot (`createBot`, `agents.yaml` `remote-ag-ui`) | AgentCore Runtime serving AG-UI; Strands adapter in `agent-strands/`, `shared/strands_*.py`. An AgentCore invocation URL is accepted as an address. |
| Models | AI connections: `bedrock`, `litellm`, `openai-compatible`, others | Bedrock (API key only; IAM role auth not documented). An external agent can call Bedrock directly with its role. |
| Tools | Custom MCP server by URL, MCP allowlist | AgentCore Gateway as an MCP server |
| Files | `FILES_STORE=objectStorage`, `S3_BUCKET` | S3 |
| Database | PostgreSQL with `vector` | RDS / Aurora PostgreSQL |
| Sign-in | SAML/OIDC at runtime, embedded JWT (`OPENBOT_EMBED_*`) | Cognito |
| Audit | OTLP export | CloudWatch / OpenSearch |

Gaps, with no documented seam: content guardrails (only Cedar action policy, approvals and grants
exist), external secret vaults, external memory stores, external sandbox providers, and replacing
Intelligence.

Governance caveat: tools the agent runs itself (for example straight from AgentCore Gateway) get no
OpenBot policy check, approval card or audit row. Tools registered in OpenBot as MCP servers do.

Other constraints: a Kubernetes management agent heartbeats to CopilotKit every minute unless
`management.enabled=false`; the API has 753 operations; upstream's 12-month API promise does not
formally cover forks; AgentCore-specific API paths were removed from the spec on 13 Dec 2026.

## 5. Options

### Option A: keep the closed backend, plug AWS behind it

Deploy OpenBot + Intelligence on EKS. Host agents on AgentCore Runtime, use Bedrock for models,
expose tools through AgentCore Gateway as MCP, add Bedrock Guardrails inside our agents.

- For: least work; full UI works; upstream upgrades stay easy.
- Against: prompts, skills, tool grants, policy, approvals, memory and conversation storage remain
  in a closed, licensed CopilotKit server. Cloud portability means "any Kubernetes", not our own
  provider abstraction. Does not meet "everything on our cloud" in substance.

### Option B: own the backend, reuse the open clients

Build our own backend behind the web and mobile clients, implementing only the API subset they need:

- sign-in (embed route or Better Auth-compatible), `getDeployment`, person and organizations,
  capabilities, Bots, conversations, approvals steps;
- the CopilotKit runtime protocol at `/api/copilotkit` (AG-UI 1.0);
- the `conversation-events` socket;
- run streaming over plain SSE, *unverified* (the client has a non-Intelligence code path that was
  not tested), or a Phoenix-Channels-compatible gateway.

Everything behind it sits on provider interfaces (section 6).

- For: meets the goal; no CopilotKit licence; real cloud pluggability.
- Against: the client is large and tuned to the closed server (extensive replay and repair code);
  we lose computers, routines, learning, artifacts and most admin screens unless we rebuild them;
  upstream merges get harder as the fork diverges.

### Option C: staged

Start on A to have a working product and learn the contract, with agents, models, tools and
guardrails already on AWS behind our own interfaces. Then replace the server area by area (B) where
ownership matters most: prompts and skills, tool registry, guardrails, memory.

### Recommendation

Option B is the only one that matches the stated goal, but its main assumption is unproven. Run a
short spike first: the web app against a stub backend using the open-source CopilotKit runtime,
streaming over SSE to one Strands agent on AgentCore Runtime with Bedrock. If the app works without
Intelligence, proceed with B. If not, fall back to C.

## 6. Provider interfaces (cloud-neutral)

| Interface | Responsibility | AWS | GCP | Azure |
|---|---|---|---|---|
| `AgentRuntime` | Run an agent over AG-UI, stream events | AgentCore Runtime | Vertex AI Agent Engine | Foundry Agent Service |
| `ModelGateway` | Model calls, routing, quotas, keys | Bedrock | Vertex AI | Azure OpenAI / Foundry |
| `ToolRegistry` | Tool discovery and execution over MCP | AgentCore Gateway | Vertex tool/MCP hosting | Foundry tools / APIM |
| `PromptStore` | Versioned instructions per Bot and organization | Bedrock Prompt Management or S3 | Vertex prompt management or GCS | Foundry prompts or Blob |
| `SkillStore` | Skill packages and their tool references | S3 + DynamoDB | GCS + Firestore | Blob + Cosmos DB |
| `Guardrails` | Content checks on input and output; action policy | Bedrock Guardrails + Cedar (Verified Permissions) | Model Armor | Azure AI Content Safety |
| `MemoryStore` | Session and long-term memory | AgentCore Memory | Vertex memory bank | Foundry memory |
| `Identity` | User sign-in, agent-to-tool credentials | Cognito + AgentCore Identity | Identity Platform | Entra ID |
| `SecretStore` | Connector and model credentials | Secrets Manager | Secret Manager | Key Vault |
| `ConversationStore` | Threads, messages, run events | DynamoDB or Aurora | Firestore or Cloud SQL | Cosmos DB or PostgreSQL |
| `AuditSink` | Decision and action log | CloudWatch / S3 | Cloud Logging | Monitor |

The thin backend holds no business logic of its own beyond authentication, routing a turn to
`AgentRuntime`, and persisting the conversation.

## 7. Open questions

- Whether the web app works end to end without Intelligence (SSE only). This is the first spike.
- Licence terms of the `ghcr.io/copilotkit/openbot*` images and of Intelligence in production.
- How OpenBot authenticates to AgentCore inbound auth beyond a static bearer (relevant to A and C).
- Wire format of `/api/copilotkit` as this app uses it (run parts by hash, history by reference);
  `node_modules` was not installed, so SDK internals were not read.
- The Helm chart guide (EKS specifics) ships only inside the chart.

## 8. Key files for later work

| Topic | Path in upstream |
|---|---|
| Architecture | `docs/architecture.md` |
| Agent contract | `docs/agent-frameworks.md`, `shared/harness_contract.py` |
| Strands adapter | `agent-strands/src/main.py`, `agent-strands-harness/src/main.py`, `shared/strands_bot.py`, `shared/strands_system_prompt.py` |
| Default engine | `agent-langgraph-ts/src/{run,history,models,capabilities}.ts` |
| Configuration | `docs/configuration.md`, `.env.example`, `docker-compose.yml` |
| API | `api/openapi/*.yaml`, `api/asyncapi.yaml`, `api/client-boundary.allow.ts` |
| Web chat path | `app/src/components/channels/channel-chat.tsx`, `chat-transcript.tsx`, `app/src/lib/copilot/` |
| Frontend tools | `app/src/lib/copilot/{computer-tools,skill-tools,bot-tools,gallery-tools}.tsx` |
| Embed sign-in | `app/src/lib/embed/config.ts` |
| Mobile streaming | `mobile/src/live-thread.ts`, `mobile/src/oauth.ts` |
| Desktop remote mode | `desktop/src-tauri/src/connected/` |
| Tenant package | `examples/fintech/` |
| Fork upkeep | `docs/upstream-upgrades.md` |
