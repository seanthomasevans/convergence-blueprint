# Research: Departure Festival + Nokia Immersive Cameras + Canadian Music Industry

**Research date:** April 15, 2026

---

## 1. Departure Festival 2026

### What It Is

Reimagined and expanded version of Canadian Music Week (CMW), which ran for 42 years. In June 2024, CMW founder Neill Dixon retired and sold to a partnership led by Randy Lennox's **Loft Entertainment** (not "Plop" as stated in the call) and **Oak View Group (OVG)** (Tim Leiweke and Irving Azoff). Rebrand announced November 2024.

**Note:** Active lawsuit from former CMW owner Neill Dixon (non-compete + payment dispute). Updated March 2025.

### Dates, Venues, Scale

- **Dates:** May 4-10, 2026
- **Location:** Downtown Toronto, 40+ venues
- **Key venues:** Hotel X (conference hub), St. Lawrence Centre, Fairmont Royal York, Koerner Hall, Massey Hall, Casa Loma, Departure House (58 Berkeley St), CityView Lot, Geary Avenue multi-space, Scotiabank Arena, Coca-Cola Coliseum
- **Scale:** 200+ speakers, 3,000+ global delegates, 100+ festival events, 100+ emerging artists

### Conference Programming Tracks

Seven streams:
1. Music
2. Radio and Audio (partnership with Radiodays North America)
3. Live Events and Touring
4. **Tech and Innovation** (bridges technology and creative industries)
5. Culture and Creativity
6. Business and Marketing
7. Film and TV

New for 2026: Creator, Live Music, Sync, Sports **Summits** (single-day deep dives).

### Notable People on Schedule

- **Departure Honours (May 7, Koerner Hall):** Sarah McLachlan, Maggie Kang, Jacob Tierney, Bruce Allen, Lilly Singh
- **Speakers:** Russell Peters, Kevin Lyman (Warped Tour), Jenna Andrews, Hollywood Jade, **Jake Gold** (Tragically Hip 40th anniversary panel)
- **Film:** Paul Rudd/Nick Jonas "Power Ballad", Boots Riley's "I Love Boosters"

### Sponsors/Partnerships

Ticketmaster, SiriusXM, FACTOR, Government of Canada, MLSE (bursary program), Canadian Live Music Association.

---

## 2. Randy Lennox: Full Background

| Period | Role | Key Achievements |
|--------|------|-----------------|
| 1998-2001 | President, Universal Music Canada | Post-Polygram-Universal merger |
| 2001-2015 | CEO, Universal Music Canada | 15 consecutive Music Company of the Year. Signed The Weeknd, discovered Shawn Mendes, developed Drake, Bieber, Tragically Hip. "Big Shiny Tunes" (best-selling album series in Canadian history) |
| 2015-2017 | President of Broadcasting, Bell Media | |
| 2017-2020 | President, Bell Media | Grew Crave to ~3M subscribers. Oversaw Pinewood Studios expansion (200K sq ft). Produced "Long Time Running" (Hip doc). "Stronger Together, Tous Ensemble" (largest non-sports Canadian broadcast, raised $8M for Food Banks) |
| 2023-present | Co-founder/CEO, Loft Entertainment | Music management + TV content |
| 2024-present | Owner, Departure Festival | Joint venture with OVG |

**Officer of the Order of Canada (2024)** -- first major-label executive to receive the honour.
**Board positions:** Canada's Walk of Fame, Banff World Media Festival, Massey Hall, Roy Thomson Hall.

**Key context:** Lennox went from Universal Music (artist relationships) to Bell Media (carrier/broadcast infrastructure) to Departure (live events + technology). He has the relationships on both sides of the artist-to-carrier pipeline.

---

## 3. Nokia 5G 360 Camera (NEW, 2024-2025)

Nokia returned to 360 cameras. Announced December 10, 2024. Shipping Q2 2025.

### Key Specs

