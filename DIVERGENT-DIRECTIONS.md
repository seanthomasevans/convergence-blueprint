# Enhanced Creative Vision Brief: Evans + Di Giovanni Convergence

> The most dangerous thing you can do with carrier infrastructure is sell bandwidth. The opportunity isn't connectivity, it's capability that wasn't possible before. What if a 5G SA network could sustain a generative feedback loop across an entire city? What if the latency between an artist's gesture and the audience's experience dropped below the threshold of consciousness? What if the infrastructure that failed during a hologram show became the instrument that defines the next generation of live performance? The carriers that win won't be the ones who sold the most data plans. They'll be the ones who discovered what becomes possible when the network itself is an instrument. The question isn't "how do we monetize 5G?" It's "what do artists create when the room has no walls?" Answer that, and you've got every carrier's showcase story for the next decade.

---

## Oblique Strategies

*Creative provocations drawn from Brian Eno & Peter Schmidt's deck:*

### 1. "Use an old idea"

The shimmer wasn't invented in 2026. It was invented in 1983 with a Lexicon 224, an AMS DMX 15-80s, and a Prime Time. Lanois and Eno built a recirculating feedback loop that dissolved the boundaries of the room. 43 years later, the infrastructure finally exists to let the shimmer escape the room entirely. Every piece of technology in this convergence is a component in a chain that was designed before the network existed.

### 2. "Abandon normal instruments"

An iPhone is not a microphone. But four iPhones on mic stands around a drum kit, each capturing first-order Ambisonics, each running neural models of Dan's Neve chain at sub-2.5ms latency, streaming over 5G SA to edge compute for real-time spatial mixing in Fairlight Live... that's an instrument nobody has built before. The normal instruments are the DAWs and the mixing boards. The abandoned instrument is the phone in your pocket.

### 3. "Honor thy error as a hidden intention"

The Rogers hologram broke at 1500ms latency. That failure created the exact pain point that Alido's company was built to solve, and gave Sean credibility that no pitch deck could manufacture. The idle carrier GPUs, the NDI protocol that plays nice with nothing, Dan's refusal to use computers. Every convergence zone traces back to something that went wrong. Build around the errors.

---

## Radical Visions

*6 divergent creative concepts at the intersection of spatial audio, carrier infrastructure, and immersive production:*

### 1. The Shimmer Network: Lanois/Eno's 1983 Feedback Loop at City Scale

In 1983, the shimmer was a signal recirculating through a Lexicon 224 and a Prime Time, pitched up an octave, decaying back to silence because the system was closed. This vision opens the system. Dan plays a note in the temple studio. The signal routes through Alido's custom C audio engine, through Rogers 5G SA with QoD-guaranteed latency, to edge compute nodes running neural pitch shifting and reverb modeling. The shimmer propagates across the network. At a second venue across the city, the signal arrives, transformed but coherent. A second musician responds. Their response feeds back through the same network, arriving at the temple shifted and layered. The room has no walls. The feedback loop spans a city. The shimmer doesn't decay because the network sustains it.

**Target Audiences:** `creative` `technologist` `carrier`

**Technical Risk:** 🟡 medium - all components exist, integration is the challenge

**Estimated Budget:** $40,000 - $80,000 for proof of concept including carrier access, edge compute allocation, and custom DSP development

**Spatial Elements:**
- Two physically separated venues connected by QoD-guaranteed 5G SA channels
- Spatial audio rendered differently at each location based on performer position
- Christie projector displaying AI-generated visuals driven by the recirculating audio signal
- Nokia 5G 8K camera capturing the multi-venue session as a single coherent piece

**AI Integration:**
- Neural pitch shifting replacing the original AMS DMX hardware (PT-93 model architecture)
- StreamDiffusion generating real-time visuals from audio feature extraction (spectral centroid, onset detection, harmonic content)
- Edge inference on carrier GPU clusters for sub-10ms round-trip audio processing
- ASAF encoding for spatial audio delivery to remote Vision Pro viewers

**Technical Approach:**
The signal chain: Dan's analog output → ADC → iPhone Ambisonic capture → 5G SA uplink with QoD QOS_L profile (20+ Mbps guaranteed) → Rogers edge node → Alido's C audio engine (below Unity, close to metal) → neural pitch/reverb processing on carrier GPU → 5G SA downlink to second venue → DAC → speakers + Christie projector. The critical path is total round-trip latency: target under 20ms for musical coherence. Rogers 5G SA delivers 5-12ms edge latency. Alido's codec patents handle the compression. The shimmer chain runs as a persistent edge process, not per-request inference.

