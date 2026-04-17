# Research: Spatial Audio End-to-End Pipeline -- From Capture to Delivery

**Research date:** April 15, 2026

---

## 1. Ambisonic Fundamentals

Channels required: **(M+1)^2** where M is order.

| Order | Channels | Spatial Resolution | Typical Use |
|-------|----------|--------------------|-------------|
| 1st (FOA) | 4 | Basic 3D | iPhone, prosumer mics |
| 2nd | 9 | Improved | Voyage Audio Spatial Mic |
| 3rd | 16 | Good | Professional production |
| 4th | 25 | High | Broadcast |
| 5th | 36 | Very high | Apple Immersive Video (Vision Pro) |

FOA: one omnidirectional (W) + three figure-of-eight (X, Y, Z).

---

## 2. Professional Ambisonic Microphones

| Microphone | Order | Capsules | Price | Key Feature |
|------------|-------|----------|-------|-------------|
| **Sennheiser AMBEO VR** | 1st | 4 (tetrahedral) | ~$1,300-1,500 | Industry standard |
| **RODE NT-SF1** | 1st | 4 | ~$750-900 | Best self-noise |
| **Zoom H3-VR** | 1st | 4 | ~$330-350 | Self-contained recorder, 24bit/96kHz |
| **Voyage Audio Spatial Mic** | **2nd** | **8** | ~$1,200-1,500 | Only prosumer 2nd-order mic, USB-C |

**Voyage Audio is notable:** Only affordable 2nd-order mic (9 channels). USB-C bus power. Works with free Spatial Record iOS app. Connects directly to iPhone for mobile spatial capture.

**iPhone vs. professional:** iPhone MEMS mics are optimized for speech/general. Professional arrays have dramatically better SNR, frequency response (20Hz-20kHz for AMBEO), max SPL (130dB). For concert recording, professional arrays are essential. iPhone is useful for reference captures and augmenting professional rigs.

---

## 3. AI-Driven Performer Tracking

### Sensor-Based (RF/UWB Tags) -- Production Standard

| System | Accuracy | Update Rate | Protocols |
|--------|----------|-------------|-----------|
| **Martin Audio Stagetracker II** | **2 cm** | 100 pos/sec | OSC, ArtNet |
| **TiMax TrackerD4** | **10 cm** | 10-50 Hz | OSC, PosiStageNet, ArtNet, sACN |
| **Follow-Me TRACK-iT** | Real-time 3D | Real-time | PSN, OSC |
| **Zactrack PRO** | Real-time 3D | Real-time | OSC, sACN, ArtNet, PSN |

Advantages: Extremely high accuracy, no line-of-sight needed, proven in major productions.
Disadvantages: Requires tags on performers, setup time, hardware cost.

### Vision-Based (Cameras + AI)

- **BlackTrax:** IR LED markers + camera array. 6DoF tracking, 100 Hz. Integrates with d&b Soundscape, L-ISA, SpaceMap Go.
- **Pure markerless CV tracking** for audio panning is not yet production-standard for live events.

### Sound-Based AI

- **OnstageAI:** AI listens to music performance in real-time. Synchronizes cameras, subtitles, lighting based on audio analysis. Currently classical music focused.

### Requirements

- **Latency:** <10ms from position change to audio update (human auditory system detects interaural differences of ~0.6ms)
- **Accuracy:** 10-30 cm sufficient for live sound
- **Update rate:** 20-100 Hz covers most movement speeds

### Integration

Tracked positions feed spatial audio processors via OSC or PosiStageNet. Processor maps 3D coordinates to panning coefficients. For Ambisonic: tracked position adjusts spherical harmonic encoding weights.

---

## 4. Spatial Audio Delivery Formats

### Apple Spatial Audio (ASAF/APAC)

- **ASAF (Apple Spatial Audio Format):** 5th-order Ambisonics (36 channels) + up to 15 audio objects + metadata
- **APAC (Apple Positional Audio Codec):** Compresses 81 Mbps raw to **~1 Mbps** (80:1 ratio)
- Supports channels, objects, HOA, dialogue, binaural, interactive
- Dual track: stereo AAC (compatibility) + APAC (spatial)
- Vision Pro: dual-driver audio pods with audio ray tracing adapting to room acoustics
- **visionOS 26:** Spatial Audio Experience API removes single-anchor constraint. Multi-window audio placement.

### Dolby Atmos

