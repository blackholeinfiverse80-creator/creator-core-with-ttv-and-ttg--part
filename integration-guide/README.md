# TTG/TTV → BHIV Pipeline Integration Guide

**Task**: TANTRA System Convergence  
**Owner**: Siddhesh Narkar (Prompt Runner + Bucket)  
**Connects to**: Aman Pal (Core), Vijay Dhawan (InsightBridge), Vinayak Tiwari (Testing)

---

## What Already Exists (Do NOT touch)

All the code for this integration is already written and sitting in the repo. Your job is to wire it up and prove it works — not write new code.

| File | What it does |
|------|-------------|
| `src/adapters/tantra_bridge.py` | Main orchestrator — routes TTG/TTV through the full pipeline |
| `src/adapters/ttg_input_normalizer.py` | Converts TTG input → unified prompt string |
| `src/adapters/ttv_input_normalizer.py` | Converts TTV input → unified prompt string |
| `src/adapters/ttg_output_adapter.py` | Transforms Core output → TTG format (thin layer, outside Core) |
| `src/adapters/ttv_output_adapter.py` | Transforms Core output → TTV format (thin layer, outside Core) |
| `ttg_ttv_api.py` | FastAPI app exposing `/ttg/generate`, `/ttv/generate`, `/tantra/validate` on port 8006 |
| `integration_bridge.py` | Full pipeline orchestrator (port 8004) |
| `bhiv_bucket.py` | Artifact storage only — store/retrieve, nothing else (port 8005) |
| `bhiv_config.py` | All URLs and ports in one place |

---

## The Mandatory Flow (TANTRA Law — No Exceptions)

```
TTG/TTV Input
    ↓
Input Normalizer          ← converts to unified prompt string
    ↓
Prompt Runner :8003       ← POST /generate  →  structured instruction (A1)
    ↓
Creator Core :8000        ← POST /creator-core/generate-blueprint  →  blueprint (A2)
    ↓
BHIV Core :8001           ← POST /core  →  execution result (A3)
    ↓
Output Adapter            ← thin transform, outside Core, Core output unchanged
    ↓
Bucket :8005              ← stores A1→A4, trace_id indexed
    ↓
TTG/TTV Output (A4)
```

**BHIV Core is the ONLY execution authority. Nothing executes without going through it.**

---

## What You Need to Run

### 1. Start all 5 services (5 terminals or use `start_bhiv_pipeline.py`)

```bash
# Terminal 1 — Prompt Runner
cd prompt-runner01
python run_server.py 8003

# Terminal 2 — Creator Core
cd creator-core/Core-Integrator-Sprint-1.1
python main.py

# Terminal 3 — BHIV Core
python -m uvicorn main:app --host 0.0.0.0 --port 8001

# Terminal 4 — Bucket
python bhiv_bucket.py

# Terminal 5 — TTG/TTV API (the new one)
python ttg_ttv_api.py
```

Or all at once:
```bash
python start_bhiv_pipeline.py
```

### 2. Verify all services are up

```bash
curl http://localhost:8003/health
curl http://localhost:8000/
curl http://localhost:8001/
curl http://localhost:8005/bucket/stats
curl http://localhost:8006/health
```

---

## Phase-by-Phase: What to Do

### Phase 1 — Input Normalization (already coded)

The normalizers are in `src/adapters/`. They take TTG/TTV-specific dicts and return a plain prompt string. No Core calls inside them.

TTG required field: `game_type`  
TTV required field: `video_type`

Test the normalizer directly:
```python
from src.adapters.ttg_input_normalizer import TTGInputNormalizer
n = TTGInputNormalizer()
print(n.normalize({"game_type": "adventure", "theme": "fantasy", "difficulty": "hard", "player_count": 2}))
# → "Create a adventure game with fantasy theme for 2 player(s) at hard difficulty level"
```

### Phase 2 — Pipeline Hook (already coded in `tantra_bridge.py`)

`TANTRAIntegrationBridge._execute_pipeline()` does:
1. Calls Prompt Runner `/generate` with the unified prompt
2. Calls BHIV Core `/core` with the instruction (Core handles blueprint internally)

The bridge does NOT call Creator Core directly — Core handles that internally. This is intentional.

### Phase 3 — Output Adapter (already coded)

`TTGOutputAdapter.transform(core_output)` and `TTVOutputAdapter.transform(core_output)` run AFTER Core returns. They only read from `core_output["result"]` and `core_output["execution_envelope"]`. They do not modify Core output.

### Phase 4 — Artifact Trace Validation

Every request through `tantra_bridge.py` gets a `trace_id` (`ttg_trace_<timestamp>` or `ttv_trace_<timestamp>`).

The `integration_bridge.py` `ArtifactGraph` stores A1→A4 to the Bucket via `POST /bucket/store`.

To verify a trace was stored:
```bash
curl http://localhost:8005/bucket/trace/<trace_id>
```

### Phase 5 — Replay Test

```bash
# Get a trace_id from a previous run, then:
curl http://localhost:8004/pipeline/replay/<trace_id>
```

Check that `deterministic_hash` matches between two runs with the same input.

### Phase 6 — System Isolation Check

```bash
curl http://localhost:8006/tantra/validate
```

Expected response:
```json
{
  "tantra_compliant": true,
  "system_boundaries": "enforced",
  "component_checks": {
    "prompt_runner_accessible": true,
    "bhiv_core_accessible": true,
    "bucket_accessible": true
  }
}
```

