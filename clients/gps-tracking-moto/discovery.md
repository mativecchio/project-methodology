# Product Discovery — App GPS para Motocicletas Argentina

**Date:** 2026-06-25
**Status:** Draft
**Author:** Matias Vecchio

---

## Target Market

### Primary: B2C — Individual motorcycle owners

Motorcycles are the right starting point over cars for several reasons:

- **Higher theft risk, higher urgency:** Motorcycles are stolen at a significantly higher rate than cars in Argentina. The emotional and financial impact is immediate — owners pay for security solutions without friction.
- **Lower hardware cost:** Motorcycle GPS trackers are cheaper and simpler to install than car equivalents (~$20–35 USD for Concox GT06N vs. $40–90 for car hardwired units).
- **Underserved market:** Most existing GPS tracking solutions in Argentina are car-oriented or B2B fleet-focused. No consumer-grade motorcycle app with good UX exists.
- **High concentration in GBA:** Greater Buenos Aires has the highest motorcycle density and theft rates in the country — ideal for early adopter validation.
- **Early adopter profile:** Delivery/courier riders (Rappi, PedidosYa) are a natural first segment — motorcycles are their primary asset, they're tech-savvy, and theft directly impacts their income.

### Secondary: B2B — Small delivery fleets (post-MVP)

B2B requires enterprise sales cycles, contracts, and dedicated support — not viable for a solo technical founder in early stages. Revisit after reaching ~200 B2C users.

---

## Hardware Analysis

### Category 1 — Hardwired trackers (recommended for motorcycles)

Installed directly into the motorcycle's 12V electrical system. Harder for thieves to find and disconnect.

| Device | Approx. price | Notes |
|---|---|---|
| Concox GT06N | $20–35 USD | **Priority for prototype.** Very popular, cheap, good API support |
| Teltonika FMB920 | $60–90 USD | More robust, better documentation, higher cost |
| Queclink GL300VC | $45–70 USD | Good battery backup, solid reliability |

**Recommended for MVP:** Concox GT06N — lowest cost, widely supported by Traccar, good community resources.

### Category 2 — Battery-powered hidden trackers

Magnetic, hidden in the frame. Don't depend on the motorcycle's power — survive even if the bike's battery is disconnected.

| Device | Approx. price | Battery life | Notes |
|---|---|---|---|
| Teltonika TAT100 | $50–80 USD | 1–2 years (sleep mode) | Best-in-class hidden tracker |
| Concox GT06N (with backup battery mod) | $25–40 USD | Hours–days | DIY option |

**Recommendation for anti-theft:** Combine hardwired (primary) + hidden battery-powered (secondary). Hardwired handles daily tracking; hidden unit survives disconnection.

### Why NOT OBD-II for motorcycles

OBD-II ports don't exist on motorcycles. This category is irrelevant for this product.

---

## Connectivity

All devices use a SIM card with mobile data (2G/4G) to transmit location to the cloud.

**Flow:**
```
GPS device → SIM (Claro/Personal/Movistar) → Cloud server → User app
```

### Tracking duration post-theft

| Tracker type | Duration | Why |
|---|---|---|
| Hardwired only | Days (while motorcycle battery holds) | Thief may not disconnect immediately |
| Hidden battery-powered | Days to weeks (sleep mode) | Survives battery disconnect |
| Combined (recommended) | Weeks | Best coverage |

---

## Stack Recommendation

```
GPS Device (Concox GT06N — hardwired, 12V motorcycle)
    ↓ proprietary protocol via SIM (Claro/Personal/Movistar)
Traccar Server (self-hosted, VPS ~$10/month — DigitalOcean or Hetzner)
    ↓ REST API + WebSocket
Backend (Node.js / NestJS)
    ↓
Mobile App (React Native — New Architecture)
```

### Why Traccar

- 100% open source, free, self-hosted
- Supports 200+ GPS device models including Concox GT06N
- Exposes REST API + WebSocket out of the box
- Active community, well-documented
- Eliminates the need to implement device protocols from scratch

