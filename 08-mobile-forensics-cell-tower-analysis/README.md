# Mobile Forensics and Cell Tower Analysis

**Tools:** AntennaSearch.com (FCC Antenna Structure Registration data) · Autopsy 4.21.0 / The Sleuth Kit
**Focus:** Cell site location information (CSLI), tower infrastructure analysis, forensic tool setup

## What I did

I worked through the infrastructure side of mobile forensics: before interpreting cell site location information from a device, an examiner has to understand the physical towers that generated it. Using AntennaSearch.com, which aggregates FCC Antenna Structure Registration data, I mapped and analyzed the cellular infrastructure within a three-mile radius of a target address in Saint Louis, MO — then installed and verified Autopsy, the open-source forensic platform, as the analysis workstation for hands-on device work.

## Key findings from the tower analysis

- **242 towers and 751 antennas** sit within three miles of the target address — extensive co-location, with multiple carriers sharing structures.
- The closest tower is **0.3 miles** away; at that density, tower data can place a device within a surprisingly small area, especially combined with sector (azimuth) data from the carrier.
- Owners include American Tower, Crown Castle, Vertical Bridge, AT&T-affiliated entities (Ccatt LLC at 0.4 miles), T-Mobile — and Union Electric Co., a reminder that utility infrastructure is routinely repurposed for antennas and is easy to overlook.
- Ownership records change with mergers and acquisitions (e.g., Spectrasite "through American Towers"), so current data matters when serving legal process on the right entity.

## Investigative value

Tower data supports geolocation corroboration (cross-checking extracted CSLI against independently verified towers), carrier identification for narrowly tailored legal requests, coverage-gap analysis that can challenge false alibis, and sector-level pattern-of-life development. I also examined a real Saint Louis-area missing-person case (Pam Cablk, 2015) where exactly this methodology — mapping call detail records against tower infrastructure — reconstructed movements of persons of interest.

## Takeaway

Mobile devices are digital witnesses, but their testimony is incomplete without context. Tower data grounds abstract call records in physical geography and turns raw metadata into spatially meaningful evidence.

📄 Full report: [document.md](document.md)


**Full document as PDF:** [document.pdf](document.pdf)
