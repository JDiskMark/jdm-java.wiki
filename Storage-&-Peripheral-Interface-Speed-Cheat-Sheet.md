# Storage & Peripheral Interface Speed Cheat Sheet

A quick reference guide comparing raw signaling bandwidth, theoretical maximum throughput, and expected real-world transfer speeds across common USB, Thunderbolt, SATA, and PCIe/NVMe interfaces.

> **Note on Units:** Interface ratings are marketed in **gigabits per second (Gbps)** using decimal math ($1\text{ GB/s} = 1,000\text{ MB/s}$). Operating systems like Windows report file transfers in binary **mebibytes per second (MiB/s)** while labeling them as "MB/s" ($1,000\text{ MB/s} \approx 953.67\text{ MiB/s}$).

---

## 1. USB & Thunderbolt Interfaces

| Interface / Standard | Legacy / Marketing Aliases | Raw Bandwidth | Theoretical Max (Decimal / Binary) | Expected Real-World Speed | Common Connectors |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **USB 2.0** | High-Speed USB | 480 Mbps | 60 MB/s *(57.22 MiB/s)* | ~35–42 MB/s | Type-A, Type-B, Micro-B, Type-C |
| **USB 3.2 Gen 1** | USB 3.0, USB 3.1 Gen 1, SuperSpeed USB | 5 Gbps | 625 MB/s *(596.05 MiB/s)* | ~400–450 MB/s | Type-A, Type-B, Micro-B, Type-C |
| **USB 3.2 Gen 2** | USB 3.1 Gen 2, SuperSpeed USB 10Gbps | 10 Gbps | 1,250 MB/s *(1,192.09 MiB/s)* | ~900–1,100 MB/s | Type-A, Type-C |
| **USB 3.2 Gen 2x2** | SuperSpeed USB 20Gbps | 20 Gbps | 2,500 MB/s *(2,384.19 MiB/s)* | ~1,700–2,100 MB/s | Type-C *(requires 2-lane support)* |
| **USB4 (20Gbps)** | USB4 Gen 2x2 | 20 Gbps | 2,500 MB/s *(2,384.19 MiB/s)* | ~1,700–2,100 MB/s | Type-C |
| **USB4 (40Gbps)** | USB4 Gen 3x2 | 40 Gbps | 5,000 MB/s *(4,768.37 MiB/s)* | ~2,800–3,800 MB/s | Type-C |
| **USB4 Version 2.0** | USB 80Gbps *(up to 120Gbps asymmetric)* | 80 Gbps | 10,000 MB/s *(9,536.74 MiB/s)* | ~6,000–7,500 MB/s | Type-C *(80Gbps/active cable)* |
| **Thunderbolt 3 / 4** | TB3, TB4 | 40 Gbps | 5,000 MB/s *(4,768.37 MiB/s)* | ~2,800–3,200 MB/s *(PCIe data capped at 32 Gbps)* | Type-C |
| **Thunderbolt 5** | TB5 | 80 Gbps | 10,000 MB/s *(9,536.74 MiB/s)* | ~6,000–7,000 MB/s *(PCIe data up to 64 Gbps)* | Type-C |

---

## 2. Internal Storage Interfaces (SATA & PCIe / NVMe)

| Interface / Standard | Lanes / Revision | Raw Bandwidth | Theoretical Max (Decimal / Binary) | Expected Real-World Speed | Typical Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SATA I** | SATA 1.5Gb/s | 1.5 Gbps | 150 MB/s *(143.05 MiB/s)* | ~110–130 MB/s | Legacy HDDs / optical drives |
| **SATA II** | SATA 3.0Gb/s | 3 Gbps | 300 MB/s *(286.10 MiB/s)* | ~250–280 MB/s | Older HDDs / early SATA SSDs |
| **SATA III** | SATA 6.0Gb/s | 6 Gbps | 600 MB/s *(572.20 MiB/s)* | ~500–560 MB/s | 2.5" SATA SSDs, modern 3.5" HDDs |
| **PCIe 3.0 x4** | NVMe 1.3 / 1.4 | 32 Gbps | 3,938 MB/s *(3,756 MiB/s)* | ~3,200–3,500 MB/s | Entry/mid-range M.2 NVMe SSDs |
| **PCIe 4.0 x4** | NVMe 1.4 / 2.0 | 64 Gbps | 7,877 MB/s *(7,512 MiB/s)* | ~6,500–7,450 MB/s | Mainstream/high-end M.2 NVMe SSDs |
| **PCIe 5.0 x4** | NVMe 2.0 | 128 Gbps | 15,754 MB/s *(15,024 MiB/s)* | ~12,000–14,500 MB/s | Enthusiast & enterprise NVMe SSDs |

