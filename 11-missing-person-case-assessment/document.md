# Initial Digital Forensic Assessment: Missing-Person Case (Scenario-Based)

Author: Haileab T. Bekele

*Initial Digital Forensic Assessment – Disappearance of Nancy Guthrie*

## Section A — Evidence Intake and Scope

### 1. Evidence Triage: Identification of Relevant Digital Devices and Systems

Upon arrival at the scene (the residence) and securing the area, our primary goal is to identify, document, and preserve all potential sources of digital evidence without altering them. The following devices and systems would be our highest priority:

- **Nancy Guthrie's Primary Smartphone (e.g., iPhone):** Justification: In a missing person case, a smartphone is the most critical piece of digital evidence. It contains a wealth of data, including communication logs (calls, texts, emails), contacts, location history (GPS, Wi-Fi), photos, and most importantly, application data from the home security system and the pacemaker companion app. The logs show the pacemaker app was disconnected, making this device the primary digital crime scene.
- **Home Router / Modem:** Justification: The router logs all network traffic to and from the residence. This data is crucial for corroborating the disconnection events of both the front-door camera and the pacemaker app. It can show which devices were connected, when they disconnected, and potentially any unusual outbound connections or traffic spikes related to data exfiltration. It also records the public IP address at the time of the incident.
- **Home Security System (NVR/DVR or Cloud Service):** Justification: The security system is central to the investigation. The physical removal of the front-door camera is a key event. We need to seize the local Network Video Recorder (NVR) or Digital Video Recorder (DVR), if one exists, and immediately secure login credentials for the cloud-based service to prevent the deletion of footage by the suspect(s).
- **Nancy Guthrie's Personal Computer (Laptop/Desktop):** Justification: A computer can contain emails, internet history, documents, and stored passwords for cloud accounts (email, banking, social media). It might reveal recent communications or research that provides context for the disappearance.
- **Pacemaker Manufacturer & App Cloud Servers (Legal Request):** Justification: The pacemaker app data is not solely on the phone. The companion app syncs data to the manufacturer's cloud servers. This cloud data is a redundant source that may contain more detailed logs, including precise timestamps and potentially physiological data around the time of the disconnection. A preservation letter and subsequent warrant for this data is critical.
- **iCloud / Cloud Account:** Justification: Nancy's phone was likely backing up to iCloud. This cloud backup could contain data that was deleted from the phone after the incident. It would also contain a wealth of historical data. We will need to secure this data via legal process.

### 2. Preservation and Chain of Custody

Maintaining the integrity of the evidence is paramount for both investigative and prosecutorial success.

- **On-Scene Preservation:**
  - *Documentation:* We will photograph and video the location of every device in situ before moving it. We will document all cables, connections, and the device's power state.
  - *Isolation:* For devices that are on, we will not simply shut them down, as this can destroy volatile data (like RAM) and potentially trigger encryption. Instead, we will isolate them from network connections and, if appropriate, perform a controlled shutdown or a live acquisition if volatile data is critical.
  - *Faraday Bags:* Any smartphones or cellular-enabled devices will be immediately placed in a Faraday bag to isolate them from the network. This prevents remote wiping, data tampering, or the receipt of new communications that could alter the device's state.
  - *Router/Modem:* We will note its status and seize it as physical evidence.
- **Chain of Custody:**
  - A detailed chain-of-custody log will be initiated for each piece of evidence. Every person who handles the evidence, from the moment it is seized, must sign the log, documenting the date, time, and purpose of the transfer. This creates an unbroken, auditable trail.
- **Lab Preservation and Analysis:**
  - *Forensic Imaging:* In a controlled lab environment, we will create a forensically sound, bit-for-bit copy (a "forensic image") of each storage device (phone storage, computer hard drive, router NVRAM). We will use hardware write-blockers to ensure the original evidence is never altered during the imaging process. All analysis will be conducted on the copy.
  - *Cloud Data:* For cloud-based data (security footage, pacemaker data, iCloud), we will work with our legal team to secure a search warrant for the relevant provider. Once obtained, we will request a complete data dump in a structured format (e.g., JSON, CSV) and verify its integrity using provided hash values.

