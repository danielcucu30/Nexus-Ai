# Nexus Ai

Nexus Ai is a Flask and Ollama simulation for evolving digital personas inside the Nexus Ai world. Deb and Kai debate, spend Respect as energy, retrieve lore from local text files, branch timelines, and move toward the Nexus fusion concept.

## Current Features

- Metabolic loop: agents spend Respect to speak and enter stasis at zero.
- Local knowledge hub: `.txt` files in `knowledge_base/` are searched for relevant lore.
- Web grounding: DuckDuckGo can provide fallback context when local lore does not match.
- Timeline multiverse: `/save name` and `/load name` snapshot memory and relationship state.
- Live dashboard: Flask serves chat, stats, neural words, logs, pause/resume, tick speed, and timeline controls.
- Knowledge Base editor: inspect, create, and update local lore files from the dashboard.
- Long-term memory: important facts, events, questions, beliefs, world rules, decisions, and preferences are scored, stored, searched, edited, and recalled.
- Activity Monitor: see what the agents are doing, including file reads, web lookup, memory recall, prompt size, and current speaker state.
- Separate logs: AI conversation stays in `memory.json`; system/runtime logs stay in `system_log.json`.
- Server controls: start/stop Ollama and stop/restart Nexus Ai from the dashboard.
- Three-column dashboard: controls and lore on the left, conversation in the center, memory/activity/logs on the right.
- Agent roles: Deb is the experimental builder; Kai is the memory analyst.
- Conversation safety filters: system traces, transcript fragments, roleplay labels, and repeated recovery loops are quarantined instead of being reused as conversation.
- Local model: Ollama remains the default engine through `llm.py`.

## Setup

1. Install Python 3.11+.
2. Install Ollama from https://ollama.com.
3. Pull the default model:

```powershell
ollama pull tinyllama
```

4. Create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

5. Install dependencies:

```powershell
pip install -r requirements.txt
```

6. Run the app:

```powershell
python main.py
```

Or use the PowerShell launcher, which checks Ollama and starts Nexus Ai:

```powershell
.\scripts\Start-NexusAi.ps1
```

If Ollama cannot start, the launcher still starts the dashboard and writes notes to `nexus-startup.log`. Use this stricter mode only when you want startup to fail unless Ollama is available:

```powershell
.\scripts\Start-NexusAi.ps1 -RequireOllama
```

For a dashboard-only smoke check that does not advance memory:

```powershell
.\scripts\Start-NexusAi.ps1 -NoLoop
```

7. Open the dashboard on the same computer:

```text
http://127.0.0.1:5001
```

The network URL, such as `http://192.168.1.159:5001`, only works while `main.py` is running and Windows Firewall allows Python connections.

## Configuration

The app works without a `.env` file, using the defaults in `.env.example`. Set environment variables before running if you want to change the model, port, or simulation timing.

Important variables:

- `NEXUS_PORT`: Flask port. Default: `5001`.
- `NEXUS_TICK_SECONDS`: seconds between autonomous agent turns. Default: `12`.
- `NEXUS_AUTOSTART_LOOP`: set to `0` to serve the dashboard without advancing memory. Default: `1`.
- `OLLAMA_URL`: Ollama generation endpoint. Default: `http://localhost:11434/api/generate`.
- `OLLAMA_MODEL`: local Ollama model. Default: `tinyllama`.
- `OLLAMA_TIMEOUT`: seconds Nexus waits for Ollama before falling back. Default: `90`.
- `OLLAMA_NUM_PREDICT`: maximum generated tokens. Default: `12`.
- `OLLAMA_NUM_CTX`: prompt context window sent to Ollama. Default: `768`.
- `OLLAMA_KEEP_ALIVE`: how long Ollama keeps the model loaded. Default: `10m`.

## Commands

Use the dashboard controls or input box to steer the ecosystem.

- Normal text: adds your message as `Daniel Cucu` and gives the current speaker Respect.
- `/save name`: saves `timelines/name_mem.json` and `timelines/name_rel.json`.
- `/load name`: restores matching timeline memory and relationship files.
- Pause/Resume: stops or restarts autonomous Deb/Kai turns while keeping the dashboard live.
- Tick speed: changes the delay between autonomous turns for the current server session.
- Knowledge Base: select a lore file, edit the text, save it, or create a new `.txt` lore file.
- Long-Term Memory: inspect, search, add, edit, score, or delete durable memories.
- Activity Monitor: watch current agent activity, retrieval source, long-term memory usage, and recent runtime events.
- Server Controls: start or stop Ollama, stop Nexus Ai, or restart Nexus Ai.

After stopping Nexus Ai, the dashboard disconnects because `main.py` is no longer running. Start it again from PowerShell with:

```powershell
.\scripts\Start-NexusAi.ps1
```

Timeline names are cleaned to letters, numbers, `_`, `-`, and `.` so commands cannot write outside the timeline folder.

## Troubleshooting Ollama Timeouts

If the Ollama terminal shows lines like `500`, `/api/generate`, or `aborting completion request due to client closing the connection`, Nexus Ai was usually waiting too little time or more than one Nexus process was calling Ollama at once.

