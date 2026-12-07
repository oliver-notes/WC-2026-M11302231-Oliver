---
title: 'Lab 6: NTN Initial Access and RRC Connection Setup (Student Guide)'

---

# Lab 6: NTN Initial Access and RRC Connection Setup (Student Guide)

## 1. Lab Objectives

In this lab, you will use the OAI RFsimulator to create a transparent LEO satellite channel and observe how a UE performs synchronization, reads system information, completes Random Access, and establishes an RRC connection in an NTN environment with long propagation delay and Doppler shift.

This lab ends when `RRCSetupComplete` and `RRC_CONNECTED` are observed. Later procedures such as NAS Registration, PDU Session establishment, and user-plane traffic are outside the scope of this lab.

The main procedure is:

```text
Load the LEO satellite channel model
→ Cell search / initial synchronization
→ MIB / SIB1 / SIB19
→ Msg1 PRACH
→ Msg2 RAR
→ Msg3 RRCSetupRequest
→ Msg4 RRCSetup
→ RRCSetupComplete
→ RRC_CONNECTED
```

## 2. Files Produced in This Lab

You will start the gNB, T-tracer recorder, and NR UE and produce the following files from the same experiment run:

| File | Purpose |
|---|---|
| `Lab6-NTN-ue.log` | Observe initial synchronization, SIB19, satellite delay, Doppler, Random Access, and the RRC state. |
| `Lab6-NTN-gnb.log` | Cross-check the gNB, LEO channel model, and RFsimulator state when necessary. |
| `Lab6-NTN-macnr.pcap` | Use Wireshark to inspect MIB, SIB1, SIB19, RAR, and RRC messages. |

Complete the data collection and confirm that RRC Setup succeeded before analyzing your log and PCAP files.

## 3. Prerequisites

Before starting the lab, confirm that:

1. The OAI gNB and NR UE have been built.
2. All commands below are executed from the `openairinterface5g` root directory.

This lab does not analyze Core procedures. The Core is started only to allow the normal SA UE procedure to run reliably.
## 4. Start the NTN System and Collect Data

### 4.1 Create the output directory

```bash
cd openairinterface5g
mkdir -p lab6-artifacts
```

Use three terminals and start the components in this order:

```text
Terminal A: gNB
Terminal B: T-tracer recorder
Terminal C: NR UE
```

### 4.2 Terminal A: Start the NTN gNB

From the `openairinterface5g` root directory, run:

```bash
sudo -E env RFSIMULATOR=server stdbuf -oL -eL \
  ./cmake_targets/ran_build/build/nr-softmodem \
  -O ci-scripts/conf_files/gnb.sa.band254.u0.25prb.rfsim.ntn-leo.conf \
  --rfsim \
  --gNBs.[0].plmn_list.[0].mcc 208 \
  --gNBs.[0].plmn_list.[0].mnc 95 \
  --gNBs.[0].tracking_area_code 40960 \
  --gNBs.[0].amf_ip_address.[0].ipv4 192.168.70.133 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NG_AMF 192.168.70.129 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NGU 192.168.70.129 \
  --T_stdout 2 \
  2>&1 | tee lab6-artifacts/Lab6-NTN-gnb.log
```

When the following message appears, leave this terminal running and continue to the next step:

```text
T tracer: waiting for connection on 0.0.0.0:2021
```

### 4.3 Terminal B: Start the T-tracer recorder

Open another terminal, enter the `openairinterface5g` root directory, and run:

```bash
./cmake_targets/ran_build/build/common/utils/T/tracer/record \
  -d common/utils/T/T_messages.txt \
  -o lab6-artifacts/Lab6-NTN.raw \
  -on WIRESHARK
```

After the recorder connects, the gNB will continue starting. Wait until Terminal A displays:

```text
Running as server waiting opposite rfsimulators to connect
```

### 4.4 Terminal C: Start the NTN NR UE

In a third terminal, enter the `openairinterface5g` root directory and run:

