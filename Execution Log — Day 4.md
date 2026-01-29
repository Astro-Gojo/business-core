# Business-Core – Day 4 Log
Date: 2026-01-29
Focus: Technical Skills → Market Value Mapping
Goal: Tie embedded/systems/AI-augmented hardware skills to real ₹ value in Indian job market

## 1. How embedded/system skills translate into ₹12–24 LPA roles

Market reality (2025–2026 data from AmbitionBox, Glassdoor, forums):
- Freshers (0–1 yoe): ₹4–9 LPA avg (~₹6–7.5 LPA). Top-tier (Qualcomm, TI, Bosch) → ₹8–15 LPA CTC for strong profiles.
- 1–3 yoe: ₹8–18 LPA common; ₹12–20 LPA realistic with specialization.
- 3–5 yoe: ₹15–30+ LPA in product/semicon companies.
- ₹12–24 LPA unlocks via:
  - Location: Bangalore / Hyderabad / Pune (20–40% premium)
  - Company type: Product/semicon (Qualcomm, TI, Bosch, Intel, NXP, Mediatek) >> service (TCS/Infy ₹4–12 LPA)
  - Skill premium: Hardware-software co-design, low-power AI/edge inference, RTOS, power optimization, real-time constraints
- Brutal truth: Average ECE freshers land ₹5–8 LPA. ₹12+ LPA requires standout projects + internships + systems depth (not just coding).

## 2. Roles that value system design over just coding

High-value roles (systems thinking = ownership + higher pay bands):
- Embedded Systems Engineer / Firmware Engineer
- Embedded Software Engineer (Low-Power / RTOS / Edge AI)
- System Software Engineer / Platform Engineer
- Embedded AI / ML Engineer (on-device inference)
- Hardware-Software Co-Design Engineer / SoC Software Roles
- Firmware Developer (industrial/automotive/IoT)

Why they pay more: Interviews heavy on "design under constraints" → power, latency, reliability, cost trade-offs.  
Companies: Qualcomm, Texas Instruments, Bosch, Intel, NXP, Mediatek, Samsung embedded teams.

## 3. How companies evaluate “system thinking” in interviews

Typical flow in product/semicon interviews (₹12+ LPA roles):
- System design questions (open-ended, high weight):
  - "Design battery-powered IoT device with real-time AI inference: <5W avg, <100ms latency"
  - Power modes vs performance trade-offs
  - Interrupt handling, memory hierarchy, protocol optimization (SPI/I2C/UART)
  - RTOS vs bare-metal choice
  - OTA firmware update, secure boot, field error handling
  - Energy profiling, thermal management
- What differentiates:
  - First-principles breakdown of constraints
  - Clear trade-off reasoning ("chose X because Y dominates")
  - Hardware reality awareness (peripheral quirks, thermal throttling)
- Brutal truth: Many candidates jump straight to code → fail. Top companies use ambiguous design questions to test how you think under real constraints.

## 4. Early portfolio signals that show business + engineering alignment

GitHub as "living brain" — signals recruiters love:
- Projects with explicit value prop (JTBD style):
  - Example: "Low-power AI anomaly detector on STM32 → 30% battery reduction in industrial monitoring"
  - Include metrics: before/after power draw, latency, accuracy
- Hardware-aware evidence: Real boards (STM32/ESP32/RPi Pico), power logs, constraint notes
- MVP mindset: Iteration commits with dates/logs > polished code
- README business hooks:
  - "Problem → Solution → Measured value (e.g., reduces cloud cost by X)"
  - "Why it matters" section linking to market need (edge IoT, automotive, etc.)
- Extras that stand out:
  - Short write-ups: "Why bare-metal over RTOS in this case"
  - User/peer feedback logs
  - Any open-source driver/optimization contribution

These scream: "I build things that create value, not just compile."

## Frameworks / Mental Models reinforced today
- Market value ladder: Systems + hardware-aware + AI/edge → premium roles & pay (₹12–24 LPA path)
- Role filter: System design ownership > isolated coding
- Interview reality: Constraints-first thinking wins
- Portfolio filter: Quantified value + iteration logs > perfection

Status: Tech → money mapping done. Logged. No fantasy. Just reality.