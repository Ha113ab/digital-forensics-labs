# Initial Digital Forensic Assessment: Missing-Person Case (Scenario-Based)

**Focus:** Case assessment — evidence triage, chain of custody, mobile/IoT/health-data analysis, unified timeline building
**Scenario:** A missing-person case built around two simultaneous anomalies at 2:28 a.m. — a front-door camera physically removed and a pacemaker companion app disconnected

> Scenario-based assessment written for training purposes, working from the case facts and simulated/hypothetical data described in the document.

## What I did

I produced the initial digital forensic assessment for a missing-person investigation: a structured plan for what evidence to seize, how to preserve it, which artifacts to prioritize, and how to correlate everything into one defensible timeline. The case turns on a critical 30–60 minute window around 2:28 a.m., when the home's front-door camera went offline at the same time the victim's pacemaker app disconnected from her phone.

## How the assessment is organized

- **Evidence intake and scope** — Prioritized the smartphone (the primary digital crime scene), home router, security system NVR/cloud, personal computer, and — via legal process — the pacemaker manufacturer's cloud servers and iCloud backups.
- **Preservation and chain of custody** — In-situ documentation, Faraday isolation for cellular devices, no shutdown of live devices (volatile data and encryption risk), write-blocked forensic imaging, and an unbroken custody log.
- **Phone and communication analysis** — Pacemaker app data first, then security app logs, communications, location data, and messengers; ransom-message analysis across metadata (sender, timestamps, IPs, device fingerprints) and content (linguistics, payment method, embedded data).
- **Home security and IoT** — Graceful vs. brutal camera-offline determination, router log correlation (unknown MAC addresses, join/leave events, exfiltration traffic), ISP metadata.
- **Pacemaker and health data** — Disconnection reason codes, Bluetooth and accelerometer correlation, and how the victim's age and health make any post-bedtime activity anomalous.
- **Timeline and leads** — A unified timeline across all sources; three priority leads (the ransom-message device, any unknown network device, the disconnection's origin); plus a candid limitations section — the "who" problem, data gaps, timestamp uncertainty, over-interpretation risk.

## Takeaway

Good forensic assessment is mostly discipline: preserve first, prioritize by evidentiary value, correlate across independent sources, and state clearly what the data proves, what it suggests, and what it cannot say.

📄 Full assessment: [document.md](document.md)


**Full document as PDF:** [document.pdf](document.pdf)