```bash
sudo -E stdbuf -oL -eL \
  ./cmake_targets/ran_build/build/nr-uesoftmodem \
  -O targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf \
  --band 254 \
  -C 2488400000 \
  --CO -873500000 \
  -r 25 \
  --numerology 0 \
  --ssb 60 \
  --rfsim \
  --rfsimulator.[0].serveraddr 127.0.0.1 \
  --rfsimulator.[0].prop_delay 20 \
  --rfsimulator.[0].options chanmod \
  --time-sync-I 0.1 \
  --ntn-initial-time-drift -46 \
  --initial-fo 57340 \
  --cont-fo-comp 2 \
  2>&1 | tee lab6-artifacts/Lab6-NTN-ue.log
```

Do not omit `prop_delay` or `chanmod`. The UE must load the LEO channel model that matches the gNB so that it can decode the PBCH under the simulated delay and Doppler conditions.

### 4.5 Confirm the RRC Setup result

Run the following command in a fourth terminal, or after stopping the UE:

```bash
grep -nE \
'SAT_LEO|propagation delay|Doppler|Initial sync successful|SIB1 decoded|SIB19|4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```

At minimum, you must find the following evidence:

```text
Initial sync successful
Found SIB19
4-Step RA procedure succeeded
Received NR_RRCSetup
State = NR_RRC_CONNECTED
Generating RRCSetupComplete
```

### 4.6 Stop the components

When data collection is complete, press `Ctrl+C` in each terminal in this order:

1. NR UE
2. T-tracer recorder
3. gNB

### 4.7 Convert the T-tracer raw file to PCAP

From the `openairinterface5g` root directory, run:

```bash
./cmake_targets/ran_build/build/common/utils/T/tracer/macpdu2wireshark \
  -d common/utils/T/T_messages.txt \
  -i lab6-artifacts/Lab6-NTN.raw \
  -no-bind \
  -to-file lab6-artifacts/Lab6-NTN-macnr.pcap
```

Check the generated files:

```bash
ls -lh lab6-artifacts/Lab6-NTN*
```

At minimum, the following files should exist:

```text
Lab6-NTN-gnb.log
Lab6-NTN-ue.log
Lab6-NTN.raw
Lab6-NTN-macnr.pcap
```

## 5. Submission Format

Use the log and PCAP files generated by your own experiment for every step. Each screenshot must show enough context to identify the relevant log line, Wireshark frame, or expanded field. Add a brief explanation below each screenshot. You do not need to draw boxes or arrows on the screenshots.

## 6. Task 1: LEO Channel and Initial Synchronization — 15 points

This task uses the UE log to confirm that the UE loaded the LEO satellite channel model and completed initial synchronization in the presence of delay and Doppler shift. These are internal RFsimulator and UE PHY states and cannot be proven using only the MAC-NR PCAP.

### Step 1: Find the LEO channel and synchronization evidence

From the `openairinterface5g` root directory, run:

```bash
grep -nE \
'SAT_LEO_TRANS|propagation delay|Downlink delay|Initial sync successful' \
lab6-artifacts/Lab6-NTN-ue.log | head -n 10
```

Your screenshot must include:

- `SAT_LEO_TRANS`
- Satellite orbit height
- `propagation delay`
- The first `Downlink delay` and `Doppler shift SAT->UE`
- `Initial sync successful` and the PCI