- Up to 128 tracks (118 objects + 10 bed channels for 7.1.2)
- Streaming: 384-768 kbps (DD+). Disc: ~6,000 kbps (TrueHD). Next-gen: AC-4 (60% less data)
- Live sports streaming on Peacock (NFL, NBA, MLB)
- Wireless Atmos via FlexConnect (up to 13.1.7)

### Sony 360 Reality Audio

- Object-based, MPEG-H 3D Audio
- 360RA Live platform for streaming spatial concerts
- Smaller ecosystem than Atmos

### Eclipsa Audio (Google/Samsung)

- Based on IAMF (Immersive Audio Model and Formats), Alliance for Open Media
- **Open-source and royalty-free** -- biggest competitive threat to Dolby Atmos
- YouTube supports uploads. Samsung integrated across 2025 TV lineup.
- Open-source DAW plugin available.

### MPEG-H Audio

- Open standard for immersive/interactive/personalized audio
- Adopted: South Korea (terrestrial UHD TV), Brazil (TV 3.0 mandatory), Japan
- User-selectable elements, accessibility, dynamic rendering

### Streaming Bandwidth

| Format | Typical Bitrate |
|--------|----------------|
| Dolby Atmos (DD+) | 384-768 kbps |
| APAC (Apple ASAF) | ~1 Mbps |
| Dolby AC-4 | 60% less than DD+ |
| Sony 360RA | ~512-1024 kbps |

---

## 5. Fairlight Live (Announced NAB 2026 -- April 14, 2026)

**This announcement happened YESTERDAY. Directly relevant.**

Blackmagic Design's **free** software-based live audio mixing solution.

### Spatial Audio Capabilities

- Mono, stereo, LCR, 5.1 surround, immersive Ambisonics, and **ASAF**
- Spherical panner for Ambisonics and spatial audio
- Binaural head tracking with AirPods Pro for monitoring Ambisonic busses
- Hundreds to thousands of input channels

### OSC Control

- Faders, pan, mute, selection, PFL, AFL, metering
- Aux sends, talkback, GPI triggers, audio follows video
- Compatible with Mackie MCU and OSC-based tablet apps
- Primary + backup engines + two simultaneous remote control machines

### Live Production Integration

- ATEM switcher direct connection via USB-C
- Audio follows video for up to 100 cameras
- **SMPTE 2110** workflows with PTP clock sync
- Sample-level delay compensation
- Virtual Sound Check recording
- Mix-minus feeds
- 16 audio cues + 16 MIDI cue slots
- Snapshot-based mixer state recall

### Processing

- 6-band EQ, gate, compressor, limiter per channel
- 4 effects slots per channel (24 plugins per channel total)
- 30 native plugins + 3rd-party AU/VST
- 128 VCA groups with nesting

### Pricing

- **Software: FREE**
- Hardware panels: $2,415 / $3,845 / $8,245

### Comparison

| Feature | Fairlight Live | d&b Soundscape | L-ISA | Wwise |
|---------|---------------|---------------|-------|-------|
| Price | **Free** | Enterprise | Enterprise | Free (indie) |
| Ambisonics | Yes (spherical panner) | Via En-Scene | 96 objects | Up to 5th order |
| OSC | Yes | Yes | Yes | Via integration |
| SMPTE 2110 | **Yes** | No (Dante) | No (Dante) | N/A |
| **ASAF support** | **Yes** | **No** | **No** | **No** |

**Fairlight Live is the first live mixing tool to natively support Apple's ASAF.** Direct pipeline to Vision Pro delivery.

---

## 6. Gaps in Current Pipelines

### Where Live Spatial Audio Breaks Down

1. **Venue infrastructure:** Most venues aren't built for speaker rings at correct height/spacing
2. **FOH console limitations:** Can't handle channel count or object metadata
3. **Engineer training:** Stereo/5.1 engineers need significant retraining
4. **Content pipeline bottleneck:** Very few productions capture, mix, and deliver true spatial end-to-end. Most "spatial" content is upmixed from stereo.
5. **Standards fragmentation:** Atmos, 360RA, MPEG-H, ASAF, Eclipsa -- different tools, codecs, playback requirements
6. **Tracking-to-audio latency:** OSC/PSN latency + processing + DA conversion must stay under ~10ms
7. **Monitoring:** Engineers can't hear what every seat hears. Binaural monitoring is an approximation.
8. **Live-to-stream gap:** In-venue spatial (multi-speaker) must simultaneously encode for streaming (binaural). Different rendering targets.
9. **Nobody has end-to-end.**

### What End-to-End Looks Like

