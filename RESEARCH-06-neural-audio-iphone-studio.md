# Research: Neural Audio Modeling, FPGA Emulation, and the iPhone as a Recording Studio

**Research date:** April 15, 2026

---

## 1. Neural Amp/Effect Modeling (NAM)

### What It Is

NAM (Neural Amp Modeler) is free, open-source technology by Steven Atkinson. Uses neural networks to create digital models of analog audio equipment. Black-box approach: learns input-output relationship by analyzing actual audio recordings.

**Training Process:**
1. Training signal (sweeps, chirps, musical content) sent through physical gear
2. Dry input (DI) and wet output recorded simultaneously
3. Neural network (WaveNet or LSTM) trained on paired recordings
4. Training takes ~15-20 minutes on a decent GPU or Google Colab

**Key Architectures:**
- **WaveNet**: Most powerful. Dilated convolutions. Higher CPU but superior accuracy.
- **LSTM**: Lighter weight, captures temporal dependencies.
- **Slimmable NAM** (2025): WaveNet variant whose size/cost can be reduced after training.

**Model Files:** .nam files are JSON with weights, typically hundreds of KB to a few MB. Trivially portable.

**Quality:** "Indistinguishable from real amps" in blind tests per Atkinson. Captures dynamics, gain staging, EQ curves, touch sensitivity, harmonic distortion. Unlike impulse responses, neural models capture nonlinear behavior.

### Beyond Guitar Amps: Studio Outboard

NAM is explicitly designed for "guitar amplifiers, bass amps, effects pedals, preamps, outboard gear and complete signal chains." Community actively modeling:
- Studio EQs, saturation devices, mic preamps, compressors, full signal chains

**Existing Neural/ML Models of Classic Gear:**

Antelope Audio's Synergy Core (FPGA-based):
- LA-2A compressor (OPTO 2A)
- Neve 1073 (BAE-1073 EQ and preamp)
- Pultec EQ emulations

Brainworx, Waves, Softube also have advanced modeling of Neve, LA-2A, etc.

**No existing neural model of a Lexicon Prime Time.** This is a genuine gap in the market.

### Neural Reverb and Delay Modeling

Active research frontier:
- **NeuralReverberator** (Christian Steinmetz): Deep autoencoder trained on room impulse responses
- **DSP-Informed Neural Networks**: Successfully modeled plate and spring reverberators
- **WaveNet for Reverb**: Superior at capturing temporal dependencies of reverberated audio

Directly relevant to modeling the Prime Time.

---

## 2. FPGA Audio Emulation

### MiSTer FPGA

Community project on Intel/Altera DE10-Nano. Primary focus: retro gaming/computing emulation at the gate level. Runs all components in actual parallel (unlike software emulation which fakes parallelism).

**Audio on MiSTer:** S/PDIF at 96kHz, audio filters replicating original hardware analog stages. Focused on game console sound chips, not studio gear.

### FPGA for Studio Audio

**Antelope Audio** is the leader:
- Custom FPGA chips for real-time analog device emulation
- Zero latency (processing before signal reaches DAW)
- Neve, Pultec, LA-2A emulations on FPGA
- "Emulation purity incomparable to traditional techniques"

### FPGA vs. Neural Modeling vs. Software DSP

| Dimension | FPGA | Neural Modeling | Software DSP |
|-----------|------|----------------|--------------|
| Latency | Sub-millisecond, deterministic | 2-10ms typical | Variable |
| Accuracy | Gate-level reproduction | Perceptually indistinguishable | Varies |
| Flexibility | Requires hardware redesign | Retrain on new gear; portable files | Most flexible |
| Cost | Expensive hardware dev | Training needs GPU; inference is cheap | Cheapest |
| Best For | Reproducing specific digital hardware | Capturing total behavior of analog/complex gear | General-purpose |

**For the Prime Time specifically:** FPGA has a unique advantage. The Prime Time IS a digital device (Z80 processor, digital delay line, DAC/ADC). An FPGA could reproduce it at the transistor/gate level with perfect accuracy. Its digital quirks (quantization noise, bandwidth limiting, VCO behavior) could be exactly replicated because they were digital quirks to begin with.

---

## 3. Running Neural Audio Models on iPhone

### A19 Pro Capabilities

- **16-core Neural Engine:** 38 TOPS
- **6-core GPU** with Neural Accelerators
- **12GB LPDDR5X RAM** at 76.8 GB/s
- **Vapor chamber cooling:** 40% better sustained performance

Neural Engine improvements over iPhone 16 Pro are modest (1.0-1.15x). GPU improvements up to 3.1x for large Transformer models. Sustained performance under continuous inference is significantly improved.

### Core ML for Audio

Core ML auto-routes to best hardware (Neural Engine, GPU, CPU). For real-time audio with sub-ms latency, CPU inference with RTNeural or custom C++ engines is preferred over Neural Engine (which is batch-optimized).

### NAM on iPhone: Already Happening

**Ampz** (iOS): Native NAM player
- Custom C++ inference engine (A2 Architecture)
- Loads any .nam file with 100% fidelity
- **Sub-2.5ms latency**
- 10-slot effects chain with polyphonic pitch shifting, drive, compression, reverb
- All running natively on-device

