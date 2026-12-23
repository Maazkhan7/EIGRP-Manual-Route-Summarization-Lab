# 🌐 EIGRP Manual Route Summarization Lab

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![EIGRP](https://img.shields.io/badge/Protocol-EIGRP-red?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-CCNA-blue?style=for-the-badge)
![Topic](https://img.shields.io/badge/Focus-Route%20Summarization-purple?style=for-the-badge)

> A hands-on Cisco Packet Tracer lab demonstrating **manual EIGRP route summarization** — including a real, easy-to-make boundary calculation mistake that left one subnet outside the intended summary, caught and documented through careful verification.

---

## 📖 Overview

As networks grow, routing tables can balloon with dozens of individual subnet entries. **Route summarization** condenses multiple contiguous subnets into a single advertised route, reducing routing table size, speeding up convergence, and improving scalability. This lab builds a 2-router EIGRP topology, each router hosting four loopback subnets, and applies **manual summarization** on one side only — allowing a direct, side-by-side comparison of a summarized vs. unsummarized routing table on the same topology.

**Goals of this lab:**
- Configure multiple loopback subnets on two EIGRP-speaking routers
- Apply manual EIGRP summarization (`ip summary-address eigrp`) to condense four subnets into one
- Verify the summary using `show ip protocols` and `show ip route`
- Compare the summarized side against the unsummarized side in the neighbor's routing table
- Catch and document a real summarization boundary calculation error

---

## 🗺️ Network Topology

![Network topology](images/topology.png)

```
L1: 192.1.65.0/24                              L1: 200.100.150.0/26
L2: 192.1.66.0/24                              L2: 200.100.150.64/26
L3: 192.1.67.0/24                              L3: 200.100.150.128/26
L4: 192.1.68.0/24                              L4: 200.100.150.192/26
 (SUMMARIZED → 192.1.64.0/22)                  (kept UN-summarized)

[PC-PT] 192.168.1.2 ─┐                                                    ┌─ 192.168.2.2 [PC-PT]
[PC-PT] 192.168.1.3 ─┼─[Switch0]──[   R1   ]══════ 1.1.1.0/24 ══════[   R2   ]──[Switch1]─┼─ 192.168.2.3 [PC-PT]
[PC-PT] 192.168.1.4 ─┘   Gi0/0      2911                              2911    Gi0/0    └─ 192.168.2.4 [PC-PT]
                     192.168.1.1/24                                      192.168.2.1/24
                        (LAN1)                                              (LAN2)

Routing Protocol: EIGRP AS 1
```

| Device | Role                                                              |
|--------|----------------------------------------------------------------------|
| R1     | LAN1 (192.168.1.0/24) + 4 loopbacks — **manually summarized** toward R2 |
| R2     | LAN2 (192.168.2.0/24) + 4 loopbacks — advertised **individually** (no summarization) |

---

## 🧾 IP Addressing Table

| Device | Interface  | IP Address       | Subnet Mask         | Notes                          |
|--------|-------------|-------------------|------------------------|-----------------------------------|
| R1     | Gi0/0       | 192.168.1.1       | 255.255.255.0          | LAN1                              |
| R1     | S0/0/0      | 1.1.1.1           | 255.255.255.0          | To R2                             |
| R1     | Loopback1   | 192.1.65.1        | 255.255.255.0          | Summarized subnet                 |
| R1     | Loopback2   | 192.1.66.1        | 255.255.255.0          | Summarized subnet                 |
| R1     | Loopback3   | 192.1.67.1        | 255.255.255.0          | Summarized subnet                 |
| R1     | Loopback4   | 192.1.68.1        | 255.255.255.0          | ⚠️ Falls **outside** the /22 summary boundary (see analysis below) |
| R2     | Gi0/0       | 192.168.2.1       | 255.255.255.0          | LAN2                              |
| R2     | S0/0/0      | 1.1.1.2           | 255.255.255.0          | To R1                             |
| R2     | Loopback1   | 200.100.150.1     | 255.255.255.192 (/26)  | Advertised individually           |
| R2     | Loopback2   | 200.100.150.65    | 255.255.255.192 (/26)  | Advertised individually           |
| R2     | Loopback3   | 200.100.150.129   | 255.255.255.192 (/26)  | Advertised individually           |
| R2     | Loopback4   | 200.100.150.193   | 255.255.255.192 (/26)  | Advertised individually           |

---

## ⚙️ Key CLI Configuration

### 🔹 R1 — Loopbacks + EIGRP + Manual Summarization
```
R1(config)#interface loopback 1
R1(config-if)#ip address 192.1.65.1 255.255.255.0

R1(config)#interface loopback 2
R1(config-if)#ip address 192.1.66.1 255.255.255.0

R1(config)#interface loopback 3
R1(config-if)#ip address 192.1.67.1 255.255.255.0

R1(config)#interface loopback 4
R1(config-if)#ip address 192.1.68.1 255.255.255.0

R1(config)#router eigrp 1
R1(config-router)#network 1.0.0.0
R1(config-router)#network 192.168.1.0
R1(config-router)#network 192.1.65.0
R1(config-router)#network 192.1.66.0
R1(config-router)#network 192.1.67.0
R1(config-router)#network 192.1.68.0
```

The manual summary is applied directly on the outgoing interface toward R2:
```
R1(config)#interface serial 0/0/0
R1(config-if)#ip summary-address eigrp 1 192.1.64.0 255.255.252.0
```

### 🔹 R2 — Loopbacks + EIGRP (no summarization)
```
R2(config)#interface loopback 1
R2(config-if)#ip address 200.100.150.1 255.255.255.192

R2(config)#interface loopback 2
R2(config-if)#ip address 200.100.150.65 255.255.255.192

R2(config)#interface loopback 3
R2(config-if)#ip address 200.100.150.129 255.255.255.192

R2(config)#interface loopback 4
R2(config-if)#ip address 200.100.150.193 255.255.255.192

R2(config)#router eigrp 1
R2(config-router)#network 1.0.0.0
R2(config-router)#network 192.168.2.0
R2(config-router)#network 200.100.150.0
R2(config-router)#network 200.100.150.64
R2(config-router)#network 200.100.150.128
R2(config-router)#network 200.100.150.192
```

---

## 🔍 Verification & Analysis

### 1️⃣ Confirming the summary is active — `show ip protocols`
```
R1#show ip protocols
Routing Protocol is "eigrp 1"
  Automatic Summarization: disabled
  Automatic address summarization:
    192.1.64.0/22 for Loopback1, Loopback2, Loopback3, Loopback4, GigabitEthernet0/0, Serial0/0/0
      Summarizing with metric 128256
```
> R1 is configured to summarize the four loopback subnets into a single `192.1.64.0/22` route before advertising it out.

### 2️⃣ R1's own routing table — connected subnets are untouched
```
R1#show ip route
D    192.1.64.0/22 is a summary, 00:02:54, Null0
C    192.1.65.0/24 is directly connected, Loopback1
C    192.1.66.0/24 is directly connected, Loopback2
C    192.1.67.0/24 is directly connected, Loopback3
C    192.1.68.0/24 is directly connected, Loopback4
D    192.168.2.0/24 [90/2172416] via 1.1.1.2
D    200.100.150.0/26 [90/2297856] via 1.1.1.2
D    200.100.150.64/26 [90/2297856] via 1.1.1.2
D    200.100.150.128/26 [90/2297856] via 1.1.1.2
D    200.100.150.192/26 [90/2297856] via 1.1.1.2
```
> **Key point:** Summarization never removes a router's *own* connected routes — R1 still sees each individual loopback locally. It only affects what R1 *advertises* to its neighbor. Note also the `Null0` route: EIGRP automatically creates a discard route for every manual summary as a **loop-prevention mechanism** — if traffic arrives matching the summary but no more-specific route exists, it's safely dropped instead of looping.
>
> Also notice: R2's four `/26` loopbacks appear **individually** here — proving R2 is *not* summarizing its own routes toward R1.

### 3️⃣ R2's routing table — the summary in action (and the boundary bug)
```
R2#show ip route
D    192.1.64.0/22 [90/2297856] via 1.1.1.1, Serial0/0/0
D    192.1.68.0/24 [90/2297856] via 1.1.1.1, Serial0/0/0
D    192.168.1.0/24 [90/2172416] via 1.1.1.1
```
> **This is the critical finding of the lab.** R2 correctly receives the single summarized route `192.1.64.0/22` from R1 — but `192.1.68.0/24` is **still showing up as a separate route!**

---

## 🐛 Root Cause: A Real Summarization Boundary Mistake

A `/22` mask spans exactly **4 contiguous /24 networks**. Counting from `192.1.64.0`:

| /24 block covered by `192.1.64.0/22` | Included? |
|----------------------------------------|-----------|
| 192.1.**64**.0/24                      | ✅ (unused — no loopback here) |
| 192.1.**65**.0/24 (Loopback1)           | ✅ Covered |
| 192.1.**66**.0/24 (Loopback2)           | ✅ Covered |
| 192.1.**67**.0/24 (Loopback3)           | ✅ Covered |
| 192.1.**68**.0/24 (Loopback4)           | ❌ **NOT covered — one block too far!** |

> The summary `192.1.64.0/22` mathematically covers `192.1.64.0` through `192.1.67.255` only. Since the four loopbacks were addressed `.65`, `.66`, `.67`, and `.68` (not starting at `.64`), the **4th loopback (`192.1.68.0/24`) falls one block outside the calculated range** and is never absorbed into the summary — it keeps propagating as its own individual route, exactly as seen on R2.
>
> **The fix** would have been to either: (a) renumber the loopbacks to `.64`–`.67` to align with the `/22` boundary, or (b) use a wider `/21` summary (`192.1.64.0/21`, covering `.64`–`.71`) to safely include all four plus headroom.

> 💡 This is a textbook example of why **binary boundary calculation** matters so much in real summarization work — a summary that "looks right" in decimal can silently miss a subnet if the block boundaries aren't checked in binary.

---

## 📊 Summarized vs. Unsummarized — Side-by-Side Comparison

| Aspect                          | R1's Loopbacks (Summarized)             | R2's Loopbacks (Not Summarized)          |
|----------------------------------|--------------------------------------------|-----------------------------------------------|
| Routes advertised to neighbor    | 1 summary route (`192.1.64.0/22`) + 1 leftover (`192.1.68.0/24`) | 4 individual `/26` routes |
| Routing table impact on neighbor | Smaller (mostly)                            | Larger — one entry per subnet                |
| Loop protection                  | Automatic `Null0` discard route created     | Not applicable (no summary)                   |
| Risk demonstrated                | Boundary miscalculation can leave a subnet unsummarized | N/A — but table stays larger permanently |

---

## 🎯 Key Learnings

- **Manual EIGRP summarization** (`ip summary-address eigrp <AS> <network> <mask>`) is configured on the *interface* facing the neighbor you want to summarize toward — not under the `router eigrp` process.
- EIGRP automatically installs a **`Null0` discard route** for every summary — this is intentional loop prevention, not an error.
- Summarization only changes what's *advertised*; the originating router always keeps its own specific connected routes.
- **Binary boundary calculation is non-negotiable** — a summary address and mask must be checked against the actual binary range of every subnet it's meant to cover. A subnet numbered just one block outside that range will silently continue as an individual route, partially defeating the purpose of summarizing.
- Comparing a summarized and unsummarized set of subnets side-by-side on the same topology is a highly effective way to *see* the real impact of summarization on routing table size.

---

## ✅ Outcomes

- Built a working EIGRP topology with 8 total loopback subnets across two routers
- Successfully configured and verified manual EIGRP route summarization
- Directly compared summarized vs. unsummarized routing table impact on the same topology
- Identified and fully documented a genuine, realistic summarization boundary calculation error
- Strengthened binary subnetting skills essential for correct real-world summary design
- Added a technically rich, interview-ready lab to my Cisco networking portfolio

---

## 🛠️ Tools Used

- Cisco Packet Tracer
- Cisco IOS (EIGRP, Loopback Interfaces, Manual Route Summarization)
- `show ip protocols`, `show ip route`, `ip summary-address eigrp`

---

## 📸 Screenshots

**R2 IP protocols**

![R2 IP protocols](images/01-r2-ip-protocols.png)

**R1 IP protocols 4 networks**

![R1 IP protocols 4 networks](images/02-r1-ip-protocols-4-networks.png)

**R1 IP protocols**

![R1 IP protocols](images/03-r1-ip-protocols.png)

**R1 IP route**

![R1 IP route](images/04-r1-ip-route.png)

**IP route**

![IP route](images/05-ip-route.png)

---

## 👤 Author

**Maaz Khan**
CCNA Certified | Network & NOC Engineer
📍 Lower Dir, KPK, Pakistan
🔗 [LinkedIn](https://www.linkedin.com/in/maazkhanms) · [GitHub](https://github.com/maazkhanms)

---

⭐ If you found this lab useful, consider starring the repo — more RIP, OSPF, EIGRP, IPv6, and routing-fundamentals labs coming in this series!
