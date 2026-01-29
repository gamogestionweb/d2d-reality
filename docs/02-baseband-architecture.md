# Baseband Processor Architecture

## Overview

Modern smartphones contain two primary processors: the Application Processor (AP) and the Baseband Processor (BP). This document examines the architecture that separates user-accessible functions from radio control.

---

## Dual-Processor Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         SMARTPHONE SoC                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────────────────┐    ┌─────────────────────────┐        │
│  │  APPLICATION PROCESSOR  │    │  BASEBAND PROCESSOR     │        │
│  │         (AP)            │    │        (BP)             │        │
│  ├─────────────────────────┤    ├─────────────────────────┤        │
│  │                         │    │                         │        │
│  │  CPU Cores (ARM)        │    │  DSP Cores              │        │
│  │  GPU                    │    │  Protocol Stack         │        │
│  │  Memory Controller      │    │  RF Control             │        │
│  │  I/O Controllers        │    │  Crypto Engine          │        │
│  │                         │    │                         │        │
│  │  ┌───────────────────┐  │    │  ┌───────────────────┐  │        │
│  │  │                   │  │    │  │                   │  │        │
│  │  │  Android / iOS    │  │    │  │  RTOS Firmware    │  │        │
│  │  │  Linux Kernel     │  │    │  │  (Proprietary)    │  │        │
│  │  │  User Apps        │  │    │  │  (Signed)         │  │        │
│  │  │                   │  │    │  │  (Closed)         │  │        │
│  │  │  OPEN             │  │    │  │  CLOSED           │  │        │
│  │  └───────────────────┘  │    │  └───────────────────┘  │        │
│  │                         │    │           │             │        │
│  └────────────┬────────────┘    └───────────┼─────────────┘        │
│               │                             │                       │
│               │      ┌──────────────┐       │                       │
│               └──────┤     RIL      ├───────┘                       │
│                      │  (Limited)   │                               │
│                      └──────────────┘                               │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Component Analysis

### Application Processor (AP)

**What it runs:**
- Operating System (Android/iOS)
- User applications
- System services
- Drivers for peripherals

**What you can do:**
- Install applications
- Modify system settings
- Root/jailbreak for deeper access
- Full visibility into operation

### Baseband Processor (BP)

**What it runs:**
- Real-Time Operating System (RTOS)
- Cellular protocol stack (GSM/UMTS/LTE/NR)
- Radio frequency control
- Power management for radio

**What you can do:**
- Nothing directly
- Send high-level commands via RIL
- No visibility into operation
- No modification possible

---

## Radio Interface Layer (RIL)

The RIL is the communication bridge between Android and the baseband processor.

### Architecture

```
┌─────────────────────────────────────────────────────┐
│                ANDROID FRAMEWORK                     │
│                                                      │
│  ┌────────────────────────────────────────────────┐ │
│  │           TelephonyManager                      │ │
│  │           SmsManager                            │ │
│  │           PhoneStateListener                    │ │
│  └────────────────────┬───────────────────────────┘ │
│                       │                              │
│                       ▼                              │
│  ┌────────────────────────────────────────────────┐ │
│  │              RILD (RIL Daemon)                  │ │
│  │           /system/bin/rild                      │ │
│  └────────────────────┬───────────────────────────┘ │
│                       │                              │
│                       ▼                              │
│  ┌────────────────────────────────────────────────┐ │
│  │           Vendor RIL Library                    │ │
│  │        /vendor/lib64/libril-*.so               │ │
│  └────────────────────┬───────────────────────────┘ │
└───────────────────────┼──────────────────────────────┘
                        │
          ──────────────┼────────────── HARDWARE BOUNDARY
                        │
                        ▼
┌─────────────────────────────────────────────────────┐
│              BASEBAND PROCESSOR                      │
│                                                      │
│        Proprietary Firmware (Inaccessible)          │
│                                                      │
└─────────────────────────────────────────────────────┘
```

### Available RIL Commands

| Command Type | Examples | Access Level |
|--------------|----------|--------------|
| Call Control | Dial, Answer, Hangup | Available |
| SMS | Send, Receive | Available |
| Network | Registration, Signal Strength | Read Only |
| SIM | Read IMSI, PIN | Limited |
| Data | Establish PDP Context | Available |
| **D2D** | **Sidelink Configuration** | **NOT EXPOSED** |

### What RIL Does NOT Expose

- Direct radio frequency control
- Sidelink channel configuration
- D2D discovery mechanisms
- ProSe communication setup
- Raw baseband commands

---

## Firmware Signing

### The Signing Chain

```
┌──────────────────────────────────────────────────────┐
│                  ROOT OF TRUST                        │
│            (Burned into silicon at factory)          │
└─────────────────────────┬────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────┐
│              MANUFACTURER KEY                         │
│         (Qualcomm / MediaTek / Samsung)              │
└─────────────────────────┬────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────┐
│             OEM SIGNING KEY                           │
│      (Device manufacturer: Samsung, Xiaomi, etc)     │
└─────────────────────────┬────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────┐
│            CARRIER CUSTOMIZATION                      │
│        (Operator-specific configurations)            │
└──────────────────────────────────────────────────────┘
```

### Verification Process

1. **Boot ROM** verifies primary bootloader signature
2. **Bootloader** verifies baseband firmware signature
3. **Baseband** only executes signed, verified code
4. **Signature mismatch** = device refuses to boot radio

