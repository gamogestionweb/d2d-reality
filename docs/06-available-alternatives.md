# Available Alternatives

## What Works Today

While cellular D2D remains locked, several technologies provide infrastructure-independent communication. This document catalogs currently available options, their capabilities, and their limitations.

---

## Software-Only Solutions (No Additional Hardware)

These solutions work on standard smartphones without modifications or additional purchases.

### WiFi Direct

| Aspect | Details |
|--------|---------|
| Technology | IEEE 802.11 (WiFi) in peer-to-peer mode |
| Frequency | 2.4 GHz / 5 GHz (unlicensed) |
| Range | 50-200 meters typical |
| Data rate | Up to 250 Mbps |
| Android support | Native since Android 4.0 |
| iOS support | Limited (proprietary AirDrop) |

**Capabilities:**
- Direct device-to-device connection
- File transfer
- Messaging (via applications)
- Group formation (one-to-many)

**Limitations:**
- Limited range
- High power consumption
- Connection setup can be slow
- Cross-platform challenges (Android/iOS)

### Bluetooth Low Energy (BLE)

| Aspect | Details |
|--------|---------|
| Technology | Bluetooth 4.0+ Low Energy |
| Frequency | 2.4 GHz (unlicensed) |
| Range | 10-30 meters typical (up to 100m in ideal conditions) |
| Data rate | 1-2 Mbps |
| Android support | Native since Android 4.3 |
| iOS support | Native since iOS 5 |

**Capabilities:**
- Very low power consumption
- Background operation
- Mesh networking (Bluetooth Mesh)
- Presence detection

**Limitations:**
- Very limited range
- Low bandwidth
- Connection management complexity

### WiFi Aware (Neighbor Awareness Networking)

| Aspect | Details |
|--------|---------|
| Technology | IEEE 802.11ah / WiFi Aware |
| Frequency | 2.4 GHz / 5 GHz |
| Range | Up to 100 meters |
| Android support | Android 8.0+ (hardware dependent) |
| iOS support | Not available |

**Capabilities:**
- Discover nearby devices without connection
- Low power discovery
- Pre-association communication

**Limitations:**
- Hardware support varies
- Android only
- Limited adoption

---

## Mesh Networking Applications

### Bridgefy

| Aspect | Details |
|--------|---------|
| Technology | Bluetooth mesh |
| Range | ~100 meters per hop |
| Platform | Android, iOS |
| Cost | Free (with premium options) |

**Notable use:** Hong Kong protests (2019), various natural disasters

**Limitations:** Short range, requires many users for effective mesh

### Briar

| Aspect | Details |
|--------|---------|
| Technology | WiFi, Bluetooth, Tor |
| Range | Depends on transport |
| Platform | Android only |
| Cost | Free, open source |

**Focus:** Privacy and censorship resistance

**Limitations:** Android only, complex for average users

### Serval Mesh

| Aspect | Details |
|--------|---------|
| Technology | WiFi ad-hoc |
| Range | WiFi range (~100m) |
| Platform | Android |
| Cost | Free, open source |

**Focus:** Emergency communication, developing regions

**Limitations:** Requires rooted devices for full functionality

---

## Hardware-Assisted Solutions

These solutions require additional hardware but extend range significantly.

### LoRa / Meshtastic

| Aspect | Details |
|--------|---------|
| Technology | LoRa (Long Range) radio |
| Frequency | 868 MHz (EU), 915 MHz (US) - unlicensed ISM |
| Range | 1-10 km typical, up to 30 km line-of-sight |
| Data rate | 0.3-50 kbps |
| Cost | $15-50 per node |

**Meshtastic specifically:**
- Open source firmware
- Smartphone app via Bluetooth
- Automatic mesh networking
- GPS integration
- Encrypted communication

**Hardware options:**

| Device | Price (USD) | Features |
|--------|-------------|----------|
| LILYGO T-Beam | $30-45 | GPS, 18650 battery |
| Heltec LoRa 32 | $18-25 | OLED display |
| RAK WisBlock | $25-40 | Modular, low power |
| TTGO T-Deck | $50-70 | Keyboard, screen |

**Limitations:**
- Requires additional hardware purchase
- Low bandwidth (text only practical)
- Regulatory variations by country

### goTenna

| Aspect | Details |
|--------|---------|
| Technology | Proprietary radio |
| Frequency | 151-154 MHz (MURS - USA), 869 MHz (EU) |
| Range | 1-6 km typical |
| Cost | $179 per unit (as of 2024) |

**Limitations:**
- Expensive
- Proprietary/closed
- USA-focused
- Company has pivoted to enterprise/government

### Sonnet (by Sonnet Labs)

| Aspect | Details |
|--------|---------|
| Technology | 900 MHz radio |
| Range | Up to 5 km |
| Cost | ~$150 per unit |

**Limitations:**
- Limited availability
- Higher cost
- Smaller community

---

## Satellite Options

### Garmin inReach

| Aspect | Details |
|--------|---------|
| Technology | Iridium satellite |
| Coverage | Global |
| Cost | $300-450 device + $15-65/month subscription |

**Capabilities:**
- Two-way messaging
- SOS with monitoring center
- GPS tracking

**Limitations:**
- Expensive (device + subscription)
- Limited message length
- Requires clear sky view