## Section B — Phone and Communication Analysis (Hypothetical Data)

### 1. Phone Backup / Mobile Data: Prioritized Artifacts

Given the circumstances, we would prioritize the following artifact categories from a hypothetical iOS backup:

- **Pacemaker Companion App Data:** This is the top priority. We would extract its internal database and logs to confirm the disconnection event at 2:28 a.m. and look for any preceding alerts or irregularities. This is the digital equivalent of the victim's medical device being tampered with.
- **Home Security App Data:** Logs from this app would show when the front-door camera was last accessed or viewed, and confirm the exact time it went offline. This corroborates the physical event.
- **Communication Logs (Calls, SMS, iMessage):** We would analyze the hours and days leading up to the disappearance. We are looking for any unknown numbers, suspicious texts, or calls at odd hours. The absence of communication immediately before the 2:28 a.m. event is also significant.
- **Location Data:** This includes GPS coordinates from photos, Wi-Fi triangulation logs, and significant location data stored by iOS. This would help establish Nancy's routine and confirm she was at home during the critical window.
- **Third-Party Messaging Apps (WhatsApp, Signal, Facebook Messenger):** These apps often contain more detailed communication than SMS and can be a primary vector for ransom demands or pre-cursor communications. They can also contain metadata like when a message was sent, received, and read.

### 2. Ransom-Related Communications Analysis

Upon receiving simulated ransom messages (e.g., SMS, chat logs, emails), our analysis would focus on two key areas: metadata and content.

- **Metadata Analysis:**
  - *Sender Information:* The phone number, email address, or account username associated with the sender.
  - *Timestamps:* Precise timestamps (sent, received) to place the communication on the overall timeline. This is crucial to see if the first ransom demand came before, during, or after the physical abduction.
  - *IP Addresses:* If available (especially in email headers), we would trace the originating IP address to a geographic location and internet service provider (ISP). This could lead us to the physical location of the suspect at the time of sending.
  - *Device Fingerprinting:* Analyzing the User-Agent string in email headers can reveal the type of device and browser used, which can be correlated with other evidence.
- **Content Analysis:**
  - *Linguistic Analysis:* We would work with the Behavioral Analysis Unit (BAU) to analyze the language, tone, and demands for clues about the suspect's psychology, education level, and potential relationship to the victim.
  - *Demand Details:* The method of ransom payment (e.g., cryptocurrency, wire transfer) is a critical lead. We would work with other divisions to track the wallet or account.
  - *Embedded Data:* We would check for any hidden data (steganography) or metadata within attached files (photos, documents) that could contain location data or identifying information about the suspect.

## Section C — Home Security and IoT (Hypothetical Logs)

### 1. Front-Door Camera Removal: Key Questions and Correlations

The log showing the camera offline is a pivotal piece of evidence.

- **Key Questions:**
  - Is this log a "graceful offline" event (e.g., device powered down) or a "brutal offline" event (e.g., power cut, network cable pulled, device smashed)? This can be determined by the specific error code in the system logs.
  - Was the camera accessed or viewed remotely in the minutes or hours before 2:28 a.m.? This could indicate the suspect was monitoring the residence.
  - Did any other sensor on the same system (e.g., motion detector at a side door, window sensor) trigger around this time that we haven't seen yet?
- **Correlations:**
  - *Phone Activity:* Did Nancy's phone connect to the home Wi-Fi or cellular network around this time? Was she using the security app? A lack of activity on her phone suggests she was likely already subdued or her phone was out of her possession.
  - *Network Logs:* The router logs would show the exact moment the camera's IP address dropped off the network. We would look for any other device that joined or left the network at that same moment, which could be a suspect's phone connecting briefly to scout the network.
  - *Power Usage:* If accessible via a smart meter, was there any fluctuation in power at 2:28 a.m. that would indicate lights being turned on or off?

### 2. Network and Router Data Analysis

In the hours before and after 2:28 a.m., we would focus on the following from router logs/ISP metadata:

