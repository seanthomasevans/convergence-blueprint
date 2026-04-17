# Research: Camara APIs and 5G Standalone in Canada

**Research date:** April 15, 2026

---

## 1. GSMA Open Gateway / Camara APIs

### What They Are

CAMARA is an open-source project hosted by the **Linux Foundation**, created to address telco industry API interoperability. It is the technical engine behind the **GSMA Open Gateway** initiative. The goal: let developers "write once" against operator-agnostic network APIs, eliminating the fragmentation of dealing with carrier-specific interfaces.

The relationship is: **CAMARA** defines and publishes the API specifications (open source, Apache 2.0 license). **GSMA Open Gateway** is the commercial/go-to-market framework that carriers use to deploy those APIs.

Sources: [CAMARA Project](https://camaraproject.org/), [GSMA Open Gateway](https://www.gsma.com/solutions-and-impact/gsma-open-gateway/)

### Capabilities Exposed

As of the **Fall 2025 meta-release**, CAMARA has **60 total APIs**: 10 stable (production-ready), 27 updated, and 23 new initial APIs.

**Stable (Production-Ready) APIs:**

| API | What It Does |
|-----|-------------|
| **Number Verification** | Silently verifies a mobile number belongs to the device making the request. No SMS OTP needed. |
| **SIM Swap** | Detects if a SIM was recently swapped -- critical for fraud prevention. |
| **Device Swap** (new) | Similar to SIM Swap but detects device changes. |
| **Device Reachability Status** | Checks if a device is currently reachable on the network. |
| **Device Roaming Status** | Determines if a device is roaming. |
| **Location Verification** | Verifies whether a device is within a specified geographic area. |
| **One-Time Password (SMS)** | Sends and validates OTPs via SMS. |
| **Quality on Demand (QoD)** | Request enhanced network performance (latency, throughput) for specific data flows. |
| **QoS Profiles** | Query available QoS profiles from the network. |
| **Simple Edge Discovery** | Discover the nearest edge compute node to a device. |

**Notable APIs in Development (Initial/Alpha):**
- Device Location (precise geolocation)
- Edge Application Management
- Carrier Billing (payment charging)
- Network Insights
- Population Density Data
- Connectivity Insights

### 2026 Development: CAMARA + MCP (Model Context Protocol)

In January 2026, CAMARA published a white paper on bridging AI systems with network infrastructure through the **Model Context Protocol (MCP)**. This means AI agents could programmatically request network capabilities (better latency, device location, fraud checks) through standardized CAMARA APIs exposed as MCP tools. This is directly relevant for AI-driven venue/event applications.

### Global Carrier Deployment

**86 operator groups** representing **300+ networks** and **80% of global mobile connections** are aligned with Open Gateway. Over **60 channel partners** (hyperscalers, aggregators, CPaaS providers) are commercializing network APIs at scale.

### Developer Access / Getting Started

Three primary paths:

1. **GSMA Open Gateway Sandbox** (free): Developer playground for testing CAMARA-compliant APIs before production. Available at open-gateway.gsma.com/sandbox.

2. **Carrier-Specific Developer Portals:**
   - Telefonica Open Gateway
   - Vodafone CAMARA Sandbox
   - T-Mobile DevEdge -- QoD API with CAMARA-compliant profiles
   - Deutsche Telekom -- Active QoD testing with Siemens Energy

3. **Aggregator Platforms (the main production route):**
   - **Azure Programmable Connectivity (APC):** Microsoft's unified abstraction layer. **Rogers is a named partner.** Available as public preview. Access via Azure portal.
   - **Aduna** (Ericsson venture): The global aggregation platform. **EnStream (Bell/Rogers/Telus joint venture) is the Canadian partner.**
   - **Google Cloud / Glide:** Glide offers GSMA Open Gateway API beta on Google Cloud, with EnStream as a partner.

### Pricing Models

- CAMARA API specs are open source (Apache 2.0) -- free to implement
- Sandbox/testing is generally free
- Production access is negotiated per-operator or per-aggregator
- Industry moving toward per-transaction or tiered models (Twilio-style)
- Specific rates not yet publicly disclosed by most carriers

---

## 2. 5G SA (Standalone) in Canada

### 5G NSA vs. 5G SA: Why It Matters

| Feature | 5G NSA (Non-Standalone) | 5G SA (Standalone) |
|---------|------------------------|-------------------|
| Core network | 4G LTE core | Cloud-native 5G core |
| Latency | Moderate (10-30ms) | Ultra-low (as low as 1ms) |
| Network slicing | **Not supported** | **Fully supported** |
| QoD/QoS APIs | Not possible | Enabled |
| Edge compute integration | Limited | Full |
| URLLC | Not supported | Supported |

**Without 5G SA, there is no network slicing, no QoD API, no URLLC, and no programmatic network control.**

### Rogers 5G SA

- **Launch:** March 28, 2022 -- Canada's first commercial 5G Standalone network
- **Partner:** Ericsson (exclusive)
- **Network slicing trial:** February 2024, tested in **Toronto, Montreal, and Vancouver**
- **5G Advanced (5G-A):** Deployed starting June 2025. First carrier in Canada.
- **Rogers Centre:** CDN $8 million investment. Massive MIMO, Ericsson Radio Dot. Supported 50,000+ concurrent connections and 7.4 TB in a single show. Equivalent of adding 33 towers to one venue.
- **TTC subway 5G:** 70% of tunnels completed by end of 2025, 88% by end of 2026.

### Bell 5G SA

- **5G+ Advanced launch:** March 5, 2026, in Ontario
- **Coverage:** Live across GTHA (Toronto, Mississauga, Brampton, Hamilton, Niagara)
- **Speeds:** Theoretical peak download 4.3 Gbps
- **Target:** 60% of Canadian population covered by 5G+ by end of 2026

### Telus 5G SA

- **Partner:** Ericsson (cloud-native, dual-mode 5G core)
- **Status:** 5G SA live in parts of Western Canada initially, national expansion underway
- **Overall 5G coverage:** 90% of Canadian population as of Q4 2025
- **Less aggressive on SA rollout compared to Rogers/Bell in Eastern Canada**

---

## 3. Quality on Demand (QoD) API -- Deep Dive

### How QoD Works Technically

1. Developer's app calls QoD API with session parameters (device ID, app server, QoS profile, duration)
2. API gateway translates to a **Policy and Charging Rules Function (PCRF/PCF)** request on the 5G SA core
3. 5G core applies the appropriate **5QI (5G QoS Identifier)** to the data flow
4. Network enforces the requested QoS -- dedicating resources for that flow
5. Session expires after specified duration or manual deletion
6. Webhook notifications inform developer of session status changes

### QoS Profiles (CAMARA Standard)

| Profile | Throughput | Notes |
|---------|-----------|-------|
| **QOS_E** | Up to 500 Kbps | Enhanced communication, prioritized low-bandwidth (voice/control) |
| **QOS_S** | Up to 4 Mbps | Small throughput guarantee |
| **QOS_M** | Up to 8 Mbps | Medium throughput guarantee |
| **QOS_L** | Up to 20 Mbps or unlimited | Large throughput guarantee |

### Rogers QoD Specifics

- Completed Canada's first network slicing trial (February 2024) in Toronto, Montreal, Vancouver
- Uses Ericsson Service Orchestration and Assurance + Dynamic Network Slicing
- Can set up an E2E network slice **in minutes, not weeks**
- Named partner in both Azure Programmable Connectivity and Aduna/EnStream
- **No public developer portal yet** -- access through APC (Microsoft) or Aduna

### How a Venue Would Access QoD

1. **Direct carrier enterprise sales:** Contact Rogers Business for dedicated slice/QoS. Proven path (Rogers Centre).
2. **Azure Programmable Connectivity (APC):** Programmatic QoD sessions through Azure. Rogers is partner. Public preview.
3. **Aduna/EnStream:** Unified access across all three carriers. Number Verification first; QoD coming.
4. **Private 5G:** For permanent venues, deploy dedicated private 5G with full control.

---

## 4. Edge Compute on Canadian Carrier Networks

| Carrier | Cloud Partner | Edge Product | Toronto Deployed | Developer Access |
|---------|--------------|-------------|-----------------|-----------------|
| **Bell** | AWS | AWS Wavelength Zones | Yes (April 2022) | AWS console/APIs |
| **Rogers** | Microsoft | Azure Edge Zones | Yes (data center) | Azure portal, APC |
| **Telus** | Google | Google Distributed Cloud / Anthos | Not publicly confirmed | Enterprise engagement |

### Bell MEC (AWS Wavelength)

- AWS Wavelength Zones embedded at edge of Bell's 5G network
- Toronto deployment: April 2022
- Full AWS compute and storage at the edge (EC2, EBS, VPC)
- Deploy same way as any AWS region

### Rogers MEC (Microsoft Azure)

- Azure Edge Zones + Azure Programmable Connectivity
- Microsoft Data Centre of Excellence in Toronto connected to Rogers 5G
- Private LTE + Azure Edge Zones solutions active as of 2025

### Telus MEC (Google Cloud)

- Google Distributed Cloud / Anthos at network edge
- 10-year strategic alliance (February 2021)
- Migrated 14+ petabytes from legacy systems
- No public MEC product comparable to Bell/Rogers offerings

### Canadian MEC Market

Projected to grow from **USD $1.7 billion (2025)** to **USD $8.4 billion (2031)**, CAGR 28.1%.

---

## Critical Connector: EnStream + Aduna

**EnStream** is the joint venture of Bell, Rogers, and Telus. Their February 2025 partnership with **Aduna** (Ericsson's global API aggregation venture) means all three Canadian carriers' network APIs will be accessible through a single platform, based on CAMARA/GSMA Open Gateway standards.

Number Verification and SIM Swap are first to market. QoD and other APIs on the roadmap.

**What does not yet exist in Canada (as of April 2026):** A public, self-service developer portal where a Canadian developer can sign up and make QoD API calls against Rogers/Bell/Telus networks. The pieces are all in motion, but production QoD access still requires enterprise-level engagement or aggregator partnership.

---

## Implications for the Convergence Blueprint

1. **Alido's company is exactly the kind of "trusted vendor" that bridges this gap.** They have CTO-level carrier relationships and can get QoD access that isn't available through public developer portals yet.
2. **Rogers is the clear primary partner** for Toronto-based work: first 5G SA in Canada (2022), first slicing trial (2024), first 5G-A (2025), Rogers Centre proof at scale.
3. **Azure Programmable Connectivity is the developer path** for Rogers network APIs. Sean should get Azure access and prototype against APC.
4. **The CAMARA + MCP white paper** is directly relevant: AI agents requesting network capabilities through standardized APIs. This is what Sean's agentic workflows could use.
5. **Bell's AWS Wavelength in Toronto** provides edge compute. Sean's FAL workloads could theoretically run on AWS Wavelength at lower latency.
6. **The May 5-8 Departure field trials** are happening on exactly the right network (Rogers 5G SA in Toronto) at exactly the right time.