### SPOT

| Aspect | Details |
|--------|---------|
| Technology | Globalstar satellite |
| Coverage | Limited polar coverage |
| Cost | $150-250 device + $12-50/month |

**Capabilities:**
- One-way messaging (predefined + custom)
- SOS
- GPS tracking

**Limitations:**
- More limited than Iridium
- One-way messaging on lower tiers

### Smartphone Satellite Features

| Device | Feature | Availability |
|--------|---------|--------------|
| iPhone 14+ | Emergency SOS via satellite | Select countries |
| Pixel 9 | Satellite SOS | Select countries |
| Samsung S25 | Satellite messaging | With carrier support |

**Limitations:**
- Emergency use only (currently)
- Geographic restrictions
- Requires clear sky
- Device-specific

---

## Comparison Matrix

### Range Comparison

```
                      10m   100m   1km    10km   100km  Global
                       │      │      │       │       │      │
Bluetooth LE      ████─┘      │      │       │       │      │
WiFi Direct       ████████────┘      │       │       │      │
WiFi Aware        ███████────┘       │       │       │      │
LoRa/Meshtastic   ████████████████████████───┘       │      │
goTenna           █████████████████████──────┘       │      │
Satellite                                     ████████████████

CELLULAR D2D      █████████████████████████──┘       │      │
(if enabled)
```

### Feature Comparison

| Solution | Range | Cost | Power | Bandwidth | Ease of Use |
|----------|-------|------|-------|-----------|-------------|
| WiFi Direct | Low | Free | High | High | Medium |
| Bluetooth LE | Very Low | Free | Very Low | Low | Medium |
| Bridgefy | Low | Free | Medium | Low | High |
| Meshtastic | High | $20-50 | Low | Very Low | Medium |
| goTenna | High | $180+ | Low | Very Low | High |
| Satellite | Global | $300+ | Medium | Very Low | High |
| **Cellular D2D** | **High** | **Free*** | **Low** | **High** | **N/A** |

*Already in your phone, disabled

---

## The Capability Gap

### What Exists (Unlicensed)

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  SHORT RANGE (unlicensed 2.4 GHz)                              │
│  ├── WiFi Direct: ~200m                                        │
│  ├── Bluetooth: ~30m                                           │
│  └── Combined mesh: Still limited by per-hop range             │
│                                                                 │
│  LONG RANGE (requires hardware)                                │
│  ├── LoRa: ~10km but $20-50 additional                        │
│  ├── Satellite: Global but $300+ additional                   │
│  └── Amateur radio: Requires license and equipment             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### What's Locked (Licensed - in your phone)

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  CELLULAR RADIO (700-2600 MHz)                                 │
│  ├── Range: 1-10+ km                                           │
│  ├── Cost: Already paid for                                    │
│  ├── Power: Optimized for mobile                               │
│  ├── Bandwidth: Voice + data capable                           │
│  └── Status: LOCKED                                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Practical Recommendations

### For Individual Preparedness

**Minimum (free):**
1. Install a mesh messaging app (Bridgefy, Briar)
2. Ensure WiFi Direct is functional
3. Know how to use Bluetooth sharing

**Enhanced ($20-50):**
1. Meshtastic node (e.g., Heltec LoRa 32)
2. Extends range to kilometers
3. Works with smartphone app

**Comprehensive ($300+):**
1. Satellite communicator (Garmin inReach)
2. Global coverage for true emergencies
3. Professional monitoring available

### For Community Resilience

**Mesh network preparation:**
1. Distribute Meshtastic nodes to key community members
2. Establish node placement for coverage (high points)
3. Practice and test regularly
4. Document communication procedures

### For Emergency Planners

**Current best practice:**
1. Don't rely solely on cellular infrastructure
2. Include mesh/alternative communication in plans
3. Pre-position satellite communicators
4. Train personnel on backup systems
5. Advocate for D2D emergency activation policies

---

## Open Source Projects

### Active Development

| Project | Focus | URL |
|---------|-------|-----|
| Meshtastic | LoRa mesh | meshtastic.org |
| Briar | Secure messaging | briarproject.org |
| Serval | Emergency mesh | servalproject.org |
| Reticulum | Network stack | reticulum.network |

### Standards Work

| Organization | Relevant Work |
|--------------|---------------|
| 3GPP | ProSe/D2D standards (SA1, RAN) |
| ETSI | Critical communications |
| IEEE | 802.11s (mesh), 802.11ah (long range WiFi) |

---

## Summary

**The current situation:**

1. **Short-range solutions exist** but are limited to ~200m maximum
2. **Long-range solutions require additional hardware** costing $20-$300+
3. **The optimal solution (cellular D2D) exists in hardware** but is disabled
4. **Emergency preparedness requires workarounds** that the average person won't have

**The gap:**

Every smartphone has a multi-kilometer radio that could enable emergency communication. Instead, users must:
- Hope WiFi/Bluetooth mesh reaches help (~200m per hop)
- Purchase additional hardware (LoRa, satellite)
- Rely on infrastructure that fails in emergencies

**The alternatives listed in this document work.** They are not equivalent to what D2D could provide. They exist because D2D does not.

---

*This document catalogs technologies available as of 2024-2025. Prices and availability vary by region. No endorsement of specific products is implied.*
