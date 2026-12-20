# Wireless Communications Study Notes
###### tags: `Wireless Communications`

## :notebook_with_decorative_cover: Personal Information
- Name:彭翔義(PENG,XIANG YI)
- number:M11302231
- Research Direction: O-RAN, 5GC
- Briefly summarize your background and why you want to take this course: I have a background in Department of Electronic Engineering and am currently pursuing a master's degree in Networking. I hope to strengthen my knowledge of wireless communication systems through this course.

📔 Assignment

- **Lab0: Basic wireshark operation and capture**

  - Assignment Information: Lab0
  - Deadline : 12:00, Sep. 28
  - Goal: The goal of Lab 0 is to learn how to use Wireshark to capture and analyze network packets. We will examine protocols such as TCP, DNS, and HTTP.
  - delivery: https://hackmd.io/@oliver-notes/HkNbpvAFfx
  - Peer review : Vote the Top3 (DL: 23:59, Sep. 30)

- **LAB1: Analyzing UE–gNB Connectivity in an OAI 5G SA Network**

  - Assignment Information: Lab1
  - Deadline : 12:00, Sep. 28
  - Goal: To use Wireshark to understand how a UE establishes an RRC connection with an OAI gNB and how NAS messages are transmitted to the 5G Core through NGAP.
  - delivery: https://hackmd.io/@oliver-notes/HJjHwsgcMg
  -  Peer review : Vote the Top3 (DL: 23:59, Sep. 30)
 
- **LAB2 : gNB TDD Traffic Analysis**

  - Assignment Information: Lab2
  - Deadline : 12:00, Nov. 9
  - Goal: In this lab,you will compare three 5-second UDP iperf3 tests. You will learn how TDD slot allocation can affect downlink and uplink performance.
  - delivery: https://hackmd.io/@oliver-notes/BJ9zhID6Gl
  - GitHub: https://github.com/oliver-notes/WC-2026-M11302231-Oliver/blob/main/Lab2/Lab2_report.md
  -  Peer review : Vote the Top3 (DL: 23:59, Nov. 11)
 
* LAB3 : Deploying a 5G Standalone Network Using OpenAirInterface
   * Assignment Information: Lab3
   * Deadline : 12:00, Nov. 16
   * Goal: In this lab, you will deploy OAI CN5G, gNB and nrUE on one Ubuntu machine with RFsimulator, verify the 5G SA connection and end-to-end IP connectivity, measure how ICMP packet size affects RTT, and diagnose and recover from a controlled UE registration failure.
   * delivery: https://hackmd.io/0PN_3UM7SuC1El8lcfR-rA
   * GitHub: https://github.com/oliver-notes/WC-2026-M11302231-Oliver/blob/main/Lab3/Lab3_report.md
   * Peer review : Vote the Top3 (DL: 23:59, Nov. 18)

* LAB4 : Deploying a 5G CU/DU Split Network with OAI
   * Assignment Information: Lab4
   * Deadline : 12:00, Nov. 23
   * Goal: In this lab, you will replace the monolithic gNB from Lab 3 with a split gNB-CU and gNB-DU, capture F1-C (F1AP over SCTP) and F1-U (GTP-U over UDP) in a single PCAP, analyze F1 Setup, RRC/UE Context messages and GTP-U TEIDs, and verify that the UE still reaches the external data network through the split architecture.
   * delivery: https://hackmd.io/ujsWAPr4RgqSA2uW1xEu_Q
   * GitHub: https://github.com/oliver-notes/WC-2026-M11302231-Oliver/blob/main/Lab4/Lab4_report.md
   * Peer review : Vote the Top3 (DL: 23:59, Nov. 25)

* LAB5 : From Initial Access to RRC Connection Setup
   * Assignment Information: Lab5
   * Deadline : 12:00, Nov. 30
   * Goal: In this lab, you will reconstruct the UE initial access procedure from cell search, MIB/SIB1 and four-step Random Access to RRC_CONNECTED using the supplied OAI UE/gNB logs and a Wireshark MAC-NR trace, and draw the corresponding UE–gNB message sequence chart.
   * delivery: https://hackmd.io/16Lfm4lLTHuzq-WrE7PUcA
   * GitHub: https://github.com/oliver-notes/WC-2026-M11302231-Oliver/blob/main/Lab5/Lab5_report.md
   * Peer review : Vote the Top3 (DL: 23:59, Dec. 2)
 
* LAB6 : NTN Initial Access and RRC Connection Setup
  * Assignment Information: Lab6
  * Deadline : 12:00, Dec. 7
  * Goal: In this lab, I use the OAI RFsimulator with a transparent LEO satellite channel to observe how a UE performs synchronization, reads MIB/SIB1/SIB19, completes 4-step Random Access and sets up the RRC connection under long propagation delay and Doppler shift, and compare it with the terrestrial procedure in Lab 5.
  * delivery: https://hackmd.io/E5E7Zk_hR2KXi2KdHVOVAQ
  * GitHub: https://github.com/oliver-notes/WC-2026-M11302231-Oliver/blob/main/Lab6/Lab6_report.md
  * Peer review : Vote the Top3 (DL: 23:59, Dec. 9)
 
* LAB7 : O-RAN Near-RT RIC and xApp
  * Assignment Information: Lab7
  * Deadline : 12:00, Dec. 14
  * Goal: In this lab, I connect the OAI gNB to a FlexRIC Near-RT RIC over E2, attach xApps over E42, subscribe to E2SM-KPM, and compare the live UE-level measurements (throughput and PRB usage) under idle, downlink and uplink iperf3 traffic, showing that the xApp only observes the RAN and sends no control.
  * delivery: https://hackmd.io/@oliver-notes/ry5GW7IeQg
  * GitHub: https://github.com/oliver-notes/WC-2026-M11302231-Oliver/blob/main/Lab7/Lab7_report.md
  * Peer review : Vote the Top3 (DL: 23:59, Dec. 16)

* LAB8 : Channel Models and KPM Observation
  * Assignment Information: Lab8
  * Deadline : 12:00, Dec. 21
  * Goal: In this lab, I enable the OAI rfsimulator AWGN channel model, change the downlink noise at runtime through telnet, and use the KPM xApp to compare a good channel (noise -60 dB) with a bad one (noise -5 dB). The SINR fell from 48.1 dB to 10.1 dB and the throughput fell from about 24.2 to 9.0 Mbps, while PRB utilization changed only from 71% to 58%, showing that PRB utilization alone cannot explain channel quality or throughput.
  * delivery: https://hackmd.io/@oliver-notes/SkmkjUJWQl
  * GitHub: https://github.com/oliver-notes/WC-2026-M11302231-Oliver/blob/main/Lab8/Lab8_report.md
  * Peer review : Vote the Top3 (DL: 23:59, Dec. 23)
