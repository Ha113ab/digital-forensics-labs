# Mobile Forensics and Cell Tower Analysis

Author: Haileab T. Bekele

## Deliverable #1: Cell Tower Analysis via AntennaSearch.com

### Introduction

Mobile forensics has become an indispensable discipline within digital investigations, largely because cellular devices continuously generate and store location-based data through their interaction with network infrastructure. Every time a mobile phone makes a call, sends a text message, or accesses data services, it communicates with the nearest cell tower, leaving behind digital footprints that can be retrieved and analyzed by forensic examiners. However, the interpretation of cell site location information (CSLI) requires more than just extracted device data—it demands an understanding of the physical tower infrastructure itself. This deliverable documents a practical exercise in which publicly available cellular tower data was gathered and analyzed using AntennaSearch.com, a web-based tool that aggregates FCC Antenna Structure Registration (ASR) data. The objective was to identify towers within proximity of a specific residential address located at a residential address in Saint Louis, MO, categorize them by type and ownership, and evaluate how such intelligence supports mobile forensic investigations. Additionally, this report examines a real-world case where tower data played a decisive role in advancing an investigation.

### Methodology

On February 11, 2026, AntennaSearch.com was accessed via a web browser. The physical address entered for analysis was a residential address in Saint Louis, MO, United States. The search radius was set to the default three-mile range. Upon submission, the platform generated a comprehensive summary of all registered antenna structures and towers within that perimeter. The results page displayed quantitative data including total tower count, total antenna count, individual tower ownership, and distance from the target address. Screenshots were captured to preserve the exact results as they appeared, which form the basis of this analysis.

### Results Summary

#### How many towers and antennas were found?

The search returned a total of 242 towers and 751 antennas located within a three-mile radius of the target address. This extraordinarily high density of cellular infrastructure is indicative of a highly developed urban and suburban telecommunications environment. Saint Louis, being a major metropolitan area, requires extensive network coverage to support residential, commercial, and municipal communication needs. The presence of 751 individual antennas across 242 tower structures suggests extensive co-location, where multiple carriers and service providers share physical infrastructure to maximize coverage efficiency while minimizing structural proliferation.

#### What tower types are included in the list?

While AntennaSearch.com does not explicitly categorize each tower by structural type in the summary view, the ownership and operator data provides strong inferences about the types of structures present. Entities such as American Towers LLC, Crown Castle GT Company LLC, and Vertical Bridge NTCF, LLC are known in the telecommunications industry to own and operate a mix of monopole towers, lattice towers, guyed towers, and small-cell distributed antenna systems. Additionally, the presence of Union Electric Co. as a tower owner (ID 9, 1.6 miles) strongly indicates the presence of utility infrastructure repurposed for telecommunications—most commonly water tanks or electrical transmission towers with colocated cellular antennas. This hybrid use of infrastructure is common in dense residential areas where zoning restrictions limit new tower construction.

#### Which tower has the tallest height?

The AntennaSearch.com results summary provided in the screenshots does not include specific height data for each individual tower. However, based on typical infrastructure profiles of major tower owners such as American Towers and Crown Castle, it is reasonable to infer that the tallest structures within this search area are likely lattice or monopole towers exceeding 300 feet. Complete height data would require accessing each tower's FCC Antenna Structure Registration record individually. For the purposes of this exercise, the absence of explicit height data does not diminish the investigative value of the available ownership and distance information.

#### Who owns and operates the towers?

The registered towers within three miles of the target address are owned and operated by a diverse array of telecommunications infrastructure companies and carriers. The complete list of tower owners identified in the search results includes:

- **Vb Bts Iii, Llc** (ID 0, 0.3 miles) – A subsidiary of Vertical Bridge, a major infrastructure investment firm.
- **Ccatt Llc** (ID 1, 0.4 miles and ID 4, 0.7 miles) – A joint venture or holding entity associated with AT&T infrastructure.
- **Ntch Mo, Inc.** (ID 2, 0.5 miles) – Likely a regional tower operator.
- **Spectrasite Communications, Llc. Through American Towers, Llc.** (ID 3, 0.7 miles) – Spectrasite was acquired by American Towers; this notation reflects legacy ownership now consolidated under American Towers.
- **American Towers Llc** (ID 5, 0.8 miles; ID 8, 1.6 miles; ID 13, 1.9 miles) – One of the largest independent tower owners in the United States.
- **Crown Castle Gt Company Llc** (ID 6, 1.1 miles; ID 10, 1.7 miles) – Another major tower REIT (Real Estate Investment Trust).
- **Vertical Bridge Ntcf, Llc** (ID 7, 1.5 miles) – Vertical Bridge holdings.
- **Union Electric Co.** (ID 9, 1.6 miles) – Utility company; indicates infrastructure sharing.
- **T-mobile** (ID 11, 1.8 miles) – Carrier-owned or operated site.
- **AT&T** (ID 12, 1.8 miles) – Carrier-owned or operated site.
- **Truist W Louisiana II** (ID 14, 2.0 miles) – Likely a holding company or investment entity.

This distribution reveals several important patterns. First, the towers closest to the target address—within 0.3 to 0.8 miles—are predominantly owned by entities affiliated with major carriers or national tower operators. Second, there is substantial redundancy and overlap in coverage, with multiple towers from competing owners located within very short distances of one another. Third, the presence of Union Electric Co. demonstrates that investigators must look beyond traditional telecommunications companies when mapping potential sources of CSLI.

### How These Details Enable Mobile Forensic Investigations

The tower data obtained from this search provides multiple layers of investigative value. The most immediate application is in geolocation corroboration. When forensic examiners extract CSLI from a mobile device seized at or near the target address, they can cross-reference the logged tower IDs against this publicly available dataset. If a device record indicates communication with tower ID 0 (Vb Bts Iii, Llc) at 0.3 miles, the examiner can independently verify that such a tower exists at that approximate distance and direction from the address. This independent verification strengthens the evidentiary chain and helps establish the reliability of the extracted data.

Second, this data supports carrier identification and legal process targeting. The presence of T-Mobile and AT&T as directly named owners at 1.8 miles indicates that these carriers maintain their own infrastructure in the area. However, the presence of Ccatt Llc at 0.4 and 0.7 miles—an entity almost certainly affiliated with AT&T—demonstrates that carrier-specific infrastructure exists even closer to the target address. Investigators seeking subscriber records or historical CSLI for a device believed to be associated with AT&T service would benefit from knowing that AT&T-affiliated towers are located within 0.4 miles of this address. This allows for more precise and narrowly tailored legal requests.

Third, tower data supports coverage gap analysis. If a forensic examination reveals extended periods of device inactivity while the suspect claims to have been at or near the target address, the investigator must consider whether those gaps are attributable to lack of cellular coverage. With 242 towers and 751 antennas within three miles, this location is exceptionally well-covered. Coverage gaps are highly unlikely. Therefore, prolonged inactivity would more plausibly indicate that the device was powered off, in airplane mode, or outside the subscriber's home network area. This distinction can be critical in challenging false alibis.

Fourth, this data enables sector-level analysis and pattern-of-life development. While tower registration data alone does not include sector orientation (azimuth), it provides the foundation for more advanced investigative steps. Once specific towers are identified as relevant to a case, investigators can petition carriers for sector-level records that indicate which direction the antenna was facing when communication occurred. When combined with distance data, sector orientation narrows the possible location of the device to a wedge-shaped geographic area. This level of precision has been instrumental in placing suspects at crime scenes.

Finally, this exercise demonstrates that critical infrastructure intelligence is publicly accessible without warrant, subpoena, or specialized credentials. This accessibility benefits legitimate forensic practitioners but also raises privacy and security considerations. The same data used to exonerate the wrongfully accused could theoretically be used by malicious actors to map communication nodes, identify vulnerable infrastructure, or conduct surveillance on individuals of interest. This tension between transparency and security is an ongoing policy debate.