![image](https://hackmd.io/_uploads/H1eRCJ61Xg.png)


Record the values from your log:

```text
Satellite orbit height = 600 km
Configured propagation delay = 20 ms
Observed downlink delay = 18.885 ms
Observed DL Doppler shift = 57.341 kHz
PCI = 0
```

Submit the screenshot and briefly answer:

1. What do `propagation delay` and the first `Downlink delay` represent? Why might their values not be exactly the same?
    * `propagation delay` is the delay configured in the simulator (a fixed reference value), while `Downlink delay` is the actual SAT→UE delay calculated from the satellite's current position. They differ because the satellite keeps moving, so the distance and the delay changes over time.
3. Which line proves that the UE successfully found and synchronized with the cell?
    * `Initial sync successful`, PCI: 0\` (UE log line 99): the UE detected the SSB, decoded PBCH and synchronized with the cell despite the LEO delay and Doppler.


Scoring: complete log screenshot, 3 points; five correct values, 5 points; two reasonable explanations, 7 points.

## 7. Task 2: NR and NTN System Information — 20 points

### Step 1: Find MIB and SIB1 — 8 points

Open your `Lab6-NTN-macnr.pcap` in Wireshark and enter this display filter:

```wireshark
nr-rrc.mib_element || nr-rrc.systemInformationBlockType1_element
```

Select one MIB packet and one SIB1 packet. Expand the following fields:

```text
MIB:
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-BCH-Message
→ mib

SIB1:
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-DL-SCH-Message
→ systemInformationBlockType1
```
![Find MIB](https://hackmd.io/_uploads/SJdymeTyQg.png)
![Find SIB1](https://hackmd.io/_uploads/Bydymg6kQx.png)

Submit one screenshot for MIB and one for SIB1, then record:

```text
MIB frame number = 3
MIB transport channel = BCH
SIB1 frame number = 4
SIB1 transport channel = DL-SCH
SIB1 trackingAreaCode = 00a000
```

Briefly answer below the screenshots:

1. Why do MIB and SIB1 appear repeatedly in the PCAP instead of only once?
    * MIB and SIB1 are system information broadcast periodically by the gNB. The gNB does not know when a UE will enter the cell, so it keeps broadcasting them. In the PCAP, MIB (frames 3, 5, …) and SIB1 (frames 4, 6, …) repeat alternately.
3. Even in an NTN experiment, why must the UE obtain MIB and SIB1 before continuing the access procedure?
    * MIB provides the SFN, subcarrier spacing and the location of SIB1 (CORESET#0). SIB1 provides the PLMN, TAC, cell selection criteria, RACH configuration and the scheduling of other SIBs. The NTN-specific SIB19 can only be found through SIB1's scheduling. NTN only adds SIB19, so without MIB/SIB1 the UE can neither find SIB19 nor start PRACH.

Scoring: two correctly expanded screenshots, 3 points; five correct fields, 2 points; two reasonable explanations, 3 points.

### Step 2: Find SIB19 — 12 points

First enter the following Wireshark display filter:

```wireshark
nr-rrc
```

Press `Cmd + F` on macOS or `Ctrl + F` on Windows/Linux. Select `Packet details` and `String`, then search for:

```text
sib19
```

Expand the following path:

```text
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-DL-SCH-Message
→ systemInformation
→ sib-TypeAndInfo
→ sib19-v1700
→ ntn-Config-r17
```
![image](https://hackmd.io/_uploads/r142rxpyXe.png)

Your screenshot must show the SIB19 hierarchy and the main fields under `ntn-Config-r17`. Record:

```text
SIB19 frame number = 18
Transport channel = DL-SCH
ntn-UlSyncValidityDuration-r17 = s5
cellSpecificKoffset-r17 = 40
ta-Common-r17 = 4627000
ta-CommonDrift-r17 = -230000
ephemerisInfo-r17 type = positionVelocity-r17
```

Next, confirm from the UE log that the UE received SIB19 and calculated NTN compensation:

```bash
grep -n -m1 'Found SIB19' \
  lab6-artifacts/Lab6-NTN-ue.log

grep -n -m1 'timing_advance_ntn:' \
  lab6-artifacts/Lab6-NTN-ue.log | fold -w 110
```
![image](https://hackmd.io/_uploads/B1_EDl6yml.png)


Submit one Wireshark screenshot and one UE log screenshot, then briefly answer:

1. Compared with MIB and SIB1, what additional type of information does SIB19 provide?
    * SIB19 provides NTN-specific information about the satellite link: satellite ephemeris (position and velocity), common TA and its drift, K\_offset, and the UL sync validity duration. MIB/SIB1 only describe the cell itself.
3. Why does an NTN UE need timing/drift and satellite position/velocity information?
    * The satellite is far away and keeps moving, so the round-trip delay is long (~37 ms) and changes continuously. The UE must pre-compensate its uplink timing before PRACH, otherwise the gNB cannot receive it. In my log, `total_ta_ms` decreases from 37.64 to 36.98 ms (lines 112–319), showing the UE keeps updating the compensation.
5. Does Wireshark's `cellSpecificKoffset-r17` correspond to `k_offset` in the UE log? What does this comparison prove?
    * Yes. `cellSpecificKoffset-r17 = 40` in Wireshark matches `k_offset = 40 ms (40 slots)` in UE log line 112 (numerology 0, 1 slot = 1 ms). This proves the UE decoded SIB19 and applied its NTN parameters instead of using a default value.


Scoring: SIB19 Wireshark screenshot, 2 points; UE log screenshot, 2 points; seven correct fields, 4 points; three reasonable explanations, 4 points.

## 8. Task 3: Random Access — 20 points

### Step 1: Find Msg1 PRACH — 10 points

First, locate PRACH transmissions in the UE log:

```bash
grep -nE 'PRACH' \
  lab6-artifacts/Lab6-NTN-ue.log
```

The UE may transmit PRACH more than once if the first access attempt is not completed. Record the `frame.slot` and `preambleIndex` of each actual transmission in the log, then identify the final transmission that matches the gNB tracer and RAR:

![image](https://hackmd.io/_uploads/HJJYvhMgXg.png)
![image](https://hackmd.io/_uploads/H1Ef0xa1ml.png)

```text
Number of PRACH transmissions in UE log = 47
Successful-chain PRACH frame.slot = 437.4
Successful-chain preambleIndex = 15
```

In Wireshark, clear the display filter. Press `Cmd + F` or `Ctrl + F`, select `Packet details` and `String`, and search for:

```text
RACH Preamble chosen
```
![image](https://hackmd.io/_uploads/B1MWWZaJQl.png)

Record:

```text
PRACH tracer frame number = 42037
RAPID = 15
RACH Attempt Number = 0
```

Submit one UE log screenshot and one Wireshark screenshot, then briefly answer:

1. Which `preambleIndex` in the UE log matches the `RAPID` in the gNB tracer? What does this comparison indicate?
    * The `preambleIndex = 15` at UE log line 322 (frame.slot 437.4, the last PRACH before `4-Step RA procedure succeeded` at line 329) matches `RAPID = 15` in tracer frame 42037. This indicates the gNB detected exactly the preamble the UE sent in its successful RA attempt.
3. If the UE log contains multiple PRACH transmissions but the gNB tracer shows only one RAPID, can you conclude that the other PRACH transmissions were never sent? Why or why not?
    * No. The UE log proves the other PRACHs were transmitted, while the gNB tracer only records the preambles the gNB detected. The gNB may have missed them, or the UE did not receive a matching RAR within its window and retried with a new preamble. The tracer also shows `attempt=0` even though the UE had retried 47 times, showing the gNB cannot see the UE's retries.


Scoring: two screenshots, 4 points; six correct fields, 3 points; two reasonable explanations, 3 points.

### Step 2: Find Msg2 RAR — 10 points

In Wireshark, press `Cmd + F` or `Ctrl + F`. Select `Packet details` and `String`, then search for:

```text
MAC-NR RAR
```

If it is not found, search for `RAPID` and select the packet decoded as `MAC-NR RAR`. Expand the RAR and record:

![image](https://hackmd.io/_uploads/BJ7FbW6JXx.png)

```text
RAR frame number = 42039
RA-RNTI = 63
RAPID = 15
Timing Advance = 16
Temporary C-RNTI = 3513
```

Submit one screenshot with the RAR fields expanded, then briefly answer:

1. Does the RAR `RAPID` match the `preambleIndex` from the successful chain in Step 1? What does this indicate?
    * Yes. RAPID = 15 in RAR frame 42039 matches preambleIndex = 15 (UE log line 322). This indicates the RAR answers this UE's successful preamble.
3. What is the purpose of the `Temporary C-RNTI` assigned by the gNB in the RAR? In which later RRC message should the same RNTI appear again?
    * It identifies the UE before contention resolution, and the UE uses it (with the RAR UL grant) to send Msg3. The same RNTI 3513 appears again in Msg3 RRCSetupRequest (frame 42045) and Msg4 RRCSetup (frame 42046).



Scoring: RAR screenshot, 3 points; five correct fields, 4 points; two reasonable explanations, 3 points.

## 9. Task 4: RRC Connection Setup — 20 points

### Step 1: Find Msg3 RRCSetupRequest — 5 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetupRequest_element
```

Select the result and expand:

```text
MAC-NR UL-SCH
→ Context
→ NR Radio Resource Control (RRC) protocol
→ UL-CCCH-Message
→ rrcSetupRequest
```

Submit one screenshot with `RRCSetupRequest` expanded and record:

![image](https://hackmd.io/_uploads/SJDDM-Ty7e.png)

```text
RRCSetupRequest frame number = 42045
Context RNTI = 3513
ue-Identity type = randomValue
establishmentCause = mo-Signalling
```

Briefly answer below the screenshot:

1. Does the `Context RNTI` match the RAR `Temporary C-RNTI` from Task 3, Step 2? What does this comparison indicate?
    * Yes. Context RNTI 0x0db9 (3513) matches the RAR Temporary C-RNTI, so Msg1 → Msg2 → Msg3 belong to the same RA chain.
3. Can the RRC connection be considered complete when only `RRCSetupRequest` has been observed? Why or why not?
    * No. It is only a request sent before contention resolution. The connection is complete only after Msg4 (RRCSetup) and RRCSetupComplete.

Scoring: screenshot, 2 points; four correct fields, 1 point; two reasonable explanations, 2 points.

### Step 2: Find Msg4 RRCSetup — 6 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetup_element
```

Select the result and expand:

```text
MAC-NR DL-SCH
→ Context
→ NR Radio Resource Control (RRC) protocol
→ DL-CCCH-Message
→ rrcSetup
→ radioBearerConfig
```

Your screenshot must show `Contention Resolution`, `Context RNTI`, `rrc-TransactionIdentifier`, and `srb-ToAddModList`. Record:

![image](https://hackmd.io/_uploads/SJhchZpy7x.png)

```text
RRCSetup frame number = 42046
Context RNTI = 0x0db9 (3513)
rrc-TransactionIdentifier = 1
Contention Resolution present = Yes
SRB identity = 1
```

Briefly answer below the screenshot:

1. Is this message sent from the UE to the gNB or from the gNB to the UE? What role does it play in the four-step Random Access/RRC Setup procedure?
    * gNB → UE (downlink). It is Msg4: it resolves contention and starts the RRC connection.
3. `Contention Resolution` and `RRCSetup` appear in the same downlink message, which also contains SRB1 and `masterCellGroup`. What is the gNB completing or configuring here?
    * Contention Resolution echoes the UE's Msg3 identity (`1a f4 15 e5 3f 06`), so the UE knows it won and the Temp C-RNTI becomes its C-RNTI. RRCSetup also adds SRB1 and gives the dedicated MAC/PHY configuration (masterCellGroup).

Scoring: screenshot, 2 points; five correct fields, 1 point; two reasonable explanations, 3 points.

### Step 3: Find RRCSetupComplete — 5 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetupComplete_element
```

Select the result and expand:

```text
MAC-NR UL-SCH
→ Context
→ RLC-NR
→ PDCP-NR
→ NR Radio Resource Control (RRC) protocol
→ UL-DCCH-Message
→ rrcSetupComplete
```

Your screenshot must show `UL-SCH`, `Context RNTI`, the PDCP uplink/SRB1 context, `rrcSetupComplete`, and the transaction ID. Record:

```text
RRCSetupComplete frame number = N/A
Context RNTI = N/A
rrc-TransactionIdentifier = N/A
selectedPLMN-Identity = N/A
```

* No `rrcSetupComplete` was found in the PCAP. The UE generated it (UE log line 335), but the gNB never received it: it kept getting NACK for Msg4 and declared RA failed (gNB log line 1435). See Troubleshooting.

![image](https://hackmd.io/_uploads/B17KROXx7x.png)

Trouble Environment

| Item | Value |
|---|---|
| OAI RAN | v2.4.0 (commit `91e7070`, as specified in Lab 3) |
| OS / CPU | Ubuntu 24.04, 8 cores |


Briefly answer below the screenshot:

1. Do this packet's RNTI and transaction ID match the earlier RAR and RRCSetup? What does this prove?
    * Cannot be verified from the PCAP. It should carry RNTI 3513 and transaction ID 1 to match the RRCSetup.
3. Which procedure is completed by `RRCSetupComplete`? Even if it carries a `dedicatedNAS-Message`, can you conclude that 5GC Registration is complete?
    * It completes RRC Connection Setup. The NAS message inside is only the start of registration, so 5GC Registration is not complete.

Scoring: screenshot, 2 points; four correct fields, 1 point; two reasonable explanations, 2 points.

### Step 4: Confirm the RRC state — 4 points

Run:

```bash
grep -nE \
'4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```
![image](https://hackmd.io/_uploads/ry2yE2Gx7l.png)

Submit one UE log screenshot containing all four lines and record their line numbers:

```text
4-Step RA procedure succeeded = line 329
Received NR_RRCSetup = line 330
State = NR_RRC_CONNECTED = line 332
Generating RRCSetupComplete = line 335
```

Briefly answer below the screenshot:

1. Why is `4-Step RA procedure succeeded` alone insufficient to prove that RRC Connection Setup is complete?
    * RA success (line 329) only means contention resolution passed at the MAC level. RRC Connection Setup also requires RRCSetup to be applied (line 330) and RRCSetupComplete to reach the gNB. In my run the UE generated it (line 335), but the gNB never received it.
3. What does `State = NR_RRC_CONNECTED` prove? Does it also prove that 5GC Registration and PDU Session establishment are complete?
    * It proves the UE applied RRCSetup and considers itself connected (line 332). It does not prove the gNB agrees — the gNB declared RA failed (gNB log line 1435) — and it does not prove 5GC Registration or PDU Session establishment, which happen later through NAS.

Scoring: screenshot, 1 point; four correct line numbers, 1 point; two reasonable explanations, 2 points.

## 10. Task 5: The Complete NTN Procedure, Compared With Terrestrial NR — 25 points

Tasks 1 to 4 asked you to locate individual pieces of evidence. This task asks you to assemble them into one picture, and then to decide what NTN actually changed.

### Step 1: Draw the NTN initial access MSC — 10 points

Using the evidence collected in Tasks 1 to 4, draw a Message Sequence Chart between `UE` and `gNB`. Use the same two-lifeline format you used in Lab 5. Include the following events in the correct order and with the correct arrow direction:

1. LEO channel, propagation delay, and Doppler shift
2. Cell Search / Initial Synchronization
3. MIB, SIB1, and SIB19
4. Msg1 PRACH
5. Msg2 RAR
6. Msg3 RRCSetupRequest
7. Msg4 RRCSetup / Contention Resolution
8. RRCSetupComplete
9. `NR_RRC_CONNECTED`

Label every message with the evidence you recorded for it: a UE log line number or a Wireshark frame number. You may draw by hand or use Mermaid, draw.io, or another tool.

![image](https://hackmd.io/_uploads/rySPKu7eQl.png)

Scoring: correct order, 4 points; correct arrow directions and UE/gNB roles, 3 points; evidence labelled on every message, 3 points.

### Step 2: Compare against the terrestrial procedure — 10 points

The chart below is the terrestrial initial access procedure you analyzed in Lab 5, on the band 78 rfsim setup used there. Use it as the reference for this step, together with your own Lab 5 work.

```mermaid
sequenceDiagram
    participant UE
    participant gNB
    Note over UE: Cell Search / Initial Synchronization
    gNB-->>UE: MIB / SIB1 broadcast
    UE->>gNB: Msg1 PRACH
    gNB-->>UE: Msg2 RAR (Temporary C-RNTI, Timing Advance)
    UE->>gNB: Msg3 RRCSetupRequest
    gNB-->>UE: Msg4 RRCSetup + Contention Resolution
    UE->>gNB: RRCSetupComplete
    Note over UE: State = RRC_CONNECTED
```

Place your Lab 6 chart next to this one and complete the table below. For every row, state what each lab shows, mark whether the two are the same or different, and name the evidence in your own Lab 6 data that supports your answer.

| Item | Lab 5 (terrestrial) | Lab 6 (NTN LEO) | Same or different | Your Lab 6 evidence |
|---|---|---|---|---|
| Message sequence and message names | MIB/SIB1 → Msg1–4 → RRCSetupComplete | Same names and order | Same | Frames 42037 / 42039 / 42045 / 42046 |
| System information the UE must read | MIB + SIB1 | MIB + SIB1 + SIB19 | Different | SIB19 frame 18, UE log 109 |
| Timing relationship between Msg2 and Msg3 | Normal UL scheduling delay | Extra K_offset = 40 slots | Different | SIB19 cellSpecificKoffset-r17 = 40, UE log 112 |
| Number of Msg1 transmissions | 1 | 47 | Different | `grep -c 'placing PRACH'` = 47; successful one at UE log 322 |
| Source of the timing advance | Fully from the RAR | UE pre-compensates ~37.6 ms from SIB19; RAR only corrects a small residual (TA = 16) | Different | UE log 112, frame 42039 |
| Final RRC state | RRC_CONNECTED (RRCSetupComplete at frame 498) | UE: RRC_CONNECTED; gNB: RA failed, no RRCSetupComplete | Different | UE log 332, gNB log 1435 |

Scoring: six rows completed and correct, 6 points; evidence named for every row, 4 points.

### Step 3: Separate protocol differences from parameter differences — 5 points

Answer briefly below your table:

1. Which rows of your table are differences in the RRC/MAC procedure itself, and which are only differences in parameters, timing, or the radio channel? Justify each answer in one sentence.
    * Procedure (RRC/MAC) difference:
        * System information: SIB19 is an extra RRC message the UE must read before RA, so the procedure itself gains a step.
   * Parameter / timing / radio channel differences:
       * Message sequence: Same messages in the same order, so there is no difference.
       * Msg2–Msg3 timing: The same Msg3 scheduling, only delayed by K_offset = 40 slots to cover the long round-trip delay.
       * Number of Msg1: The same RA retry mechanism; it was simply triggered 47 times because of the long delay and Doppler.
       * Source of TA: The same TA command in the RAR, but most of the TA (~37.6 ms) is pre-compensated by the UE from SIB19 parameters.
       * Final RRC state: Not a protocol difference; the gNB-side failure in my run is an implementation/environment issue (OAI v2.4.0).

3. Both labs end at `RRC_CONNECTED`. Does the state mean the same thing in both? State what it proves and what it does not prove in each case.
    * Lab 5: `RRC_CONNECTED` proves the UE applied RRCSetup, and the gNB also received RRCSetupComplete (frame 498), so both sides agree the RRC connection is set up. It does not prove 5GC Registration or PDU Session establishment.
   * Lab 6: `RRC_CONNECTED` (UE log 332) only proves the UE applied RRCSetup and considers itself connected. It does not prove the gNB agrees (the gNB declared RA failed, gNB log 1435, and never received RRCSetupComplete), nor 5GC Registration or a PDU Session.



Scoring: correct separation with justification, 3 points; correct explanation of `RRC_CONNECTED`, 2 points.

## 11. Total

| Task | Points |
|---|---:|
| Task 1: LEO channel and initial synchronization | 15 |
| Task 2: NR and NTN system information | 20 |
| Task 3: Random Access | 20 |
| Task 4: RRC Connection Setup | 20 |
| Task 5: Complete procedure and comparison with terrestrial NR | 25 |
| **Total** | **100** |
