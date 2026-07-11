# App GPS para Motocicletas — Argentina

## Project Identity

**Name:** App GPS para Motocicletas — Argentina
**Type:** own-b2c
**Description:** B2C GPS tracking app for motorcycles in Argentina. User buys a GPS device (hardwired 12V), pays a monthly subscription. No comparable product with good UX + remote engine cutoff exists in the local market.
**Current State:** Phase 01 — Project Kickoff (in progress)

## Business Model

- User buys GPS device (hardwired 12V motorcycle)
- Monthly subscription: ~$8–12 USD/month
- SIM with data: managed by user or included in subscription
- Initial market: individual B2C users. Early adopters: delivery/courier

## Hardware

| Device | Approx. price | Notes |
|---|---|---|
| Concox GT06N | $20–35 USD | Priority for prototype |
| Teltonika FMB920 | $60–90 USD | More robust, hardwired |
| Queclink GL300VC | $45–70 USD | Good battery |

- All: hardwired 12V, IP65+, remote engine cutoff support
- Communication: SIM 4G/2G → cloud server

## Tech Stack

```
GPS Device (Concox GT06N)
    ↓ proprietary protocol via SIM
Traccar (self-hosted, VPS ~$10/month — DigitalOcean or Hetzner)
    ↓ REST API + WebSocket
Backend (Node.js / NestJS)
    ↓
Mobile App (React Native — New Architecture)
```

## Key Features

### MVP (v1)
1. Real-time position map
2. Motorcycle status (on / off / moving)
3. Trip history
4. Movement alerts (parked bike that starts moving)
5. Geofences with alerts
6. Remote engine cutoff
7. Onboarding and device pairing

### V2
- Active theft mode (GPS every 5s + contact notification)
- Live location sharing (temporary link)
- Jammer detector
- Night safe zone
- Community recovery network (Waze-like)

### V3
- Route assistance / SOS
- Maintenance history
- Integrated insurance
- Family plan (up to 3 motorcycles)

## Competition in Argentina

| Company | Problem |
|---|---|
| Mototracker AR | Basic, poor UX, no remote cutoff |
| Copiloto | Car-oriented |
| Tracsat | B2B fleet, no consumer app |

**Gap:** no motorcycle app with good UX + remote engine cutoff in Argentina.

## Methodology

8-phase structured software engineering methodology.
**Rule:** no phase advancement without passing the previous gate.

| # | Phase | Status |
|---|---|---|
| 00 | Pre-sale / Budget | ✅ |
| 01 | Project Kickoff | 🔄 |
| 02 | Requirements | ⬜ |
| 03 | Architecture & Design | ⬜ |
| 04 | Planning | ⬜ |
| 05 | Iterative Development | ⬜ |
| 06 | Testing & QA | ⬜ |
| 07 | Deploy & Launch | ⬜ |
| 08 | Post-launch | ⬜ |

## Next Concrete Steps

1. Buy Concox GT06N for prototype
2. Install Traccar on VPS (DigitalOcean or Hetzner)
3. Connect device and validate REST API + WebSocket
4. Build MVP in React Native

## Session Conventions

- Respect the phase checklist: confirm deliverables before advancing
- Each session: state which phase we're in and which items get completed
- Gates are blockers: no advancement until green
- Document architecture decisions as ADRs from Phase 03 onward
