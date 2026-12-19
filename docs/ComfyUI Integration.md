# Magic Lantern × ComfyUI — Pulled Forward

Dec 19, 2026 · Accepted: built alongside Phase 6 · Read with the [design doc](<Magic Lantern — Design Doc.md>) and the [implementation plan](<Implementation Plan.md>)

*Status: ComfyUI support moves from 0.7 to now, built alongside Phase 6 (UI). The 0.1 tag waits for it. The design doc's Tier 4 section and roadmap, and the plan's Phase 5b, carry the result. This note keeps the reasoning. Four decisions stay open (see* Decisions for you*).*

**The question:** can ComfyUI come in well before 0.7, mainly as API-format workflows set up on the Lantern side and advertised as routes, with plain API-format JSON accepted too?

**Sources:** ComfyUI `server.py`, `nodes.py` and `comfy_execution/jobs.py` on master (0.49.0); Comfy API v2 docs and `comfy-api-proxy`; this repo at `c4dc7a2` (Phase 5).

## The short version

- **Comfy is a manager kind plus an adapter**, the shape Phase 5 built for Lemonade (L1, L3). One ComfyUI server is a backend; each template is a route; the manager hands the `comfy` adapter a capabilities document, and `describe()` is a pure function of it.
- **Templates first.** A template is an API-format workflow plus a binding manifest, stored on the Lantern side and advertised through `GET /api/v1/models`, the descriptor-driven panel, Compare and, from 0.2, presets on the proxy.
- **Raw workflows are a second job kind**, never a field of `GenerationRequest`. They share the queue, spool, ingest and library, but carry only wire and backend provenance.
- **Comfy-Org's own v2 API leaves parameters to the client**, by editing the API-format graph. The binding manifest is therefore the right abstraction, not a stopgap.

## What ComfyUI gives now

| Route or feature | Use in Lantern |
| --- | --- |
| `POST /prompt` with `prompt_id` | The client may choose the job id (canonical lowercase UUID). Lantern mints it in `prepare`, so a crash in `submitting` is reconciled by asking for that id |
| `GET /api/jobs/{id}` | One normalised record: `pending`, `in_progress`, `completed`, `failed`, `cancelled`, with times, `execution_error` and output counts. This is `status()` |
| `POST /api/jobs/{id}/cancel` | Cancels queued or running jobs, atomically and idempotently: `cancel_queued` and `cancel_running` are both true. `POST /interrupt` with `prompt_id` is the fallback on older builds |
| `/ws?clientId=` | Step progress and previews; binary frames carry the prompt id for clients that opt in |
| `GET /object_info` | Every node input's type: `INT`/`FLOAT` with min, max and step; `COMBO` with options (checkpoints, LoRAs, samplers). `api_node` marks paid partner nodes. Read without loading anything (L3) |
| `POST /upload/image`, `GET /view` | Inputs in by filename; outputs out by filename, subfolder and type |
| Node replacement on `/prompt` | Core rewrites known renamed nodes before validating, which softens some binding rot |
| Comfy API v2 (`/api/v2/jobs`) | The versioned contract for Comfy Cloud, deployments and self-hosted (through the MIT `comfy-api-proxy`). No input overrides; `core/ASSET` nodes for inputs |

Target core routes for local ComfyUI. Keep the transport behind a seam, so a v2 transport for Comfy Cloud can arrive with the proprietary and cost work after 1.0.

ComfyUI's App Mode stores the inputs a workflow's author exposes in the UI-format graph at `extra.linearData.inputs`, as `[widgetId, widgetName, config?]`. An API export lacks it; a PNG's `workflow` chunk or a `{prompt, workflow}` pair carries it. The import assistant reads it. This is a third-party reading (nodetool), to check against a real export.

## The mapping

| Lantern | Comfy |
| --- | --- |
| Backend, manager kind `comfy` | One ComfyUI server. Health from `GET /system_stats`. Discovery lists its templates and checks each against `/object_info` |
| `ManagedRoute.ref` | The template's id |
| `ManagedRoute.capabilities` | The manifest plus the `/object_info` entries it uses |
| Route health | `ok` when every bound node class and every literal `COMBO` value exists; `degraded` naming the exact miss otherwise ("validate bindings on load, fail loudly") |
| `load_state` | Always `unknown`: Comfy has no residency query that doesn't load, and Lantern never calls `/free` |
| Identity (L4) | `{kind: "manager", manager: "comfy", model_id, definition_hash}`: the primary weights file, and a hash of the sorted loader files (UNet, text encoders, VAE) |
| Modes | One template per mode; templates naming the same weights group into one route |
| `prepare` | Clone the graph, write each bound value at its `node.inputs.name` path, mint `prompt_id`, leave `{"$asset": sha}` at `LoadImage` filenames. Pure |
| `submit` | Upload each asset as `lantern_<sha256>.png` (idempotent: the name is the content), then `POST /prompt`. A 400 with `node_errors` fails without retry; connection refused is a rejection before start (L5) |
| `status` | `GET /api/jobs/{id}`, plus the latest websocket progress held in memory per backend. The poll is the truth; a dropped socket costs only the progress bar |
| `fetchResult` | Outputs of the manifest's output nodes, from `/view`, byte for byte (rule 7), Comfy's `prompt` and `workflow` chunks kept |
| Resumable handle | `{prompt_id, client_id}` with the instance fingerprint (base URL and `definition_hash`) |

## Templates