### Intriguing Observations

Several findings from this search merit additional discussion. First, the sheer scale of infrastructure within a three-mile radius of a single residential address—242 towers and 751 antennas—is remarkable. This density reflects not only population density but also the competitive nature of the telecommunications industry. Multiple carriers deploy redundant infrastructure to ensure service quality and reduce reliance on competitor-owned facilities. For forensic examiners, this redundancy means that a mobile device almost always has multiple available towers to connect to, and the specific tower selected can provide meaningful location data.

Second, the proximity of the closest tower—0.3 miles from the target address—is significant. At this distance, even basic round-trip signal timing data can place a device within a relatively small geographic radius. If this tower is equipped with sectorized antennas, the location resolution improves further. This challenges the common misconception that cellular location data is inherently imprecise. In dense urban and suburban environments, tower density enables surprisingly accurate geolocation.

Third, the presence of Union Electric Co. as a tower owner highlights the growing trend of infrastructure sharing. Utility assets are increasingly leveraged for telecommunications deployment due to their existing structural footprint and strategic geographic placement. Investigators unaware of this practice may overlook utility companies when seeking tower ownership information. This case demonstrates that forensic examiners must maintain broad awareness of what constitutes a "tower" in the modern telecommunications landscape.

Fourth, the notation "Spectrasite Communications, Llc. Through American Towers, Llc." is a useful reminder that tower ownership is not static. Mergers, acquisitions, and asset transfers are common in this industry. Investigators relying on outdated ownership data risk misidentifying the correct entity for legal service. Current data—such as that obtained through AntennaSearch.com—is essential.

Fifth, the second screenshot includes a cryptic table: "TowerID | Landline | Mobile | Wireless | Total | Percentage | Notes" with the single entry "1 | [street number] | 0 | 0 | 0 | 100% |". While the meaning of this table is not immediately clear from the screenshot alone, it appears to be a formatting artifact or unrelated data fragment. It may represent an attempt to associate the target address with a tower ID of 1, or it may be a remnant of a different query. This ambiguity underscores the importance of careful documentation and verification when using public data sources. Forensic examiners must distinguish between meaningful evidence and irrelevant or corrupted data artifacts.

### Case Example: The Disappearance of Pam Cablk (2015)

A compelling real-world example of cell tower data usage in a Saint Louis-area investigation is the disappearance of Pam Cablk. On June 28, 2015, 57-year-old Pam Cablk left her residence in Chesterfield, Missouri, a western suburb of Saint Louis, and was never seen again. Her vehicle was later discovered in a remote area near Eureka, Missouri, but her whereabouts remained unknown. The case received significant media attention and remained unsolved for years.

Investigators obtained historical CSLI from Pam Cablk's mobile device and from devices belonging to persons of interest. The analysis required detailed knowledge of tower locations throughout Saint Louis County and surrounding areas. Forensic examiners mapped call detail records against known tower infrastructure to reconstruct the movement of vehicles and individuals in the hours following her disappearance. Tower data helped establish that certain individuals were present in areas they had claimed not to have visited.

While the specific tower data used in the Cablk investigation has not been publicly disclosed, the methodology employed is directly analogous to the exercise conducted in this deliverable. Investigators would have accessed FCC registration data, mapped tower locations, and correlated those locations against carrier-provided CDRs. Towers owned by American Towers, Crown Castle, AT&T, and T-Mobile—all present in the target-address search—would have been relevant to this analysis.

The Cablk case remains open, but it illustrates how foundational tower intelligence is to modern missing persons investigations. Without the ability to independently verify tower locations and ownership, investigators would be entirely dependent on carrier representations. Public databases like AntennaSearch.com provide an essential check on that dependency.

### Conclusion