### Why NOT direct manufacturer API

Locks you into a single hardware vendor. Traccar keeps the stack hardware-agnostic — you can switch devices without changing your backend.

---

## Feature Analysis

### MVP (v1) — Core tracking + anti-theft

| Feature | Priority | Notes |
|---|---|---|
| Real-time map | Must | Live position, auto-refresh via WebSocket |
| Motorcycle status | Must | On / off / moving — inferred from GPS data |
| Trip history | Must | Route line with timestamps |
| Movement alert | Must | Parked bike starts moving → push notification |
| Geofences | Must | Safe zones with entry/exit alerts |
| Remote engine cutoff | Must | Key differentiator vs. competition |
| Device onboarding | Must | Pairing flow for non-technical users |

### V2 — Differentiation features

| Feature | Priority | Notes |
|---|---|---|
| Active theft mode | High | GPS every 5s + alert to contacts |
| Live location sharing | High | Temporary link (mechanic, family) |
| Jammer detector | Medium | Detect GPS signal blocking |
| Night safe zone | Medium | Alert if bike moves outside curfew hours |
| Community recovery network | Low | Waze-like crowdsourced stolen bike alerts |

### V3 — Monetization expansion

| Feature | Priority | Notes |
|---|---|---|
| Route assistance / SOS | Medium | Emergency button with geolocation |
| Maintenance history | Low | KM-based reminders |
| Insurance integration | High | Potential partnership with insurers |
| Family plan | Medium | Up to 3 motorcycles per account |

---

## Competitive Landscape (Argentina)

| Company | Model | Price approx. | Weakness |
|---|---|---|---|
| Mototracker AR | Hardware + app | $10–15 USD/month | Basic UX, no remote cutoff |
| Copiloto | Hardware + app | $15–25 USD/month | Car-oriented, not motorcycle-first |
| Tracsat | B2B fleets | $20–40 USD/month | No consumer app |
| Autotrack | Hardware + platform | $18–30 USD/month | Outdated app, no modern features |

**Our gap:** No motorcycle-first app in Argentina with:
- Good mobile UX (they all have mediocre apps)
- Remote engine cutoff (most don't have it or hide it in premium tiers)
- Modern features (live sharing, active theft mode, community recovery)
- Competitive price ($8–12 USD/month)

---

## Business Model

| Component | Detail |
|---|---|
| Hardware | User buys device (~$30–35 USD Concox GT06N). Resell with margin or direct MercadoLibre link. |
| Subscription | ~$8–12 USD/month. Competitive vs. market. |
| SIM | User manages their own SIM, or include in subscription (add ~$3–5 USD/month cost). |

**Unit economics at scale:**

| Users | MRR |
|---|---|
| 50 | ~$500 USD |
| 100 | ~$1,000 USD |
| 500 | ~$5,000 USD |

Scalable without large infrastructure: single VPS handles hundreds of devices. No physical staff needed.

---

## Key Risks

| Risk | Severity | Mitigation |
|---|---|---|
| Hardware import/sourcing in Argentina | High | Source via MercadoLibre importers or AliExpress + forwarding |
| SIM availability / data cost for users | Medium | Partner with MVNO or recommend Claro prepaid |
| Traccar reliability at scale | Low | Self-hosted, well-proven, can migrate to dedicated server |
| User trust (sharing location data) | Medium | Clear privacy policy, local hosting, no third-party data sharing |
| Competition copying features | Low | Speed of execution + community moat (V2) |

---

## Next Concrete Steps

1. Buy Concox GT06N for prototype (~$30 USD via MercadoLibre)
2. Install Traccar on VPS (DigitalOcean Droplet $6/month or Hetzner CX11 $4/month)
3. Connect device to Traccar and validate REST API + WebSocket with real location data
4. Build React Native MVP screens on top of Traccar API
