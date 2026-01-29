# Technical Specifications

## 3GPP D2D/ProSe Standards

### Overview

Device-to-Device (D2D) communication in cellular networks was first standardized in **3GPP Release 12** (March 2015) under the name **Proximity Services (ProSe)**. The technology enables direct communication between User Equipment (UE) without routing data through the network infrastructure.

---

## Standard Evolution

| Release | Year | Feature | Specification |
|---------|------|---------|---------------|
| Rel-12 | 2015 | ProSe Discovery & Communication | TS 23.303 |
| Rel-13 | 2016 | ProSe Enhancements, Relay | TS 23.303 |
| Rel-14 | 2017 | V2X Sidelink | TS 23.285 |
| Rel-15 | 2018 | 5G NR Foundation | TS 38.300 |
| Rel-16 | 2020 | NR Sidelink (V2X) | TS 38.331 |
| Rel-17 | 2022 | NR ProSe, Public Safety | TS 23.304 |

---

## Core Interfaces

### PC5 Interface

The **PC5** interface is the direct communication link between two UEs (User Equipment). It operates independently of the Uu interface (UE to base station).

```
┌──────────┐                              ┌──────────┐
│          │          PC5 Interface       │          │
│   UE A   │◄────────────────────────────►│   UE B   │
│          │    Direct D2D Communication  │          │
└──────────┘                              └──────────┘
         │                                      │
         │              Uu Interface            │
         │         (Optional/Not Required)      │
         ▼                                      ▼
    ┌─────────────────────────────────────────────┐
    │              Base Station (eNB/gNB)         │
    │           (Not required for D2D)            │
    └─────────────────────────────────────────────┘
```

### Sidelink Channels

The PC5 interface uses dedicated sidelink channels:

| Channel | Full Name | Purpose |
|---------|-----------|---------|
| PSBCH | Physical Sidelink Broadcast Channel | System information broadcast |
| PSCCH | Physical Sidelink Control Channel | Control signaling |
| PSSCH | Physical Sidelink Shared Channel | User data transmission |
| PSDCH | Physical Sidelink Discovery Channel | Device discovery |

---

## Operating Modes

### Mode 1: Network-Scheduled

The base station allocates resources for D2D communication.

```
UE A ──► eNB: "I want to communicate with UE B"
eNB ──► UE A: "Use these time/frequency resources"
UE A ──► UE B: Direct communication on allocated resources
```

**Requires:** Network coverage

### Mode 2: UE-Autonomous

UEs select their own resources from a pre-configured pool.

```
UE A: Selects resources from sidelink resource pool
UE A ──► UE B: Direct communication
```

**Requires:** Pre-configured resource pools (can work out of coverage)

---

## Frequency Bands

### LTE Sidelink Bands

| Band | Frequency Range | Region | Notes |
|------|-----------------|--------|-------|
| Band 14 | 758-768 / 788-798 MHz | USA | FirstNet (Public Safety) |
| Band 28 | 703-748 / 758-803 MHz | EU/APAC | APT 700 MHz |
| Band 31 | 452.5-457.5 / 462.5-467.5 MHz | Americas | 450 MHz |
| Band 47 | 5855-5925 MHz | Global | V2X ITS Band |

### 5G NR Sidelink Bands

| Band | Frequency Range | Primary Use |
|------|-----------------|-------------|
| n47 | 5855-5925 MHz | V2X |
| n38 | 2570-2620 MHz | TDD |
| n41 | 2496-2690 MHz | TDD |

---

## Power and Range

### Transmission Power Classes

| Power Class | Max Power | Typical Use |
|-------------|-----------|-------------|
| Class 1 | 31 dBm (1.26 W) | Vehicle UE |
| Class 2 | 26 dBm (0.4 W) | Road-side units |
| Class 3 | 23 dBm (0.2 W) | Standard smartphones |
| Class 5 | 20 dBm (0.1 W) | Power-limited devices |

### Theoretical Range

Based on link budget calculations for Class 3 devices (smartphones):

| Environment | Estimated Range |
|-------------|-----------------|
| Line of sight (rural) | 1-5 km |
| Urban (NLOS) | 200-800 m |
| Indoor | 50-200 m |
| Dense urban | 100-400 m |

*Note: These are theoretical maximums. Actual implementation would depend on many factors.*

