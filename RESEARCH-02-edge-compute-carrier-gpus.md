# Research: Edge Compute for Creative AI -- Carrier GPU Infrastructure

**Research date:** April 15, 2026

---

## 1. Canadian Carrier GPU Infrastructure

### TELUS -- Rimouski Sovereign AI Factory

**Corrected spelling: Rimouski, Quebec** (not "Remuski").

Launched September 2025. Canada's first Sovereign AI Factory.

- **500 NVIDIA Hopper GPUs** (up to) in 10,000 sq ft server module
- Powered by **99% renewable energy** (Quebec hydroelectric)
- Part of TELUS's $51 billion investment commitment
- Second facility planned for **Kamloops, BC**
- First North American telco in the NVIDIA Cloud Partner Program

**Developer access:**
- Self-service **AI Studio** (powered by Rafay) for GPU-powered Kubernetes clusters and VMs on demand
- Serverless deployment of open-source models via NVIDIA NIM microservices
- **Pay-per-token** consumption model for inference
- Partnership with **L-SPARK** for Canadian startups: reserved compute capacity ([l-spark.com/telus-sovereign-ai-factory](https://www.l-spark.com/telus-sovereign-ai-factory/))

### Bell Canada -- AI Fabric

Launched May 2025. Canada's largest AI compute project.

- Data centre **supercluster in British Columbia** targeting 500+ MW across six facilities
- **Groq** as exclusive inference provider (LPU-based, not GPU)
- **BUZZ HPC (HIVE Digital)** providing NVIDIA Ampere, Hopper, and Blackwell GPU clusters
- **Hypertec** partnership (Feb 2026) for Canadian-built GPU infrastructure
- **300 MW data centre in Saskatchewan** (March 2026) -- largest purpose-built AI facility in Canada
- Customers include CoreWeave and Cerebras
- Enterprise/government/research focused. No public self-service developer pricing.

### Rogers Communications

**Different path.** Not building GPU infrastructure directly.

- **Sold nine data centers** to InfraRed Capital Partners (now **Qu Data Centres**)
- $7.74 billion AI investment over three years, but focused on **network optimization**
- Does **NOT** offer GPU-as-a-Service or developer compute access
- AI investment is network-centric, not infrastructure-as-a-service

**This means:** For GPU compute, TELUS is the partner. For network/5G/QoD, Rogers is the partner. Different carriers for different parts of the stack.

---

## 2. The Idle GPU Problem

**The "1,000 H100s never used" story is consistent with industry data.**

- Regional telco GPU clusters achieve **30-50% utilization** vs. hyperscalers' 60-70%
- Average GPU-enabled Kubernetes clusters run at **15-25% utilization**
- Without blended workload strategies, idle overnight capacity destroys profitability
- Carriers are desperate for workloads to justify their GPU investments

**GPU-as-a-Service market for telcos: $35-70 billion by 2030** (McKinsey), 30%+ CAGR.

Four strategic models emerging:
1. **Sovereign Cloud Provider** (TELUS, Bell)
2. **Smart Landlord** (Rogers via Qu, AT&T)
3. **Vertical Solutions Specialist** (T-Mobile, Spectrum)
4. **Specialized Inference Provider** (Bell via Groq)

---

## 3. MEC Architecture and Latency

### Edge vs. Cloud

| Metric | Cloud | Edge | Improvement |
|--------|-------|------|-------------|
| Network round-trip | 50-500+ ms | 5-12 ms | 10-40x |
| Total inference (including network) | 100-2000 ms | 10-100 ms | 5-20x |
| GPU compute alone | 10-30 ms | 10-30 ms | **Same** |
| Jitter/variability | High | Low/deterministic | Critical for real-time |

**Key insight: GPU compute speed is the same everywhere.** What edge eliminates is network latency, jitter, and egress costs. For video generation: ~5.5 Mbps per stream, 3.3 GB per 10-minute session. Edge placement is critical for **egress economics**, not just latency.

### Which AI Workloads Benefit Most from Edge

**High benefit (latency-critical, streaming):**
- Real-time video generation/transformation
- Computer vision / video analytics
- Interactive AI (voice, gaming, AR/VR)

**Moderate benefit:**
- Image generation at scale (egress costs)
- Fine-tuning small models on local data

**Low benefit (better in cloud):**
- Model training
- Batch processing
- Infrequent inference

---

## 4. NVIDIA AI Grid + Carrier Partnerships

At GTC 2026, NVIDIA launched the **AI Grid reference design** for distributed edge AI:

| Carrier | Partner | Focus |
|---------|---------|-------|
| **AT&T** | Cisco + NVIDIA | IoT, public safety, video analytics |
| **Comcast** | NVIDIA + Decart | **Real-time video gen, gaming, advertising** |
| **Spectrum** (Charter) | NVIDIA | **Animation rendering, CGI for studios** |
| **T-Mobile** | Nokia + NVIDIA | AI-RAN, smart city |
| **Akamai** | NVIDIA | Distributed inference across 4,400 locations |

Hardware standard for carrier edge in 2026: **NVIDIA RTX PRO 6000 Blackwell** in 2U/4U configs, up to 8 GPUs per node.

---

## 5. Real-World Creative AI Deployments

### Spectrum: Animation/CGI Rendering at the Edge

**The direct precedent for this partnership.**

- Spectrum deploying NVIDIA RTX PRO 6000 Blackwell GPUs across **1,000+ edge data centers**
- **5-10ms latency** to 500 million connected devices
- **100 Gbps fiber** connecting studios to nearby edge nodes
- Remote workstations perform like local powerhouses
- Specifically targeting proximity to **LA-area studios**
- Artists render blockbuster-level CGI using carrier edge compute

### Comcast + Decart: Real-Time Video Gen at the Edge

- Decart's **Lucy** model running on NVIDIA GPUs within Comcast's network
- **Sub-12ms network latency** (below human perception)
- **~20ms round-trip** total
- **29-30 FPS** sustained at the edge
- **90-100% GPU utilization** during testing
- WebRTC with adaptive jitter buffer

### Living Venues (Journey / MSG Sphere lineage)

- AI generates real-time responsive content: lighting, sound, visuals adapt to audience/performance
- Requires **on-site edge computing hardware and micro data centers**
- Cloud processing deemed "too risky, too slow, too power-intensive"

### Sports Venues: 5G + AI Content

- University of Bristol: 5G private network + OpenRAN + on-site AI
- Real-time personalized content: live stats, queue navigation, behind-the-scenes
- AI object recognition at the edge

---

## 6. Cost Comparison

### Cloud GPU Pricing (Current)

**FAL.ai:**
| Resource | Price |
|----------|-------|
| H100 (80GB) | $1.89/hr |
| H200 (141GB) | $2.10/hr |
| Wan 2.5 video | $0.05/sec |
| Kling 2.5 Turbo Pro | $0.07/sec |
| Veo 3 | $0.40/sec |
| FLUX Kontext Pro image | $0.04/image |

**Replicate:**
| Resource | Price |
|----------|-------|
| H100 (single) | $5.49/hr |
| WAN 2.1 video (480p) | $0.09/sec |
| WAN 2.1 video (720p) | $0.25/sec |

**Raw H100 market:**
| Provider | Price/hr |
|----------|---------|
| RunPod (community) | $1.99 |
| Lambda Labs | $2.89 |
| FAL.ai | $1.89 |
| CoreWeave | $6.16 |
| AWS/GCP (on-demand) | $3.00-4.00 |

### Carrier Edge vs. Cloud

NVIDIA AI Grid benchmarks show:
- **76% lower cost-per-token** under burst loads vs. centralized cloud
- **52.8% lower at baseline**

**Modeling $300/day FAL.ai spend:**
- At $0.05/sec for video: ~6,000 seconds (100 minutes) of generated video per day
- At $1.89/hr H100 rate: ~159 GPU-hours of raw compute
- At 76% edge reduction: theoretically **~$72/day**
- **But:** No drop-in replacement exists yet. APIs, model catalogs, developer experience aren't there.

### The Reality

No carrier has published transparent per-GPU or per-inference pricing yet.
- TELUS: pay-per-token, rates not public
- Bell: enterprise/contract-based
- Rogers: not in this business

**The opportunity is in custom deployments:** negotiate directly with carrier for dedicated GPU capacity.

---

## 7. Technical Requirements for Deployment

### Container/Orchestration

- All major carrier MEC platforms use **Kubernetes** (KubeEdge, OpenShift, StarlingX)
- Models must be containerized with all dependencies
- NVIDIA NIM microservices provide pre-packaged, optimized inference containers

### Network Requirements

| Requirement | Spec |
|-------------|------|
| Network latency to edge node | < 12ms ideal, < 50ms acceptable |
| Bandwidth per video gen stream | ~5.5 Mbps |
| 10-min video gen session data | ~3.3 GB |
| Protocol | WebRTC with adaptive jitter buffer |

### GPU Hardware at Edge Nodes

Standard: NVIDIA RTX PRO 6000 Blackwell in 2U/4U configs, up to 8 GPUs/node.
For training at centralized facilities: NVIDIA HGX B300.

---

## 8. Key Takeaways for the Blueprint

1. **The idle GPU problem is real and widespread.** 30-50% utilization at carrier clusters. Carriers need workloads. Sean's inference spend ($300+/day) is exactly the kind of demand they want.

2. **TELUS is the most accessible Canadian carrier for GPU compute.** Developer-ready AI Studio, self-service, pay-per-token, startup program. But their infrastructure is in Rimouski/Kamloops, not at the edge in Toronto.

3. **Rogers has NO GPU infrastructure.** They sold their data centers. Their value is the 5G SA network and QoD APIs, not compute.

4. **This means the stack splits across carriers:** Rogers for network (5G SA, QoD, low-latency connectivity) + TELUS for GPU compute (Sovereign AI Factory, NIM inference) + Bell for AWS Wavelength edge compute in Toronto.

5. **Spectrum's animation rendering is the direct precedent.** Carrier edge compute for creative professionals, 5-10ms latency, 100 Gbps fiber to studios. Proves the model works.

6. **Comcast + Decart proves real-time video gen at the edge.** Sub-12ms network latency, 29-30 FPS, 90-100% GPU utilization. This is what Sean's Daydream/StreamDiffusion pipeline could look like on carrier edge.

7. **The pitch to carriers: "We'll fill your idle GPUs with creative inference."** Mutual value. Cheaper compute for Sean, higher utilization for the carrier. The creative AI use case gives them a showcase story.

8. **Cost savings are real (76% per NVIDIA) but not yet accessible as drop-in.** The developer experience gap is the main barrier. Alido's carrier relationships could bridge this.

9. **The L-SPARK / TELUS startup program is an immediate action item.** Sean should apply for reserved compute capacity.
