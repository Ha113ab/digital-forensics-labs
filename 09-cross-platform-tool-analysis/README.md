# Cross-Platform Forensic Tool Analysis

**Focus:** Tool coverage matrix — Windows vs. macOS vs. mobile (iOS/Android) across six forensic functions, with gap analysis
**Tools surveyed:** FTK Imager, EnCase, X-Ways, Autopsy/Sleuth Kit, KAPE, Volatility, Cellebrite UFED, Magnet AXIOM, mac_apt, iLEAPP/ALEAPP, and more

## What I did

I mapped the forensic tool landscape across three platforms — Windows, macOS, and mobile (iOS/Android) — for six core functions: imaging and acquisition, file analysis and viewing, memory (RAM) analysis, registry/plist analysis, internet history and email, and system artifact extraction. For each cell of the matrix I identified the standard tools, then wrote a gap analysis with concrete remediation for every function.

## Biggest gaps I found

1. **Mobile device forensics** — Acquisition depends on physical access and expensive commercial tools (Cellebrite, Magnet); free/open-source mobile acquisition is limited and often requires jailbreaking or rooting. Memory forensics on modern, non-jailbroken phones is effectively blocked by sandboxing.
2. **Cloud data acquisition** — Artifacts increasingly live in cloud services and apps, and obtaining them often requires a separate legal process, whatever platform the device runs.
3. **Cross-platform knowledge** — The tools exist; the gap is analysts knowing which artifacts matter on each OS and how to interpret proprietary structures like macOS plists, iOS manifest.db, and SQLite app databases.
4. **Live-system acquisition** — Capturing the full state of a running, encrypted system (macOS T2/M-series, Windows BitLocker) remains difficult; first responders must capture RAM before shutdown.

## Remediation approach

A tiered model: train analysts on free logical-acquisition tools for basic mobile work, maintain a commercial tool subscription and partner-agency relationships for advanced extractions, run continuous cross-platform artifact training (monthly deep-dive sessions), and strengthen first-responder checklists for live and encrypted systems.

## Takeaway

No single tool covers a modern investigation. Competence means knowing the matrix — which tool, on which platform, for which artifact — and being honest about where the coverage ends.

📄 Full matrix and gap analysis: [document.md](document.md)


**Full document as PDF:** [document.pdf](document.pdf)