```
CAPTURE                    MIX                      DELIVER
-----------               -----------               -----------
Ambisonic mics      -->   Object-based mixer  -->   Venue PA (speaker array)
  + performer             with tracking input        + binaural stream (headphones)
  tracking tags           + AI-assisted panning       + archival master (ADM/ASAF)
  + iPhone FOA            + real-time encoding         + on-demand (Atmos/360RA/ASAF)
  reference
```

Needs:
- Unified metadata model (ADM/S-ADM is closest standard)
- Simultaneous multi-format rendering
- Tracking-to-mix automation with sub-10ms latency
- AI-assisted mixing
- Consumer personalization (HRTF, dialog balance, accessibility)

### Who Is Closest?

| Company | Strengths | Gaps |
|---------|-----------|------|
| **Dolby** | De facto delivery standard. AC-4. Live sports proven. | No capture tools. No tracking. Closed/licensed. |
| **d&b audiotechnik** | Best tracking integration (Stagetracker, BlackTrax, TiMax, Zactrack). | Venue-only. No consumer delivery. Expensive. |
| **L-Acoustics** | L-ISA 3.0 powerful for live touring. | Venue-only. No streaming pipeline. |
| **Apple** | ASAF/APAC most advanced codec. iPhone captures FOA. Vision Pro premium endpoint. | No live mixing tools (until Fairlight Live). No tracking. |
| **Blackmagic (Fairlight Live)** | Free. ASAF native. OSC. SMPTE 2110. | Brand new. Unproven at scale. No built-in tracking. |
| **Google (Eclipsa)** | Open-source, royalty-free. YouTube distribution. | Very new. No live tools. No tracking. |

**Nobody has solved end-to-end.** The closest combination: d&b Soundscape (venue + tracking) + Fairlight Live (mixing + ASAF encoding) + Apple delivery pipeline (APAC + Vision Pro / AirPods).

---

## 7. iPhone as Spatial Audio Platform

### iOS 26 Capabilities

- Native FOA recording via four mics using `AVCaptureMultichannelAudioMode.firstOrderAmbisonics`
- Dual-track: stereo AAC + APAC spatial
- QuickTime Audio (.qta) containers
- Audio Mix: isolate speech from ambient

### Developer APIs

| Framework | Purpose |
|-----------|---------|
| AVFoundation | Spatial capture, recording, playback |
| PHASE | 3D audio rendering with geometry/materials |
| Core ML | On-device neural audio inference |
| RealityKit Audio | Spatial audio for visionOS |

### On-Device Neural Audio (A19 Pro)

- Neural Engine: 38 TOPS
- Sub-millisecond inference for CNN audio models (0.225-0.635ms demonstrated)
- Parakeet v3 (0.6B params): 4.3x faster on Neural Engine than GPU
- WhisperKit: billion-scale Transformers on-device for real-time ASR

### Spatial Capture Apps

- **Voyage Audio Spatial Record:** Free. Records from Spatial Mic USB at 24-bit/96kHz. Higher-order Ambisonics.
- **Apple Voice Memos (iOS 26):** Native spatial recording in .qta
- **Apple Camera:** Spatial audio + video

### For the Partnership

iPhone serves as:
1. **Reference capture** alongside professional arrays
2. **Edge compute node** for AI audio analysis (sub-ms latency)
3. **Monitoring endpoint** with AirPods Pro head-tracked binaural
4. **Consumer pipeline demonstrator**

For professional capture: pair with Voyage Audio Spatial Mic (2nd order, 9 channels) over USB-C.

---

## 8. Strategic Summary

The convergence:

**Capture:** iPhone FOA + professional Ambisonic mics + Voyage Audio 2nd-order
**Track:** AI-driven performer tracking (Stagetracker/BlackTrax/AI vision) -> OSC/PSN
**Mix:** Fairlight Live (free, ASAF-native, OSC) + custom C engine for venue rendering
**Render:** Low-latency C engine below Unity for venue PA + binaural stream
**Deliver:** ASAF/APAC for Vision Pro, Dolby Atmos for headphones, Eclipsa for open platforms

**Fairlight Live (announced literally yesterday) is a gift.** Free. ASAF native. OSC control. SMPTE 2110. That plus AI tracking plus a custom low-latency C engine is the stack nobody else has assembled.

**The end-to-end pipeline that nobody has built is exactly what these two companies could build together.** d&b Soundscape gets you close for the venue side, but adding AI tracking + Fairlight Live + ASAF encoding + carrier-grade 5G delivery creates a complete chain from performer to remote listener.