- **Resolution:** 8K 360-degree video at 30fps
- **Audio:** Nokia 3D spatial audio (OZO Audio heritage)
- **Connectivity:** 5G, Wi-Fi, Ethernet
- **Durability:** IP67 waterproof, shock-resistant, vibration-resistant
- **Two variants:** 5G version + Wi-Fi-only version
- **Software:** Paired with Nokia RXRM (Real-time eXtended Reality Multimedia)

### Viewport-Dependent Delivery (VDD) -- The Game Changer

- Processing performed **inside the camera** (no external computing)
- Streams only the viewer's current field of view
- **Reduces bandwidth by up to 90%** while maintaining full 360 experience
- Without VDD: 4-camera 8K setup needs ~600 Mbps uplink
- With VDD: Same setup needs ~60 Mbps
- This makes multi-camera 360 over 5G actually viable

### Nokia RXRM Software Platform

- Extensive APIs for customer AI platforms
- Enables analytics, overlays, extended reality, and innovative applications on top of immersive live video
- End-to-end solution: camera to viewer
- Supports real-time remote use cases

### Deployments

| Partner | Use Case |
|---------|----------|
| TPG Telecom + MediaTek | Live 360 broadcast over 5G, 159 Mbps uplink (Sydney) |
| A1 + FC Red Bull Salzburg | Fan experience at UEFA qualifier, 2 cameras |
| EintrachtTech / Eintracht Frankfurt | Deutsche Bank Park "Arena of IoT" |
| Digita + CoreGo | Live streaming at motorsport events |
| Pyhäsalmi Mine (Finland) | Remote operations and training |

### Nokia OZO History (for context)

- Launched November 2015, priced ~$45,000
- 8 lenses, stereoscopic 3D 360, aimed at professional filmmakers
- Disney adopted it in 2016
- **Discontinued October 2017.** Nokia cited "slower-than-expected" VR market. 310 layoffs.
- OZO Audio technology survived and expanded into smartphones (licensed to OnePlus, ASUS, Oppo, HMD Global)

---

## 4. Multi-Camera 360 Live Production

### Real-Time Stitching Solutions

| Solution | Capabilities |
|----------|-------------|
| 360designs StitchBox | First commercially available broadcast-quality live 360 stitching appliance |
| StereoStitch | Real-time 8K 30fps stitching for professional 360 cameras |
| Vahana VR (stitchEm) | Camera-rig independent, open-source on GitHub |
| Mistika VR (SGO) | Professional post-production and real-time stitching |
| Nokia RXRM (in-camera) | Viewport-dependent stitching performed inside the camera |

### Bandwidth Requirements

| Resolution | Per-Camera Bitrate | With Nokia VDD |
|------------|-------------------|----------------|
| 4K 360 | ~25-50 Mbps | ~2.5-5 Mbps |
| 8K 360 | ~150 Mbps | ~15 Mbps |

### Directing Multi-Camera 360

- Director wears VR headset to see what audience sees in real-time
- Camera switching follows traditional multi-cam logic (switching between positions, not angles within a single 360)
- Each camera gets its own spatial audio perspective
- Strategic mic placement for full spatial audio delivery

---

## 5. Intel Panther Lake / Crescent Island

### Panther Lake (Client, Launched January 2026)

- **Process:** Intel 18A (2nm equivalent), RibbonFET + PowerVia
- **GPU (Xe3 "Celestial"):** Up to 12 Xe3 cores, 50%+ better graphics than Lunar Lake
- **NPU 5:** Up to 50 TOPS (INT8)
- **Total AI:** Up to 180 TOPS combined
- **Media Engine:** AV1 hardware encode/decode, **VVC (H.266) hardware decode** (first Intel gen), HEVC encode/decode
- **Memory:** LPDDR5X-9600, up to 128GB

### Crescent Island (Data Center, H2 2026)