Also: **NAM XT**, **GigFast Lite**, **IK Multimedia ToneX** (AI Machine Modeling, AUv3 support)

**FluidAudio:** Swift SDK for fully local, low-latency audio AI on Apple devices with Neural Engine offloading.

### Full Signal Chain on iPhone: Feasible

Mic model → preamp model → EQ model → compressor model, all in real-time.

**Assessment: Feasible today with constraints.**
- Ampz runs 10-slot chain with neural model at sub-2.5ms
- Each model adds 1-2ms; chain of 4-5 models approaches 5-10ms total
- 10ms is within acceptable threshold for live monitoring (equivalent to ~10 feet from amp)
- RTNeural achieves ~3x performance over naive implementations
- **Practical path:** Lightweight LSTM models for linear processors (EQ, clean preamp), WaveNet for nonlinear (saturating preamp, character compressor)

---

## 4. iPhone 17 Pro Max as Recording Device

### Microphone Specs

- **Four studio-quality microphones** with wind noise reduction
- Apple doesn't publish detailed specs (frequency response, noise floor, SNR)
- Faber Acoustical measurements show flat-ish midrange, significant variation above 10kHz
- Some users report regression in high-frequency fidelity vs. iPhone 16 Pro

### Spatial Audio / Ambisonic Recording

**iOS 26 (WWDC 2025) introduces:**
- **First Order Ambisonics (FOA) recording** via AVAssetWriter API
- 4 spherical harmonic components (omni + X, Y, Z dipoles)
- Dual-track: stereo AAC + 4-channel spatial in APAC/PCM
- Head-tracking playback on AirPods
- QuickTime Audio (.qta) format for audio-only spatial