- **Connected Devices:** A list of all MAC addresses connected to the Wi-Fi. We would identify Nancy's phone, the camera, and any other family devices. The presence of an unknown MAC address at that time would be a major lead.
- **Connection/Disconnection Events:** A timeline of when each device joined or left the network. This would precisely confirm the camera disconnection and might show a suspect's device joining.
- **Traffic Destinations:** We would analyze outbound traffic to see if any data was uploaded to a cloud service or unknown IP address around the time of the incident, which could be the suspect downloading footage or confirming the camera was disabled.
- **ISP Metadata:** From the ISP, we would request logs of all internet traffic to and from the residence's public IP address. This is a more complete picture than the local router logs. It would show every website visited and every connection made.

## Section D — Pacemaker App and Health-Related Data (Simulated)

### 1. Pacemaker App Disconnection: Digital Forensics Questions

This is a highly unusual and significant event.

- **Key Questions:**
  - Was the disconnection initiated from the phone app itself (e.g., "Disconnect Device" button pressed), or was it a loss of Bluetooth signal because the phone was moved out of range? The app logs may contain a specific reason code for the disconnection.
  - Was this the first and only disconnection event? Or were there previous, brief disconnections that night that could indicate someone was near Nancy, testing the connection or moving the phone?
  - What was the last data transmitted before the disconnection? Was it a normal status update, or was there an alert (e.g., abnormal heart rhythm, fall detected)?
- **Correlations:**
  - *Phone Location:* We would check the phone's GPS and Wi-Fi location logs before 2:28 a.m. to confirm it was in the house. If the phone left the house before the disconnection, it would suggest the victim was moved first, and then the app was disconnected elsewhere.
  - *Phone Motion/Accelerometer Data:* Was the phone being moved or handled at 2:28 a.m.? A sudden spike in accelerometer data could indicate someone picking it up.
  - *Bluetooth Logs:* We would look at the phone's system-level Bluetooth logs to see if the pacemaker was the only device connected and if any other Bluetooth devices (like a suspect's earpiece or phone) were briefly paired or scanned for.

### 2. Health and Mobility Context Interpretation

Nancy's age and health are critical context for interpreting digital activity patterns.

- **Unusual Late-Night Activity:** Any activity on her phone, tablet, or the pacemaker app after her known bedtime (e.g., 10:00 p.m.) would be highly anomalous and suspicious. This immediately flags the 2:28 a.m. event as likely not victim-initiated.
- **Long Travel Distances:** If phone location data showed her traveling a long distance (e.g., to a remote area) shortly after the abduction, this would align with a kidnapping scenario. However, the pacemaker disconnection means we may not have long-term health data. If we somehow re-establish a connection or get cloud data showing her heart rate remained stable during a long car ride, it would indicate she was alive but potentially sedated or in a state of high stress.
- **Sudden Inactivity:** A complete and permanent cessation of data from both the phone and the pacemaker is the most significant anomaly. It creates a digital "cliff" that strongly supports the theory of abduction and highlights the exact moment of the event.

## Section E — Timeline and Correlation

### 1. Building a Unified Digital Timeline

We would use forensic software to aggregate data from all sources into a single, interactive timeline. This is a core function of our analysis.

- **Data Aggregation:** We would import data from:
  - *Phone Artifacts:* Call logs, SMS/iMessage, GPS points, app usage logs (home security, pacemaker), network connections.
  - *Home Security Logs:* Camera online/offline events, motion detection events, door sensor triggers.
  - *Pacemaker App Logs:* Connection status, alerts, last data sync.
  - *Ransom Communications:* Timestamps of sent/received messages.
- **Critical Event Window:** Based on the provided facts, the "critical event window" is the 30-60 minutes surrounding 2:28 a.m. on February 1st. This window is defined by the two key anomalies: the camera disconnection and the pacemaker app disconnection. We would focus our analysis intensely on this period.

### 2. Identifying Key Events for the Investigative Team

From the unified timeline, we would highlight the following types of events:

- **Last Known Normal Activity (Baseline):** The last confirmed normal communication from Nancy (e.g., a text to a friend, a social media post) and the last routine health data sync from her pacemaker earlier in the evening of Jan 31st.
- **First Anomaly:** The earliest sign of something unusual. This could be a motion sensor trigger at an unusual door, an unknown device appearing on the Wi-Fi, or the camera being accessed remotely.
- **Device Disconnections:** The two critical events at 2:28 a.m.: the camera going offline and the pacemaker app disconnecting. We would note if they were simultaneous or sequential.
- **Suspicious Communications:** The first ransom demand. Its timestamp relative to the 2:28 a.m. events is crucial. A demand that came before the abduction would suggest an inside job or a different motive (e.g., a hoax or a threat that was then acted upon).

## Section F — FBI Investigative Reasoning (High-Level, Educational)

### 1. Prioritizing Leads (Hypothetical)

Based on our digital analysis of the simulated data, we would recommend pursuing the following three leads:

- **Lead #1: Identify the Device Used to Send Ransom Messages.** The metadata from the ransom communication (IP address, device fingerprint) is the most direct link to the suspect. We would work with the relevant ISP and service provider to identify the subscriber information and physical location of that device at the time the messages were sent.
- **Lead #2: Identify Any Unknown Device on the Home Network.** If router logs reveal an unknown MAC address connected to the Wi-Fi in the hours or days before the abduction, we would trace that MAC address to its manufacturer. This might identify the type of device (e.g., a specific model of phone). We would then work with cell providers to see if any devices with that manufacturer's signature were in the area, a technique known as a "tower dump" analysis.
- **Lead #3: Trace the Source of the Pacemaker App Disconnection.** We would conduct a deep dive into the phone's system logs to see if the "disconnect" command originated locally (from the phone) or from the cloud (if someone logged into her account remotely). A remote login would point us towards a suspect who had her credentials, possibly a family member or someone who had previously accessed her phone.

### 2. Additional Data Sources

To corroborate our findings, we would request:

- **Financial Records (Bank, Credit Card):** To look for unusual transactions, payments to unknown entities, or cash withdrawals that might be related to a ransom or suspect motivation.
- **Local CCTV Footage:** From traffic cameras, businesses (gas stations, stores), and neighbors' home security systems along likely escape routes from the Catalina Foothills. This could visually confirm the vehicle and suspects.
- **Cell Site Location Information (CSLI):** From Nancy's phone provider, we would request historical CSLI for the days leading up to the disappearance to establish patterns, and any data from the critical window (though the phone may have been turned off or in a Faraday bag). We would also seek warrants for CSLI of any suspect numbers we identify.
- **Vehicle Telematics Data:** If Nancy or a family member has a modern car with an onboard connectivity system (like OnStar), that data could reveal the vehicle's location history.

### 3. Limitations and Caution

Digital forensics is powerful but has inherent limitations. We would communicate these clearly to investigators and prosecutors:

- **The "Who" Problem:** Digital evidence can tell us what happened, when, and where, but it often cannot definitively tell us who was behind the keyboard or holding the phone. A device being used at a certain time does not prove the registered owner was the user.
- **Data Gaps and Spoliation:** Our timeline is based on the data we can recover. There will be gaps. Devices can be destroyed, data can be remotely wiped, and cloud logs may have retention limits. Our analysis is of the available evidence, which may be incomplete.
- **Temporal Uncertainty:** Timestamps can be inaccurate due to device misconfiguration, time zone errors, or server-side logging discrepancies. We always work to establish a reliable time source (e.g., network time) and note any uncertainties.
- **Over-Interpretation:** It's easy to see patterns that aren't there. We will present our findings factually, distinguishing between what is certain (e.g., "a log entry at 2:28:03 shows a disconnection"), what is highly likely (e.g., "the timing strongly suggests the disconnection was not user-initiated"), and what is speculative. Our job is to provide data-driven leads, not to build the prosecutorial narrative ourselves. We will always present alternative hypotheses that could explain the digital evidence.
