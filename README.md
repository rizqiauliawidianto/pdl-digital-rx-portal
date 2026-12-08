# Premium Dental Lab - Digital Rx & Clinical Operations Portal

Interactive digital prescription and case-triage prototype engineered specifically for **Premium Dental Lab Pty Ltd** (T20C Ripley Town Centre, 20 Main Street, Ripley, QLD 4306, Australia; ABN 93 645 982 501).

## Live Links

- **Interactive Portal:** https://rizqiauliawidianto.github.io/pdl-digital-rx-portal/
- **90-Second Executive Walkthrough Video:** https://rizqiauliawidianto.github.io/pdl-digital-rx-portal/demo-video.html

## Operational Bottlenecks Addressed

1. **17 Static Downloadable PDFs (2021-2025):** Replaces printable Crown & Bridge, Surgical Guide, and Full-Arch AOX PDFs with structured digital intake and validation.
2. **Anterior High-Strength Zirconia & SLA Guardrails:** Enforces the Crown & Bridge order rule ("High Strength Zirconia is not suitable for anterior teeth and supports Stain and Glaze finish only") and flags Crown & Bridge (< 10 working days) or Full-Arch AOX (< 15 working days) rush cases automatically before scan intake.
3. **Disconnected Scan vs Lab Card Routing:** Pairs intraoral scanner channels (`Dentsply Sirona Connect`, `3Shape Communicate`, `iTero`, `Medit Link`, `Direct STL`) with the 32-tooth Australian FDI chart, 3-zone VITA shade selector, CBCT/photo upload readiness checklist, and direct routing to `cases@premiumdentallab.com.au` and `implants@premiumdentallab.com.au`.

## Capabilities Included

- **Lab Case Queue & Live Ticket Inspector:** Global search (`Rx#`, `Patient ID`, clinician, practice, scanner), scope/rush filters, empty-filter recovery, 5-stage production progression (`Scan Received` -> `CAD Design` -> `Milling / Layering` -> `QC Check` -> `Ready for Dispatch`), Lab JSON payload copy, and CSV export.
- **Crown & Bridge Digital Rx:** Australian FDI 32-tooth selector (`18-11 | 21-28`, `48-41 | 31-38`), conditional implant abutment controls, live anterior Zirconia guardrail, interactive 3-zone shade preview, and 10-working-day QLD SLA validation.
- **Surgical Guide & Full-Arch AOX Intake:** 10-day vs 3-week AOX SLA check, FP1/FP3 framework configuration, 4-asset clinical upload checklist (`CBCT`, `Intra Oral Scan`, `Maximum Smile Photo`, `Bite Photos`), and Queensland clinician consent gate.

## Built By

**Rizqi Aulia Widianto** - Product & Workflow Engineering  
Portfolio: https://rizqiauliawidianto.github.io/
