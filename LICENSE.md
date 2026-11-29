# Nexus N1 Supplemental Terms
**Copyright (C) 2025 Nexus. All rights reserved.**

These Supplemental Terms apply to all use of the Nexus N1 hardware, the Nexus mobile application, and the Nexus Cloud API. They are **in addition to** the CERN-OHL-S v2 (for hardware) and any separate End User License Agreement (EULA) for the app. In the event of conflict, the stricter provision governing personal data protection applies.

## 1. Definitions
- **"Device"** : The Nexus N1 ESP32-CAM module and any associated enclosure.
- **"Driver"** : An individual who installs or operates the Device in a vehicle.
- **"Passenger"** : Any person who enters a vehicle equipped with the Device.
- **"Enterprise Customer"** : A fleet operator, ride-hailing company (including Uber), or any entity with 10+ vehicles.
- **"PDPC"** : The Egyptian Personal Data Protection Center.
- **"Personal Data"** : Any data relating to an identified or identifiable natural person, including images and audio.

## 2. General Rules (Apply to All Users)

1.  **License Grant** : The Device hardware design is licensed under CERN-OHL-S v2. The firmware and app are licensed under a separate proprietary EULA. No trademark rights are granted.
2.  **Source Location** : Per CERN-OHL-S v2 §4, any product made from this source must display the Source Location (https://github.com/nexus-eg/nexus-n1) visibly on the external case.
3.  **PDPC Licensing** : The Driver or Enterprise Customer is the **data controller** for footage captured by the Device. You must obtain a visual surveillance license from the PDPC (1,000 EGP / 3 years) before activating recording. Nexus provides technical assistance, not the license itself.
4.  **Passenger Consent** : Recording is **prohibited** unless the Passenger has been explicitly informed and has given consent. A visible LED or sticker indicating active recording must be present and functional. Silent or hidden recording is a breach of these terms and Egyptian Law 151/2020.
5.  **Data Minimization** : Footage must be retained only as long as necessary for the stated purpose (incident verification). Default retention is **30 days**, after which automatic deletion must occur unless a legal hold is placed.
6.  **Breach Notification** : Any personal data breach must be reported to the PDPC within **72 hours** and to affected individuals within **3 working days**.
7.  **Cross-Border Transfer** : Footage may not be transferred outside Egypt without prior PDPC approval and explicit consent from the data subject.
8.  **No Unauthorized Access** : The Device must not be modified to stream footage to any endpoint not explicitly authorized in the Nexus app.
9.  **Security** : The Driver must set a unique PIN (16 characters: 12 digits, 2 special, 2 letters) as enforced by the app. Sharing PINs is prohibited.
10. **Compliance Audit** : Nexus reserves the right to audit compliance with these terms upon reasonable notice. Non-compliance may result in remote disabling of cloud features.
11. **Disclaimer** : Nexus is not liable for legal consequences arising from unconsented recording, failure to obtain PDPC licenses, or misuse of footage. The Driver/Enterprise assumes full liability.
12. **Governing Law** : These terms are governed by the laws of the Arab Republic of Egypt.

## 3. Enterprise Customer Rules (43 Clauses)

Enterprise Customers (including fleet operators and ride-hailing platforms) agree to the following **additional obligations**:

### A. Data Governance & PDPC Compliance (1–10)
1.  **Controller Status** : The Enterprise is the data controller for all footage from its vehicles. Nexus is a data processor.
2.  **PDPC License** : The Enterprise must obtain and maintain a valid visual surveillance license from the PDPC for all operational areas.
3.  **Data Protection Officer (DPO)** : The Enterprise must appoint a DPO registered with the PDPC and notify Nexus of the DPO's contact details.
4.  **Consent Management** : The Enterprise must implement a mechanism to obtain and record Passenger consent **before each trip** where recording is active. Consent logs must be retained for PDPC inspection.
5.  **Notice** : All vehicles must display a clear, visible notice (sticker or LED) stating that recording is active and identifying the Enterprise as the data controller.
6.  **Data Subject Rights** : The Enterprise must respond to Passenger requests for access, rectification, or erasure within the timelines set by the PDPC.
7.  **Retention Policy** : The Enterprise must define and enforce a retention period not exceeding **30 days** unless a specific incident is under investigation.
8.  **Breach Response** : The Enterprise must notify Nexus immediately (within 24 hours) of any suspected data breach, enabling joint PDPC notification within 72 hours.
9.  **Cross-Border Transfer** : The Enterprise may not transfer footage outside Egypt without prior PDPC approval and documented Passenger consent.
10. **Audit Rights** : Nexus may audit the Enterprise's consent logs and data handling practices annually or upon suspicion of non-compliance.

### B. Access Control & Use Restrictions (11–20)
11. **No Unfiltered Access** : The Enterprise **shall not** have direct, unfiltered access to raw footage. Access is mediated by Nexus's API, which applies face-blurring by default.
12. **Legal Request Only** : Unblurred footage may be released only upon a formal written request from Egyptian law enforcement or a court order. The Enterprise must forward such requests to Nexus for processing.
13. **Purpose Limitation** : Footage may be used only for incident verification, insurance claims, or legal defense. Marketing, surveillance of passengers, or behavioral profiling is prohibited.
14. **No Re-identification** : The Enterprise must not attempt to re-identify blurred individuals using external data.
15. **Access Logging** : Every access to footage via the API must be logged (user ID, timestamp, purpose). Logs must be retained for 2 years.
16. **Role-Based Access** : Only authorized Trust & Safety personnel may access footage. The Enterprise must maintain a list of authorized users and update it quarterly.
17. **Training** : All personnel with footage access must complete annual training on Egyptian PDPL and these terms.
18. **Sub-processors** : The Enterprise may not sub-contract footage processing to third parties without prior written approval from Nexus.
19. **Security Incident Reporting** : The Enterprise must report any unauthorized access attempt to Nexus within 4 hours.
20. **Remote Disable** : Nexus may remotely disable the Device if the Enterprise fails to maintain PDPC licensing or breaches these terms.

### C. Fleet Operations & Hardware (21–30)
21. **Vehicle Installation** : Devices must be installed per Nexus specifications. Tampering with the camera angle or lens is prohibited.
22. **Visible Indicators** : The Enterprise must ensure the recording indicator (LED/sticker) is functional and visible to Passengers at all times.
23. **Maintenance** : The Enterprise is responsible for hardware maintenance and must report malfunctions to Nexus within 48 hours.
24. **Firmware Updates** : The Enterprise must apply security firmware updates within 14 days of release.
25. **No Modification** : The Enterprise may not modify the Device firmware to disable consent prompts, encryption, or logging.
26. **Vehicle Transfer** : When a vehicle is sold or transferred, the Enterprise must factory-reset the Device and notify Nexus to deregister it.
27. **Driver Onboarding** : The Enterprise must ensure each Driver has signed an individual acknowledgment of these terms before operating a Device-equipped vehicle.
28. **Driver Monitoring** : The Enterprise may use footage to monitor driver behavior only for safety and incident verification, not for productivity surveillance.
29. **B2B Pricing** : Enterprise pricing is custom and includes PDPC licensing assistance. Minimum commitment is 10 vehicles for 12 months.
30. **Warranty** : Enterprise hardware warranty is 12 months, void if tampering is detected.

### D. Uber-Specific Clauses (31–43)
*These clauses apply specifically to Uber Technologies Inc. and its Egyptian subsidiaries (or any successor entity).*

31. **Dual Consent Architecture** : Uber must integrate Nexus consent prompts into its own passenger app. A trip cannot begin with an active Nexus Device unless the passenger has tapped "I consent to recording" in the Uber app.
32. **Data Isolation** : Uber's access to footage is limited to a **read-only API** that returns blurred clips. Uber may not request raw footage except through a court order served on Nexus.
33. **Incident Escalation Protocol** : Uber must notify Nexus within 2 hours of any incident involving a Nexus-equipped vehicle that results in a police report or injury.
34. **Passenger Notification** : Uber must display a clear notice in its app and on its website that some vehicles may be equipped with Nexus recording devices, and link to Nexus's privacy policy.
35. **No Analytics Use** : Uber may not use Nexus footage for algorithmic training, driver scoring, or any purpose other than incident verification.
36. **Data Retention Alignment** : Uber's internal retention policies for Nexus footage must not exceed the 30-day limit, and Uber must certify deletion quarterly.
37. **PDPC Cooperation** : Uber must cooperate fully with any PDPC investigation related to Nexus-equipped vehicles and provide Nexus with copies of all correspondence.
38. **Liability Cap** : Uber's liability for breaches of these terms is capped at the total fees paid to Nexus in the preceding 6 months.
39. **Audit Frequency** : Nexus may audit Uber's compliance **twice per year** (instead of annually).
40. **Source Location Display** : Uber must ensure the Source Location (CERN-OHL-S §4) is visible on the external case of every Nexus Device it deploys.
41. **Regulatory Changes** : If Egyptian law changes to require additional consent or licensing, Uber must implement the new requirements within 30 days of the law's effective date.
42. **Termination for Cause** : Nexus may terminate Uber's access immediately if Uber fails to obtain or maintain its PDPC license, or if Uber is found to have accessed unblurred footage without a court order.
43. **Survival** : Clauses 31–42 survive termination of the Enterprise agreement for a period of 3 years.

## 4. Acceptance
By installing, activating, or using the Nexus N1 Device or Nexus Cloud API, you acknowledge that you have read, understood, and agree to be bound by these Supplemental Terms, the CERN-OHL-S v2, and applicable Egyptian law. If you do not agree, do not use the Device.

---