**Limitation:** FOA provides coarser spatial resolution than dedicated ambisonic mics (e.g., Voyage Audio's 8-capsule second-order system).

### iPhone vs. Professional Microphones

| Spec | Neumann U87 ($3,600) | iPhone 17 Pro Max MEMS |
|------|----------------------|----------------------|
| Capsule size | 1-inch diaphragm | Fractions of a millimeter |
| Self-noise | 7-15 dBA | Estimated 25-35 dBA |
| Dynamic range | ~117dB | Significantly lower |
| Polar patterns | Selectable omni/cardioid/figure-8 | Fixed by physical arrangement |
| Proximity effect | Musical bass boost at close range | Minimal |

iPhone excels at: portability, always-available, computational audio, spatial audio. Four iPhones cost less than one U87.

### Four iPhones Around a Drum Kit

**Viability: High for supplementary room capture. Medium-Low as primary close mics.**

**What works:**
- Four spatial perspectives of the kit
- Each records FOA natively (iOS 26+)
- Neural mic modeling applied post-capture
- Zero additional cost if phones already exist

**Challenges:**
- **Clock sync:** Four independent iPhones will drift. Need wireless timecode or post-alignment.
- **Noise floor:** Cumulative MEMS noise higher than professional condensers
- **Transient response:** MEMS limited dynamic range; iPhone AGC may compress drum transients
- **Positioning:** Can't get iPhone inside kick drum or clip to snare rim

**Realistic path:** iPhones as room/overhead mics for spatial information. Supplement with inexpensive close mics on kick and snare. Apply neural mic modeling to everything.

---

## 5. Mic Modeling

### What It Is

Transforms tonal character of one mic to sound like another. Captures transfer function (frequency coloring, polar pattern, proximity effect, harmonic distortion).

### Existing Products

- **Slate Digital VMS:** ML-1 mic + VMS-One preamp + software. Effective for on-axis close-miking. Can't model polar pattern or proximity effect.
- **Townsend Labs Sphere L22** ($1,499): Dual-capsule FET condenser. Reconstructs polar pattern, proximity effect, transient response, harmonics. Most accurate system available.
- **Antelope Audio Edge Series:** FPGA-based real-time processing. Zero latency. 18+ mic emulations.

### iPhone to U87: Partially Feasible

**What modeling CAN do:** Apply frequency response curve, harmonic coloring, approximate tonal signature.

**What modeling CANNOT recover:**
- Information below the noise floor (10-20dB gap in self-noise)
- Transient detail lost to AGC
- Polar pattern behavior
- Proximity effect

**Neural approach is more promising than EQ-curve matching.** A network trained on paired recordings (iPhone + U87 simultaneously) could learn complex nonlinear transformations. Still can't recover information never captured.

**Bottom line:** Gets you from "obviously a phone" to "decent condenser in a treated room." Won't get you to "indistinguishable from U87 through Neve 1073."

---

## 6. The Lexicon Prime Time

### Technical Specifications (Model 93, 1978)

- **Architecture:** Z80-based computer with audio I/O and RAM
- **Conversion:** 12-bit ADC/DAC with companding (DBX modules)
- **The "15-bit" claim:** 12-bit converters with companding expands dynamic range to approximate 15-bit. Actual hardware is 12-bit; effective range is expanded through analog companding.
- **Clock:** Crystal oscillator (fixed) + VCO (UnCal mode, ultrasonic)
- **LFO** for modulation
- **Mono delay line** with two inputs and two independent taps

**Delay Times and Bandwidth:**
| Multiply | Max Delay | Bandwidth |
|----------|-----------|-----------|
| 1x | 256ms | 12kHz |
| 2x | 512ms | 6kHz |
| 4x | 1.024s | 3kHz (telephone quality) |
| 8x | 2.048s | 1.5kHz |

Multiply doubles delay time by halving sample rate. This is the core of its lo-fi character.

### Why It Sounds Unique

1. **12-bit quantization with companding:** Specific digital grit. Companding shapes quantization noise differently at different signal levels.
2. **Bandwidth reduction on multiply:** Progressively more aliased, lo-fi echoes. Cost-saving measure that became a creative tool.
3. **VCO modulation:** Real-time pitch shifting and delay modulation.
4. **Non-linearities:** ADC/DAC, companding circuits, analog mixing stages all add subtle coloring.
5. **Feedback path:** Each pass through 12-bit converter accumulates quantization character.

### How Lanois Uses It

- **Freeze/Sample:** Captures 2.5-second loops via hold button, manipulates in real-time
- **Octave shifting:** Delay/sample rate knob drops captured audio down an octave
- **VCO stacking:** Sends processed audio back through, adding "VCO on top of VCO" for irregularities. Seeks these specifically for ambient music: "the constant motion of nature that never repeats"
- **Performance printing:** Processes sources (piano), prints to multitrack, re-processes through Prime Time for layered textures

### The Eno/Lanois Shimmer Sound

AMS DMX 15-80s (pitch +1 octave) + Lexicon 224 (Concert Hall, ~5s decay) + Lexicon Prime Time (modulated delay) + EMT 250. Signal feeds back on itself "almost recirculating out of control."

### Existing Software Emulations

**SoundToys PrimalTap** ($129): The primary emulation. Faithfully recreates multiply function, VCO section. Extends max delay to 2500ms. Sync-to-DAW-tempo. Notable users: same Lanois/Eno lineage.

No other significant software emulations exist. **Remarkably underserved niche given the unit's legendary status.**

### Market Value

- Working units in good condition: $1,500-$3,000
- Professionally serviced: Up to $3,500-$4,000
- Sean's $3K-$5K estimate is accurate for clean, serviced units with memory expansion

### Could Neural Modeling Capture Its Character?

**Yes. One of the most compelling use cases for neural modeling of studio outboard.**

**Why it's strong:**
- Character dominated by nonlinear digital behavior (companding, quantization, bandwidth limiting) = exactly what neural models excel at
- NAM already captures gain staging, EQ, saturation, dynamics
- Freeze/sample and VCO are harder (stateful, time-varying) but achievable with LSTM or explicit DSP + neural hybrid

**Hybrid approach (most promising):**
- Conventional DSP delay line for core timing/feedback
- Neural models replace ADC/DAC/companding stages (the character)
- Real-time parameter control (delay time, multiply, VCO) without retraining
- **This is essentially what Sean's PT-93 JUCE plugin is already attempting. The research confirms the approach is sound.**

---

## 7. Key Technical Infrastructure for JUCE Plugin Suite

- **RTNeural** (CCRMA): C++ library for real-time neural network inference in audio. 3x performance over naive. Used in production plugins.
- **Anira**: Framework for real-time-safe neural network inference. Supports LibTorch, ONNXRuntime, TF Lite. JUCE/VST3 templates.
- **GuitarML**: Multiple JUCE-based neural audio plugins. Some running on Raspberry Pi (NeuralPi).
- **Core ML + JUCE**: Emerging pattern for Mac builds with ONNX for Windows. Not yet mature.

---

## 8. Opportunity Map

| Concept | Feasibility | Timeline | Differentiation |
|---------|------------|----------|-----------------|
| Neural model of Prime Time conversion | **High** | Now | **No existing neural model. Genuine moat.** |
| FPGA reproduction of Prime Time | High (it's digital hardware) | 6-12 months | Cycle-accurate reproduction |
| Neural models of Neve/Pultec/LA-2A | High | Now (NAM capture is mature) | Many SW emulations exist, but neural captures of specific units are unique |
| Full signal chain on iPhone | Medium-High | Now with constraints | Ampz demonstrates feasibility; stacking models is the frontier |
| iPhone mic modeling to U87 | Medium | 1-2 years for convincing results | Physics limits apply; neural approach narrows but doesn't close gap |
| Four iPhones as drum mics | Medium-Low primary, High supplementary | Now for room capture | iOS 26 ambisonics is the enabler; best as complement |
| iPhone as complete studio | Medium, improving | Now for demos; 2-3 years for approaching pro quality | Apple's trajectory clearly pointed here |

**The single most defensible technical asset:** Neural model of the Prime Time's conversion character, combined with DSP-based delay/feedback, packaged as both JUCE desktop plugin and iOS AUv3 plugin. Nobody else has this. The combination of Lanois's name, his actual unit as the training source, and the technical chops to execute it is a genuine moat.
