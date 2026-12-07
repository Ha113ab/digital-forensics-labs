# Fraudulent Hardware in Digital Investigations: ATM Skimming and Incident Response

**Focus:** Fraudulent hardware — ATM/POS skimmers, evidence preservation, incident response
**Sources:** U.S. Secret Service skimming guidance · Casey, *Digital Evidence and Computer Crime*

## What I did

I analyzed how fraudulent hardware — specifically ATM and point-of-sale skimming devices — is investigated from a digital forensics and incident response perspective. Skimmers secretly capture card data and PINs, often hidden inside the machine itself, so they can compromise large numbers of customers before anyone notices. I worked through the full response: how the device is contained and preserved, what the forensic examination looks for, and what the client should do next.

## Investigation approach

1. **Contain and preserve** — Take the affected ATM or POS device offline to stop further data loss, then photograph, document, and secure it to maintain the chain of custody.
2. **Examine the hardware** — Remove the skimming device carefully and analyze it in a controlled forensic setting: firmware, memory components, and any wireless capability used to exfiltrate data.
3. **Scope the compromise** — Review system and transaction logs to establish how long the device was active and estimate how many customers were affected.
4. **Advise the client** — Notify financial partners and law enforcement immediately, inform impacted customers, and increase monitoring for fraudulent transactions; report to regulators where required.
5. **Harden against recurrence** — Recommend tamper-resistant, encrypted card readers, routine physical inspections, intrusion detection, and employee training, since staff are often the first to spot tampering.

## Takeaway

Fraudulent hardware incidents sit at the intersection of physical and digital evidence. A structured approach — technical forensic analysis combined with legal and procedural discipline — is what determines the true scope of a compromise and whether the evidence holds up afterward.

📄 Full write-up: [document.md](document.md)


**Full document as PDF:** [document.pdf](document.pdf)
