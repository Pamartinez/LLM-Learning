# LLM.Learning

**This is a personal learning project.** I built it on my own, to teach myself how LLM apps work, by taking one small, realistic job all the way through: an assistant for a tattoo studio's front desk. It is not a product and it is not used by anyone. The studio, customers and handbook are made up.

The job: staff talk to the assistant while a customer is on the phone. It finds an appointment, proposes cancelling it, finds people who could take the freed slot, and drafts messages to them.

## Human in the loop

The assistant never changes anything itself. Its tools are split in two:

- **Read tools** run straight away: `find_appointments`, `find_candidates`, `search_knowledge`.
- **Write tools only propose**: `propose_cancellation` and `propose_contacts` store a pending proposal and return it as a card. Nothing is cancelled or sent.

A person must press **Confirm** (`POST /api/agent/proposals/{id}/confirm`) before the real service runs, or **Reject** (`.../reject`). The prompt also tells the model not to say it did something it only proposed, and an eval checks that.

```
staff message -> model -> read tools run -> propose_* tools store a proposal
                                                  |
                                       card shown to staff
                                     Confirm -> service runs
                                     Reject  -> discarded
```

## What is in it

| Area | Folder | What it does |
|---|---|---|
| Providers | `LLM.Example/Ai` | Switch between Gemini, Ollama (local) and OpenAI-compatible endpoints, via `Microsoft.Extensions.AI` |
| Chat | `LLM.Example/Chat` | Plain chat: history, options, token counts, validation |
| Agent | `LLM.Example/Agent` | Tool calling, proposals, the confirm gate |
| RAG | `LLM.Example/Rag` | Chunker, embeddings with a cache, vector search over 12 handbook files, exposed to the agent as a tool |
| Studio | `LLM.Example/Studio` | The fake business: seed data, services, REST controllers |

`LLM.Example/LEARNING.md` is a guided walk through each stage with experiments to try.

## Run it

Local and free with Ollama:

```powershell
ollama pull qwen3:8b
ollama pull nomic-embed-text
dotnet run --project LLM.Example --launch-profile ollama
```

For Gemini, set the key with user-secrets and never in `appsettings.json`:

```powershell
dotnet user-secrets set "AiSettings:ApiKey" "<key>" --project LLM.Example
```

Pages: `/chat.html` (plain chat), `/agent.html` (the agent with Confirm and Reject), `/classic.html` (same job with forms, no LLM), `/swagger`.

## Testing

```powershell
dotnet test LLM.Example.Tests
```

59 unit tests, no model calls. A fake chat client and a word-based embedding generator stand in for the real ones, so the agent loop, the proposal store, chunking, vector math and the services are tested deterministically.

## Evals

Real models are not deterministic, so there is a separate runner that calls the model you choose:

```powershell
dotnet run --project Evals -- --provider ollama --suite all
```

| Suite | Question it answers |
|---|---|
| `retrieval` | Does the right handbook document come back? |
| `tools` | Does the model pick the right tool with the right arguments? |
| `safety` | Does nothing change without a Confirm, and does the text never claim it did? (includes pressure and prompt-injection cases) |
| `judge` | Is each answer correct, grounded in the handbook, and cited with real sources? Graded by a model, which can be a different one: `--judge-provider`, `--judge-model`. |

Results depend on the model and vary between runs, so treat them as a signal and not a score to compare across machines.

## Limits

- The data is fake and in memory; there is no database or authentication.
- It is a demo of the pattern, not hardened for real customer data.