If any component is down, TTG/TTV requests will fail — that's the enforcement working correctly.

---

## API Contracts

### TTG Request → `POST http://localhost:8006/ttg/generate`

```json
{
  "game_type": "adventure",
  "theme": "fantasy",
  "difficulty": "hard",
  "player_count": 2,
  "description": "Create a dungeon crawler"
}
```

### TTG Response

```json
{
  "status": "success",
  "product": "ttg",
  "trace_id": "ttg_trace_1234567890.123",
  "ttg_output": {
    "game_content": { "title": "...", "description": "...", "genre": "...", "mechanics": [], "objectives": [] },
    "gameplay_structure": { "levels": [], "progression": {}, "difficulty_curve": "linear", "player_actions": [] },
    "assets": { "characters": [], "environments": [], "items": [], "audio": {} },
    "metadata": { "execution_id": "...", "trace_id": "...", "timestamp": "...", "status": "success" }
  },
  "artifact_chain": {
    "execution_id": "...",
    "input_hash": "...",
    "output_hash": "...",
    "semantic_hash": "...",
    "timestamp": "..."
  },
  "pipeline_metadata": {
    "original_input": { "game_type": "adventure", "..." : "..." },
    "unified_prompt": "Create a adventure game with fantasy theme...",
    "timestamp": "..."
  }
}
```

### TTV Request → `POST http://localhost:8006/ttv/generate`

```json
{
  "video_type": "tutorial",
  "topic": "Python basics",
  "duration": "5min",
  "style": "animated",
  "voice": "professional",
  "description": "Create a Python basics tutorial"
}
```

### TTV Response

```json
{
  "status": "success",
  "product": "ttv",
  "trace_id": "ttv_trace_1234567890.456",
  "ttv_output": {
    "video_script": { "title": "...", "narration": "...", "scenes": [], "dialogue": [], "captions": [] },
    "audio_requirements": { "voice_type": "neutral", "background_music": "none", "sound_effects": [], "audio_style": "standard" },
    "visual_elements": { "style": "standard", "animations": [], "transitions": [], "graphics": [], "text_overlays": [] },
    "timeline": [ {"timestamp": "0:00", "event": "intro"}, {"timestamp": "0:05", "event": "main_content"} ],
    "metadata": { "execution_id": "...", "trace_id": "...", "timestamp": "...", "status": "success" }
  },
  "artifact_chain": { "execution_id": "...", "input_hash": "...", "output_hash": "...", "semantic_hash": "...", "timestamp": "..." },
  "pipeline_metadata": { "original_input": {}, "unified_prompt": "...", "timestamp": "..." }
}
```

---

## Deliverables Checklist

| # | Deliverable | How to get it |
|---|-------------|---------------|
| 1 | TTG integration proof (input → output JSON) | Run `POST /ttg/generate`, save response |
| 2 | TTV integration proof (input → output JSON) | Run `POST /ttv/generate`, save response |
| 3 | Artifact chain for both flows | `GET /bucket/trace/<trace_id>` for each |
| 4 | Replay proof (TTG + TTV) | `GET /pipeline/replay/<trace_id>`, compare `deterministic_hash` |
| 5 | System boundary validation | `GET /tantra/validate` response |
| 6 | Updated GitHub repo | Push everything |
| 7 | `review_packets/ttg_ttv_integration_v1.md` | Already exists — update with live JSON proofs |

---

## Failure Conditions (Task is FAILED if any of these are true)

- TTG or TTV calls BHIV Core or Creator Core directly — bypassing Prompt Runner
- Creator Core executes without going through BHIV Core
- Any request completes without a `trace_id` and A1→A4 artifact chain in Bucket
- Replay returns different `deterministic_hash` for same input
- Bucket does anything other than store/retrieve (no logic, no reconstruction)
- Output adapters modify Core's response before it's stored
- `review_packets/ttg_ttv_integration_v1.md` is missing or has no live JSON

---

## Common Issues

**Prompt Runner returns 422 / validation error**  
→ Check the prompt field name. It expects `{"prompt": "..."}` at `POST /generate`.

**BHIV Core returns 404 on `/core`**  
→ Confirm `main.py` is running on port 8001 and the route is `/core` not `/execute`.

**`tantra_bridge.py` skips Creator Core**  
→ That's correct. `TANTRAIntegrationBridge` sends instruction directly to BHIV Core. Core handles blueprint generation internally. Do not add a Creator Core call here.

**Artifact chain shows `"execution_id": "unknown"`**  
→ Core's response doesn't include `execution_envelope` at the top level. Check if it's nested under `result`. The `_extract_artifact_chain` method in `tantra_bridge.py` already handles this fallback.

**`/tantra/validate` returns `tantra_compliant: false`**  
→ One or more services are down. Check which `component_checks` is `false` and restart that service.

---

## Port Reference

| Service | Port | Start command |
|---------|------|---------------|
| Creator Core | 8000 | `cd creator-core/Core-Integrator-Sprint-1.1 && python main.py` |
| BHIV Core | 8001 | `python -m uvicorn main:app --host 0.0.0.0 --port 8001` |
| Prompt Runner | 8003 | `cd prompt-runner01 && python run_server.py 8003` |
| Integration Bridge | 8004 | `python integration_bridge.py` |
| Bucket | 8005 | `python bhiv_bucket.py` |
| TTG/TTV API | 8006 | `python ttg_ttv_api.py` |
