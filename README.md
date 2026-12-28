# Travel Support Agent

A travel support chatbot built with FastAPI and LangGraph. It answers general travel questions, explains booking procedures, and searches the web for current policies. The chat interface shows which route handled each request and links to sources for research answers.

> **Booking changes are simulated.** You can approve or decline a request in the chat. The app has no connection to airline, hotel, or payment systems.

[Quick start](#quick-start) · [How it works](#how-it-works) · [API reference](#api-reference) · [Project documentation](docs/Travel-Support-AI-Documentation.md)

## Example requests

| Ask the assistant | Route | What to expect |
| --- | --- | --- |
| What should I pack for a long-haul flight? | Support | General travel advice |
| How do I change a hotel reservation? | Booking | Step-by-step guidance |
| What is the current Emirates baggage allowance for economy class? | Research | An answer with numbered sources or a notice if the policy could not be verified |
| Cancel my hotel reservation. | Approval | A prompt to approve or decline the simulated cancellation |

## Quick start

Use Python 3.12 and run the commands from the repository root. You need OpenAI for chat, embeddings, and safety checks, Pinecone for conversation memory, and Ateve for web research.

### 1. Install dependencies

**Windows PowerShell**

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

**macOS or Linux**

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

<details>
<summary>Use Conda instead</summary>

```bash
conda create -n travel-support python=3.12 -y
conda activate travel-support
python -m pip install -r requirements.txt
```

</details>

### 2. Configure credentials

Create a `.env` file next to [requirements.txt](requirements.txt) and replace the placeholders with your API keys. Keep this file out of version control. Provider usage may incur charges.

```dotenv
OPENAI_API_KEY=your_openai_api_key
PINECONE_API_KEY=your_pinecone_api_key
ATEVE_API_KEY=your_ateve_api_key
```

The app checks the Pinecone index at startup and creates it if missing. For a new index, the key needs creation permissions in the selected region. If you reuse an index, it must be dense with 1,536 dimensions and cosine similarity.

<details>
<summary>Optional environment variables and defaults</summary>

| Variable | Default | Purpose |
| --- | --- | --- |
| `OPENAI_MODEL` | `gpt-4o-mini` | Chat model for routing, query generation, and answers |
| `ATEVE_BASE_URL` | `https://api.ateve.ai` | Base URL for web search |
| `PINECONE_INDEX_NAME` | `travel-support-memory` | Index for conversation memory |
| `PINECONE_CLOUD` | `aws` | Cloud provider for a new index |
| `PINECONE_REGION` | `us-east-1` | Region for a new index |

NeMo Guardrails uses its own model settings in [guardrails/config.yml](guardrails/config.yml). The [memory service](app/services/memory.py) uses OpenAI's `text-embedding-3-small` model.

</details>

### 3. Start the server

```bash
python -m uvicorn app.main:app --reload
```

Open the [chat interface](http://127.0.0.1:8000/) to start a session. The chat displays sources and citations for research answers.

## How it works

![Multi-agent architecture](docs/Ateve%20Multi-Agent%20Travel%20Support%20Architecture.png)

FastAPI checks each question with NeMo Guardrails and retrieves up to four relevant exchanges from the current session in Pinecone. The LangGraph supervisor uses that context to choose one route.

```mermaid
flowchart TD
    Chat[Chat interface] --> API[FastAPI]
    API --> Input{Input check}
    Input -->|Blocked| Block[Policy message]
    Input -->|Passed| Memory[Recall session history]
    Memory --> Supervisor{LangGraph supervisor}
    Supervisor --> Support[General support]
    Supervisor --> Booking[Booking guidance]
    Supervisor --> Research[Web research]
    Supervisor --> Approval[Pause for human approval]
    Support --> Response[Generate answer]
    Booking --> Response
    Research --> Search[Search and format sources]
    Search --> Response
    Response --> Output{Output check}
    Output -->|Blocked| Block
    Output -->|Passed| Save[Save exchange in Pinecone]
    Approval --> Decision[Approve or decline]
    Decision --> Confirm[Simulated result] --> Save
```

**Research.** The research agent generates a query and requests up to five results from Ateve. The response agent uses highlights or snippets to cite sources. If the search returns no results, the app directs the user to the official provider. Check time-sensitive details with the airline, airport, or government agency before traveling.

**Answer comparison.** Enable **Compare full text vs Highlights** to generate a second answer using longer excerpts from the same results. The interface shows the input token count for each answer. This adds a model call, and the comparison depends on how much text each source returns.

**Approval.** LangGraph pauses the session for a decision. The user must approve or decline before sending another question. The app checks generated answers with NeMo Guardrails and uses fixed messages for approval decisions.

## API reference

Open the [interactive API docs](http://127.0.0.1:8000/docs) after starting the server. Visit `GET /` first and keep the `travel_session` cookie for both POST requests.

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/` | Open the chat interface and establish a session |
| `POST` | `/api/chat` | Submit a question of up to 4,000 characters. Set `compare` to `true` to compare research answers. |
| `POST` | `/api/approve` | Resume a pending request with the decision and matching approval ID |

### Ask a question

```json
{
  "question": "What is the current Emirates baggage policy?",
  "compare": true
}
```

### Resolve a pending request

If a chat response includes an `approval_id`, send that value to `/api/approve` in the same session. Set `approved` to `false` to decline.

```json
{
  "approval_id": "replace_with_the_returned_id",
  "approved": true
}
```

A `401` response means the session is missing or expired. Reopen the chat page to start a session. A `409` response means a decision is pending or the submitted ID does not match the pending request.

## Session data and deployment

- **Storage.** Pinecone stores conversation text and embeddings in a namespace for each session. Avoid entering personal travel documents, payment details, or real booking references.
- **Restarts.** The server keeps active sessions, pending approvals, and graph checkpoints in memory. Restarting it ends those sessions. Previously saved exchanges remain in Pinecone.
- **Public deployment.** The app is designed for local demonstration. A public service needs authentication, durable session storage, data retention controls, rate limits, and monitoring.

### Proposed AWS deployment

![AWS deployment architecture](docs/Travel%20Support%20Agent%20AWS%20CI_CD%20Architecture.png)

## Code and documentation

| Resource | Contents |
| --- | --- |
| [FastAPI application](app/main.py) | Session cookies, request validation, and HTTP endpoints |
| [Workflow](app/graph.py) and [agents](app/agents.py) | Routing, answer generation, and approval handling |
| [Search](app/services/ateve.py), [memory](app/services/memory.py), and [safety](app/services/safety.py) | External services and guardrail checks |
| [Chat interface](app/templates/index.html) and [browser logic](app/static/app.js) | Chat form, source display, and approval controls |
| [Architecture diagram](docs/Ateve%20Multi-Agent%20Travel%20Support%20Architecture.png) and [component reference](docs/components.md) | System architecture and links to the source files |
| [AWS deployment diagram](docs/Travel%20Support%20Agent%20AWS%20CI_CD%20Architecture.png) | Proposed AWS deployment using GitHub Actions, Docker, ECR, and EC2 |

## License

[Apache License 2.0](LICENSE)