**Consequence:** Modified baseband firmware cannot run without manufacturer keys.

---

## Major Baseband Vendors

### Qualcomm

**Market Share:** ~60% of Android devices

**Baseband Products:**
| Generation | Model | Technology |
|------------|-------|------------|
| 4G | X12, X16, X20, X24 | LTE Cat 12-20 |
| 5G | X50, X55, X60, X65, X70, X75 | Sub-6 + mmWave |

**Firmware:** Completely proprietary, runs on Hexagon DSP

### MediaTek

**Market Share:** ~30% of Android devices

**Baseband Products:**
| Generation | Model | Technology |
|------------|-------|------------|
| 4G | Helio series | LTE Cat 4-18 |
| 5G | Dimensity series | Sub-6 GHz |

**Firmware:** Proprietary, partially documented

### Samsung (Exynos)

**Market Share:** Samsung devices in select regions

**Baseband Products:**
| Generation | Model | Technology |
|------------|-------|------------|
| 5G | Exynos Modem 5100, 5123, 5300 | Sub-6 + mmWave |

**Firmware:** Proprietary

### Intel (Historical)

**Market Share:** Former iPhone supplier (2016-2019)

**Status:** Modem business sold to Apple in 2019

### Apple

**Market Share:** All iPhones (future)

**Status:** Developing in-house baseband, currently uses Qualcomm

---

## Security Implications

### The Baseband as a Black Box

```
┌───────────────────────────────────────────────────────────────┐
│                                                               │
│    WHAT THE BASEBAND CAN DO:                                 │
│                                                               │
│    ✓ Access radio hardware directly                          │
│    ✓ Transmit on cellular frequencies                        │
│    ✓ Access shared memory with AP                            │
│    ✓ Execute code independently of Android                   │
│    ✓ Receive and process over-the-air updates               │
│    ✓ Operate even when phone appears "off"                   │
│                                                               │
│    WHAT YOU CAN VERIFY:                                       │
│                                                               │
│    ✗ Nothing                                                  │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

### Known Baseband Vulnerabilities (Historical)

| Year | Vulnerability | Impact |
|------|---------------|--------|
| 2011 | CDMA baseband buffer overflow | Remote code execution |
| 2012 | GSM stack vulnerabilities | Multiple |
| 2016 | Qualcomm ASN.1 parsing | Remote code execution |
| 2020 | MediaTek-SU | Privilege escalation |
| 2021 | 5G baseband vulnerabilities | Multiple vendors affected |

These vulnerabilities were discovered through reverse engineering. The closed nature of baseband firmware means unknown vulnerabilities may exist.

---

## The D2D Capability Gap

### Hardware Capability

Modern basebands include:
- Sidelink physical layer support (PHY)
- PSCCH/PSSCH channel processing
- D2D resource pool management
- ProSe protocol stack capability

### Software Exposure

What is exposed to Android: **Nothing related to D2D**

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│   BASEBAND HARDWARE CAPABILITIES                        │
│                                                         │
│   ┌─────────────────────────────────────────────────┐  │
│   │                                                 │  │
│   │  Cellular (Uu Interface)     ◄── EXPOSED       │  │
│   │  - Voice calls                                  │  │
│   │  - SMS                                          │  │
│   │  - Data connection                              │  │
│   │                                                 │  │
│   └─────────────────────────────────────────────────┘  │
│                                                         │
│   ┌─────────────────────────────────────────────────┐  │
│   │                                                 │  │
│   │  D2D / Sidelink (PC5 Interface) ◄── NOT EXPOSED│  │
│   │  - Direct discovery                             │  │
│   │  - Direct communication                         │  │
│   │  - ProSe relay                                  │  │
│   │                                                 │  │
│   └─────────────────────────────────────────────────┘  │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## Open Source Alternatives

### Projects Attempting Open Basebands

| Project | Status | Notes |
|---------|--------|-------|
| OsmocomBB | Active | GSM only, requires specific hardware |
| OpenBTS | Limited | Base station implementation |
| srsRAN | Active | Software radio, requires SDR hardware |

**Practical limitation:** These projects cannot run on commercial smartphone baseband hardware due to:
1. Signed firmware requirements
2. Undocumented hardware interfaces
3. Legal restrictions on spectrum use

---

## Regulatory Considerations

### Why Basebands Are Locked

**Official justification:**
1. Prevent interference with licensed spectrum
2. Ensure compliance with RF emission limits
3. Maintain network integrity
4. Enable lawful intercept capabilities

**Practical effect:**
- Users cannot modify radio behavior
- D2D capabilities remain inaccessible
- Manufacturers control all radio functionality

---

## Summary

The dual-processor architecture of modern smartphones creates an impenetrable boundary between user-accessible software and radio hardware control. The baseband processor:

- Contains all D2D/ProSe capability in hardware
- Runs proprietary, signed firmware
- Exposes only carrier-approved functionality via RIL
- Remains a closed system by design

This architecture ensures that regardless of what standards define or what hardware supports, **actual implementation of features like D2D requires cooperation from the entire chain**: chipset vendor, device manufacturer, and carrier.

That cooperation, for consumer D2D communication, has not occurred.

---

*This document describes the technical architecture. It does not advocate for circumventing security measures or violating regulatory requirements.*