---

## 3. Enterprise Storage & Fabric Interfaces

Enterprise storage relies on dedicated protocols for high availability (dual-port multipath), hot-swapping, and switched Storage Area Networks (SANs).

| Interface / Standard | Generation / Spec | Raw Bandwidth | Theoretical Max (Decimal / Binary) | Expected Real-World Speed | Primary Use Case / Connector |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SAS-2** | 6G SAS *(1 lane)* | 6 Gbps | 600 MB/s *(572.20 MiB/s)* | ~500–550 MB/s | Legacy enterprise HDDs / JBODs |
| **SAS-3** | 12G SAS *(1 lane)* | 12 Gbps | 1,200 MB/s *(1,144.41 MiB/s)* | ~1,000–1,100 MB/s | Enterprise 2.5"/3.5" HDDs & SSDs *(SFF-8639)* |
| **SAS-4** | 24G SAS *(1 lane)* | 22.5 Gbps *(24G marketed)* | 2,400 MB/s *(2,288.82 MiB/s)* | ~2,100–2,250 MB/s | High-throughput enterprise SAS SSDs |
| **SAS-3 Wide Port** | 12G SAS x4 *(4 lanes)* | 48 Gbps | 4,800 MB/s *(4,577.64 MiB/s)* | ~4,000–4,400 MB/s | HBA-to-backplane / JBOD uplinks *(SFF-8643/8644)* |
| **Fibre Channel** | 16GFC | 14.025 Gbps | 1,600 MB/s *(1,525.88 MiB/s)* | ~1,400–1,550 MB/s | Legacy SAN storage arrays *(LC Optical)* |
| **Fibre Channel** | 32GFC | 28.05 Gbps | 3,200 MB/s *(3,051.76 MiB/s)* | ~2,900–3,100 MB/s | Mainstream enterprise SAN & NVMe/FC |
| **Fibre Channel** | 64GFC | 57.8 Gbps | 6,400 MB/s *(6,103.52 MiB/s)* | ~5,800–6,200 MB/s | All-flash SAN arrays & low-latency databases |
| **Enterprise Ethernet** | 25GbE / 100GbE | 25 / 100 Gbps | 3,125 / 12,500 MB/s *(2,980 / 11,921 MiB/s)* | ~2,800 / 11,200 MB/s | iSCSI, NVMe/TCP, NVMe/RoCEv2 *(SFP28 / QSFP28)* |
| **InfiniBand** | HDR / NDR | 200 / 400 Gbps | 25,000 / 50,000 MB/s *(23,842 / 47,684 MiB/s)* | ~23,000 / 46,000 MB/s | AI/ML clusters, HPC, RDMA storage fabrics *(QSFP56 / OSFP)* |

---

## 4. Why Real-World Speeds Are Lower Than Theoretical Maximums

1. **Line Encoding Overhead:**
   * **8b/10b encoding** (USB 3.2 Gen 1, SATA, PCIe 1.0/2.0) uses 10 bits to transmit 8 bits of actual data, losing **20%** of raw bandwidth immediately.
   * **128b/132b encoding** (USB 3.2 Gen 2/2x2, USB4) and **128b/130b encoding** (PCIe 3.0/4.0/5.0) cut overhead down to **~1.5%–3%**.
2. **Protocol & Packet Framing:** Packet headers, acknowledgments, and error-correction metadata consume additional bandwidth on top of line encoding.
3. **Reserved Display Bandwidth (Thunderbolt 4 / USB4):** Thunderbolt 4 reserves bandwidth for DisplayPort video tunneling, capping raw PCIe storage data to **32 Gbps** (~4,000 MB/s theoretical, ~3,000 MB/s real-world) even on a 40 Gbps link.
4. **Weakest-Link Bottlenecks:** A connection negotiates down to the lowest common denominator across the **host controller**, **cable rating** (e.g., e-marker chip limits or missing 2x2 lane wiring), **bridge chipset**, and **drive NAND/SLC cache**.