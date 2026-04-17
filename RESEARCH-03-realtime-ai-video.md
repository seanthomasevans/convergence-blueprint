# Research: Real-Time AI Video Generation for Live Performance

**Research date:** April 15, 2026

---

## 1. StreamDiffusion

### What It Is

Pipeline-level optimization framework for real-time interactive image/video generation using diffusion models. Published December 2023, accepted at ICCV 2025. Not a new model but engineering optimizations that make existing Stable Diffusion models run at interactive framerates.

**GitHub:** [cumulo-autumn/StreamDiffusion](https://github.com/cumulo-autumn/StreamDiffusion)

### Core Innovations

- **Stream Batch:** Batches denoising steps across rolling window of frames (~1.5x speedup)
- **Residual CFG (RCFG):** Up to 2.05x speedup by caching negative prompt computations
- **Stochastic Similarity Filter:** Skips computation on similar frames (2.39x energy reduction)
- **TensorRT Acceleration:** Significant speedup via NVIDIA's inference compiler

### Latency Benchmarks (RTX 4090, i9-13900K)

| Model | Steps | Txt2Img FPS | Img2Img FPS |
|---|---|---|---|
| SD-Turbo | 1 step | 106.16 | 93.90 |
| LCM-LoRA + KohakuV2 | 4 steps | 38.02 | 37.13 |

**At 1-step denoising: input-to-output latency under 10ms on RTX 4090.**

### StreamDiffusion V2 (November 2025)

Major evolution: image-to-image becomes true video generation with temporal coherence.

- Training-free streaming, adapts video diffusion models (DiT-based) with pipeline parallelism
- **58.28 FPS with 14B-parameter model on four H100 GPUs**
- **64.52 FPS with 1.3B model**
- Time to first frame: under 0.5 seconds
- Motion-aware noise controller adapts denoising per-chunk based on motion magnitude
- Near-linear FPS scaling across heterogeneous GPU environments

### Hardware Requirements

- **Minimum:** NVIDIA GPU with 6GB VRAM (limited)
- **Recommended:** RTX 4090 (24GB VRAM)
- Does NOT run on edge devices like Jetson. Tightly coupled to CUDA/TensorRT.

---

## 2. Daydream Platform

**Website:** [daydream.live](https://daydream.live/) | **Docs:** [docs.daydream.live](https://docs.daydream.live)

### What It Is

Open-source platform for real-time AI video generation, built on Livepeer's decentralized GPU infrastructure. Core product: **Daydream Scope**, Electron-based desktop app (community alpha).

### Supported Models

1. **StreamDiffusion V2** -- fastest
2. **LongLive** (NVIDIA) -- 1.3B, narrative control, 20.7 FPS on H100
3. **Krea Realtime 14B** -- highest quality, 32GB+ VRAM
4. **RewardForcing** -- quality optimization
5. **MemFlow** -- optical flow consistency

New models added weekly.

### Interfaces

- **Spout** (Windows) / **Syphon** (macOS) -- near-zero-latency GPU texture sharing with TouchDesigner, Resolume, Unity, OBS
- **NDI** for network video streaming
- **OSC, MIDI, DMX** for control input
- **WebRTC** for cloud inference streaming
- **API** for programmatic integration

### Audio-Reactive

Audio is a supported input type. BPM/beat-sync is NOT built into Scope itself. Achieved through integration: OSC/MIDI signals from audio analysis tools (Ableton Live, TouchDesigner, VDMX) drive Scope's parameters in real-time.

### Pricing

- **Software:** Completely free, open-source (Apache 2.0)
- **Cloud inference:** 10 free hours, then pay-per-use
- **Livepeer network:** 50-80% cheaper than traditional cloud GPU

---

## 3. Live Event AI Visuals: State of the Art

### TouchDesigner + AI

The most mature integration path.

**StreamDiffusionTD** (by dotsimulate / Lyell Hintz):
- TD operator that pipes any input into StreamDiffusion
- Multiple simultaneous ControlNets, IP Adapter with FaceID, native SDXL-Turbo
- Feedback loop, color grading, StreamV2V for temporal consistency
- Can use Daydream API for remote inference (no local GPU needed)

**Daydream TouchDesigner Plugin:**
- Official plugin routes TD inputs to Daydream cloud GPUs via API key
- Eliminates local GPU requirement

### Resolume + AI

Resolume does NOT have native AI diffusion. Integration via:
1. **Spout/NDI bridge:** Run Daydream Scope separately, pipe output into Resolume Arena
2. **Resolume as source:** Send Resolume output via NDI into Scope for AI transformation, then back
3. Resolume remains industry standard for projection mapping, edge blending, DMX control, Ableton Link

### Notch

Dominant for large-scale tours/festivals. Real-time node-based graphics, AI background removal. No native diffusion integration. AI diffusion's non-deterministic nature conflicts with tour production requirements.

### Notable Live AI Events

- **Jean-Michel Jarre** "Bienvenue au Stade" (2024): AI-driven stage director
- **Reinier Zonneveld** R^2 Festival (2024): 10-hour set with AI trained on his catalogue
- **"Living Venues"** concept: Spaces where lighting/sound/visuals adapt in real-time

---

## 4. BPM-Synced Generation

### How Tools Handle Musical Timing

Standard architecture separates audio analysis from visual generation:

```
Audio Source -> BPM/Beat Detection -> OSC/MIDI/Link -> Visual Engine -> Output
```

**Ableton Link** is the dominant sync protocol:
- Auto-syncs BPM and bar position across all connected devices on local network
- Supported by: Resolume, TouchDesigner, VDMX, GrandVJ, Traktor, Serato

### Delay Compensation Techniques

1. **Predictive Pre-Generation (Look-Ahead Buffer):** Pre-generate future output so a buffer absorbs computation delay. Generate content for a future window before it's needed for playback.

2. **Beat-Quantized Triggering:** Trigger visual state changes on beat boundaries. If inference takes N ms, schedule the request N ms before target beat. With known BPM and stable inference time, this is predictable.

3. **Musical Latency Tolerance:** 40ms one-way delay is the threshold for acceptable musical sync. For visuals, humans tolerate ~80-100ms audio-visual offset. For "tight" beat-sync, sub-40ms is the target.

### Practical BPM-Aligned Architecture

```
DJ/Performer -> Ableton Link (BPM + phase) -> TouchDesigner
                                                    |
                                           Beat prediction engine
                                           (knows: BPM, phase, inference_latency_ms)
                                                    |
                                           Pre-fire generation requests
                                           (beat_time - inference_latency = trigger_time)
                                                    |
                                           StreamDiffusionTD / Daydream API
                                                    |
                                           Frame buffer (beat-aligned output)
                                                    |
                                           Spout/NDI -> Resolume -> Projectors
```

With StreamDiffusion v1 at 1-step (~10ms on RTX 4090), BPM alignment is nearly trivial. With cloud or multi-step (50-100ms), look-ahead buffer is necessary.

---

## 5. World Models for Interactive Environments

### Current Models

| Model | FPS | Hardware | Notes |
|---|---|---|---|
| **GameNGen** (Google, Aug 2024) | 20 | Single TPU | Playable DOOM, neural-generated |
| **Genie 3** (DeepMind, Jan 2026) | 20-24 | Cloud (Google) | Text/image to interactive 3D world |
| **DIAMOND** (Microsoft, May 2024) | ~10 | RTX 3090 | 25 Atari games, also Counter-Strike |
| **Oasis** (Decart, Nov 2024) | 20-30 | H100 / Sohu ASIC | Real-time AI Minecraft |
| **Overworld/Waypoint-1.5** (Apr 2026) | **60** | **Consumer GPU, local** | First real-time diffusion world model on consumer hardware |

**Overworld is the breakthrough for live performance:** 60 FPS, consumer GPU, no cloud required. Performer navigates AI-generated world via controller, audience sees it projected.

### 360/Immersive World Generation

Early-stage:
- **Imagine360:** Speech-based prompts with AI agents for VR perspective adjustments
- **Marble:** Persistent 3D environments from text/images/video/360 panoramas
- **Overworld** closest to live performance viability

---

## 6. Camera -> AI -> Projector Feedback Loops

### The Pipeline

```
Camera (capture) -> Frame grab -> AI Processing -> Frame output -> Projector
     ^                                                               |
     '---------------- (optical feedback) --------------------------'
```

### Existing Implementations

**Daydream Scope:** Natively supports this loop. Webcam/Syphon/Spout/NDI in, any pipeline, Syphon/Spout/NDI out. "Near-zero latency, all without leaving the GPU."

**StreamDiffusionTD in TouchDesigner:** Camera via Video Device In TOP, processed through StreamDiffusionTD, output via Spout Out TOP. Feedback loops native in TD.

### Edge Compute Requirements

| Setup | Hardware | Expected FPS | Resolution |
|---|---|---|---|
| Minimum viable | RTX 4060 Ti (16GB) | 30-50 | 512x512 |
| Professional | RTX 4090 (24GB) | 90+ | 512x512, 30+ at SDXL |
| Touring | Dual RTX 4090 or RTX 6000 Ada | Full | Dedicated AI + output GPUs |
| Cloud | Any laptop + Daydream API | Varies | Adds 50-200ms round-trip |

### Proven Production Chain

```
Camera -> TouchDesigner (capture + audio analysis + parameter mapping)
               |
        StreamDiffusionTD (or Daydream API)
               |
        Spout/Syphon/NDI
               |
        Resolume Arena (compositing, projection mapping, edge blending, DMX)
               |
        Projectors / LED walls
```

NestNDI can stream up to 8K at 60fps over standard 1G Ethernet.

---

## Key Takeaways for the Blueprint

1. **Daydream/Livepeer is the platform layer.** Open-source, decentralized GPU network, integrates with TouchDesigner and Resolume. This is what Sean referenced in the call.

2. **StreamDiffusion latency is production-viable.** Sub-10ms for 1-step image generation. V2 gives true video at 58+ FPS on H100 cluster.

3. **BPM-aligned delay compensation is solvable but not solved out-of-the-box.** Needs: Ableton Link for tempo, TouchDesigner for beat prediction and pre-fire scheduling, frame buffer for beat-aligned output. The 40ms musical threshold is achievable with local GPU.

4. **World models work at 20-60 FPS today.** Overworld runs at 60 FPS on consumer hardware locally. For live performance: performer navigates AI-generated world, audience sees it projected.

5. **Camera-to-AI-to-projector loops work today.** StreamDiffusionTD + TouchDesigner + Resolume via Spout/Syphon/NDI. Proven chain with tutorials.

6. **The hardware gap is closing.** Consumer GPUs handle image-to-image locally. True video with temporal coherence still needs datacenter GPUs or cloud. Overworld's local-first 60 FPS on consumer hardware is the leading edge.

7. **Alido's edge compute could serve as the "local cloud."** Instead of Daydream's Livepeer network or FAL's cloud H100s, carrier edge compute with H100s could provide the same inference at lower latency and lower cost. The camera-to-edge-to-projector loop running on a Nokia 5G connection with QoD is the convergence.