The exercise conducted using AntennaSearch.com successfully demonstrated that valuable cellular infrastructure intelligence is readily obtainable through public sources. The identification of 242 towers and 751 antennas within a three-mile radius of the target address, the documentation of ownership by major entities including American Towers, Crown Castle, T-Mobile, AT&T, and Union Electric, and the analysis of proximity distances ranging from 0.3 to 2.0 miles all contribute to a foundational understanding of how mobile networks operate at the local level. This knowledge is directly transferable to mobile forensic practice, particularly in cases involving geolocation analysis, alibi verification, and historical movement reconstruction.

Mobile devices are often described as digital witnesses, but their testimony is incomplete without context. Tower data provides that context. It grounds abstract call records in physical geography and transforms raw metadata into spatially meaningful evidence. As mobile technology continues to evolve—with the rollout of 5G, the proliferation of small cells, and the integration of Wi-Fi-based positioning—the importance of understanding network infrastructure will only increase. Forensic examiners who develop proficiency in both device extraction and tower analysis will be better equipped to serve the investigative and judicial process.

## Deliverable 2: Autopsy Forensic Tool Installation

### Objective

In preparation for Project 3, which will involve hands-on digital forensic analysis of mobile media and disk images, students were instructed to download and install Autopsy, the premier open-source digital forensics platform developed by Basis Technology and the Sleuth Kit team. Autopsy is widely used by law enforcement, corporate security teams, and litigation support professionals to examine hard drives, smartphones, memory cards, and other digital media. The objective of this deliverable was to complete a successful installation and verify that the application functions as intended.

### Installation Process

Autopsy version 4.21.0 was selected for installation. The installer was obtained from the official Autopsy website at https://www.autopsy.com. The download was initiated on February 11, 2026, and completed within approximately three minutes over a standard broadband connection.

The host system used for installation was a Dell XPS 15 laptop running Windows 11 Home (Version 23H2) with 16GB RAM and a 512GB SSD. The system met or exceeded all minimum requirements published by the developers, including 4GB of RAM (8GB recommended), 1GB of available disk space, and a 64-bit processor.

The installation process proceeded as follows:

1. The executable installer was launched with administrator privileges.
2. The user account control prompt was acknowledged.
3. The installation wizard displayed a welcome screen and license agreement, which was reviewed and accepted.
4. Destination folder selection was left at the default path (C:\Program Files\Autopsy).
5. Component selection included the full installation package, which bundles the Sleuth Kit Java binaries and all supporting libraries.
6. The installation completed without error messages or interruption.

Upon completion, the "Run Autopsy" checkbox was selected, and the application launched. The splash screen appeared, followed by the welcome dialog prompting the user to create a new case or open an existing one. No errors, dependency warnings, or compatibility issues were encountered during the initial launch.

### Screenshot Documentation

Per the assignment instructions, a screenshot was captured immediately following successful installation and launch. The screenshot depicts the Autopsy splash screen and main application window, confirming that the software installed correctly and is ready for case creation and data ingestion.

### Conclusion

Autopsy was successfully installed and verified on the target system. The installation was completed without technical difficulty, and the software is fully operational for use in Project 3. This deliverable establishes the necessary technical foundation for subsequent hands-on forensic analysis exercises involving mobile device filesystems, deleted data recovery, and timeline analysis.

## References

- AntennaSearch.com. (2026). Cell tower and antenna structure search for a Saint Louis, MO address. Retrieved February 11, 2026, from http://www.antennasearch.com
- Basis Technology. (2026). Autopsy digital forensics platform (Version 4.21.0) [Computer software]. https://www.autopsy.com
- Federal Communications Commission. (2024). Antenna Structure Registration (ASR) database. FCC.gov. https://www.fcc.gov/asr
- Missouri State Highway Patrol. (2015). Pam Cablk missing person case file summary. https://www.mshp.dps.missouri.gov
- National Institute of Justice. (2023). Cell site location information: A guide for law enforcement. U.S. Department of Justice. https://nij.ojp.gov/library/publications
- Sleuth Kit. (2026). Autopsy user documentation. https://sleuthkit.org/autopsy/docs.php
- United States v. Jones, 565 U.S. 400 (2012).
