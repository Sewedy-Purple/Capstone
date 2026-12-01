<div align="center">

https://makerselectronics.com/product/esp32-wrover-e-board-ov2640-camera/
https://pdpc.gov.eg/guidelines

---

**Build something extraordinary. Then prove it works.**
[![License: CERN-OHL-S 2.0](https://img.shields.io/badge/License-CERN--OHL--S%202.0-brightgreen.svg)](LICENSE)
[![Firmware: ESP-IDF v5.3](https://img.shields.io/badge/Firmware-ESP--IDF%20v5.3-blue?logo=espressif)](firmware/)
[![Target: Egypt NTRA + PDPL](https://img.shields.io/badge/Regulatory-Egypt%20NTRA%20%2B%20PDPL-red)](docs/legal/)

**Document 1: B2C Track — Individual Drivers**

- **Target:** Individual ride-hailing drivers (inDrive, Uber)
- **Pain points:** False accusations, unpaid fares, personal safety
- **Channels:** TikTok/Facebook Reels demos, local driver Facebook/WhatsApp/Telegram groups, auto-accessory shops near transit hubs
- **Tactics:** 15-second demo clips; engage drivers in groups by asking about disputes then offering camera as solution; "Founder's Batch" discount (first 20–50 drivers) for testimonials + footage rights; commission deals with accessory shops
- **Goal:** Fast cash flow + real-world proof for later B2B pitch
- **Speed to sale:** Days to weeks
- **Main hurdle:** Upfront cost for driver

**Document 2: B2B Track — Ride-Hailing Companies & Fleets**

---

## Overview
Nexus is an in-vehicle safety and dispute-resolution system for ride-hailing drivers and fleet operators. It combines a low-cost ESP32-CAM hardware module with a mobile application (Java/.apk) and a secure API to provide real-time incident verification, encrypted clip retrieval, and tamper-resistant event logging.

## Problem
Ride-hailing drivers face false accusations, unpaid fares, and personal safety risks. Fleet operators lack affordable, privacy-compliant telemetry to verify incidents and reduce liability. Existing dashcams are expensive, lack API integration, and often violate local privacy regulations.

## Solution
A two-track product:
1.  **B2C (Individual Drivers):** A plug-and-play ESP32-CAM module with a mobile app that lets drivers instantly save encrypted clips during a dispute.
2.  **B2B (Fleets & Enterprises):** An API-driven telemetry platform that flags hard braking, route deviations, and cabin altercations, with encrypted upload to a secure server for Trust & Safety teams.

## Hardware
| Component | Specification | Notes |
|-----------|---------------|-------|
| Microcontroller | ESP32-CAM (AI-Thinker) | Standard OV2640 sensor (JPEG support) |
| Camera | OV2640 (2MP) | **Do not use GC2145 or RHYX variants**; they lack JPEG compression and break standard libraries. |
| Programmer | USB-to-Serial (ESP32-CAM-MB) | Required for flashing; not built into the base board. |
| Alarm | Piezo buzzer | Connected to GPIO; triggers on unauthorized API access. |
| Enclosure | Plastic case (50 EGP) | Carbon fiber cases are not locally available; 3D printing is an alternative. |
| Power | 5V micro-USB | Standard. |

## System Architecture
```
[ESP32-CAM] <--HTTP/JSON--> [Local API Server (Python/Node)] <--HTTPS--> [Nexus Cloud Backend]
       |                               |
       | (MJPEG Stream)                | (PostgreSQL, Redis)
       v                               v
[Android App (Java)] <--REST API--> [Cloud API]
```

- **ESP32 Firmware:** Runs an HTTP server with a PIN-protected endpoint. Streams MJPEG on demand. Beeps on failed PIN attempts.
- **Local API Server:** (Optional, for home/office use) Receives JPEG frames via HTTP POST, transcodes to H.264, and forwards to cloud.
- **Cloud Backend:** Handles user authentication, encrypted storage, clip retrieval, and license management.
- **Android App:** Polls the API for status (green/yellow dot). Forces 12-digit + 2 special character + 2 letter PIN creation. Triggers recording and cloud upload.

## Security Model
- **PIN Requirement:** The app enforces a 16-character PIN (12 digits, 2 special, 2 letters) during device pairing. The ESP32 stores only a hash.
- **API Status Detection:** The app pings the `/status` endpoint every 30 seconds. If the API is closed (previously exposed), a yellow dot appears with a warning. If active, a green dot.
- **Unauthorized Access:** Three failed PIN attempts trigger a 60-second buzzer alarm and a log entry sent to the cloud.

## Compliance & Legal (Egypt)
**Critical:** This section is a summary, not legal advice. Engage an Egyptian lawyer before deployment.

### Personal Data Protection Law (Law 151/2020)
- In-vehicle recording captures personal data (images). **Passenger consent is mandatory.** Driver acceptance of ToS/PDCP does not cover passengers.
- **PDPC License:** Visual surveillance in publicly accessible places requires a license from the Personal Data Protection Center (PDPC). Fee: **1,000 EGP for 3 years** (or 500 EGP annually). Unlicensed operation fines: **500,000 to 5,000,000 EGP**.
- **Visible Notice:** A sticker or LED indicator must inform passengers that recording is active.

### Data Handling
- **Storage:** All footage is encrypted at rest (AES-256) and in transit (TLS 1.3). Retention period: **30 days**, after which automatic deletion occurs unless a legal hold is placed.
- **Enterprise Access:** Enterprise customers **cannot** directly access raw footage. Data is provided only to **law enforcement** upon a formal legal request. Any internal access requires a court order or explicit passenger consent for that specific incident.
- **Face Blurring:** Automatic face blurring is applied to all footage shared with third parties, **except** when a formal legal request overrides it. This is to comply with the data minimization principle.

### Terms of Service (ToS) & Privacy Policy (PDCP) – Key Clauses
1.  **Consent:** By using the Nexus device, the driver agrees to record only with passenger notification. The driver is responsible for obtaining passenger consent where required.
2.  **Data Ownership:** The driver owns the footage. Nexus acts as a data processor. Enterprise customers are data controllers for their fleet data, subject to PDPC regulations.
3.  **Liability:** Nexus is not liable for legal consequences arising from unconsented recording. The driver/fleet must ensure compliance with local laws.
4.  **License:** The PDPC license is held by the fleet operator or the driver (if required). Nexus provides the technical means but does not assume the licensing obligation.

## Business Model

### B2C (Individual Drivers)
- **Channel:** TikTok/Facebook Reels, local driver WhatsApp/Telegram groups, auto-accessory shops.
- **Tactics:** "Founder's Batch" discount for first 50 drivers (testimonials + footage rights). Commission deals with accessory shops.
- **Pricing:**  
  - Basic (Cloud recording, 30-day retention): **480 EGP/month**  
  - Premium (3-month warranty, priority support): **1,240 EGP/3 months** (then 1,130 EGP/month)  
  - Enterprise Lite (Data recovery, heavy encryption): **3,000 EGP** (one-time add-on)
- **Hurdle:** Upfront hardware cost (499–599 EGP). Offer financing or bundle with a 6-month subscription.

### B2B (Fleets & Enterprises)
- **Channel:** LinkedIn (Regional Ops Managers, Head of Trust & Safety), cold email to fleet owners (50+ cars).
- **Pitch:** "Automated Incident Verification" / "AI Safety Telemetry" – reduce liability, automate safety.
- **Pilot:** Free 30-day pilot for 10 vehicles.
- **Pricing:** Custom quote. Includes PDPC license assistance, encrypted storage, and legal-request handling.
- **Hurdle:** Privacy laws, software integration, and the requirement for a PDPC license.

## Pricing Comparison Table
| Tier | Target | Price (EGP) | Features |
|------|--------|-------------|----------|
| Basic | Individual | 480 / month | Cloud recording, 30-day retention, app alerts |
| Premium | Individual | 1,240 / 3 months | Warranty, priority support, 90-day retention |
| Enterprise Lite | Individual / Small fleet | 3,000 one-time | Data recovery, heavy encryption, 1-year retention |
| Fleet | Enterprise | Custom | API integration, PDPC license assistance, legal-request workflow |

## Roadmap
1.  **Phase 1 (Q3 2026):** Finalize ESP32 firmware (PIN, buzzer, MJPEG). Complete Android app MVP.
2.  **Phase 2 (Q4 2026):** Launch B2C "Founder's Batch" in Cairo. Obtain PDPC license for pilot.
3.  **Phase 3 (Q1 2027):** B2B pilot with 2 local fleets. Integrate enterprise API.
4.  **Phase 4 (Q2 2027):** Scale to 1,000 drivers. Add AI flagging (hard braking, route deviation).

## Contributing
Pull requests are welcome. For major changes, open an issue first to discuss.

## License
Proprietary. All rights reserved. Nexus is a product of [Nexus].

---

- **Target:** Uber, inDrive, local fleet owners (50+ cars)
- **Pitch framing:** "Automated Incident Verification" / "AI Safety Telemetry" / "Dispute Resolution Hardware" — never "spy"
- **Value prop:** Reduce liability, automate safety; API integration flagging hard braking, altercations, route deviations with encrypted clip upload to safety teams
- **Channels:** LinkedIn (Regional Ops Managers, Head of Trust & Safety), cold email to fleet managers
- **Tactics:** Free 30-day pilot for 10 vehicles; sell to local fleet owners first (immediate financial incentive) before corporate
- **Speed to sale:** Months
- **Main hurdle:** Privacy laws + software integration

**Shared caveat:** Hardware must include visible recording indicators (blinking LED, window stickers) — consent/notice required by law and company policy.

---

# Report :

Two-track go-to-market: B2C sells drivers via social demos, group outreach, founder discounts, accessory-shop commissions—fast cash, proof. B2B pitches Uber/fleets "incident verification telemetry" via LinkedIn, pilots. Mandatory visible recording indicators for legal consent compliance.


Sources:
https://circuits-elec.com/products/esp-camera-case?utm_source=electronicsegypt&utm_medium=referral&utm_campaign=price_comparison&utm_content=esp32-cam-camera-case&ref=electronicsegypt.com
https://electronicsegypt.com/p/esp32-cam-development-board-with-ov2640-camera
https://mostelectronic.com/shop/arduino-development-boards/esp32-cam-development-board-with-camera/?srsltid=AY6E960ambs5Y44ktoBB5aR8K_1KPrpbvVwILIA0cXttmctXwTqmOlc6
