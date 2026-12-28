# Component reference

[Request flow](Travel-Support-AI-Documentation.md) · [Configuration](../README.md#2-configure-credentials)

## Application

| Source | Responsibility |
| --- | --- |
| [HTTP endpoints](../app/main.py) | FastAPI validates request bodies, manages session cookies, and serializes requests within each session. |
| [Workflow](../app/graph.py) | LangGraph connects the supervisor to four routes, checkpoints pending decisions, and prepares the final response. |
| [Agents](../app/agents.py) | The supervisor classifies requests. The support and booking nodes supply guidance, the research node retrieves evidence, and the approval node pauses for a decision. |
| [Configuration](../app/config.py) | Loads the root `.env` file and caches the OpenAI chat client. |
| [Dependencies](../requirements.txt) | Lists the Python packages and supported version ranges. |

## Services and policies

| Source | Responsibility |
| --- | --- |
| [Web search](../app/services/ateve.py) | Sends queries to Ateve and formats numbered citations from highlights, snippets, or longer text. |
| [Conversation memory](../app/services/memory.py) | Creates or validates the Pinecone index, embeds conversation turns, and retrieves matches by session. |
| [Safety checks](../app/services/safety.py) | Runs NeMo Guardrails on incoming questions and generated replies. |
| [Guardrail configuration](../guardrails/config.yml) and [prompts](../guardrails/prompts.yml) | Define the safety model, input and output checks, and review criteria. |

## Browser interface

| Source | Responsibility |
| --- | --- |
| [Chat template](../app/templates/index.html) | Defines the question form, comparison option, and result panels. |
| [Browser logic](../app/static/app.js) | Sends questions and approval decisions, displays sources, and compares input token counts. |
| [Styles](../app/static/style.css) | Controls the layout of the chat and activity panels. |
