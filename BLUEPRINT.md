# Convergence Blueprint: Sean Evans + Alido Di Giovanni / Ron Nessim

*Source: Video call transcript, April 2026. Connected through Jake Gold.*
*This is not a meeting summary. This is a technical and creative convergence map.*
*Research synthesis completed April 15, 2026. Six deep research reports integrated.*

---

## The Players

### Alido Di Giovanni
Montreal-based. Runs a telecom software company (name TBD from docs they'll send). Deep engineering: PhD-level codec engineers, 50+ patents in video encoding. Trusted vendor inside carrier networks (Rogers, Bell, Verizon). Works with Nokia, Intel, Ericsson, Cisco. Goes "close to the metal" on edge compute, codecs, and network orchestration. Has CTO-level access at Rogers. Was at Rogers offices last week when the CTO crashed their meeting because he wants this to work.

### Ron Nessim
Alido's colleague. Operational/logistics. Has two Obsidian cameras. Handles scheduling and field work. In Toronto May 5-8 for Departure field trials.

### The Connection Chain
Jake Gold → Sean Evans → Dan Lanois → artist community
Jake Gold → Randy Lennox (Bell, now Loft Entertainment/Departure) → Rogers → Alido
Tony Chapman also name-dropped Jake independently.

---

## Sean's Technical Claims (Every Salient Point)

### Immersive / VR Production History
1. **360 and stereographic capture since 2013-2014.** Not a newcomer. A decade of experience.
2. **The Holy City (2018):** Stereo 360 volumetric video + volumetric capture of the holiest sites in Jerusalem. Used Obsidian cameras. Stereo 360. The dataset is massive ("pretty big data wise"). Has both a 360 video version (plays on Quest 3) and a full volumetric version that needs a PC with dedicated GPU.
3. **Ontario Centers of Innovation grant:** 4G/5G solutions fund. Built a pipeline: virtual instance hosting a game engine VR experience, streamed via Nvidia CloudXR to a remote headset. Real-time cloud-rendered VR. Tested at the MaRS building with two 5G ranges. Line-of-sight 5G was performant enough for streaming VR.
4. **Motion-to-photon latency expertise:** Knows the 10ms threshold for VR comfort. Has done the math, run the tests.
5. **Vice immersive producer (Toronto studio):** Six major productions + smaller pieces. This was when Vice had money and a Toronto studio.
6. **Samsung VR:** Primary VR producer in Canada for Samsung during their VR push.
7. **The Rogers/Eric Andre Hologram Disaster (Great Hall):** Rogers-sponsored event. Pusha T concert. Live streaming hologram from LA (Eric Andre). Holo gauze + Christie projector. Rogers-provided connectivity: **1000-1500ms latency.** Packets routing through lowest bidder. Comic timing breaks at 300-500ms. They were cooked. Contingency: double-ender news broadcast style. Salvation: someone had a Bell Business DSL line upstairs. Ran 200ft of cable up a staircase into an office at the back of Great Hall. That worked. Show went off. **This is literally the exact problem Alido's company solves.**

### Animation / Post-Production
8. **Tragically Hip documentary (Amazon):** Sean did all the animation. Every moving photo. This is the documentary that made Alido reach out to Jake Gold in the first place. The direct origin of this entire connection.
9. **Career origin:** Animator → animation director → pipeline/infrastructure (Disney gig forced scaling from 6 to 45 people in 4 months). Learned rendering, backplane storage, workstation infrastructure, Linux, terminal operations. Almost died doing it.
10. **Five MMVAs for music videos. Multiple Canadian Screen Award nominations. Seven CSA wins with the Hip doc.**

### Current Lanois Work
11. **Immersive exhibition with Daniel Lanois.** New album coming June. Atmospheric, almost film score. Sean is making the visual component + immersive component. Both traditional film pieces and 270-degree wraparound projection.
12. **The studio:** Converted Buddhist temple. Half a million dollars of guitars on the couch. Piano mic'd, drums ready, hit a button and it records. Christie projector. Projection mapping onto surfaces.
13. **Dan's phone art:** Thousands of short video pieces made on his phone. Dan is "wildly prolific." Sean's job partly involves sorting/organizing these and incorporating them into the visual/performance feedback loop.
14. **The complete thought:** Dan's pictures + Dan's sounds = a film. Not a traditional music video. Something else. Sean doesn't always know what he's building, but he knows the pieces fit.
15. **Musicians passing through:** Jim Wilson (longtime Lanois collaborator), Jermaine (D'Angelo's vocalist/drummer, recently passed away), Donna (Prince's guitarist). World-class talent in and out constantly. Non-obtrusive capture of these moments is a goal.

### AI and Generative Tools
16. **Daydream platform:** Remote compute with H100/H200 GPUs doing stream diffusion. Real-time video generation. Can modulate video input, inject text, generate output. World models that generate frames from keyboard/controller input. An environment for real-time generation deployed into interactions: someone speaks into a mic → words appear on walls. Video input → modulated → output. For live performance: rhythmic alignment to compensate for inherent delay (BPM-synced run of show).
17. **Agentic development:** Using Claude Code, PI, OpenClaw to create workflows. "A million little projects now getting finished with Claude Code."
18. **Programmatic content generation:** "A really excellent system for doing programmatic flows of content generation." FAL backend. Can also run inference locally if you have the compute. "You don't necessarily need to be using a model from Google."
19. **Moment-based marketing:** If one team wins and one loses, dynamically generated content happens instantaneously. Real-time contextual content at sporting events.
20. **Running inference on FAL:** "It's running on a machine that has eight H100s. You end up paying... I've had days where I've spent hundreds of bucks." This is a cost problem that edge compute could solve.

### Neural Modeling and Audio
21. **Lexicon Prime Time (late 1970s):** Dan's signature delay unit. First digital delay. "Incredible feat of engineering" with effectively 15-bit resolution on 1978 chips. Dan plays it like an instrument. Brings one on tour. They're $3K-5K, not being made anymore. Sean is trying to model it.
22. **FPGA emulation (MiSTer):** Floating point gate array emulation all the way back to the first video games. Hardware-accurate emulation. Sean is exploring this for the Prime Time.
23. **Neural modeling:** Putting sweeps through equipment, building profiles. Like Kemper guitar profiling. Trying to capture the sonic character of Dan's gear: Neve board, Pultec EQs, LA-2A compressors, vocal chain (mic → preamp → EQ → compressor → recorder).
24. **The freeze pedal plugin:** Sean built a plugin replicating Dan's freeze pedal (telegraph key on guitar that captures a sample). Part of making the touring rig lighter.
25. **Touring musician perspective:** Sean was a touring musician. Knows the pain of hauling analog gear. "As much as you can do in the computer, you should do in the computer."

### Mobile Production
26. **iPhone 17 Pro Max Ambisonic mic:** Similar to the Sennheiser Ambisonic mic used on Holy City. Sean is exploring how much mic modeling can be done natively on the phone. Goal: "Could you have a studio that is 'go mic up a drum kit with four iPhones'?"
27. **MacBook mic quality:** Apple has invested in mic quality across devices. Creators are using these.
28. **The Dan Litmus Test:** "If you make the interface easy enough for him to use, it would be transformative, because it will then be easy enough for millions of people to use." Dan doesn't use email. Doesn't use computers. Lives on his phone. **This is the ultimate product design constraint.**

### Remote Production
29. **Multi-location infrastructure:** Sean has machines at his Muskoka location, 510 Queen Street studio, and Dan's studio. Connected via Tailscale.
30. **Marta Vanabao onboarding:** Norwegian photographer working with Dan. In LA. Sean is onboarding her machine to the Tailscale network. Goal: hit play in Premiere → NDI stream to Marta's machine for interactive remote playback of edit sessions without flying to LA.
31. **Remote desktop editing precedent:** Sean's first Lanois edit started as "can you help me sync this clip" and turned into a 3.5-hour remote editing session via Zoom screen control.
32. **London post-production facility:** An entire show's Avids were in London, operated remotely. It works, just laggy. "You hit the thing and tap back a couple frames."

### Spatial Audio Experience
33. **Unity spatial audio:** Built mix architectures inside Unity for spatial sound. Sound placement so as you walk closer, it gets louder. Built spatial representations of sound (mono/stereo sources positioned in 3D space with distance-based attenuation and reflection calculation).
34. **Wwise:** Knows this middleware as an implementation methodology for spatial audio.
35. **Reaper Ambisonic mixing:** Used Reaper for the Holy City's Ambisonic mix from the Sennheiser capture.
36. **DaVinci Resolve / Fairlight:** Has the full Pro version. Aware of Fairlight's new spatial audio + OSC commands.
37. **Ambisonic capture + stereo output:** Understands the computational stereography pipeline (e.g., Obsidian's 6-lens to stereo computation).

---

## Alido's Technical Claims (Every Salient Point)

### Core Business
1. **Software for telecom video delivery.** Write software that goes inside carrier networks. Edge compute platforms inside radio towers. Orchestration between towers. Balancing and optimization. "We go down to the metal."
2. **Quality of Service (QoS) / Quality on Demand (QoD):** Making mobile networks reliable enough to run a business on. Guaranteed uplinks for venues without fiber.
3. **Client-side native code:** Written for every platform: Vision Pro, Android, iOS, PC, web. Low-level code, not just Unity wrappers.
4. **Carrier relationships:** Rogers CTO-level access (CTO crashed their meeting last week). Bell. Verizon. Trusted vendor status = they're allowed to deploy code inside the carrier network.
5. **Hardware partnerships:** Nokia (co-developing cameras), Intel (demoing at NAB on Intel booth), Ericsson, Cisco.

### Network Technology
6. **5G SA (Standalone):** The "real" 5G. Disconnected from the 4G core. Enables true guaranteed QoS routing. Already deployed on select towers in Toronto. They know which towers.
7. **Camara APIs (Linux Foundation):** Public APIs for network-guaranteed QoS. User identity verification (is this user on Rogers with a premium plan?), bandwidth allocation, quality guarantees. They're building on this. Testing in Toronto in weeks.
8. **Edge compute orchestration:** Software inside radio tower edge compute platforms. Routing, balancing, optimization between towers. Can route traffic through the edge before it hits the public internet.
9. **Codec engineering:** PhD-level engineers. 50+ patents in codec encoding. Specialize in 360 encoding (tiling, FOV-dependent coding). Work with university professors.
10. **Intel Panther Lake / Crescent Island:** Intel's new server-side chip (Q4 2026 launch). Great codec capabilities. Alido's company is working with Intel on the server component. Demoing at NAB.

### Cameras and Capture
11. **Nokia 5G 8K 360 camera:** Has a 5G modem built in. Connects directly to the carrier edge. They co-developed the software inside it. 8K equirectangular (yields ~2K viewport). Nokia provides them for field work. "As many as venues we can use."
12. **Multiple camera setups:** Tripods with motorized monopods (go up and down). Understand the multi-angle challenge.

### Spatial Audio
13. **Real-time Ambisonic with AI tracking:** AI detects artist position on stage. As artist moves, the system tells the Ambisonic panners where to position them (left, right, up, down). Sub-channel mix from front of house → dedicated Ambisonic mix → position-tracked spatial output. Delivered to Vision Pro / phone in real time.
14. **Custom C audio engine under Unity:** Wrote their own low-level audio layer beneath Unity for control over native device audio engines (Android, headsets). Don't use Unity audio plugins. More agile to adapt to different use cases.
15. **Fairlight integration planned:** Saw the new Blackmagic Fairlight spatial audio + OSC. Planning to "quickly ingest it, add support." On a live event: "everyone says hey we're using Fairlight, we're like, perfect."

### Interactive / Feedback Systems
16. **Camera → AI → projector feedback loop:** Already integrated with Resolume. Camera sees what's happening → AI processes → projector responds. "If you say hey, when the camera is doing this or seeing this, make the projection do this." All happening inside the edge compute loop.
17. **Live audience interactivity:** Real-time audience interaction through the same edge infrastructure. Poll generation example: AI hears presenter ask "what's your favorite song?" → generates poll → pushes to all devices → collects responses. All in real time.

### Cost / Business Model
18. **Carrier monetization:** Rogers will sell QoD API access. Venues/artists pay for guaranteed connectivity. The carrier wants business cases for their 5G infrastructure investment.
19. **Unused GPU infrastructure:** "One carrier purchased 1000 H100s, put them in a California data center, never used them for a minute." They couldn't justify business cases. Power costs too high without revenue-generating use cases.
20. **Cost reduction mission:** "Try to reduce costs. Real world." Acknowledge that AI inference costs are the bottleneck. Looking for ways to side-channel compute.

### The Departure Field Trials
21. **Randy Lennox's Departure:** May 5-8 in Toronto. Shows at multiple venues. Alido/Ron coming with Nokia 5G cameras and Rogers to do field trials. Testing Camara API QoD. Multiple venue deployments.
22. **Already testing with artists:** "We're testing artists now. We're testing some artists as we speak."

---

## Convergence Zones

### ZONE 1: The Rogers Hologram — Sean Lived Their Sales Pitch

Sean's Eric Andre hologram disaster at the Great Hall is the single most powerful demo story these two could tell together. Sean experienced **exactly** the failure mode that Alido's company exists to solve: a Rogers-sponsored event where Rogers' own network delivered 1000-1500ms latency, breaking comedy timing (which fails at 300-500ms). The fix was running 200ft of cable to a Bell DSL line. That's humiliating for Rogers. Alido's QoD API and 5G SA routing would have solved this at the network level.

**The pitch writes itself:** "Here's what happened in 2017/2018. Here's what our technology does. This never happens again."

Sean isn't a hired testimonial. He's a producer who lost a live show to bad infrastructure and had to improvise under fire. That credibility is irreplaceable.

**Research confirmed:**
- Rogers launched Canada's first commercial 5G SA network on March 28, 2022 (Ericsson partnership). First network slicing trial: February 2024 in Toronto, Montreal, Vancouver. First 5G Advanced (5G-A) in Canada: June 2025.
- Rogers Centre: CDN $8M investment, Massive MIMO, supported 50,000+ concurrent connections and 7.4 TB in a single show. Equivalent of adding 33 towers to one venue. This is their flagship proof.
- **No public QoD developer portal exists yet.** Access routes: (1) Azure Programmable Connectivity (Rogers is a named partner, public preview), (2) Aduna/EnStream (Bell+Rogers+Telus joint venture, QoD on roadmap), (3) Direct enterprise sales.
- Alido's "trusted vendor" status is the bridge. He can get QoD access that isn't available through public developer portals. This is his specific value.
- CAMARA APIs total 60 (10 stable, 27 updated, 23 new). QoD is production-ready. QoS profiles: QOS_E (500 Kbps) through QOS_L (20+ Mbps). Developer calls the API with session parameters, 5G core enforces the QoS. Duration-based sessions with webhook notifications.
- January 2026: CAMARA published a white paper on bridging AI systems with network infrastructure through Model Context Protocol (MCP). AI agents could programmatically request network capabilities. Directly relevant for Sean's agentic workflows.

---

### ZONE 2: Lanois Studio as Living Laboratory

The studio is already halfway there:
- Christie projector (projection mapping ready)
- Instruments mic'd and recording-ready
- Performance space (converted Buddhist temple)
- World-class musicians walking in and out
- Dan's phone art archive (thousands of pieces)
- Sean's generative AI pipeline (stream diffusion, FAL)
- Sean's neural modeling plugins (PT-93, freeze, vocal chain)

What Alido adds:
- Nokia 5G 8K camera(s) with built-in 5G modem
- Edge compute node connected to Rogers 5G SA
- Ambisonic AI positional tracking
- Camera → AI → projector feedback loop (Resolume integrated)
- Guaranteed low-latency streaming to remote audiences

**Together:** A fully instrumented, AI-augmented, 5G-enabled creative space that serves as proof of concept for every venue in the world. Every session is content. Every performance is a broadcast. Every experiment is a carrier demo.

**The Lanois studio becomes the R&D lab that the telecom industry funds and the music industry benefits from.**

**Research confirmed:**
- Nokia 5G 8K 360 camera (announced Dec 2024, shipping Q2 2025): IP67 waterproof, 5G/Wi-Fi/Ethernet connectivity, Nokia 3D spatial audio (OZO heritage). Two variants: 5G and Wi-Fi-only.
- **Viewport-Dependent Delivery (VDD)** is the game changer: processing happens inside the camera, streams only the viewer's current FOV, reduces bandwidth by up to 90%. A 4-camera 8K setup drops from ~600 Mbps to ~60 Mbps.
- Nokia RXRM software platform provides APIs for customer AI platforms, analytics, overlays, extended reality. End-to-end: camera to viewer.
- Already deployed at: TPG Telecom (Sydney, 159 Mbps uplink), FC Red Bull Salzburg (UEFA qualifier), Eintracht Frankfurt (Deutsche Bank Park). Entertainment deployment is newer but on their roadmap.
- The studio would need: 5G coverage confirmation on that specific tower, a Nokia camera, and an edge compute node. The camera's built-in VDD means the studio's uplink requirements are manageable even without fiber.

---

### ZONE 3: Edge Compute Solves Sean's Inference Cost Problem

Sean: "I've had days where I've spent hundreds of bucks" on FAL (H100 cloud inference).
Alido: "One carrier purchased 1000 H100s, put them in a California data center, never used them for a minute."

Sean's workloads (video generation, neural modeling, stream diffusion) are exactly the kind of GPU-intensive work that would give carriers a business case for their stranded GPU infrastructure.

**The convergence:** Sean's creative AI pipeline runs on carrier edge compute instead of cloud. Costs drop dramatically. Latency drops (edge is closer than cloud). And the carrier gets a showcase use case for their GPU investment.

**This isn't charity.** This is mutual value creation. The carrier needs artists like Sean to prove that their GPU infrastructure has revenue-generating applications.

**Research confirmed. The stack splits across three carriers:**

| Carrier | What They Have | What They Don't |
|---------|---------------|-----------------|
| **Rogers** | 5G SA network, QoD APIs, Azure Edge Zones, first slicing trial | **Sold their data centers. NO GPU infrastructure.** |
| **TELUS** | 500 NVIDIA Hopper GPUs at Rimouski (99% renewable), AI Studio self-service, pay-per-token, L-SPARK startup program | Less aggressive 5G SA rollout in Eastern Canada |
| **Bell** | AI Fabric (500+ MW), Groq inference, Hypertec GPUs, AWS Wavelength edge in Toronto | Enterprise/government focused, no public self-service |

- TELUS Rimouski Sovereign AI Factory (launched Sept 2025): Canada's first. 10,000 sq ft, up to 500 NVIDIA Hopper GPUs, 99% renewable (Quebec hydro). Second facility planned for Kamloops, BC.
- **TELUS developer access is real and immediate:** Self-service AI Studio (Rafay-powered), GPU-powered Kubernetes clusters on demand, serverless open-source model deployment via NVIDIA NIM, pay-per-token pricing. **L-SPARK partnership offers reserved compute capacity for Canadian startups.** Sean should apply.
- The idle GPU problem is industry-wide: carrier clusters achieve 30-50% utilization vs. hyperscalers' 60-70%. GPU-as-a-Service market for telcos projected at $35-70 billion by 2030 (McKinsey).
- **NVIDIA AI Grid benchmarks show 76% lower cost-per-token under burst loads vs. centralized cloud.** At Sean's ~$300/day FAL spend, theoretical edge cost: ~$72/day. But no drop-in replacement exists yet.
- **Direct precedents proving the model works:**
  - **Spectrum (Charter):** NVIDIA RTX PRO 6000 Blackwell GPUs across 1,000+ edge data centers, 5-10ms latency, 100 Gbps fiber to LA-area studios. Artists render blockbuster CGI on carrier edge compute. This is exactly the model.
  - **Comcast + Decart:** Real-time video generation at the edge. Sub-12ms network latency. 29-30 FPS sustained. 90-100% GPU utilization.
- **The pitch to all three carriers: "We'll fill your idle GPUs with creative inference."** Rogers for the network, TELUS for GPU compute, Bell for edge in Toronto. Alido's relationships bridge the gaps.

---

### ZONE 4: The iPhone Studio

Sean's vision: "Could you have a studio that is 'go mic up a drum kit with four iPhones'?"

Components:
- iPhone 17 Pro Max has an Ambisonic mic array
- Sean is building neural models of Lanois's vocal chain (Neve → Pultec → LA-2A → mic)
- Sean is exploring mic modeling that runs natively on the phone
- Alido has a custom C audio engine that runs below Unity on native device hardware
- Alido's spatial audio pipeline can position-track and spatially mix in real time
- 5G SA can guarantee the uplink from multiple phones simultaneously

**Together:** Four iPhones on mic stands around a drum kit. Each phone captures Ambisonic audio, runs on-device neural modeling to add the character of Dan's Neve chain, streams over 5G to an edge compute node that does real-time Ambisonic mixing with AI position tracking, and outputs a fully spatialized mix to remote listeners in real time.

**And if it's easy enough for Dan to use, it's easy enough for everyone.**

**Research confirmed. This is feasible now with known constraints:**

- **iPhone A19 Pro:** 16-core Neural Engine at 38 TOPS, 6-core GPU, 12GB LPDDR5X at 76.8 GB/s, vapor chamber cooling (40% better sustained performance).
- **iOS 26 introduces native First Order Ambisonics (FOA) recording.** 4 spherical harmonic components via AVAssetWriter. Dual-track: stereo AAC + 4-channel spatial in APAC/PCM. Head-tracking playback on AirPods. QuickTime Audio (.qta) format.
- **NAM on iPhone is already shipping.** Ampz app: custom C++ inference engine, loads any .nam file with 100% fidelity, **sub-2.5ms latency**, 10-slot effects chain with polyphonic pitch shifting, drive, compression, reverb. All natively on-device.
- **Full signal chain feasibility:** Each neural model adds 1-2ms. Chain of 4-5 models approaches 5-10ms total. 10ms is within acceptable threshold for live monitoring (equivalent to ~10 feet from amp). RTNeural achieves ~3x performance over naive implementations.
- **Practical path:** Lightweight LSTM models for linear processors (EQ, clean preamp), WaveNet for nonlinear (saturating preamp, character compressor). Hybrid DSP + neural for the Prime Time.
- **Four iPhones as drum mics:** High viability for supplementary room/overhead capture. Medium-low as primary close mics (MEMS noise floor, limited dynamic range, AGC may compress transients). Best approach: iPhones as room mics for spatial information, supplement with inexpensive close mics on kick/snare. Apply neural mic modeling to everything.
- **Clock sync is the main challenge.** Four independent iPhones will drift. Need wireless timecode or post-alignment.
- **iPhone mic modeling to U87:** Gets you from "obviously a phone" to "decent condenser in a treated room." Neural approach narrows but can't close the gap entirely. Can't recover information below the MEMS noise floor.
- **No existing neural model of a Lexicon Prime Time anywhere.** This is a genuine gap and a genuine moat. The PT-93's hybrid approach (conventional DSP delay line + neural ADC/DAC/companding stages) is confirmed as sound by research.

---

### ZONE 5: Real-Time Generative Performance

Sean's tools:
- Daydream platform (stream diffusion on H100/H200)
- Text → video in real time
- Video input → AI modulation → video output
- BPM-aligned delay compensation for live performance
- Programmatic content generation pipeline (FAL)

Alido's tools:
- Camera → AI → projector feedback loop (already integrated with Resolume)
- Edge compute for AI inference (inside the network, not cloud)
- Low-latency guaranteed delivery to audience devices
- Live audience interactivity (polls, responses, bidirectional)

**Together:** Dan plays at the studio. The Christie projector shows AI-generated visuals that respond to the music in real time (stream diffusion modulated by audio input). Nokia 5G cameras capture the performance in 360. The generative visuals are fed back into the 360 stream. Remote audiences on Vision Pro experience a spatially mixed, AI-augmented, immersive performance. If someone in the audience speaks into a mic, what they say appears on the walls. The whole thing runs on edge compute, not cloud, so the latency is human-perceptible.

**This is what a concert looks like in 2028.** And they can build it in 2026.

**Research confirmed. The latency numbers work:**

- **StreamDiffusion V1:** Sub-10ms input-to-output on RTX 4090 at 1-step denoising. 106 FPS txt2img, 94 FPS img2img with SD-Turbo.
- **StreamDiffusion V2 (Nov 2025):** True video with temporal coherence. **58.28 FPS with 14B-parameter model on 4x H100.** 64.52 FPS with 1.3B model. Time to first frame: under 0.5 seconds. Motion-aware noise controller adapts denoising per-chunk.
- **Daydream platform** (daydream.live): Open-source (Apache 2.0), built on Livepeer decentralized GPU network. Supports StreamDiffusion V2, LongLive (NVIDIA), Krea Realtime 14B. Interfaces: Spout/Syphon (near-zero-latency GPU texture sharing with TouchDesigner, Resolume, Unity, OBS), NDI, OSC, MIDI, DMX, WebRTC. 10 free hours, then pay-per-use. 50-80% cheaper than traditional cloud GPU.
- **BPM-aligned delay compensation architecture:** Ableton Link for tempo sync → TouchDesigner for beat prediction → pre-fire generation requests (beat_time - inference_latency = trigger_time) → frame buffer for beat-aligned output → Spout/NDI → Resolume → projectors. With StreamDiffusion at sub-10ms, BPM alignment is nearly trivial.
- **Camera-to-AI-to-projector loops are proven today.** StreamDiffusionTD + TouchDesigner + Resolume via Spout/Syphon/NDI. Tutorials exist.
- **World models:** Overworld/Waypoint-1.5 (April 2026) runs at **60 FPS on consumer GPU, locally.** First real-time diffusion world model on consumer hardware. Performer navigates AI-generated world via controller, audience sees it projected.
- **Alido's edge compute is the "local cloud."** Instead of Daydream's Livepeer network or FAL's cloud H100s, carrier edge with H100s provides the same inference at lower latency and lower cost. Camera → Nokia 5G → edge compute (StreamDiffusion) → 5G → projector. The QoD guarantee makes this deterministic, not best-effort.

---

### ZONE 6: Spatial Audio End-to-End Pipeline

Sean's experience:
- Unity spatial audio (distance-based attenuation, reflection modeling)
- Wwise middleware
- Reaper Ambisonic mixing (Holy City)
- DaVinci Resolve / Fairlight with OSC
- iPhone Ambisonic capture
- Sennheiser Ambisonic mic experience

Alido's technology:
- AI-driven real-time Ambisonic positional tracking
- Custom C audio engine (below Unity, direct device hardware access)
- Edge compute for spatial audio encoding
- Integration planned with new Fairlight spatial audio + OSC
- Delivery to Vision Pro, phones, headsets

**Together:** A complete pipeline from capture to delivery. Capture with iPhone Ambisonic mics or professional arrays. AI tracks performer positions. Custom engine processes and encodes. Edge compute handles the heavy lifting. Fairlight or Reaper handles the creative mix. Delivered over 5G SA to any device with spatial audio support.

Nobody has this pipeline end-to-end. There are pieces everywhere, but nobody has the capture + AI tracking + custom engine + edge compute + carrier delivery + creative mixing tools all working together.

**Research confirmed. Fairlight Live (announced April 14, 2026 at NAB) changes everything:**

- **Fairlight Live is FREE.** Software-based live audio mixing. Mono, stereo, LCR, 5.1, immersive Ambisonics, and ASAF. Spherical panner. Binaural head tracking with AirPods Pro. OSC control (faders, pan, mute, metering, aux sends, talkback). SMPTE 2110 workflows. Hundreds to thousands of input channels.
- **Fairlight Live is the first live mixing tool to natively support Apple's ASAF.** Direct pipeline to Vision Pro. d&b Soundscape, L-ISA, and Wwise do NOT support ASAF.
- **Apple ASAF/APAC:** 5th-order Ambisonics (36 channels) + up to 15 audio objects + metadata. APAC compresses 81 Mbps raw to ~1 Mbps (80:1 ratio). Dual track: stereo AAC (compatibility) + APAC (spatial). visionOS 26 adds Spatial Audio Experience API with multi-window audio placement.
- **Performer tracking options:** Martin Audio Stagetracker II (2 cm accuracy, 100 positions/sec, OSC), BlackTrax (IR LED markers, 6DoF, 100 Hz), Zactrack PRO. All output OSC/PosiStageNet → spatial audio processors. Required latency: <10ms from position change to audio update.
- **The gap analysis is clear.** Nobody has end-to-end. Dolby has delivery but no capture/tracking. d&b has venue + tracking but no consumer delivery. Apple has codec + endpoint but no live mixing (until Fairlight Live). Google's Eclipsa is open-source/royalty-free but has no live tools.
- **The closest combination that could exist:** d&b Soundscape (venue rendering + tracking integration) + Fairlight Live (mixing + ASAF encoding + OSC) + Apple delivery pipeline (APAC + Vision Pro/AirPods) + Alido's custom C engine (low-latency device rendering) + 5G SA delivery (carrier-grade). **This is what these two companies could build together.** Nobody else has the pieces assembled.
- **Eclipsa Audio (Google/Samsung):** Open-source, royalty-free alternative to Dolby Atmos. Based on IAMF (Alliance for Open Media). YouTube supports uploads. Samsung integrated across 2025 TV lineup. Worth watching as a parallel delivery format.

---

### ZONE 7: Dynamic Content at Scale (Sporting Events, Live Events)

Sean: "Let's say it's a sporting event. One team wins and one team loses. The ability to do moment-based marketing stuff where you have a whole programmatic flow of content generation."

Alido: "Agent will prompt the presenter on a tablet, do you want a poll? Poll gets generated, popped up, all the recipients get a poll."

**Together:** Real-time event data (score, player actions, crowd energy) feeds into Sean's programmatic generation pipeline running on carrier edge compute. AI generates branded content, highlight clips, AR overlays. Alido's QoD network delivers it to every phone in the venue with guaranteed bandwidth. Interactive elements (polls, reactions) flow back through the same pipe.

This is the business model that justifies the carrier's GPU investment. Sponsorship revenue, fan engagement metrics, premium content tiers.

**Research confirmed:**
- Rogers Centre proves venue-scale 5G: $8M investment, 50,000+ concurrent connections, 7.4 TB single-show throughput. Equivalent of 33 cell towers.
- StreamDiffusion V2 at 58 FPS on H100 cluster means real-time branded content generation is production-viable.
- Daydream's OSC/MIDI/DMX interfaces mean event data can drive generation parameters directly.
- University of Bristol precedent: 5G private network + OpenRAN + on-site AI for real-time personalized content at sports venues. AI object recognition at the edge.
- The "Living Venues" concept (Journey/MSG Sphere lineage): AI generates real-time responsive content, requires on-site edge computing hardware. Cloud processing deemed "too risky, too slow, too power-intensive."
- **Revenue model:** QoD API access sold per-session or per-event. Sponsors pay for guaranteed delivery of branded content to every device. Fan engagement analytics as premium data product.

---

### ZONE 8: The Dan Test (Product Design Constraint)

Sean: "If you make the interface easy enough for him to use, it would be transformative, because it will then be easy enough for millions of people to use."

Dan Lanois:
- Doesn't use email
- Doesn't use computers
- Lives on his phone
- Makes thousands of short video pieces on his phone
- "Wildly prolific"
- Not technically unskilled. Unwilling to tolerate friction.

**This is the most important product insight in the entire conversation.** Every tool, every pipeline, every interface that comes out of this collaboration must pass the Dan Test. If Dan picks it up and uses it without instruction, it ships. If he doesn't, it goes back to the lab.

This isn't a limitation. It's a competitive advantage. The entire consumer market is Dan. Most people don't use email productively. Most people live on their phones. Most people won't tolerate friction.

---

### ZONE 9: Remote Production Without the Pain

Sean's current setup:
- Machines at 3 locations (Muskoka, 510 Queen, Lanois studio)
- Tailscale mesh network
- NDI streaming for remote playback
- Remote desktop for editing
- Trying to onboard Marta in LA for interactive edit review

The problems Sean has experienced:
- NDI: "I love it and I hate it. Works well as master of its own universe, doesn't play nice with other codecs." (Alido's quote, but Sean agreed)
- Remote desktop: laggy, "hit the thing and tap back a couple frames"
- The Rogers hologram: 1000-1500ms to LA

**Alido's solution:** Guaranteed QoS routing. Edge compute codec optimization. Private channel through the network. "Before, he was going over the top and was challenged by this. Now we've given him a private channel in."

**Together:** Sean's multi-location production infrastructure, connected through carrier-grade private channels instead of best-effort internet. NDI streams routed through optimized paths. Remote editing with sub-frame latency. Marta in LA reviewing edits in real time, not buffered playback.

**Research confirmed:**
- 5G SA QoD profiles available: QOS_E (500 Kbps, prioritized low-bandwidth for control) through QOS_L (20+ Mbps or unlimited). Developer calls API with session parameters, 5G core enforces QoS, session-based with webhook notifications.
- Edge vs. cloud latency: network round-trip drops from 50-500+ ms to 5-12 ms. Total inference including network: 100-2000 ms (cloud) vs. 10-100 ms (edge). Jitter goes from high/variable to low/deterministic.
- Bell's AWS Wavelength Zones in Toronto (live since April 2022) could serve as edge compute for codec transcoding on NDI streams.
- NestNDI can stream up to 8K at 60fps over standard 1G Ethernet. Combined with QoD-guaranteed 5G, remote editing latency could approach local-network performance.
- **The Tailscale + QoD stack:** Tailscale for mesh routing intelligence, QoD for guaranteed carrier bandwidth. These aren't competing. Tailscale handles the overlay network and encryption. QoD handles the underlay guarantee.

---

### ZONE 10: The Canadian Music Industry Pipeline

The relationship network is extraordinary:

```
Jake Gold (manager, Tragically Hip doc connection)
    |-- Sean Evans (artist/technologist, Lanois collaborator)
    |   |-- Dan Lanois (legendary producer, studio, artist network)
    |   |   |-- Jim Wilson, Jermaine (D'Angelo), Donna (Prince)
    |   |   +-- Marta Vanabao (photographer, Norway/LA)
    |   |-- Tragically Hip documentary -> Amazon
    |   |-- Vice immersive -> Samsung VR
    |   +-- Paladin Artists (40-person shop, wants to be client)
    |
    |-- Randy Lennox (Bell -> Loft Entertainment/Departure)
    |   +-- Canadian music festival circuit
    |
    +-- Tony Chapman (independent reference)

Alido Di Giovanni (telecom/immersive tech)
    |-- Rogers (CTO-level, 5G SA deployment partner)
    |-- Bell (former Randy Lennox connection)
    |-- Nokia (camera co-development, NAB demos)
    |-- Intel (Panther Lake/Crescent Island, NAB booth)
    |-- Ericsson, Cisco (infrastructure partners)
    |-- Verizon (US carrier partner)
    +-- University partnerships (codec research, patents)
```

**Together:** A complete Canadian pipeline from artist creation to carrier delivery to global audience. The carriers fund the infrastructure, the artists create the content, the technology enables both. Every link in the chain is already connected. Nobody needs to be introduced. They just need to be activated.

**This is what "Canadian-made" looks like when it's not a marketing slogan.**

**Research confirmed:**

- **Departure Festival 2026:** May 4-10, downtown Toronto, 40+ venues including Massey Hall, Scotiabank Arena, Casa Loma. 200+ speakers, 3,000+ global delegates, 100+ festival events. Seven programming tracks including **Tech and Innovation** (bridges technology and creative industries). New for 2026: Creator, Live Music, Sync, Sports Summits.
- **Jake Gold is on the Departure schedule** for a Tragically Hip 40th anniversary panel. In-person meeting coordination is trivial.
- **Randy Lennox background:** CEO of Universal Music Canada for 15 years (signed The Weeknd, discovered Shawn Mendes, developed Drake/Bieber/Hip). Then President of Bell Media (grew Crave to ~3M subs, oversaw Pinewood Studios expansion, produced "Long Time Running" Hip doc). Now CEO of Loft Entertainment + owner of Departure. **Officer of the Order of Canada (2024).** He has the relationships on both sides of the artist-to-carrier pipeline.
- **Alido/Ron's Toronto visit (May 5-8) overlaps with Departure (May 4-10).** They're coming for Departure.
- **Funding stack:** FACTOR (up to $67,500/album, $75,000 live performance) + Canada Media Fund ($346M/year, interactive/immersive) + Ontario Creates (XR, up to $20,000) + Government of Canada ($70M for artists/live music, $45M for 5G/advanced networks) + TELUS L-SPARK startup program (reserved GPU compute). No single "5G + live music" program, but these stack into a viable package.
- **TELUS 5G Lab (Montreal):** Partnership between Lenovo, TELUS, and Zu creative hub. First experimental 5G lab in Canada dedicated to creative/entertainment. Capabilities: AR/VR, 3D holograms, live volumetric performance. This is the closest existing model to what Sean and Alido would build.
- **Note:** Lorna's move is May 6. Departure runs May 4-10. Schedule carefully.

---

### ZONE 11: Multi-Camera 360 Done Right

Sean: "You either need to move the camera or you need to have many cameras, or ideally both."

This is a problem statement from someone who's been doing 360 production for a decade. Single-camera 360 is a compromise. You get one perspective. The viewer is stuck. Moving the camera in VR is disorienting (you're moving someone's head for them). Multiple cameras give you cuts, perspectives, editorial control.

Alido: "Nokia will give us as many as venues we can use." Plus motorized monopods.

**Together:** Multi-camera 360 capture with editorial control. Each camera connected via 5G with guaranteed bandwidth. Edge compute handles real-time stitching per camera. Director (Sean) can cut between perspectives live. Remote viewers get a produced 360 experience, not a static fishbowl.

**Research confirmed. Nokia's VDD is the unlock:**

- **Nokia 5G 8K 360 camera** (shipping Q2 2025): 8K 360 at 30fps, Nokia 3D spatial audio (OZO heritage), IP67 waterproof, built-in 5G modem. Processing happens inside the camera.
- **Viewport-Dependent Delivery (VDD) reduces bandwidth by up to 90%.** Without VDD: 4-camera 8K setup needs ~600 Mbps uplink. With VDD: ~60 Mbps. This makes multi-camera 360 over 5G actually viable.
- Per-camera bandwidth: 8K 360 without VDD ~150 Mbps, with VDD ~15 Mbps. 4K 360 with VDD: 2.5-5 Mbps per camera.
- **Real-time stitching options:** Nokia RXRM (in-camera, viewport-dependent), 360designs StitchBox (first commercially available broadcast-quality appliance), StereoStitch (8K 30fps), Vahana VR (open-source).
- **Multi-camera 360 directing:** Director wears VR headset to see audience perspective in real-time. Camera switching follows traditional multi-cam logic. Each camera gets its own spatial audio perspective. Strategic mic placement for full spatial audio delivery.
- **Intel Panther Lake** (launched Jan 2026): Hardware AV1 encode/decode + first-gen VVC (H.266) hardware decode. 50 TOPS NPU. Relevant for edge processing of 360 feeds. **Crescent Island** (H2 2026): inference-only data center GPU, 160 GB LPDDR5X, air-cooled. Cost-optimized for carrier edge inference.

---

## Research Completed

All 10 items from the original research queue have been investigated. Key findings integrated into convergence zones above.

| # | Topic | Status | Key Finding |
|---|-------|--------|-------------|
| 1 | Camara APIs + 5G SA | **Done** | 60 CAMARA APIs, 10 stable. QoD production-ready. No public Canadian dev portal yet. Azure APC + Aduna/EnStream are the paths. |
| 2 | Edge compute for creative AI | **Done** | Stack splits: Rogers=network, TELUS=GPU compute (Rimouski), Bell=edge (AWS Wavelength Toronto). 76% cost reduction at edge. L-SPARK startup program is immediate action. |
| 3 | Real-time AI video gen | **Done** | StreamDiffusion V1 sub-10ms, V2 58 FPS on 4xH100. Daydream is the platform layer (Apache 2.0, Livepeer). Overworld 60 FPS world model on consumer GPU. |
| 4 | Spatial audio end-to-end | **Done** | Nobody has it. Fairlight Live (free, ASAF native, announced yesterday) changes the game. d&b + Fairlight + APAC + custom C engine = the stack. |
| 5 | Nokia 5G cameras | **Done** | 8K 360 with built-in 5G modem, shipping Q2 2025. VDD: 90% bandwidth reduction. Multi-camera 360 over 5G is viable. |
| 6 | Departure + Randy Lennox | **Done** | May 4-10, 40+ Toronto venues, 3,000+ delegates. Tech and Innovation track. Lennox is Order of Canada, Universal Music to Bell Media to Departure. Jake Gold on schedule. |
| 7 | iPhone as studio | **Done** | iOS 26 FOA recording. NAM at sub-2.5ms on iPhone (Ampz). A19 Pro 38 TOPS Neural Engine. Full signal chain feasible at 5-10ms. |
| 8 | Neural audio modeling on mobile | **Done** | NAM mature, .nam files portable (KB-scale). No neural model of Prime Time anywhere. FPGA uniquely suited (it's digital hardware). Hybrid DSP+neural is the right approach. |
| 9 | In-venue dynamic content | **Done** | Rogers Centre proves venue-scale 5G. StreamDiffusion + Daydream + QoD = real-time branded content. "Living Venues" concept validated. |
| 10 | Canadian telecom + creative | **Done** | TELUS 5G Lab Montreal is closest existing model. Funding stacks: FACTOR + CMF + Ontario Creates + federal 5G + L-SPARK. |

---

## Next Steps (Immediate)

1. **Sean:** Wait for API documentation from Alido/Ron. When it arrives, map every API endpoint to a capability in Sean's existing pipeline.
2. **Sean:** Prepare a demo package for when Alido/Ron visit the studio (May 5-8). Show: stream diffusion, neural modeling plugins, projection mapping, the phone mic experiments.
3. **Sean:** Connect with Jake Gold to coordinate the in-person meeting during Departure. Gold is already on the schedule for the Hip 40th anniversary panel.
4. **Sean:** Apply to L-SPARK / TELUS Sovereign AI Factory startup program for reserved GPU compute capacity.
5. **Sean:** Get Azure access and prototype against Azure Programmable Connectivity (Rogers QoD path).
6. **Alido/Ron:** Send Camara API docs + platform specs + Nokia camera specs.
7. **Alido/Ron:** Confirm Toronto dates and whether a studio visit is on the schedule.
8. **Both:** Identify a specific experiment to run during the May visit. Something small, demonstrable, and impressive.
9. **Both:** Schedule around Lorna's move (May 6) during the Departure overlap.

## Next Steps (Strategic)

1. **Position the Lanois studio as an R&D lab** for carrier-funded immersive experiences. Not a one-off demo. A permanent testbed. The TELUS 5G Lab in Montreal is the closest existing model.
2. **Build a joint deck** (Sean's creative pipeline + Alido's network infrastructure) for Rogers, Bell, and Nokia. Not asking for sponsorship. Offering them a showcase.
3. **Identify 2-3 Departure shows** where a Nokia 5G camera + Sean's generative pipeline could run simultaneously. Even as a background capture, this produces valuable test footage. Target: Tech and Innovation track events.
4. **Explore TELUS Rimouski GPU access** for Sean's inference workloads. Sean already has a contact. Alido may have a parallel path through carrier relationships. The L-SPARK startup program is the structured path.
5. **Define the "Dan Test" product spec** for the iPhone Studio concept. What would Dan need to see to pick it up?
6. **Assemble the spatial audio stack:** Fairlight Live (free, ASAF native) + performer tracking (Stagetracker/BlackTrax via OSC) + Alido's custom C engine + 5G SA delivery. This is the end-to-end pipeline nobody else has.
7. **Stack funding applications:** FACTOR + CMF (interactive/immersive) + Ontario Creates (XR) + federal 5G money + TELUS L-SPARK. Build the application narrative around "Canadian-made immersive pipeline."
8. **Target Departure's Tech and Innovation track** for a 2027 presentation/demo of the full pipeline. Use the May 2026 field trials as proof of concept.

---

*Research synthesis completed April 15, 2026. Six deep research reports archived in this directory. This document is the convergence map. The research reports contain full citations, benchmarks, and technical specifications.*
