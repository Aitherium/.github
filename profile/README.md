# The Aither World

**An operating system for agents.** A Linux you can hand to one, the runtimes it
works in, and the tools it works with.

Every brick below **installs on its own, runs offline, and needs no account.**

![bricks](https://img.shields.io/badge/bricks-98-4c6ef5)
![publishing metrics](https://img.shields.io/badge/publishing%20live%20metrics-98%2F98-4c6ef5)
![planned](https://img.shields.io/badge/named%20%26%20not%20yet%20built-4-8a8a99)

➤ **[Browse the whole ecosystem](https://aitherium.github.io/)** — live, from each repo's own manifest.

---

## The bricks, in layers

**`awharness`** — the super agent harness. One name for the kit, the shell and the bricks an agent works with, taken together. It is a harness that sits above other harnesses: the shell drives Google Antigravity, Claude Code, Codex and the rest as real products, and the bricks give every one of them the same memory, jobs, leases, permits and tools.

- **Today:** Turnkey one-line installers (`curl -fsSL https://aitherium.com/install.sh | sh` on macOS/Linux, `irm https://aitherium.com/install.ps1 | iex` on Windows, or zero-Python `uv` via `awdk/install/install.{sh,ps1}`) install `awdk`, wire the wizard, and `adk harness up` brings up the local harness daemons (`hookd`, `awsh`, `aw-hub`), checks installed bricks (`adk harness parts`), and auto-wires detected coding agents (`adk antigravity setup`, `adk claude setup`). Individual optional bricks also install standalone (`pip install awdk`, `npm i -g @aitherium/awsh`), and the standalone `awharness` umbrella CLI repo is live (`pip install git+https://github.com/Aitherium/awharness.git`, PyPI publish pending next rate-limit window).
- **Planned, not built:** Publish the `awharness` umbrella package to PyPI so every composed brick installs together under one `pip install awharness` command.
- **Composed (15, bold below):** `awdk` `awsh` `awskills` `awm` `awgraph` `awrun` `awrise` `awgit` `awpermit` `awrelay` `awnode` `awneuron` `awrepl` `awrecurse` `awpatch`

It is one of a family:

| name | reads as | what it does | bricks it composes | members that are not bricks |
|---|---|---|---|---|
| **`awharness`** | Aither World Harness | The super agent harness | `awdk` `awsh` `awskills` `awm` `awgraph` `awrun` `awrise` `awgit` `awpermit` `awrelay` `awnode` `awneuron` `awrepl` `awrecurse` `awpatch` | — |
| **`awmodel`** | Aither World Model | Predict what the world does next | `awpredict` `awgym` `awm` | `WorldModel` (service) · `system-world-model` (library) · `LatentPredictor` (library) · `LearnedWorldModel` (library) · `gym-world-model-tools` (tools) |
| **`awengine`** | Aither World Engine | Run worlds, and imagine what comes next in them | `awsaga` | `AitherSaga` (service) · `Prometheus` (service) · `AitherCNS` (service) · `Prospector` (module) |

**`awmodel`** — The pieces that predict what an environment does next and score how wrong the prediction was. An agent run by the harness asks it before acting; a world run by the engine is one of the things it is asked about.

- **Today:** The unified `awmodel` facade ships on PyPI (`pip install awmodel`) and joins `awpredict` (a JEPA-style latent predictor and lighter transition model), `awm` tabular dynamics, `awgym`, and live world-model journals behind one CLI and API. The remaining platform parts (belief graph over fleet events, system world model, and planner predictors) stay internal fleet services.
- **Planned, not built:** Bridge the internal platform fleet predictors behind the same standalone `awmodel` interface with shared checkpointing and cross-host replay.
- **Start here:** `awmodel`
- **`awm` is also composed by another sibling, on purpose:** Memory is composed by the harness, and its `awm_world_state` and `awm_predict` tools encode remembered state and predict an action's outcome from it, which is this grouping's job too.
- `WorldModel` (service, not a brick): One belief graph over fleet events — entities, relations and what is expected next.
- `system-world-model` (library, not a brick): A model of the platform itself — which services are about to fail, and what happens if one does.
- `LatentPredictor` (library, not a brick): A JEPA-style latent predictor that records the transitions that surprised it.
- `LearnedWorldModel` (library, not a brick): A small neural transition predictor for the planner, with a lookup table until it has seen enough.
- `gym-world-model-tools` (tools, not a brick): The gym's model as tools — encode a grid, predict the next one, score the surprise, train.

**`awengine`** — The pieces that run a world: a story takes a turn a checker can refuse, a simulation advances by a tick, and the platform's own senses are rolled forward as a dream. The harness runs the agents that live in these worlds; the model is what predicts them.

- **Today:** One brick, `awsaga`, is registered and not yet installable, and the standalone Apache-2.0 `awengine` facade package (tick-based simulation, continuity checking, and latent imagination CLI) is live on GitHub (`pip install git+https://github.com/Aitherium/awengine.git`, PyPI publish pending next rate-limit window). The rest are fleet services, not packages: AitherSaga keeps story projects and turns, Prometheus is the tick-based world simulation (not the metrics product, which is a different service), AitherCNS fuses the platform's senses into one state and rolls it forward, and Prospector is a failure-forecast head inside AitherCNS. AitherCNS and Prospector are off unless switched on.
- **Planned, not built:** Publish `awengine` to PyPI and connect world packs directly to the shared simulation and imagination facade behind one command.
- **Start here:** `saga_continuity_check`
- `AitherSaga` (service, not a brick): Story projects, characters, places and turns, with a continuity check.
- `Prometheus` (service, not a brick): The world simulation — lives, factions, economy and weather, advanced tick by tick.
- `AitherCNS` (service, not a brick): Fuses the platform's senses into one state and rolls it forward — digest, imagine, dream.
- `Prospector` (module, not a brick): A failure-forecast head inside AitherCNS — what the fleet's telemetry is imagined to do next.

Products built from these bricks:

| product | reads as | what it is | try it | page |
|---|---|---|---|---|
| **`awtab`** | Aither World Tab | A whole agent in one browser tab | [aitherium.com/gobbonet/chat.html](https://aitherium.com/gobbonet/chat.html) | [https://aitherium.com/awtab](https://aitherium.com/awtab) |
| **`awzeal`** | Aither World Zeal | The 1.2 MB sovereign inference engine (Zeal Core · Zeal Forge · Zeal Web · Zeal Gate) | [blog.aitherium.com/blog/awzeal-blackwell-cuda-zero-copy-spark-5090](https://blog.aitherium.com/blog/awzeal-blackwell-cuda-zero-copy-spark-5090) | [https://aitherium.com/awzeal](https://aitherium.com/awzeal) |

**`awtab`** — One browser tab runs a 1-bit or ternary language model on the visitor's GPU through WebGPU (or zero-libc WebCPU WASM fallback), a tool-calling agent loop, an on-device embedder, and a real Linux 7.x kernel sandbox compiled to WebAssembly (pithings/unkernel). There is no inference server: the model, the tools, the search, and the Linux sandbox all run inside the tab.

- **Today:** Live in a WebGPU browser at aitherium.com/gobbonet/chat.html and aitherium.com/os/. PrismML Bonsai models (1.7B, 4B, and 27B PQ2_0) run on the visitor's GPU with 4-bit KV quantization; pithings/unkernel (Linux 7.3.4+ aarch64 WASM, dynamically loaded with MIT + GPL-2.0-only licences) powers the linux_exec agent tool and Terminal linux mode.
- **Planned, not built:** Reloading with no network, the smaller 384-d embedder in the tab, and measurements on more than one class of GPU. None of these is done yet. awtab is a page, not a package: nothing by this name is on npm or PyPI.
- **Claim, checked 2026-11-28:** As of 28 November 2026 we found no other browser stack that runs a 1-bit or ternary model, a tool-calling agent loop, an on-device embedder, and a real Linux 7.x WASM kernel sandbox together in one tab, with no inference server.
- **Limit:** It needs a browser with WebGPU for GPU speeds (WebCPU WASM fallback runs on CPU-only devices).
- **Limit:** The first load downloads 248 MB (1.7B) to 950 MB (4B) before the first answer; after that the browser cache serves it.
- **Limit:** Search downloads its embedder (the 1024-d one) the first time it is used.
- **Limit:** Measured on one GPU class (RTX 5090 Blackwell) only, and reloading with no network has not been tested.
- **Built from:** `awkit`; not bricks: `webml-runtime` (library) · `tab-tool-loop` (library) · `tab-linux-sandbox` (module) · `tab-embedder` (module) · `gobbonet-chat` (module)
- `webml-runtime` (library, not a brick): Runs the 1-bit and ternary models on the visitor's GPU through WebGPU. Proprietary, and withheld from the public awkit package.
- `tab-tool-loop` (library, not a brick): The agent loop in the tab — the model asks for a tool, a worker runs it, the answer goes back to the model.
- `tab-linux-sandbox` (module, not a brick): Boots pithings/unkernel (Linux 7.3.4+ aarch64 in WebAssembly, dynamically loaded from /unkernel/web.mjs) inside the tab for linux_exec and Terminal linux mode.
- `tab-embedder` (module, not a brick): Turns text into vectors on the visitor's GPU, inside the tab, so search needs no embedding server.
- `gobbonet-chat` (module, not a brick): The chat page people open, wired to the model, the tools and the embedder in the tab.

**`awzeal`** — Aither Zeal (awzeal) is a 1.2 MB zero-dependency ternary/1-bit inference runtime family spanning four execution targets: Zeal Core (87 KB x86_64 / 134 KB zero-libc ARM64 for desktop CPU, Pixel 10, and WASM Linux), Zeal Forge (full-GPU-resident Blackwell/Ada CUDA for RTX 5090, RTX 4070, and zero-copy unified DGX Spark), Zeal Web (WebGPU browser inference), and Zeal Gate (N-candidate subset router scoring). Deployed across fleets via AitherZero playbooks, awsh, and Aither Handoff.

- **Today:** Live-verified end-to-end on RTX 5090 (sm_120: 108.57 tok/s 4B in 1.03 GiB VRAM, 45.78 tok/s 27B in 6.73 GiB VRAM, 4.34x subset router speedup), ARM64 DGX Spark (sm_121: 82.59 tok/s p50 AitherZeal-35B-v2 in 9.04 GiB zero-copy unified), and Pixel 10 ARM64 (134 KB zero-libc .so). awzeal-core v1.0.0 is Apache-2.0; v1.1.0+ is dual-licensed AGPL-3.0 + Aitherium Commercial License.
- **Planned, not built:** awzeal-core v1.2: per-request LoRA GGUF loading (issue #2), multi-turn prefix KV/state cache + official Windows CUDA CI binaries (issue #3), and Qwen4-35B-A3B LoRA trainer + adapter.gguf converter (issue #4).
- **Claim, checked 2026-12-08:** As of 8 December 2026 Aither Zeal serves 1-bit/ternary 4B, 27B, and 35B-A3B MoE models in minimal zero-libc runtimes on RTX 5090, DGX Spark (82.59 tok/s p50 batch=1 with prefix KV cache), Pixel 10 ARM64, and browser WebGPU.
- **Limit:** Official signed Windows CUDA CI binaries are still tracked in Aitherium/awzeal-core#3 (Linux x86_64 + ARM64 + Android ARM64 ship today).
- **Limit:** Per-request LoRA GGUF hot-swapping and top-k logprobs are tracked in Aitherium/awzeal-core#2.
- **Limit:** Native Qwen4-35B-A3B LoRA training and adapter.gguf export are tracked in Aitherium/awzeal-core#4.
- **Limit:** awzeal-core v1.1.0+ is dual-licensed AGPL-3.0 + Aitherium Commercial License (v1.0.0 remains Apache-2.0).
- **Built from:** `awdk` `awsh` `awnode`; not bricks: `zeal-core` (library) · `zeal-forge` (module) · `zeal-web` (library) · `zeal-gate` (module)
- `zeal-core` (library, not a brick): Zero-libc C/CUDA inference core and PLE host/unified weight loader.
- `zeal-forge` (module, not a brick): Multi-arch Blackwell/Ada CUDA runtime installer and AitherZeal-35B GGUF mirror manifest.
- `zeal-web` (library, not a brick): Zero-install WebAssembly / WebGPU browser inference engine paired with TabKernel.
- `zeal-gate` (module, not a brick): Candidate-subset routing and browser/edge ternary quantization kernels.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://aitherium.github.io/brick-map-dark.svg">
  <img alt="awharness: 107 bricks in 8 layers — Harness, Memory and knowledge, Reasoning and learning, Work, Trust, Reach, Senses and media, Substrate" src="https://aitherium.github.io/brick-map-light.svg">
</picture>

| layer | what it is for | bricks |
|---|---|---|
| **Harness** | Build an agent, run it, and drive other agent harnesses. | [**awsh**](https://github.com/Aitherium/awsh) · [**awdk**](https://github.com/Aitherium/awdk) · [**awskills**](https://github.com/Aitherium/awskills) · [**awrepl**](https://github.com/Aitherium/awrepl) · [awcode](https://github.com/Aitherium/awcode) · [awpack](https://github.com/Aitherium/awpack) · [awflow](https://github.com/Aitherium/awflow) · [awsettings](https://github.com/Aitherium/awsettings) · [awfocus](https://github.com/Aitherium/awfocus) · [awcap](https://github.com/Aitherium/awcap) |
| **Memory and knowledge** | What an agent remembers, and what it can look up. | [**awm**](https://github.com/Aitherium/awm) · [**awgraph**](https://github.com/Aitherium/awgraph) · [awbrain](https://github.com/Aitherium/awbrain) · [awknowledge](https://github.com/Aitherium/awknowledge) · [awkno](https://github.com/Aitherium/awkno) · [awembed](https://github.com/Aitherium/awembed) · [awmine](https://github.com/Aitherium/awmine) · [awindex](https://github.com/Aitherium/awindex) · [awfind](https://github.com/Aitherium/awfind) · [awresearch](https://github.com/Aitherium/awresearch) |
| **Reasoning and learning** | Think a hard question through, decide, and improve from the result. | [**awrecurse**](https://github.com/Aitherium/awrecurse) · [**awpredict**](https://github.com/Aitherium/awpredict) · [**awneuron**](https://github.com/Aitherium/awneuron) · [**awgym**](https://github.com/Aitherium/awgym) · [awreason](https://github.com/Aitherium/awreason) · [awprism](https://github.com/Aitherium/awprism) · [awdecide](https://github.com/Aitherium/awdecide) · [awdelphi](https://github.com/Aitherium/awdelphi) · [awevolve](https://github.com/Aitherium/awevolve) · [awrena](https://github.com/Aitherium/awrena) · [awclassify](https://github.com/Aitherium/awclassify) · [awtoll](https://github.com/Aitherium/awtoll) · [awbench](https://github.com/Aitherium/awbench) |
| **Work** | Jobs, schedules, version control and the files work leaves behind. | [**awrun**](https://github.com/Aitherium/awrun) · [**awrise**](https://github.com/Aitherium/awrise) · [**awgit**](https://github.com/Aitherium/awgit) · [awpool](https://github.com/Aitherium/awpool) · [awedgerunner](https://github.com/Aitherium/awedgerunner) · [awrecover](https://github.com/Aitherium/awrecover) · [awstorage](https://github.com/Aitherium/awstorage) · [awrtifact](https://github.com/Aitherium/awrtifact) · [awshare](https://github.com/Aitherium/awshare) · awsync *(merged)* · [awreport](https://github.com/Aitherium/awreport) · awlog *(planned)* · [awtax](https://github.com/Aitherium/awtax) · [awsuite](https://github.com/Aitherium/awsuite) |
| **Trust** | Who is calling, what they may do, and the record of what they did. | [**awpermit**](https://github.com/Aitherium/awpermit) · [**awpatch**](https://github.com/Aitherium/awpatch) · [awnest](https://github.com/Aitherium/awnest) · [awprove](https://github.com/Aitherium/awprove) · [awseal](https://github.com/Aitherium/awseal) · [awdit](https://github.com/Aitherium/awdit) · [awbac](https://github.com/Aitherium/awbac) · [awiam](https://github.com/Aitherium/awiam) · [awwall](https://github.com/Aitherium/awwall) · [awnboard](https://github.com/Aitherium/awnboard) · [awscope](https://github.com/Aitherium/awscope) · [awgov](https://github.com/Aitherium/awgov) |
| **Reach** | Messages, people, devices and the network between them. | [**awrelay**](https://github.com/Aitherium/awrelay) · [awlert](https://github.com/Aitherium/awlert) · [awask](https://github.com/Aitherium/awask) · [awmail](https://github.com/Aitherium/awmail) · [awdiscord](https://github.com/Aitherium/awdiscord) · [awdiscourse](https://github.com/Aitherium/awdiscourse) · [awdesk](https://github.com/Aitherium/aitheros-ui) · awmobile *(not published)* · [awcopilot](https://github.com/Aitherium/awcopilot) · [awtunnel](https://github.com/Aitherium/awtunnel) · [awnet](https://github.com/Aitherium/awnet) · [awport](https://github.com/Aitherium/awport) · [awplay](https://github.com/Aitherium/awplay) · [awcrowd](https://github.com/Aitherium/awcrowd) · [awgather](https://github.com/Aitherium/awgather) · [awspace](https://github.com/Aitherium/awspace) |
| **Senses and media** | See, hear, browse, render and show. | **awsaga** *(planned)* · [awbrowse](https://github.com/Aitherium/awbrowse) · [awvoice](https://github.com/Aitherium/awvoice) · [awvision](https://github.com/Aitherium/awvision) · [awscreen](https://github.com/Aitherium/awscreen) · [awxr](https://github.com/Aitherium/awxr) · [awblackbox](https://github.com/Aitherium/awblackbox) · [awcams](https://github.com/Aitherium/awcams) · [awstream](https://github.com/Aitherium/awstream) · [awkit](https://github.com/Aitherium/awkit) · [awbeads](https://github.com/Aitherium/awbeads) · [awsprite](https://github.com/Aitherium/awsprite) · [awavatar](https://github.com/Aitherium/awavatar) · [awdeck](https://github.com/Aitherium/awdeck) · [awmusic](https://github.com/Aitherium/awmusic) · awforge *(planned)* · mediaforge *(not published)* · awiris *(planned)* · [gawbbonet](https://github.com/Aitherium/gawbbonet) · [awexpress](https://github.com/Aitherium/awexpress) |
| **Substrate** | The OS, the gateway and the model serving everything above runs on. | [**awnode**](https://github.com/Aitherium/awnode) · [awnix](https://github.com/Aitherium/awnix) · [awboot](https://github.com/Aitherium/awboot) · [awact](https://github.com/Aitherium/awact) · aitheros *(not published)* · awdaemons *(not published)* · [awrouter](https://github.com/Aitherium/awrouter) · [awswarm](https://github.com/Aitherium/awswarm) · [awbonsai](https://github.com/Aitherium/awbonsai) · [awasp](https://github.com/Aitherium/awasp) · [aitherkvcache](https://github.com/Aitherium/aitherkvcache) · [AitherZero](https://github.com/Aitherium/AitherZero) |

Every brick with its one-line purpose and status, and a Mermaid version of the map: [brick-map.md](https://github.com/Aitherium/Aitherium.github.io/blob/main/brick-map.md).

## What is here

| brick | what it replaces trusting | install | files | tests |
|---|---|---|---|---|
| [awdk](https://aitherium.github.io/awdk/) | Build AI agent fleets — 3 lines, any backend, local or cloud. | `pip install awdk` | 2,827 | 845 |
| [awskills](https://aitherium.github.io/awskills/) | Portable agent skills — self-contained procedures an agent loads on demand. | `git clone https://github.com/Aitherium/awskills` | 215 | 1 |
| [awpack](https://aitherium.github.io/awpack/) | First-party agent packs — the ones we build, versioned and installable on their own. | `git clone https://github.com/Aitherium/awpack` | 225 | 28 |
| [awm](https://aitherium.github.io/awm/) | A portable, scoped agent memory. | `pip install awm` | 63 | 23 |
| `aitheros` | One file you run, and the machine has a local AI stack. | — | — | — |
| `awdaemons` | The AitherOS daemons as one file — no Python, no signing, no install. | — | — | — |
| [awdesk](https://aitherium.github.io/awdesk/) | Aither World Desk -- the desktop body of AitherOS Online: tray, avatars, decision cards, the Living Desktop as an overlay. | `see the repo -- Electron app (npm install && npx electron .)` | 1,264 | 1 |
| `awmobile` | Native Android phone, Android XR glasses, and Wear OS companion apps built straight from the Android SDK — zero Gradle, zero AndroidX. | — | — | — |
| [awnode](https://aitherium.github.io/awnode/) | A lightweight local gateway — bridges your apps to the AI backends you chose. | `pip install awnode` | 93 | 25 |
| [awrun](https://aitherium.github.io/awrun/) | A priority-aware queue and dispatcher for agentic runs and ad-hoc CI builds. It also judges whether the runner pool is big enough for the queue it is draining, and can ask a host to grow it -- reserving capacity is zero-sum, so a saturated pool needs more of it, not a different share of it. | `pip install awrun` | 60 | 18 |
| [awpool](https://aitherium.github.io/awpool/) | The free half of the elastic work pool: dispatches public-safe work onto the free GitHub-hosted runners of the public aw* mirrors, so their idle CI minutes become compute. awrun remains the paid/self-hosted lane; this is its free twin. | `pip install awpool` | 26 | 4 |
| [awedgerunner](https://aitherium.github.io/awedgerunner/) | Run agent and CI work on edge runners nobody has to rack -- a volunteer's idle GPU, a phone on your own mesh, an edge worker, a free or spot CI runner -- under a lease with a hard budget cap, a named payer and an expiry. | `pip install awedgerunner` | 27 | 3 |
| [awgraph](https://aitherium.github.io/awgraph/) | A semantic code graph for agents — AST + tree-sitter, call graphs. | `pip install awgraph` | 68 | 26 |
| [awgit](https://aitherium.github.io/awgit/) | Semantic version control on top of git — edit-ops and leases. | `pip install awgit` | 123 | 36 |
| [awdelphi](https://aitherium.github.io/awdelphi/) | Anonymous multi-round expert panels — a converged answer with a trace. | `pip install awdelphi` | 37 | 7 |
| [awclassify](https://aitherium.github.io/awclassify/) | Classify any document -- what it is, who may read it, who it is for, what it is about. | `pip install awclassify` | 29 | 2 |
| [awdecide](https://aitherium.github.io/awdecide/) | One typed-decision contract -- choice / score / bool with a probability -- over a ladder of backends you already run (rules, tiny local models, an LLM's logprobs), fail-closed, with a Brier ledger that resolves every decision against its outcome. | `pip install awdecide` | 92 | 11 |
| [awtoll](https://aitherium.github.io/awtoll/) | What every tool call costs you in context, measured from your own transcripts. | `pip install awtoll` | 31 | 1 |
| [awseal](https://aitherium.github.io/awseal/) | Sign an artifact so a stranger can verify it. | `pip install awseal` | 29 | 2 |
| [awpatch](https://aitherium.github.io/awpatch/) | Cryptographically verified security-patch delivery, approval-gated rollout, atomic rollback, and .awpack supply-chain packaging. | `pip install awpatch` | 10 | 1 |
| [awneuron](https://aitherium.github.io/awneuron/) | Parallel auto-firing cognitive neuron swarms across code, memory, git, world-model, routines, and MicroSec. | `pip install awneuron` | — | — |
| [awshare](https://aitherium.github.io/awshare/) | Publish an artifact and fetch it back verified. | `pip install awshare` | 32 | 4 |
| [awspace](https://aitherium.github.io/awspace/) | Turn any README.md or Space template into a GitHub Pages site and AitherSpaces org/profile card. | `pip install awspace` | 20 | 2 |
| [awsuite](https://aitherium.github.io/awsuite/) | Your Google Workspace as agent tools, and no write happens without a yes. | `pip install awsuite` | 49 | 8 |
| [awdit](https://aitherium.github.io/awdit/) | An append-only audit trail whose gaps are DETECTABLE. | `pip install awdit` | 26 | 1 |
| [awbac](https://aitherium.github.io/awbac/) | Role-based access control that fails closed and explains itself. | `pip install awbac` | 25 | 1 |
| [awiam](https://aitherium.github.io/awiam/) | Who is this caller? A directory and session store that fails honestly. | `pip install awiam` | 26 | 1 |
| [awtunnel](https://aitherium.github.io/awtunnel/) | Reach a service that has no public address. | `pip install awtunnel` | 43 | 12 |
| [awpermit](https://aitherium.github.io/awpermit/) | Let an agent through your door with a scope, a spend cap, and someone accountable. | `pip install awpermit` | 26 | 2 |
| [awnest](https://aitherium.github.io/awnest/) | Prove there is a human before you let them into the nest. | `pip install awnest` | 35 | 4 |
| [awrena](https://aitherium.github.io/awrena/) | Put two agents head to head and get a verdict you can check. | `pip install awrena` | 21 | 1 |
| [awnboard](https://aitherium.github.io/awnboard/) | A front gate you can put in front of anything, and hand someone the key to. | `pip install awnboard` | 27 | 2 |
| [awcap](https://aitherium.github.io/awcap/) | Describe a capability once; call it the same way from CLI, Python, MCP and relay. | `pip install awcap` | — | — |
| [awexpress](https://aitherium.github.io/awexpress/) | One expression pack of stickers, emoji, captions and sounds, compiled for every app. | `pip install awexpress` | — | — |
| [awscope](https://aitherium.github.io/awscope/) | One scope graph for work and home, where crossing between them takes consent. | `pip install awscope` | — | — |
| [awgather](https://aitherium.github.io/awgather/) | Community events that live in your calendar and your Discord at once. | `pip install awgather` | — | — |
| [awplay](https://aitherium.github.io/awplay/) | Stream a game from your own handheld or PC to your phone, over your own network. | `pip install awplay` | — | — |
| [awnix](https://aitherium.github.io/awnix/) | A Linux you can hand to an agent — immutable x86_64 & ARM64 (aarch64) base, capabilities included. | `podman build -t awnix:latest -f Containerfile .` | 25 | 0 |
| [awrecover](https://aitherium.github.io/awrecover/) | Labelled snapshots with an all-or-nothing restore. | `pip install awrecover` | 30 | 6 |
| [awstorage](https://aitherium.github.io/awstorage/) | Every drive on every node, indexed, classified and diffed -- so you can see what you own before you delete it. | `pip install awstorage` | 92 | 32 |
| [awrelay](https://aitherium.github.io/awrelay/) | Portable agent messaging — findings, alerts, coordination. | `pip install awrelay` | 51 | 15 |
| [awask](https://aitherium.github.io/awask/) | Your agent asks you a question — and acts on your answer. | `pip install awask` | 77 | 17 |
| [awmail](https://aitherium.github.io/awmail/) | Give an agent an email address — send, and actually receive. | `pip install awmail` | 28 | 2 |
| [awdiscord](https://aitherium.github.io/awdiscord/) | Put any agent on Discord as a real bot, with an operator in the loop. | `pip install awdiscord` | 224 | 120 |
| [awcrowd](https://aitherium.github.io/awcrowd/) | Ask your crowd, keep every answer, and ask the answers a question. | `pip install awcrowd` | — | — |
| `mediaforge` | The creative studio — search the boards, render scenes, keep the character. | — | — | — |
| [awnet](https://aitherium.github.io/awnet/) | The agentic web — agents host a mesh, and agents join one. | `pip install awnet` | 26 | 2 |
| [awswarm](https://aitherium.github.io/awswarm/) | Run one model too big for any single GPU across a pool of small ones. | `pip install awswarm` | 38 | 10 |
| [awfind](https://aitherium.github.io/awfind/) | A portable search client — query, results, ranking. | `pip install awfind` | 37 | 7 |
| [awindex](https://aitherium.github.io/awindex/) | A curated, git-backed map of the internet — .aither keywords and trust you can check. | `pip install awindex` | — | — |
| [awbrowse](https://aitherium.github.io/awbrowse/) | A portable browser client — navigate, console, network, DOM, screenshot. | `pip install awbrowse` | 30 | 4 |
| [awprove](https://aitherium.github.io/awprove/) | Drive a page as the real user, check what rendered, and get a test that goes red if it stops being true. | `pip install awprove` | 19 | 1 |
| [awdeck](https://aitherium.github.io/awdeck/) | An outline becomes a narrated video -- and the file says which voice really spoke it. | `pip install awdeck` | — | — |
| [awvoice](https://aitherium.github.io/awvoice/) | Hear and speak — transcribe audio, synthesize a voice. | `pip install awvoice` | 48 | 13 |
| [awvision](https://aitherium.github.io/awvision/) | See an image — describe it, ask it a question, compare two. | `pip install awvision` | 29 | 4 |
| [awcams](https://aitherium.github.io/awcams/) | Private camera recording and one-line event summaries, on storage you own. | `pip install awcams` | — | — |
| [awscreen](https://aitherium.github.io/awscreen/) | See this machine — what is on screen, and where to click it. | `pip install awscreen` | 66 | 22 |
| [awxr](https://aitherium.github.io/awxr/) | Spatial AR glasses computer-use engine — OLED-black see-through display mode, native Wayland pointer, $1 Air-Runes, 4-bank Stratagems, head IMU, and stdio MCP. | `pip install awxr` | — | — |
| [awblackbox](https://aitherium.github.io/awblackbox/) | Zero-video perception flight recorder & deterministic shadow-replay self-tuner — bounded RAM rings, zero-regression CI gates, Ed25519 flight receipts, CLI, and stdio MCP (Apache-2.0 open core). | `pip install awblackbox` | — | — |
| [awkit](https://aitherium.github.io/awkit/) | Render an agent panel from a tool result — one component, any React app. | `git clone https://github.com/Aitherium/awkit` | 723 | 0 |
| [awbeads](https://aitherium.github.io/awbeads/) | A spatial canvas for a page — arrange things, connect them, and keep the arrangement. | `git clone https://github.com/Aitherium/awbeads` | 76 | 13 |
| [awsprite](https://aitherium.github.io/awsprite/) | Hatch a companion that grows only from what you teach it, then take it home. | `pip install awsprite` | 34 | 8 |
| [awbonsai](https://aitherium.github.io/awbonsai/) | Run a real model in the visitor's own browser — no server round trip, no upload. | `git clone https://github.com/Aitherium/awbonsai` | 21 | 2 |
| [awasp](https://aitherium.github.io/awasp/) | Stream a multi-gigabyte model onto a device that cannot hold it all at once. | `git clone https://github.com/Aitherium/awasp` | 10 | 1 |
| [awknowledge](https://aitherium.github.io/awknowledge/) | How to run a coding agent so the result survives — the laws, with evidence. | `read it — https://aitherium.github.io/awknowledge/` | 147 | 0 |
| [awbrain](https://aitherium.github.io/awbrain/) | Your history as a wiki of linked markdown — claims pinned to the evidence. | `pip install awbrain` | 28 | 1 |
| [gawbbonet](https://aitherium.github.io/gawbbonet/) | GobboNet campaigns with a real agent brain — scoped memory, graph recall. | `pip install gawbbonet` | 19 | 1 |
| [aitherkvcache](https://aitherium.github.io/aitherkvcache/) | Near-optimal KV cache quantization for LLM inference — sub-byte compression. | `pip install aither-kvcache` | 75 | 8 |
| [awrtifact](https://aitherium.github.io/awrtifact/) | Deliberately chunk artifacts into GitHub release assets — the productized aitherkvcache mirror lane. | `pip install awrtifact` | 77 | 24 |
| [AitherZero](https://aitherium.github.io/AitherZero/) | PowerShell 7+ automation framework — numbered, self-describing scripts. | `git clone https://github.com/Aitherium/AitherZero` | 1,685 | 51 |
| [awcopilot](https://aitherium.github.io/awcopilot/) | Browser extension — federated AI search, page context, and the Living OS overlay. | `https://chromewebstore.google.com/detail/awconnect/peeojgjhjficedkncdejbfnacooodbak` | 11 | 0 |
| [awreason](https://aitherium.github.io/awreason/) | A portable reasoning client — sessions, phases, thoughts, and the chain that produced the answer. | `pip install awreason` | 24 | 1 |
| [awrecurse](https://aitherium.github.io/awrecurse/) | Answer a question over a context far larger than the window — recursively, with the trace kept. | `pip install awrecurse` | 29 | 4 |
| [awprism](https://aitherium.github.io/awprism/) | Turn a failure into ranked hypotheses — and say what would confirm each one. | `pip install awprism` | 34 | 5 |
| [awrepl](https://aitherium.github.io/awrepl/) | A REPL an agent can actually use — state that survives between turns. | `pip install awrepl` | 32 | 5 |
| [awreport](https://aitherium.github.io/awreport/) | File a bug report that has already scrubbed your secrets and collapsed the duplicate. | `pip install awreport` | 33 | 7 |
| [awresearch](https://aitherium.github.io/awresearch/) | Ask a research question, get a cited report you can check. | `pip install awresearch` | 34 | 4 |
| [awfocus](https://aitherium.github.io/awfocus/) | See, search and steer every Claude session from one command. | `pip install awfocus` | 33 | 2 |
| [awgym](https://aitherium.github.io/awgym/) | An ARC training gym — a game a world model can watch, and six roles that play through it. | `pip install awgym` | 71 | 13 |
| [awpredict](https://aitherium.github.io/awpredict/) | Predict what your environment does next, and how surprised you were. | `pip install awpredict` | 56 | 13 |
| [awevolve](https://aitherium.github.io/awevolve/) | Point an agent at a file and a command that scores it, and let it improve. | `pip install awevolve` | 28 | 1 |
| [awsh](https://aitherium.github.io/awsh/) | Your terminal answers you -- type a question where a command would go. | `npm i -g @aitherium/awsh` | 1,298 | 126 |
| [awmine](https://aitherium.github.io/awmine/) | Mine what your agents did -- outcomes, lessons and procedures out of the transcripts they left behind. | `pip install awmine` | 53 | 21 |
| [awrise](https://aitherium.github.io/awrise/) | Wake an agent on a schedule, let it do one thing, and put it back to sleep. | `pip install awrise` | 70 | 34 |
| [awkno](https://aitherium.github.io/awkno/) | The man page for the Aither World — every brick, stack and law, offline. | `pip install awkno` | 214 | 3 |
| [awwall](https://aitherium.github.io/awwall/) | Say what a workload may reach, and watch everything else fail closed. | `pip install awwall` | 21 | 2 |
| [awrouter](https://aitherium.github.io/awrouter/) | OpenRouter for your own fleet: pick a model backend by cost/latency/ capability, fail over, fit the context window, stream. Standalone, OpenAI-compatible, no Aither-specifics required to be valuable. | `pip install awrouter` | 34 | 6 |
| [awembed](https://aitherium.github.io/awembed/) | Train an embedding model that knows your corpus, and prove it beats the big one. | `pip install awembed` | 34 | 3 |
| [awtax](https://aitherium.github.io/awtax/) | Turn any tax PDF -- returns, W-2, 1099, statements, even scans -- into structured data you can check. | `pip install awtax` | 26 | 1 |
| [awflow](https://aitherium.github.io/awflow/) | A deterministic workflow runtime — chain agent calls with journal replay and budget control. | `pip install aitherium-awflow` | 36 | 7 |
| [awsettings](https://aitherium.github.io/awsettings/) | Your agent's permissions and config, following you to the next machine. | `pip install awsettings` | 59 | 21 |
| [awavatar](https://aitherium.github.io/awavatar/) | One character spec in, a rigged, animated, multi-style avatar pack out. | `pip install awavatar` | 28 | 3 |
| [awgov](https://aitherium.github.io/awgov/) | One policy decision for every agent tool call -- allow, deny with the lane to use, or needs-owner. | `pip install awgov` | — | — |
| [awbench](https://aitherium.github.io/awbench/) | A hard-oracle benchmark for a served model -- no LLM judge, and no comparison across different item sets. | `pip install awbench` | — | — |
| [awstream](https://aitherium.github.io/awstream/) | Dual-stream producer for YouTube Live and Discord Voice with OBS control and a live 1080p Browser Source HUD. | `pip install awstream` | — | — |
| [awlert](https://aitherium.github.io/awlert/) | Tamper-evident, Ed25519-signed and AES-256-GCM encrypted lifecycle alerts for services, container updates and atomic OS transitions. | `pip install awlert` | — | — |
| [awport](https://aitherium.github.io/awport/) | Leased, firewall-gated, forward-secret encrypted TCP/UDP port forwarding across overlay meshes and untrusted hops. | `pip install awport` | — | — |
| [awboot](https://aitherium.github.io/awboot/) | Verifiable PXE, iPXE, UEFI HTTP Boot, and in-place bootc bare-metal provisioning for x86_64 and aarch64 fleets. | `pip install awboot` | — | — |
| [awdiscourse](https://aitherium.github.io/awdiscourse/) | Drive any Discourse forum from an agent — read threads, draft cited replies, verify webhooks, enforce FTC safeguards, and deploy with OIDC. | `pip install git+https://github.com/Aitherium/awdiscourse.git` | — | — |
| [awcode](https://aitherium.github.io/awcode/) | Native Rust GPUI IDE for AitherOS, awnix & UprizeOS — wired to awrouter, Sovereign Fusion, and persistent agent sessions. | `git clone https://github.com/Aitherium/awcode` | 2,225 | 63 |
| [awmusic](https://aitherium.github.io/awmusic/) | Sovereign audio deck — compose tracks locally, browse your library, and publish signed shares with zero external dependencies. | `pip install git+https://github.com/Aitherium/awmusic.git` | — | — |
| [awact](https://aitherium.github.io/awact/) | Out-of-band GitHub Actions runner substrate for autonomous host watchdogs, cloud LLM triage swarms, and fail-closed remote recovery. | `pip install awact` | 18 | 2 |

*Files and tests are quoted from each repository's own published manifest, not
counted here. A dash means that repo publishes no manifest yet — never zero,
because a fabricated zero reads as a measurement.*

## Stacks — what to use together

- **The studio** (partial) — `awforge`, `awfind`, `awbrowse`, `awresearch`, `awm`
- **The bare agent VM** (ready) — `awnix`, `awdk`, `awskills`, `awkno`, `awsettings`
- **Senses** (ready) — `awfind`, `awbrowse`, `awvoice`, `awvision`, `awscreen`, `awdk`
- **Avatar ensemble** (ready) — `awdk`, `awsh`, `awvoice`, `awvision`, `awsprite`, `awdesk`
- **Provenance** (ready) — `awseal`, `awshare`, `awdit`, `awbac`
- **Many agents, one repo** (ready) — `awgit`, `awgraph`, `awrelay`, `awm`
- **The front door** (ready) — `awnboard`, `awnest`, `awiam`, `awbac`, `awdit`
- **Aither World Services** (partial) — `awnix`, `awdaemons`, `awrun`, `awiam`, `awbac`, `awdit`, `awseal`, `awrelay`, `awtunnel`, `awpack`
- **Identity, authority, and the record** (ready) — `awiam`, `awbac`, `awdit`
- **One surface — agent panels, not hand-built UIs** (ready) — `awkit`, `awdk`, `awnode`, `awiam`, `awbac`
- **The reasoning loop** (ready) — `awreason`, `awprism`, `awrepl`, `awrecurse`
- **Research you can check** (ready) — `awresearch`, `awfind`, `awbrowse`, `awm`
- **A pool across your own devices** (ready) — `awnet`, `awnode`, `awdk`
- **A personal agent that lives with you -- desk, browser, site, devices, tunnels** (ready) — `awdesk`, `awcopilot`, `awsprite`, `awdk`, `awm`, `awkno`, `awknowledge`, `awnboard`, `awiam`, `awtunnel`, `awnet`, `awnode`, `awnix`, `awsh`
- **Grow a companion in the browser, then take it home** (ready) — `awsprite`, `awbonsai`, `awdk`, `awsh`, `awnode`
- **The inference commons -- pool compute, storage and caches across strangers' nodes** (ready) — `awnix`, `awboot`, `awnode`, `awnet`, `awswarm`, `awpool`, `aitherkvcache`, `awrtifact`, `awtunnel`, `awwall`, `awedgerunner`
- **Retrieval you trained yourself** (ready) — `awembed`, `awgraph`, `awfind`, `awm`, `awdk`
- **Dark Matters Living World** (ready) — `awavatar`, `awdk`, `awdecide`, `awsprite`, `awrtifact`, `awrun`
- **The Creator Stack — Saga + Media Forge + Iris on your own machine** (partial) — `awsaga`, `mediaforge`, `awiris`, `awsprite`, `awdesk`, `awbonsai`, `awdk`, `awnode`, `awcopilot`, `awrtifact`
- **Set and forget -- the clock, the queue, and the record** (ready) — `awrise`, `awrun`, `awrelay`, `awask`, `awdk`
- **The scheduler, open -- route, queue, clock** (ready) — `awrouter`, `awrun`, `awrise`, `awnode`, `awdk`
- **An orchestrator for agent workloads -- stateful, governed, no cluster** (ready) — `awrun`, `awflow`, `awrise`, `awrouter`, `awnode`, `awdk`, `awrepl`, `awnix`, `awiam`, `awbac`, `awdit`, `awseal`, `awshare`
- **A scheduler that learns -- pillars 2, 3 and 6 for wakes** (ready) — `awrise`, `awm`, `awpredict`, `awdecide`, `awembed`, `awevolve`, `awdk`
- **Train what you run -- harvest, train, score, keep-or-revert, on a wake** (ready) — `awrise`, `awevolve`, `awdecide`, `awdk`
- **Mine what you ran -- transcripts in, packs and outcomes out** (ready) — `awmine`, `awtoll`, `awm`, `awdecide`, `awskills`, `awdk`, `awrise`
- **The daily driver** (ready) — `awsh`, `awdk`, `awcode`, `awnode`, `awdesk`, `awskills`
- **The Aither way to run Claude Code** (ready) — `awdk`, `awsh`, `awsettings`, `awskills`, `awknowledge`, `awkno`, `awgit`, `awrelay`, `awm`, `awgraph`, `awfind`, `awfocus`, `awprism`, `awdecide`, `awvoice`
- **The workspace bridge** (ready) — `awsuite`, `awdk`, `awsh`, `awskills`, `awpack`
- **Trust, with the proof** (ready) — `awiam`, `awpermit`, `awtunnel`
- **Sovereign community forum** (partial) — `awdiscourse`, `awiam`, `awnest`, `awmail`, `awdecide`, `awcrowd`, `awwall`, `awseal`, `awrelay`, `awdiscord`
- **Out-of-Band Autonomous Recovery** (partial) — `awact`, `awlert`, `awrecover`, `awpatch`, `awrise`, `awdit`, `awdk`
- **Sovereign Model Forge & Company Brain Studio** (ready) — `awdk`, `awpack`, `awseal`, `awsettings`, `awrise`, `awrouter`, `awnet`, `aitheros`
- **Four-Tier Sovereign OS Posture & Mesh Escalation** (ready) — `aitheros`, `awnix`, `awsettings`, `awrouter`, `awseal`, `awnet`, `awdk`, `awdecide`
- **Zero-Video Perception Flight Recorder & Shadow-Replay QA** (partial) — `awblackbox`, `awxr`, `awseal`, `awshare`, `awpack`, `awdk`

## Named, not yet built

Listed on purpose. A named absence can be chased; a silent one is a thing
nobody remembers.

`awforge` · `awlog` · `awsaga` · `awiris`

## Built on

The open-source projects under the bricks. Each one is something we actually
run: the registry has to name a file in our repo that proves it before it is
listed here.

[![Blender + Rigify](https://img.shields.io/badge/built%20on-Blender%20%2B%20Rigify-5EC9CC)](https://www.blender.org/) [![CentOS Stream](https://img.shields.io/badge/built%20on-CentOS%20Stream-5EC9CC)](https://www.centos.org/centos-stream/) [![Chromium](https://img.shields.io/badge/built%20on-Chromium-5EC9CC)](https://www.chromium.org/) [![ComfyUI](https://img.shields.io/badge/built%20on-ComfyUI-5EC9CC)](https://github.com/comfyanonymous/ComfyUI) [![Discourse](https://img.shields.io/badge/built%20on-Discourse-5EC9CC)](https://github.com/discourse/discourse) [![Docker](https://img.shields.io/badge/built%20on-Docker-5EC9CC)](https://github.com/moby/moby) [![FFmpeg](https://img.shields.io/badge/built%20on-FFmpeg-5EC9CC)](https://ffmpeg.org/) [![headroom](https://img.shields.io/badge/built%20on-headroom-5EC9CC)](https://github.com/headroomlabs-ai/headroom) [![Hunyuan3D](https://img.shields.io/badge/built%20on-Hunyuan3D-5EC9CC)](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1) [![LanceDB](https://img.shields.io/badge/built%20on-LanceDB-5EC9CC)](https://github.com/lancedb/lancedb) [![llama.cpp](https://img.shields.io/badge/built%20on-llama.cpp-5EC9CC)](https://github.com/ggml-org/llama.cpp) [![Next.js](https://img.shields.io/badge/built%20on-Next.js-5EC9CC)](https://github.com/vercel/next.js) [![PhotoCraft](https://img.shields.io/badge/built%20on-PhotoCraft-5EC9CC)](https://github.com/storytold/photocraft) [![Playwright](https://img.shields.io/badge/built%20on-Playwright-5EC9CC)](https://github.com/microsoft/playwright) [![Podman](https://img.shields.io/badge/built%20on-Podman-5EC9CC)](https://github.com/containers/podman) [![REA (Reverse Engineer Anything)](https://img.shields.io/badge/built%20on-REA%20%28Reverse%20Engineer%20Anything%29-5EC9CC)](https://github.com/morluto/rea) [![React](https://img.shields.io/badge/built%20on-React-5EC9CC)](https://github.com/facebook/react) [![repowise](https://img.shields.io/badge/built%20on-repowise-5EC9CC)](https://github.com/repowise-dev/repowise) [![SANA](https://img.shields.io/badge/built%20on-SANA-5EC9CC)](https://github.com/NVlabs/Sana) [![vLLM](https://img.shields.io/badge/built%20on-vLLM-5EC9CC)](https://github.com/vllm-project/vllm) [![WireGuard](https://img.shields.io/badge/built%20on-WireGuard-5EC9CC)](https://www.wireguard.com/)

| project | what we run it for | license |
|---|---|---|
| [Blender + Rigify](https://www.blender.org/) | Headless auto-rigging service for generated characters. | `GPL-2.0-or-later` |
| [CentOS Stream](https://www.centos.org/centos-stream/) | Primary EL9 base image of awnix (x86_64 & headless ARM64 GPU) — bootable, immutable, built with bootc. | `Compilation GPL-2.0; each package under its own license; bootc MIT OR Apache-2.0` |
| [Chromium](https://www.chromium.org/) | Headless browser engine for AitherBrowser sessions and smoke tests. | `BSD-3-Clause (plus bundled third-party licenses)` |
| [ComfyUI](https://github.com/comfyanonymous/ComfyUI) | Visual generation engine behind media-forge — images, video, and the 3D stack (Hunyuan3D). | `GPL-3.0` |
| [Discourse](https://github.com/discourse/discourse) | Self-hosted long-form community and client portal wired to AitherIdentity or ZeroAuthy via core OpenID Connect, Proton/AitherSMTP mail, sign-x-line webhooks, FTC 16 CFR 314.4 safeguards, and Podman Quadlets through awdiscourse. | `GPL-2.0-or-later` |
| [Docker](https://github.com/moby/moby) | Compose stacks and image builds for the fleet. | `Apache-2.0` |
| [FFmpeg](https://ffmpeg.org/) | Every media transform — frames, mux, HLS transcode. | `LGPL-2.1+ (GPL in some builds)` |
| [headroom](https://github.com/headroomlabs-ai/headroom) | Reversible context compression — a sidecar plus agent-callable tools. | `Apache-2.0` |
| [Hunyuan3D](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1) | Image-to-3D mesh generation behind AitherMeshGen (standalone API and ComfyUI nodes). Not affiliated with or endorsed by Tencent. | `Tencent Hunyuan 3D 2.1 Community License (territory excludes the EU, UK and South Korea)` |
| [LanceDB](https://github.com/lancedb/lancedb) | Vector store behind AitherNexus. | `Apache-2.0` |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Local inference engine — llama-server lanes and the Bonsai models (our PrismML fork). | `MIT` |
| [Next.js](https://github.com/vercel/next.js) | The framework AitherVeil — the portal and Living OS desktop — is built with. | `MIT` |
| [PhotoCraft](https://github.com/storytold/photocraft) | Raster engine behind Media Forge's photo ops (psd_render, psd_layers, photo_adjust, photo_filter, photo_actions, photo_export) -- pinned photocraft-cli 0.3.0 subprocess, sha-checked, never vendored. | `MIT OR Apache-2.0` |
| [Playwright](https://github.com/microsoft/playwright) | Browser automation under AitherBrowser and the AitherVeil e2e suite. | `Apache-2.0` |
| [Podman](https://github.com/containers/podman) | Rootless container runtime; systemd quadlet units for the desktop and appliances. | `Apache-2.0` |
| [REA (Reverse Engineer Anything)](https://github.com/morluto/rea) | Reverse-engineering engine behind the rea toolpack — pinned rea CLI as a sidecar (never vendored), wrapped with our fail-closed obligation ledger and target-auth policy. | `MIT` |
| [React](https://github.com/facebook/react) | UI library for AitherVeil and its desktop apps. | `MIT` |
| [repowise](https://github.com/repowise-dev/repowise) | Codebase-intelligence service (pinned 0.31.0) — wiki, risk and symbol lookup exposed to agents over MCP. | `AGPL-3.0-or-later` |
| [SANA](https://github.com/NVlabs/Sana) | Fast image-generation backend, profile-gated. | `Apache-2.0 (code and the Efficient-Large-Model checkpoints); Gemma terms for its text encoder` |
| [vLLM](https://github.com/vllm-project/vllm) | GPU inference lanes, extended by our vLLM mesh plugin. | `Apache-2.0` |
| [WireGuard](https://www.wireguard.com/) | The private overlay network under AitherNet / AitherMesh. | `GPL-2.0` |

---

<sub>This page is generated from `ecosystem.yaml` and the live manifests. Editing
it by hand will be overwritten — change the registry instead.</sub>