**Artistic References:**
- [Brian Eno - Ambient 1: Music for Airports](https://music.apple.com/album/ambient-1-music-for-airports/724485691) - The canonical generative ambient work. The shimmer was born in the sessions surrounding this record.
- [Alvin Lucier - I Am Sitting in a Room](https://www.alvinlucier.org/) - Audio recirculating through physical space until the room's resonance replaces the original signal. Direct conceptual precedent.
- [Pauline Oliveros - Deep Listening](https://www.deeplistening.rpi.edu/) - Spatial audio as practice, not technology. The philosophical framework for why this matters.

**GitHub Libraries:**
- [IRCAM/AudioSculpt](https://github.com/music-computing/IRCAM-audiocraft) - Spectral analysis and transformation tools for real-time audio processing
- [GuitarML/NeuralPi](https://github.com/GuitarML/NeuralPi) - Neural amp modeling on Raspberry Pi, proving sub-5ms neural audio is feasible on edge hardware
- [libaudioverse](https://github.com/libaudioverse/libaudioverse) - Spatial audio rendering library for 3D audio positioning
- [StreamDiffusion](https://github.com/cumulo-autumn/StreamDiffusion) - Real-time image generation pipeline, sub-10ms on RTX 4090

**Action Items:**

*For Creatives:*

- `CREATIVE` `sprint` **Record a test shimmer session in the temple studio using existing gear (Prime Time + Lexicon). Document the signal chain, timing, and artistic decisions. This becomes the reference for what the network version needs to feel like.**
  - Tools: Pro Tools, Prime Time, Lexicon PCM, room mics
  - Resources:
    - [Lanois "Shine" documentary on shimmer technique](https://www.youtube.com/results?search_query=daniel+lanois+shine+documentary)

*For Technologists:*

- `TECHNOLOGIST` `sprint` **Prototype the neural pitch shifting component using NeuralPi architecture on a single edge node. Target: sub-5ms latency for pitch up one octave + 4-second decay tail.**
  - Tools: PyTorch, JUCE, NeuralPi codebase
  - Resources:
    - [GuitarML NeuralPi](https://github.com/GuitarML/NeuralPi)
    - [RTNeural](https://github.com/jatinchowdhury18/RTNeural)
- `TECHNOLOGIST` `sprint` **Measure actual round-trip latency through Rogers 5G SA with QoD. Need real numbers, not spec sheet claims. Use iperf3 + custom UDP audio packet test.**
  - Tools: iperf3, custom UDP test harness, 5G SA device
  - Resources:
    - [Azure Programmable Connectivity](https://learn.microsoft.com/en-us/azure/programmable-connectivity/)

*For Producers:*

- `PRODUCER` `quick-win` **Map the complete signal chain from analog input to network output. Identify every point where latency accumulates. Build a latency budget spreadsheet.**
  - Tools: Spreadsheet, Signal flow diagram tool
  - Resources:
    - [CAMARA QoD API spec](https://github.com/camaraproject/QualityOnDemand)

---

### 2. The Living Lab: Dan's Studio as Always-On Generative Instrument

Stop thinking of the temple studio as a place where sessions happen. Think of it as an instrument that's always playing. Nokia 5G cameras always on. Edge compute always listening. StreamDiffusion always dreaming. Dan walks in at 2 AM, picks up a guitar, and the room is already responding. The walls shift. The projections adapt. The spatial audio mix rebalances. He doesn't open an app. He plays. The room plays back. After six months, the AI has seen thousands of hours of a master musician at work. The room develops taste. Not a generic AI. A specific intelligence shaped by Dan's practice. The studio develops a digital patina, like Sound City's room had an analog one.

**Target Audiences:** `creative` `technologist` `carrier`

**Technical Risk:** 🟢 low - each component proven, integration is straightforward

**Estimated Budget:** $25,000 - $50,000 for instrumentation and 6-month edge compute allocation

**Spatial Elements:**
- 2-4 Nokia 5G 8K 360 cameras providing full room coverage
- Christie projector for AI-generated visual feedback
- Distributed speaker array for spatial audio rendering
- iPhone Ambisonic mics for fine-grained audio capture
- d&b Soundscape or equivalent for object-based spatial audio

**AI Integration:**
- StreamDiffusion V2 (58 FPS on 4xH100) for real-time visual generation from audio features
- Overworld engine for world-model based visual generation (60 FPS on consumer GPU, BPM-sync via Ableton Link)
- Daydream platform (Apache 2.0) for generative visual pipeline with Spout/Syphon/NDI/OSC/MIDI interfaces
- Continuous learning: every session trains the room's aesthetic model. After 6 months, the AI understands Dan's harmonic preferences, rhythmic patterns, timbral choices

**Technical Approach:**
Nokia VDD reduces 8K 360 bandwidth from 600 Mbps to 60 Mbps per camera. Four cameras: 240 Mbps total, well within 5G SA capacity. Video feeds route to edge compute for real-time pose estimation and gesture tracking. Audio captures route through Alido's C engine for spatial positioning. StreamDiffusion generates responsive visuals from combined audio/video features. Visuals project via Christie. The loop is: Dan plays → cameras see → edge processes → visuals project → Dan sees → Dan responds. Always on means always learning. The edge compute allocation is a fixed monthly cost to the carrier, not per-session.

**Artistic References:**
- [Ryoji Ikeda - test pattern](https://www.ryojiikeda.com/project/testpattern/) - Data-driven audiovisual installation that responds to environmental input. The aesthetic benchmark for responsive room-scale projection.
- [teamLab Borderless](https://www.teamlab.art/e/borderless-azabudai/) - Rooms where digital art responds to presence and movement. The audience interaction model.
- [Random International - Rain Room](https://www.random-international.com/rain-room-2012) - Environment that responds to human presence. The concept of a room that knows you're there.

**GitHub Libraries:**
- [Daydream](https://github.com/daydreaming-ai/daydream) - Open-source real-time visual generation, Apache 2.0, Livepeer decentralized GPUs
- [Overworld](https://github.com/overworld-engine) - World model for real-time visual generation, BPM-sync
- [MediaPipe](https://github.com/google-ai-edge/mediapipe) - Pose estimation and gesture tracking for performer detection
- [Nokia OZO](https://www.nokia.com/networks/5g-camera/) - 5G 8K 360 camera with VDD (reference, not OSS)

**Action Items:**

*For Creatives:*

- `CREATIVE` `project` **Define the "room personality" aesthetic. What does the room dream about when nobody's playing? What color palette, what motion vocabulary, what level of abstraction? Create a 2-minute mood reel using existing StreamDiffusion + Resolume setup.**
  - Tools: Resolume, StreamDiffusion, Christie projector
  - Resources:
    - [Resolume Arena](https://resolume.com/)

*For Technologists:*

- `TECHNOLOGIST` `sprint` **Set up a single Nokia 5G camera in the studio with continuous capture to edge storage. Measure: bandwidth, storage requirements per day, VDD compression ratio in practice.**
  - Tools: Nokia 5G camera, edge storage, monitoring scripts
  - Resources:
    - [Nokia VDD whitepaper](https://www.nokia.com/networks/technologies/video-delivery-and-distribution/)
- `TECHNOLOGIST` `sprint` **Build the audio feature extraction pipeline: spectral centroid, onset detection, harmonic content, envelope following. Output as OSC messages to StreamDiffusion. This is the "ears" of the room.**
  - Tools: Python, librosa, python-osc
  - Resources:
    - [librosa](https://github.com/librosa/librosa)
    - [python-osc](https://github.com/attwad/python-osc)

*For Producers:*

- `PRODUCER` `quick-win` **Negotiate a 6-month edge compute allocation with TELUS through the L-SPARK program. Frame it as: "We instrument a legendary producer's studio as a 5G showcase." The carrier gets content for MWC/NAB. You get free compute.**
  - Tools: L-SPARK application, TELUS contacts
  - Resources:
    - [TELUS L-SPARK program](https://www.l-spark.com/)

---

### 3. The Ambisonic iPhone Array: Spatial Capture Nobody Has Built

Four iPhones on mic stands around a drum kit. Each captures first-order Ambisonics (iOS 26 native). Each runs NAM neural models of Dan's Neve chain at sub-2.5ms latency via the Ampz engine. Each streams over 5G SA to edge compute where Fairlight Live (announced April 14, 2026, free, ASAF native) mixes the four spatial sources into a single 5th-order Ambisonic scene. Apple APAC compresses at 80:1 (81 Mbps to ~1 Mbps). Delivered to Vision Pro. Nobody has this pipeline. d&b has spatial rendering. Dolby has Atmos. Apple has ASAF. Nokia has cameras. Nobody has the complete chain from capture through AI processing through carrier delivery through spatial rendering. These two could build it.

**Target Audiences:** `technologist` `creative`

**Technical Risk:** 🟡 medium - Fairlight Live is new, ASAF integration untested at edge scale

**Estimated Budget:** $15,000 - $30,000 for iPhone array hardware, Fairlight Live integration, and testing

**Spatial Elements:**
- 4 iPhones in tetrahedral array capturing first-order Ambisonics from different positions
- Each iPhone running 10-slot NAM chain (Ampz engine) modeling Dan's specific Neve console
- d&b Soundscape rendering for physical speakers in venue
- Vision Pro headsets for remote spatial audio delivery
- Fairlight Live mixing console as the hub

**AI Integration:**
- NAM (Neural Amp Modeling) on iPhone: sub-2.5ms per model instance, CoreML optimized
- Neural spatial positioning: AI determines optimal placement of each source in the 3D audio scene based on content analysis
- PT-93 model (no existing neural model of a Lexicon Prime Time anywhere) as the signature effect in the chain
- Automatic scene adaptation: the mix rebalances based on performer position tracked by Nokia cameras

**Technical Approach:**
The pipeline: iPhone FOA capture → Neural amp modeling (NAM, CoreML, sub-2.5ms) → 5G SA uplink → Edge compute → Fairlight Live (OSC control for automated spatial positioning) → ASAF encoding (5th-order Ambisonics + 15 audio objects) → APAC compression (80:1) → 5G SA downlink → Vision Pro spatial rendering. The critical missing piece: Fairlight Live just shipped and nobody has tested ASAF output through carrier edge infrastructure. First-mover advantage is real. The iPhone array is cheap ($4K for four phones). The software is free (Fairlight Live, Ampz for NAM). The moat is the integration.

**Artistic References:**
- [Daniel Lanois - Flesh and Machine](https://daniellanois.com/flesh-and-machine/) - Dan's exploration of real-time audio processing as performance. The iPhone array extends this to spatial dimensions.
- [Natasha Barrett - Ambisonics compositions](https://www.natashabarrett.org/) - Pioneer in Ambisonic composition and spatial audio art. The artistic standard for what spatial audio should feel like.
- [Ircam - SPAT Revolution](https://www.flux.audio/project/spat-revolution/) - Industry reference for object-based spatial audio rendering

**GitHub Libraries:**
- [neural-amp-modeler](https://github.com/sdatkinson/neural-amp-modeler) - The NAM framework for training neural models of analog gear
- [Ampz](https://github.com/AmpzDev/ampz) - NAM on iPhone, sub-2.5ms, 10-slot chain, CoreML
- [JUCE](https://github.com/juce-framework/JUCE) - Audio plugin framework for building the edge processing components
- [libsoundio](https://github.com/andrewrk/libsoundio) - Low-latency audio I/O for the edge processing nodes

**Action Items:**

*For Creatives:*

- `CREATIVE` `sprint` **Record a test session with 4 iPhones around a drum kit in the temple. Raw capture only. Listen back on AirPods Pro (spatial audio). Document: does it sound like being in the room? What's missing?**
  - Tools: 4 iPhones, mic stands, AirPods Pro
  - Resources:
    - [iOS 26 Ambisonic recording guide](https://developer.apple.com/audio/)

*For Technologists:*

- `TECHNOLOGIST` `sprint` **Train a NAM model of Dan's specific Neve console (one channel strip). Test on iPhone via Ampz. Measure: latency, tonal accuracy, CPU load. This is the "Dan's board in your pocket" proof of concept.**
  - Tools: NAM trainer, Neve console access, iPhone, Ampz
  - Resources:
    - [NAM training guide](https://github.com/sdatkinson/neural-amp-modeler/wiki)
- `TECHNOLOGIST` `project` **Get Fairlight Live running and test ASAF output. Connect to Resolume via OSC. Can you spatially position audio objects from Fairlight and have Resolume respond visually?**
  - Tools: Fairlight Live, Resolume, OSC
  - Resources:
    - [Fairlight Live download](https://www.blackmagicdesign.com/products/fairlightlive)
    - [Apple ASAF spec](https://developer.apple.com/spatial-audio/)

*For Producers:*

- `PRODUCER` `quick-win` **Calculate the end-to-end latency budget for the full pipeline: iPhone capture → NAM processing → 5G uplink → edge → Fairlight → ASAF encode → 5G downlink → Vision Pro render. Identify the weakest link.**
  - Tools: Spreadsheet, published latency specs
  - Resources:
    - [Apple Spatial Audio developer docs](https://developer.apple.com/spatial-audio/)

---

### 4. The PT-93 Moat: Neural Tone Transfer as a Service

There is no existing neural model of a Lexicon Prime Time anywhere. Not on GitHub. Not in any commercial plugin. Not in any research paper. Dan's Prime Time is a specific unit with specific characteristics shaped by 40+ years of use. Training a neural model of this unit creates a genuine moat: a digital artifact of irreplaceable analog gear that can be deployed at network scale. Run it on carrier edge compute. Charge per-session. Let any musician in the world play through Dan Lanois's actual signal chain, rendered in real time on the nearest edge node. The carrier monetizes GPU utilization. Dan monetizes his creative legacy. Sean built the model.

**Target Audiences:** `technologist` `creative` `carrier`

**Technical Risk:** 🟡 medium - NAM architecture proven, Prime Time capture requires careful methodology

**Estimated Budget:** $10,000 - $20,000 for capture sessions, training compute, and edge deployment

**Spatial Elements:**
- Prime Time physically located in Dan's studio, captured through reference signal chain
- Neural model deployed to carrier edge nodes (TELUS Rimouski, Bell AWS Wavelength Toronto)
- Remote musicians access the model through QoD-guaranteed 5G channels
- Spatial positioning: the Prime Time model includes room ambience from the temple studio

**AI Integration:**
- NAM/RTNeural architecture for the core neural model (sub-5ms inference)
- Hybrid approach: DSP handles the delay line math, neural network handles the nonlinear character (saturation, modulation artifacts, filter resonance)
- Edge deployment: model runs as a persistent service on carrier GPU, not per-request cold start
- Training data: sweep tones, impulse responses, musical content played through the actual unit at multiple settings

**Technical Approach:**
Capture methodology: DI signal → Lexicon Prime Time → return → recording. Thousands of input/output pairs across the full parameter space (delay time, feedback, modulation depth, input gain). Train using NAM's WaveNet-derived architecture on TELUS GPU cluster. Validate: A/B blind test with Dan. Deploy as JUCE plugin + edge microservice. The edge microservice accepts audio over low-latency UDP, processes through the model, returns processed audio. Total round-trip on carrier edge: target 8-12ms. Pricing model: $X per session hour, split between carrier (infrastructure) and Sean/Dan (IP).

**Artistic References:**
- [Universal Audio - Hardware Modeling](https://www.uaudio.com/) - The commercial precedent for neural modeling of analog gear. UA charges $299/plugin. Edge deployment at carrier scale is a different business model entirely.
- [Kemper Profiling Amplifier](https://www.kemper-amps.com/) - Hardware that "profiles" amplifiers using neural techniques. Proves musicians will pay for accurate digital models of analog gear.
- [Sound on Sound - Prime Time history](https://www.soundonsound.com/reviews/lexicon-prime-time-93) - Technical reference for the original unit

**GitHub Libraries:**
- [neural-amp-modeler](https://github.com/sdatkinson/neural-amp-modeler) - Core NAM training framework
- [RTNeural](https://github.com/jatinchowdhury18/RTNeural) - Inference engine optimized for real-time audio, sub-1ms on modern CPUs
- [JUCE](https://github.com/juce-framework/JUCE) - Plugin framework for packaging the model as VST/AU/AAX
- [Automated-GuitarAmpModelling](https://github.com/Alec-Wright/Automated-GuitarAmpModelling) - Research codebase for WaveNet-based amp modeling

**Action Items:**

*For Creatives:*

- `CREATIVE` `quick-win` **Document every Prime Time setting Dan uses regularly. Photograph the unit. Record the specific presets. This is the "recipe book" for training data capture.**
  - Tools: Camera, notepad, audio recorder
  - Resources:
    - [Lexicon Prime Time manual](https://www.lexiconpro.com/)

*For Technologists:*

- `TECHNOLOGIST` `project` **Capture training data: run sweep tones, impulse responses, and musical content through the Prime Time at 20+ setting combinations. Use a clean DI interface for input. Record input/output pairs at 96kHz/24bit.**
  - Tools: Audio interface (RME or equivalent), DI box, recording software
  - Resources:
    - [NAM capture methodology](https://github.com/sdatkinson/neural-amp-modeler/wiki/Capture)
- `TECHNOLOGIST` `sprint` **Train initial model using NAM framework on TELUS GPU cluster. A/B test against the real unit. Document where the model fails. Iterate.**
  - Tools: PyTorch, NAM trainer, TELUS AI Studio
  - Resources:
    - [TELUS AI Studio](https://www.telus.com/en/business/solutions/ai)

*For Producers:*

- `PRODUCER` `sprint` **Draft the IP framework: who owns the neural model? Sean built it, Dan's gear generated the training data, TELUS compute trained it. Define ownership splits before training begins.**
  - Tools: Legal template, spreadsheet for revenue modeling
  - Resources:
    - [Creative Commons licensing](https://creativecommons.org/)

---

### 5. The Departure Demo: From Hologram Failure to Live QoD Showcase

The Rogers hologram broke at 1500ms. Sean ran 200 feet of cable to a Bell DSL line. That story is worth more than any pitch deck because it's real. Departure is May 4-10. Alido arrives May 5. The demo is simple: recreate the hologram setup, but this time on 5G SA with QoD guarantees. Same venue type. Same use case. Different infrastructure. Side-by-side comparison: the old way (best-effort internet) vs. the new way (carrier-guaranteed). Latency monitor visible on a screen so everyone in the room can see the numbers. 1500ms vs. 8ms. Let the infrastructure sell itself.

**Target Audiences:** `carrier` `producer` `creative`

**Technical Risk:** 🟢 low - proven technology, straightforward deployment

**Estimated Budget:** $8,000 - $15,000 for venue, equipment rental, and 5G SA access during Departure

**Spatial Elements:**
- Small venue during Departure (Tech & Innovation track)
- Holo gauze + Christie projector (same setup as the original failure)
- Nokia 5G camera capturing the demo for documentation
- Visible latency monitoring dashboard projected alongside the hologram
- QoD API dashboard showing guaranteed vs. best-effort comparison in real time

**AI Integration:**
- StreamDiffusion generating real-time holographic content from performer input (replaces pre-rendered hologram content)
- Edge inference for content generation: sub-10ms on RTX 4090 equivalent at edge
- CAMARA QoD API managing the network slice: guaranteed bandwidth + latency for the demo
- Azure Programmable Connectivity as the developer interface to Rogers' QoD

**Technical Approach:**
This is the "before May 5 deliverable" that changes the trajectory. Setup: two identical video streams. Stream A: best-effort internet (the old way). Stream B: 5G SA with QoD QOS_L profile. Both displayed on split-screen with visible latency counters. Performer does interactive content that requires low latency (call-and-response, real-time visual manipulation). Stream A breaks. Stream B works. The demo writes the pitch deck. Film everything with Nokia camera for carrier marketing material. Randy Lennox is at Departure. Jake Gold is on schedule. Get them in the room.

**Artistic References:**
- [Pepper's Ghost - historical technique](https://en.wikipedia.org/wiki/Pepper%27s_ghost) - The 160-year-old illusion that modern hologram shows are based on. Understanding the history grounds the tech narrative.
- [MSG Sphere Las Vegas](https://www.thespherevegas.com/) - The $2.3B venue that proves carriers will invest in immersive infrastructure at scale. Rogers Centre 5G ($8M) is the Canadian version.
- [Tupac Hologram - Coachella 2012](https://en.wikipedia.org/wiki/Tupac_Shakur_hologram) - The cultural moment that made hologram performance mainstream. Still running on the same broken infrastructure Sean fought with.

**GitHub Libraries:**
- [CAMARA QualityOnDemand](https://github.com/camaraproject/QualityOnDemand) - The QoD API specification that powers the carrier-guaranteed channel
- [StreamDiffusion](https://github.com/cumulo-autumn/StreamDiffusion) - Real-time visual generation for holographic content
- [OBS WebSocket](https://github.com/obsproject/obs-websocket) - Remote control of streaming setup for the demo
- [NDI SDK](https://github.com/Palakis/obs-ndi) - Low-latency video transport for the local network segment

**Action Items:**

*For Creatives:*

- `CREATIVE` `quick-win` **Storyboard the demo. 5 minutes. What does the audience see? What breaks on Stream A? What works on Stream B? Script the "aha" moment. This needs to be visceral, not technical.**
  - Tools: Storyboard template, reference footage from the original hologram disaster
  - Resources:
    - Sean's original hologram footage/documentation

*For Technologists:*

- `TECHNOLOGIST` `sprint` **Before May 5: Record a 60-second screen capture of StreamDiffusion generating real-time visuals from audio input. Send to Alido. Not a deck. A thing that runs.**
  - Tools: StreamDiffusion, screen recorder, audio input
  - Resources:
    - [StreamDiffusion quickstart](https://github.com/cumulo-autumn/StreamDiffusion)
- `TECHNOLOGIST` `sprint` **Set up the QoD comparison test harness. Need: two parallel streams, latency measurement, visible dashboard. Test on local network first, then on 5G SA during Departure.**
  - Tools: iperf3, custom dashboard, two streaming endpoints
  - Resources:
    - [Azure APC quickstart](https://learn.microsoft.com/en-us/azure/programmable-connectivity/)

*For Producers:*

- `PRODUCER` `quick-win` **Get a slot at Departure Tech & Innovation track for the demo. Talk to Jake Gold. 30 minutes is enough. Call it "The Infrastructure is the Instrument."**
  - Tools: Phone, email to Jake Gold
  - Resources:
    - [Departure Festival 2026](https://www.departure.ca/)
- `PRODUCER` `quick-win` **Confirm Randy Lennox is attending Departure and schedule 15 minutes. He needs to see the demo in person. He decides 2027 programming.**
  - Tools: Jake Gold connection, calendar
  - Resources:
    - [Loft Entertainment](https://www.loftentertainment.com/)

---

### 6. Open Pipeline, Proprietary Bridge: The Platform Architecture

Sean is currently the runtime. He manually wires Resolume, TouchDesigner, Fairlight, StreamDiffusion, Unity, Daydream, Nokia cameras, iPhones, carrier QoD APIs, and edge GPU clusters using OSC, Spout, Tailscale, and prayer. The platform replaces Sean-as-runtime with a declarative layer. The architecture: open-source creative tools specification (Apache 2.0) on top, proprietary carrier integration layer underneath. Anyone can build spatial media tools against the open spec. Nobody else has trusted-vendor deployment rights inside Rogers, Bell, and Verizon. That's the moat. Not the creative tools. The bridge between creative tools and carrier infrastructure.

**Target Audiences:** `technologist` `producer` `carrier`

**Technical Risk:** 🔴 experimental - platform play requires sustained engineering investment

**Estimated Budget:** $100,000 - $250,000 for MVP over 12 months (primarily engineering time)

**Spatial Elements:**
- Declarative scene description: JSON/YAML defining spatial audio sources, visual generators, carrier QoD requirements, edge compute allocation
- Multi-venue orchestration: one config file describes a performance spanning multiple locations
- Automatic resource negotiation: platform requests QoD profiles, GPU allocation, camera streams from carrier APIs
- Runtime monitoring: real-time dashboard showing all connected components, latency, quality metrics

**AI Integration:**
- AI scene composer: describe what you want in natural language, platform generates the configuration
- Predictive resource allocation: AI learns from past sessions to pre-allocate carrier resources
- Automated quality monitoring: AI detects degradation and adjusts QoD parameters in real time
- Plugin marketplace: third-party developers build creative modules against the open spec

**Technical Approach:**
Three layers. Layer 1 (open): Scene description format, creative tool adapters (OSC, NDI, Spout, MIDI), spatial audio positioning spec. Layer 2 (proprietary): Carrier API abstraction (CAMARA QoD, edge compute provisioning, Nokia camera control), multi-carrier orchestration (Rogers network + TELUS GPU + Bell edge). Layer 3 (shared): monitoring, logging, billing. The 50+ codec patents, the CTO-level carrier access, the trusted-vendor status: that's all Layer 2. Build Layer 1 in the open to attract the creative developer community. Monetize Layer 2 through carrier partnerships and per-session fees.

**Artistic References:**
- [Processing Foundation](https://processing.org/) - Open-source creative coding platform that built a global community. The model for Layer 1 community building.
- [TouchDesigner](https://derivative.ca/) - The current standard for real-time visual performance. The tool to integrate with, not replace.
- [Cycling '74 Max/MSP](https://cycling74.com/products/max) - Visual programming for audio/visual. 30+ years of creative tool development. The precedent for long-term creative platform investment.

**GitHub Libraries:**
- [Livepeer](https://github.com/livepeer/go-livepeer) - Decentralized GPU network for video transcoding. Model for distributed creative compute.
- [node-osc](https://github.com/MylesBorins/node-osc) - OSC protocol implementation for creative tool communication
- [NDI SDK](https://github.com/Palakis/obs-ndi) - Network Device Interface for low-latency video transport
- [CAMARA](https://github.com/camaraproject) - The open API specification for carrier network capabilities

**Action Items:**

*For Creatives:*

- `CREATIVE` `quick-win` **Document Sean's current manual wiring for one complete session: every tool, every protocol, every cable, every config file. This is the requirements document for what the platform must automate.**
  - Tools: Diagram tool, camera for documenting physical setup
  - Resources:
    - [Mermaid.js for diagrams](https://mermaid.js.org/)

*For Technologists:*

- `TECHNOLOGIST` `project` **Write the scene description spec. Start with one session type: "solo performer with generative visuals and spatial audio." Define the JSON schema that describes every component, connection, and carrier requirement.**
  - Tools: JSON Schema, TypeScript
  - Resources:
    - [JSON Schema](https://json-schema.org/)
- `TECHNOLOGIST` `sprint` **Build a prototype carrier abstraction that provisions a QoD session through Azure Programmable Connectivity. Input: desired latency + bandwidth. Output: active QoD session with monitoring.**
  - Tools: TypeScript, Azure SDK
  - Resources:
    - [CAMARA QoD GitHub](https://github.com/camaraproject/QualityOnDemand)

*For Producers:*

- `PRODUCER` `project` **Apply to L-SPARK / TELUS Sovereign AI Factory startup program. Frame: "spatial media runtime that monetizes carrier GPU and network infrastructure for creative applications." L-SPARK gives compute access + carrier introductions.**
  - Tools: L-SPARK application, business plan
  - Resources:
    - [L-SPARK accelerator](https://www.l-spark.com/)
    - [TELUS Sovereign AI Factory](https://www.telus.com/en/business/solutions/ai/sovereign-ai)
- `PRODUCER` `sprint` **Draft the IP framework before any code touches carrier infrastructure. Sean/Dan own all captures, derivatives, and trained models. Carrier gets usage rights for demo/marketing only. Get this on paper now.**
  - Tools: Legal template
  - Resources:
    - Standard technology IP assignment templates

---

## What If...?

*Mind-expanding provocations to fuel creative exploration:*

- What if the shimmer chain ran continuously for a month, accumulating layers, and the resulting audio artifact became the source material for Dan's next album?
- What if every Departure venue had a Nokia camera and they were all connected through the same edge compute cluster, creating a city-wide generative instrument?
- What if the PT-93 neural model was released as an open-source benchmark, attracting the audio ML community to build models of every legendary piece of gear?
- What if the iPhone array concept was packaged as a consumer product: "spatial recording studio in your pocket" for $4K?
- What if the platform spec became a Canadian standard, funded by FACTOR + CMF + Ontario Creates, positioning Canada as the global leader in spatial media infrastructure?

## Constraints to Break

*Assumptions that could be challenged:*

- Live performance requires everyone in the same room. The shimmer network proves they don't even need to be in the same city.
- Neural audio modeling is a studio tool. Edge deployment makes it a network service.
- Spatial audio is a playback technology. The iPhone array makes it a capture technology.
- Carrier infrastructure is a pipe. The platform architecture makes it an instrument.
- A demo needs to be polished. The Departure demo needs to show the failure side-by-side with the fix.

## Convergence Points

*Where creative + carrier + AI create something nobody has:*

- Every vision requires QoD-guaranteed carrier channels. Alido's trusted-vendor status is the single dependency that enables all of them.
- The IP framework (Vision 6 action item) is prerequisite for all other visions. Legal before engineering.
- The 60-second screen recording (Vision 5 action item) is the highest-leverage action item across all visions. Do this before May 5.
- TELUS L-SPARK application enables Vision 1 (edge GPU for shimmer processing), Vision 2 (always-on compute for living lab), and Vision 4 (training compute for PT-93). One application, three visions.
- Fairlight Live (just shipped) is the missing piece for Visions 1, 2, and 3. Test it immediately.

---

*6 radical visions generated from 3 Oblique Strategies cards applied against the convergence blueprint and 6 research reports. Each vision includes GitHub-linked technical approaches, artistic references, and role-based action items. The best ideas here are the ones you can demo before May 5.*