- **Architecture:** Xe3P (performance-enhanced Xe3)
- **Purpose:** Inference-only data center GPU
- **Memory:** 160 GB LPDDR5X onboard (not HBM, optimizing cost/power)
- **Modes:** INT8, FP8, FP16, BF16 inference
- **Target:** Air-cooled enterprise servers, cost-optimized for inference
- **Customer sampling:** H2 2026

### Relevance

Panther Lake's hardware AV1 encode/decode + VVC decode makes it relevant for edge processing of 360 feeds. Crescent Island extends this to server-side inference at carrier edge nodes.

---

## 6. Jake Gold

- Born in New Jersey, raised in Toronto
- 1981: Founded **The Management Trust**
- Managed **The Tragically Hip** for 17 years (ended 2003), transforming them into a national icon
- Also managed Big Wreck, The Watchmen, The Pursuit of Happiness
- 2003-2008: Judge on Canadian Idol (6 seasons)
- Three-time Canadian Music Industry Manager of the Year (1991, 1993, 1994)
- **2024: Inducted into Canadian Music Industry Hall of Fame**
- **On Departure 2026 schedule:** Tragically Hip 40th anniversary panel

## 7. Tony Chapman

- Co-founded Communiqué (1982), became Canada's premier corporate communications agency
- Inducted into Marketing Hall of Legends (2008)
- Host of "Chatter That Matters" podcast (top 0.5% worldwide)
- Current venture: **Chatter AI** (AI-powered campaigns)
- Has spoken at CMW/Departure before
- Interviewed Jake Gold on his podcast
- Bridges marketing/business world with creative industries

---

## 8. Government Funding Programs

| Program | Relevance | Funding |
|---------|-----------|---------|
| **FACTOR** | Sound recordings, marketing, touring, videos, digital content | Up to $67,500/album, $75,000 live performance |
| **Canada Media Fund (CMF)** | Interactive Digital Media: XR, immersive, interactive. $15.5M in 19 IDM projects recently | $346M/year total |
| **Ontario Creates** | IP Fund for games and XR. Futures Forward for emerging companies | Up to $20,000/project |
| **Canada Council for the Arts** | 6 funding programs for artists and orgs | Varies |
| **Government of Canada** | $70M for artists and live music sector. $45M for 5G and advanced networks | Infrastructure-level |
| **Telefilm Canada** | First AI business policy (Nov 2025). Supports digital media | Production-focused |

**Key gap:** No single "5G + live music" program. But FACTOR + CMF (interactive/immersive) + Ontario Creates (XR) + federal 5G money + potential TELUS 5G Lab partnership could stack into a viable funding package.

### TELUS 5G Lab (Montreal)

- Partnership between Lenovo, TELUS, and Zu (creative hub)
- **First experimental 5G lab in Canada entirely dedicated to creative and entertainment industries**
- Capabilities: AR/VR, 3D holograms, mobile gaming, interactive storytelling, live volumetric performance, 4K live streaming

---

## Strategic Observations

1. **Departure's Tech and Innovation track is the insertion point.** May 4-10, 3,000+ delegates, explicitly programs tech + creative industries.

2. **Nokia's VDD is the unlock for multi-camera 360 at live events.** Bandwidth drops from ~600 Mbps to ~60 Mbps for a 4-camera setup. Makes it viable on 5G.

3. **The Nokia camera is shipping now.** Deployed at European sports venues. Entertainment use case is on their roadmap but has fewer deployments.

4. **Departure dates (May 4-10) overlap with Alido/Ron's Toronto visit (May 5-8).** This isn't a coincidence. They're coming for Departure.

5. **Jake Gold is already on the Departure schedule.** Coordinating an in-person meeting during the festival is trivial.

6. **Randy Lennox went from Universal Music to Bell Media to Departure.** He has the relationships on both sides of the artist-to-carrier pipeline. His involvement means this festival already has carrier/tech DNA.

7. **Funding should be stacked.** FACTOR + CMF + Ontario Creates + federal 5G money. The TELUS 5G Lab in Montreal is the closest existing model.

8. **Lorna's move is May 6.** Departure runs May 4-10. This needs careful scheduling.