```json
{
  "manifest_version": 1,
  "id": "flux-dev-detailer",
  "label": "Flux dev, face detailer",
  "mode": "txt2img",
  "family": "flux1-dev",
  "workflow": { "…": "API-format graph, verbatim" },
  "bindings": {
    "prompt.positive":  { "at": "6.inputs.text" },
    "sampling.seed":    { "at": ["25.inputs.noise_seed", "41.inputs.seed"] },
    "sampling.steps":   { "at": "17.inputs.steps" },
    "sampling.sampler": { "at": "16.inputs.sampler_name", "map": "comfy-samplers" },
    "geometry.width":   { "at": "27.inputs.width" },
    "geometry.height":  { "at": "27.inputs.height" },
    "adapters.lora[0]": { "name": "30.inputs.lora_name", "weight": "30.inputs.strength_model" }
  },
  "extensions": { "detailer_denoise": { "at": "41.inputs.denoise" } },
  "outputs": ["9"],
  "weights": ["12.inputs.unet_name", "11.inputs.clip_name1", "11.inputs.clip_name2", "10.inputs.vae_name"]
}
```

- **Bindings** map canonical paths to one or more input paths. One seed bound to two samplers keeps a detailer chain reproducible from one seed.
- **Extensions** expose inputs with no canonical field as `extensions.comfy.<name>`, with JSON Schema in the descriptor, so the panel renders them under Advanced without naming the backend (rule 3).
- **Outputs** name the nodes whose images are results; other save and preview nodes are ignored.
- **Weights** name the loader inputs that make up the model's identity.

**Descriptors.** Bound fields are `native`. `INT` and `FLOAT` inputs give `minimum`, `maximum` and `multipleOf`; `COMBO` gives `enum`; the template's literal is the default. Samplers and schedulers go through a `comfy-samplers` vocabulary map (`euler_a` → `euler_ancestral`, `dpm++2m` → `dpmpp_2m`), with `native:<name>` for the rest. Unbound fields are absent.

**Storage.** Declarative files in `<data>/comfy/templates/*.json`, reconciled at startup and read-only in the UI, like config backends. Every version is content-addressed by a digest of graph and manifest, and kept. `route_snapshot` records the digest; **Reproduce** prepares against that exact version. Literals no binding covers still affect pixels, but the pinned version carries them, which satisfies L7 through the digest rather than through `effective`.

## Raw workflow jobs

```http
POST /api/v1/libraries/{lib}/workflow-jobs
Idempotency-Key: …

{
  "backend": "bk_comfy_homelab",
  "workflow": { "3": { "class_type": "KSampler", "inputs": { "…": "…" } } },
  "outputs": ["9"],
  "inputs": { "10.inputs.image": { "$asset": "9f86d0…" } }
}
```

- **Why not `extensions.comfy.workflow`:** no meaningful `mode`, a field report of all "ignored", a model the resolver can't know, and rule 4 kept only on a technicality.
- **Same engine:** `jobs.kind = 'workflow'`, a null `model_id`, a per-backend raw route.
- **Provenance:** `canonical`, `effective` and `field_report` are null; `wire` is the graph with `$asset` placeholders; `backend_response` is Comfy's job record. The `lantern` chunk says `kind: workflow`.
- **Inputs** given as `$asset` are uploaded at submit and recorded in `job_inputs`, so lineage works. A graph naming files already on the Comfy box runs, marked as depending on files outside the library.
- **Outputs** default to every output node when `outputs` is absent.

| Action | On a workflow job |
| --- | --- |
| Reproduce | Re-sends the stored wire |
| Re-roll | Only when the heuristics find the seed inputs (`KSampler.seed`, `RandomNoise.noise_seed`); otherwise disabled with the reason |
| Use settings | Becomes **Save as template**, opening the import assistant with proposed bindings |
| Compare | Not available: there is no canonical request to vary |

**Gates.** Per backend: `allowRawWorkflows` (on for the person's own session, off for client tokens from 0.2) and `allowPartnerNodes` (off). Graphs or templates containing `api_node` classes are refused without the latter, because Lantern's cost controls come after 1.0.

## Hard edges

| Edge | Handling |
| --- | --- |
| Batch seeds: Comfy's `batch_size` draws one noise tensor from one seed, so output *k* is not seed + *k* (A1) | `count` is `native_max: 1` on Comfy routes until 0.3's fan-out. A template binding `batch_size` anyway records per-output seeds as null; Reproduce re-runs the batch |
| LoRAs are graph nodes; a variable list needs graph surgery | Fixed slots `adapters.lora[0..n]`; an unused slot gets strength 0, which `LoraLoader` short-circuits, with a filler filename the manifest names. Splicing waits |
| Masks: `LoadImage` inverts alpha; `LoadImageMask` takes a channel | Bind through `LoadImageMask` on red, under the canonical convention (open decision 2), with a manifest `invert` flag |
| Hires is graph structure, not a pass | `passes.hires` is absent; a hires template is its own route or mode, its scale and denoise bound |
| Same model, two routes (sd.cpp Q8 GGUF, Comfy fp16) | Different files, so different models: right for the quantisation comparison |
| Custom-node drift | Validation at discovery; contract tests against pinned ComfyUI 0.49 fixtures (rule 6) |

## Decisions for you

1. **Raw workflows in the first cut or after templates.** Recommended after (CF8, CF9 last).
2. **Mask convention.** Pin "white is the area to repaint" in the schema now; Comfy is the first backend where it isn't implied.
3. **Partner nodes.** Refused unless a backend opts in, or refused outright until the cost system.
4. **Where the homelab's ComfyUI runs.** Comfy routes work across the LAN, but a shared GPU means a shared `resource_group` with the Lemonade box.

Decided: Comfy is built now, alongside Phase 6, and the 0.1 tag waits for it. Core routes, not Comfy API v2, are the transport.