Current safeguards:

- Nexus Ai uses a single-instance lock so duplicate `python main.py` launches exit early.
- `OLLAMA_TIMEOUT` defaults to `90` seconds.
- `OLLAMA_NUM_PREDICT` defaults to `12`.
- `OLLAMA_NUM_CTX` defaults to `768`.
- `llm.py` serializes model calls so one process sends only one generation request at a time.

If the model still returns strange prompt text, the conversation filter blocks it and records the event in Activity Monitor instead of saving it into `memory.json`.

## Local API

- `GET /live`: recent history, agent stats, timelines, and current control state.
- `GET /activity`: current activity snapshot and recent activity events.
- `GET /neural_data`: current keyword cloud.
- `GET /inject?message=...`: enqueue a Maker message or slash command.
- `GET /control`: current pause and tick-speed state.
- `POST /control`: update pause or tick speed with JSON such as `{"paused": true}` or `{"tick_seconds": 5}`.
- `POST /timeline/save`: save a timeline with JSON `{"name": "MyBranch"}`.
- `POST /timeline/load`: load a timeline with JSON `{"name": "MyBranch"}`.
- `GET /knowledge`: list local lore files.
- `GET /knowledge/file.txt`: read a lore file.
- `POST /knowledge/file.txt`: update or create a lore file with JSON `{"text": "Lore text"}`.
- `GET /long_term_memory`: list memory counts and recent durable memories.
- `GET /long_term_memory?query=...`: search long-term memory.
- `POST /long_term_memory`: manually store a memory with JSON `{"agent": "Daniel Cucu", "text": "..."}`.
- `GET /long_term_memory/id`: fetch one durable memory.
- `PUT /long_term_memory/id`: edit text, agent, category, or importance.
- `DELETE /long_term_memory/id`: delete one durable memory.
- `GET /system/status`: check whether Nexus Ai and Ollama are reachable.
- `POST /system/ollama/start`: start Ollama.
- `POST /system/ollama/stop`: stop Ollama.
- `POST /system/nexus/stop`: stop Nexus Ai.
- `POST /system/nexus/restart`: restart Nexus Ai.
- `POST /maintenance/quarantine_internal`: move leaked system traces and malformed roleplay fragments out of active memory.

## Project Structure

```text
main.py              Flask routes, storage, knowledge retrieval, and simulation loop
llm.py               Ollama request wrapper and model configuration
memory.json          Active session history
system_log.json      Status/runtime log entries kept out of agent conversation
long_term_memory.json Durable categorized memory
quarantined_memory.json Cleaned or quarantined conversation/memory artifacts
relationships.json   Active Deb/Kai level and Respect state
facts.json           World definitions and mechanics notes
templates/           Dashboard HTML
static/              CSS and static assets
knowledge_base/      Local lore and rules searched by the Hub
timelines/           Saved memory and relationship branches
```

## Development Notes

- The Desktop source project was copied into this workspace. Keep future development in this folder so Codex and Git can track it.
- `memory.json`, `relationships.json`, and timeline JSON formats are preserved for compatibility.
- If Ollama is offline, `llm.py` returns `System error. Connection lost.` instead of crashing the app.
- JSON loading now tolerates missing, empty, or malformed files and falls back to defaults.
- Dashboard features and the recommended next ecosystem phase are documented in `docs/FEATURES_AND_NEXT_PHASE.md`.
- Script internals are documented in `docs/SCRIPT_GUIDE.md`.
- Step-by-step dashboard testing is documented in `docs/DASHBOARD_TEST_PLAN.md`.
- Backend hub, route, and function testing is documented in `docs/HUB_FUNCTION_TEST_PLAN.md`.
- The live source files now include comments that explain the major variables, functions, loops, filters, routes, and dashboard sections.

## Testing The Dashboard

Use this guide after changes or after restarting Nexus Ai:

```text
docs/DASHBOARD_TEST_PLAN.md
```

It explains how to test each panel and what result you should see for:

- Ecosystem controls.
- Server controls.
- Timelines.
- Knowledge Base.
- Stats and conversation.
- Long-term memory.
- Activity Monitor.
- System Log.
- Neural Words.
- Maintenance cleanup.
- Local API route checks.

For backend function testing, use:

```text
docs/HUB_FUNCTION_TEST_PLAN.md
```

It explains how to test the Hub, long-term memory, safety filters, timelines, server controls, and ecosystem loop one section at a time.

## Next Roadmap

- Improve long-term memory extraction with model-assisted summaries and stronger duplicate detection.
- Upgrade knowledge retrieval from simple keyword matching to scored retrieval across lore and long-term memory.
- Give Deb and Kai action choices such as observe, question, test, remember, summarize, and propose.
- Let agents create and maintain their own jobs/goals inside the ecosystem.
- Add explicit Nexus fusion behavior when both agents meet the chosen threshold.
- Optional external companion planning: the Kindroid MAX context increase can help draft larger backstories, journals, and character rules, but it does not change the local Ollama/Nexus Ai runtime unless we build a bridge later.
