# Travel Support Agent architecture

The [FastAPI application](../app/main.py) manages browser sessions. A [LangGraph supervisor](../app/agents.py) selects one route for each question. Requests to change a reservation or issue a refund pause for a decision in the chat. **Approval is a simulation.** The application has no connection to a booking or payment system.

[Component reference](components.md) · [Architecture diagram](Ateve%20Multi-Agent%20Travel%20Support%20Architecture.png) · [Setup and API reference](../README.md#quick-start)

## Request handling

The browser sends the question and its session cookie to `POST /api/chat`. NeMo Guardrails checks the question before the app retrieves up to four relevant exchanges from the session's Pinecone namespace. The supervisor receives the question and those exchanges.

| Route | Request type | Behavior |
| --- | --- | --- |
| Support | General travel advice | The response agent answers using the question and conversation context. |
| Booking | Questions about how to change or cancel a reservation | The response agent explains the procedure without quoting current fees. |
| Research | Current policies, schedules, prices, or disruptions | The research agent searches the web and passes numbered sources to the response agent. |
| Approval | Requests to perform an action | The graph pauses and returns an approval ID to the browser. |

```mermaid
flowchart TD
    Chat[Chat request] --> Input{Input check}
    Input -->|Blocked| Block[Policy message]
    Input -->|Passed| Recall[Retrieve session context]
    Recall --> Supervisor{Supervisor}
    Supervisor -->|Support| General[General guidance]
    Supervisor -->|Booking| Steps[Booking procedures]
    Supervisor -->|Research| Search[Web search]
    General --> Answer[Generate answer]
    Steps --> Answer
    Search -->|Results| Answer
    Search -->|No results| Warning[Verification notice]
    Answer --> Check{Output check}
    Warning --> Check
    Check -->|Blocked| Block
    Check -->|Passed| Save[Save exchange in Pinecone]
    Supervisor -->|Approval| Pause[Wait for a decision]
    Pause -->|Approve or decline| Confirmation[Fixed confirmation]
    Confirmation --> Save
```

## Research and citations

The research agent generates one query from the question and session context. Its prompt asks the model to omit passport details and booking references. The [Ateve client](../app/services/ateve.py) requests up to five results, with highlights and up to 5,000 characters of text per result.

Each numbered source includes a title, URL, publication date when available, and an excerpt. The default answer uses highlights with a snippet as a fallback. If the search fails or returns no results, the app tells the user it could not verify the information.

When `compare` is enabled and results are available, the response agent makes a second model call using the longer text from the same results. The browser displays the input token counts for both calls. If a source lacks text or highlights, both calls may use the same snippet.

## Approval and session state

During a pending approval, the server returns `409` for new questions in that session. A decision sent to `POST /api/approve` must include the matching `approval_id` and the original session cookie. LangGraph resumes with the decision and returns a fixed message.

NeMo checks generated answers before display. If the primary answer fails the check, the app blocks the response. If only the comparison fails, the app omits it. Fixed approval messages bypass the generated-answer check.

The server stores sessions, pending decisions, and graph checkpoints in process memory. A restart ends active sessions. Conversation text and embeddings already saved to Pinecone persist independently. If a write fails, the app still returns the answer with `memory_status` set to `unavailable`.
