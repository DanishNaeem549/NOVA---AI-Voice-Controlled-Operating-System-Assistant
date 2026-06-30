# NOVA — Phase 2: The Brain

An intelligent core that understands natural language, classifies intent, routes
work to the right AI model, and remembers — across one conversation and across
sessions — backed by SQLite.

## Architecture

```
nova/
├── brain/
│   ├── __init__.py          # public exports
│   ├── database.py          # SQLite layer (the ONLY file that writes SQL)
│   ├── models.py             # shared dataclasses (Message, CommandResult, ...)
│   ├── ai_engine.py          # OpenAI / Gemini / Claude providers + routing
│   ├── intent_classifier.py  # rule-based + AI-based + hybrid intent detection
│   ├── memory_engine.py      # short-term conversation + long-term memory
│   └── command_router.py     # the Command Processor — ties it all together
├── main.py                   # composition root + interactive CLI
├── test_smoke.py             # end-to-end test with fake providers (no API keys)
├── requirements.txt
└── .env.example
```

### Request flow

```
user text
   │
   ▼
CommandRouter.process()
   │
   ├─► MemoryEngine.get_context()        (load recent turns — context awareness)
   ├─► IntentClassifier.classify()       (rules first, AI fallback)
   ├─► dispatch to intent handler
   │      ├─ chat/question  → AIEngine.generate() → OpenAI/Gemini/Claude
   │      ├─ reminder_set   → INSERT INTO reminders
   │      ├─ memory_store   → MemoryEngine.remember_fact() → settings table
   │      └─ settings_*     → INSERT/SELECT settings
   ├─► MemoryEngine.log_turn() ×2        (persist user + assistant turns)
   ├─► log to commands table
   ▼
CommandResult(success, response, intent, model_used, data)
```

## SOLID principles applied

| Principle | Where |
|---|---|
| **S**ingle Responsibility | `Database` only does SQL. `ConversationMemory` only does short-term context. `LongTermMemoryStore` only does durable facts. `IntentClassifier` implementations only classify. `CommandRouter` only orchestrates. |
| **O**pen/Closed | New AI providers: add one class implementing `AIProvider`, no existing code changes. New intents: add one `IntentType` value + one handler method, register it in `_handlers`. |
| **L**iskov Substitution | Any `AIProvider` (OpenAI/Gemini/Claude) is interchangeable wherever `AIEngine` expects one. Any `IntentClassifier` (rule/AI/hybrid) is interchangeable wherever the router expects one. |
| **I**nterface Segregation | `AIProvider` exposes only `generate`/`is_available`. `IntentClassifier` exposes only `classify`. Consumers never depend on methods they don't use. |
| **D**ependency Inversion | `CommandRouter`, `AIIntentClassifier`, and `HybridIntentClassifier` all take their dependencies as constructor arguments (the abstractions `AIEngine`, `IntentClassifier`, `MemoryEngine`), never instantiate concrete implementations themselves. All wiring happens once, in `main.py`'s composition root. |

## Database schema

| Table | Purpose |
|---|---|
| `users` | registered NOVA users, with a JSON `preferences` blob |
| `conversations` | every message (role, content, intent, model used) — the source of truth for conversation history and context |
| `commands` | audit log of every command processed, its intent, and outcome |
| `reminders` | user-scheduled reminders (`message`, `remind_at`, `is_done`) |
| `settings` | generic per-user key/value store; also doubles as the **long-term memory** store under the `memory:<topic>` key namespace |

## Features

- **Command Processor** (`command_router.py`) — single pipeline every message goes through: context → intent → routing → persistence → response.
- **Intent Classification** (`intent_classifier.py`) — fast regex rules for clear cases, AI fallback (via any configured provider) for ambiguous input, returned as structured JSON.
- **Context Awareness** — every AI call is given the last N turns of the current session (`MemoryEngine.get_context`), so follow-up questions work correctly.
- **Conversation Memory** — full history persisted to `conversations`, retrievable per `user_id` + `session_id`.
- **Long-Term Memory** — "remember that I'm vegetarian" persists across sessions in `settings`, injected into the system prompt on every future chat turn via `build_memory_context()`.
- **AI Model Routing** — `AIEngine` picks a provider by explicit request, by a `task_routes` map (e.g. route classification to OpenAI, deep reasoning to Claude, casual chat to Gemini), or a default, with automatic fallback to whichever provider actually has credentials configured.
- **Multi-turn conversations** — `session_id` scopes a conversation; same `user_id` can run many parallel sessions.

## Setup

```bash
cd nova
pip install -r requirements.txt
cp .env.example .env
# edit .env and add at least ONE of: OPENAI_API_KEY, GEMINI_API_KEY, ANTHROPIC_API_KEY
python main.py
```

## Testing without API keys

```bash
python test_smoke.py
```

This runs the entire pipeline (intent classification → routing → memory →
SQLite persistence) against a `FakeProvider`, so you can validate the brain's
wiring with zero network calls or API keys.

## Usage as a library

```python
from main import NovaBrain

nova = NovaBrain(db_path="nova.db", default_provider="claude")

result = nova.chat(user_id="alice", session_id="session-1", text="Remind me to drink water in 20 minutes")
print(result.response)        # "Got it — I'll remind you to ..."
print(result.intent)          # "reminder_set"

result = nova.chat(user_id="alice", session_id="session-1", text="What's the capital of France?")
print(result.response)        # routed to AI model
print(result.model_used)      # e.g. "claude:claude-sonnet-4-6"

nova.close()
```

## Extending

- **Add a 4th AI provider**: subclass `AIProvider`, implement `is_available()` and `generate()`, pass an instance into `AIEngine(providers=[...])`.
- **Add a new intent**: add a value to `IntentType`, add a `_handle_xxx` method to `CommandRouter`, register it in `self._handlers`.
- **Change routing strategy**: pass a custom `task_routes` dict to `AIEngine`, or replace `_resolve_provider` with your own logic (e.g. cost-based, latency-based).
- **Swap SQLite for Postgres later**: only `database.py` needs to change — every other module depends on `Database`'s `execute`/`query`/`fetch_one` interface, not on SQLite directly.