---

## Protocol Stack

```
┌─────────────────────────────────────────┐
│            Application Layer            │
├─────────────────────────────────────────┤
│          ProSe Protocol Layer           │
│   (Discovery, Communication, Relay)     │
├─────────────────────────────────────────┤
│               PDCP                      │
│    (Packet Data Convergence Protocol)   │
├─────────────────────────────────────────┤
│               RLC                       │
│      (Radio Link Control)               │
├─────────────────────────────────────────┤
│               MAC                       │
│      (Medium Access Control)            │
├─────────────────────────────────────────┤
│            PHY (Sidelink)               │
│   PSBCH | PSCCH | PSSCH | PSDCH        │
└─────────────────────────────────────────┘
```

---

## Discovery Mechanisms

### Direct Discovery (Model A)

The announcing UE broadcasts its presence. Other UEs monitor and discover.

```
UE A ──► Broadcast: "I am UE A, Service X available"
UE B: Monitors discovery channel
UE B: "UE A is nearby with Service X"
```

### Direct Discovery (Model B)

A monitoring UE requests presence information.

```
UE B ──► Broadcast: "Who has Service X?"
UE A ──► Response: "I have Service X"
```

---

## Security

### ProSe Security Architecture

| Function | Purpose |
|----------|---------|
| ProSe Function | Network entity managing ProSe |
| PROSE Key Management | Generates and distributes keys |
| Discovery Security | Encrypts/authenticates discovery messages |
| Communication Security | E2E encryption for D2D traffic |

### Key Hierarchy

```
K_ASME (Master Key)
    │
    ├──► PF Key (ProSe Function Key)
    │        │
    │        ├──► PRUK (ProSe Remote UE Key)
    │        │
    │        └──► Discovery Keys
    │
    └──► PTK (ProSe Traffic Key)
              │
              └──► Encryption/Integrity Keys
```

---

## Chipset Support

### Qualcomm

| Chipset | ProSe Support | V2X Support | Market Segment |
|---------|---------------|-------------|----------------|
| Snapdragon X50 | Supported* | Yes | Flagship 2018 |
| Snapdragon X55 | Supported* | Yes | Flagship 2019-2020 |
| Snapdragon X60 | Supported* | Yes | Flagship 2020-2021 |
| Snapdragon X65 | Supported* | Yes | Flagship 2021-2022 |
| Snapdragon X70 | Supported* | Yes | Flagship 2022-2023 |
| Snapdragon X75 | Supported* | Yes | Flagship 2023-2024 |

*Hardware capable, firmware support varies by device/carrier

### MediaTek

| Chipset | D2D Capability | Notes |
|---------|----------------|-------|
| Dimensity 9000+ | Hardware capable | V2X focus |
| Dimensity 8000 | Hardware capable | Limited implementation |

### Samsung Exynos

| Chipset | D2D Capability | Notes |
|---------|----------------|-------|
| Exynos Modem 5300 | Hardware capable | Samsung devices only |

---

## Implementation Gap

### What the standard defines:
- Complete protocol stack for D2D
- Discovery mechanisms
- Security architecture
- Resource allocation schemes
- Coexistence with cellular traffic

### What consumer devices implement:
- V2X in automotive contexts
- Public safety (limited, specific devices)
- Consumer smartphones: **Not enabled**

---

## References

### 3GPP Technical Specifications

1. **TS 23.303** - Proximity-based Services (ProSe)
2. **TS 23.304** - Proximity-based Services (ProSe) in 5G
3. **TS 23.285** - Architecture enhancements for V2X services
4. **TS 36.211** - E-UTRA Physical Channels and Modulation
5. **TS 36.300** - E-UTRA and E-UTRAN Overall Description
6. **TS 36.331** - E-UTRA RRC Protocol Specification
7. **TS 38.331** - NR RRC Protocol Specification

### ETSI Documents

1. **ETSI TS 122 278** - Service requirements for ProSe
2. **ETSI TS 123 303** - ProSe functional architecture

### Regulatory

1. **FCC 47 CFR Part 90** - Private Land Mobile Radio Services (USA)
2. **ECC Decision (08)01** - 5875-5925 MHz for ITS (Europe)

---

*All specifications referenced are publicly available from 3GPP (www.3gpp.org) and ETSI (www.etsi.org).*
