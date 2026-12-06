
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

**Our experiment:** We used OAI v2.4.0 with AMF `192.168.70.132` instead of the example `192.168.70.133` in the command above. The original assignment command is preserved. The working OAI directory was `~/openairinterface5g-v2.4.0`.

![gNB waiting for tracer](images/step-gnb-tracer-waiting.png)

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

![gNB processing after connecting the tracer](images/step-gnb-running.png)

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
  --rfsimulator.serveraddr 127.0.0.1 \
  --rfsimulator.prop_delay 20 \
  --rfsimulator.options chanmod \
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

![UE result from our run](images/step-rrc-success-grep.png)

**Our observed result:** The UE reached `NR_RRC_CONNECTED` and generated `RRCSetupComplete`. Successful reception at the gNB was not verified in the saved PCAP (see Task 4, Step 3).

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

![PCAP file generated from our own T-tracer recording](images/step-generated-pcap.png)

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

Record the values from your log:

```text
Satellite orbit height = 600.000000 km
Configured propagation delay = 20.000000 ms
Observed downlink delay = 18.885125 ms
Observed DL Doppler shift = +57.341459 kHz
PCI = 0
```

Submit the screenshot and briefly answer:

1. What do `propagation delay` and the first `Downlink delay` represent? Why might their values not be exactly the same?
2. Which line proves that the UE successfully found and synchronized with the cell?

**Our evidence:**

![Our UE channel and synchronization log](images/task1-leo-channel-sync.png)

**Answers:**

1. The configured `propagation delay` is the RFsimulator's 20 ms setting. The first observed `Downlink delay` (18.885125 ms) reflects the simulated instantaneous LEO geometry and is not required to equal the configured value.
2. UE log **line 100**, `Initial sync successful, PCI: 0`, confirms initial cell synchronization.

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

Submit one screenshot for MIB and one for SIB1, then record:

```text
MIB frame number = 1
MIB transport channel = BCCH-BCH
SIB1 frame number = 2
SIB1 transport channel = BCCH-DL-SCH
SIB1 trackingAreaCode = 40960 (0x00A000)
```

Briefly answer below the screenshots:

1. Why do MIB and SIB1 appear repeatedly in the PCAP instead of only once?
2. Even in an NTN experiment, why must the UE obtain MIB and SIB1 before continuing the access procedure?

**Our evidence:**

![MIB decoded in Wireshark, frame 1](images/task2-mib-wireshark.png)

![SIB1 decoded in Wireshark, frame 2](images/task2-sib1-wireshark.png)

![SIB1 tracking area code](images/task2-sib1-tracking-area-code.png)

**Answers:**

1. MIB and SIB1 are broadcast periodically so UEs entering the cell can acquire the necessary information.
2. An NTN UE still needs the basic cell configuration and access parameters conveyed by MIB and SIB1 before proceeding with Random Access.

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

Your screenshot must show the SIB19 hierarchy and the main fields under `ntn-Config-r17`. Record:

```text
SIB19 frame number = 18
Transport channel = BCCH-DL-SCH
ntn-UlSyncValidityDuration-r17 = s5 (0)
cellSpecificKoffset-r17 = 40
ta-Common-r17 = 4627000
ta-CommonDrift-r17 = -230000
ephemerisInfo-r17 type = positionVelocity-r17 (0)
```

Next, confirm from the UE log that the UE received SIB19 and calculated NTN compensation:

```bash
grep -n -m1 'Found SIB19' \
  lab6-artifacts/Lab6-NTN-ue.log

grep -n -m1 'timing_advance_ntn:' \
  lab6-artifacts/Lab6-NTN-ue.log | fold -w 110
```

Submit one Wireshark screenshot and one UE log screenshot, then briefly answer:

1. Compared with MIB and SIB1, what additional type of information does SIB19 provide?
2. Why does an NTN UE need timing/drift and satellite position/velocity information?
3. Does Wireshark's `cellSpecificKoffset-r17` correspond to `k_offset` in the UE log? What does this comparison prove?

**Our evidence:**

![SIB19 decoded in Wireshark](images/task2-sib19-wireshark.png)

![SIB19 additional timing fields](images/task2-sib19-ta-fields.png)

![UE log confirms SIB19 and K-offset](images/task2-sib19-ue-log.png)

**Answers:**

1. SIB19 carries NTN-specific parameters, including satellite ephemeris, common timing advance, timing drift, uplink synchronization validity and K-offset.
2. The UE uses satellite position/velocity and timing/drift to compensate for the long and time-varying propagation path when scheduling its uplink.
3. Yes. Wireshark reports `cellSpecificKoffset-r17 = 40`, and UE log **line 113** reports `k_offset = 40 ms (40 slots)`; this supports that the UE applied the broadcast NTN timing offset. UE log **line 110** confirms `Found SIB19`.

Scoring: SIB19 Wireshark screenshot, 2 points; UE log screenshot, 2 points; seven correct fields, 4 points; three reasonable explanations, 4 points.

## 8. Task 3: Random Access — 20 points

### Step 1: Find Msg1 PRACH — 10 points

First, locate PRACH transmissions in the UE log:

```bash
grep -nE 'PRACH' \
  lab6-artifacts/Lab6-NTN-ue.log
```

The UE may transmit PRACH more than once if the first access attempt is not completed. Record the `frame.slot` and `preambleIndex` of each actual transmission in the log, then identify the final transmission that matches the gNB tracer and RAR:

```text
Number of PRACH transmissions in UE log = 261
Successful-chain PRACH frame.slot = 245.4
Successful-chain preambleIndex = 48
```

In Wireshark, clear the display filter. Press `Cmd + F` or `Ctrl + F`, select `Packet details` and `String`, and search for:

```text
RACH Preamble chosen
```

Record:

```text
PRACH tracer frame number = 15698
RAPID = 48
RACH Attempt Number = 0
```

Submit one UE log screenshot and one Wireshark screenshot, then briefly answer:

1. Which `preambleIndex` in the UE log matches the `RAPID` in the gNB tracer? What does this comparison indicate?
2. If the UE log contains multiple PRACH transmissions but the gNB tracer shows only one RAPID, can you conclude that the other PRACH transmissions were never sent? Why or why not?

**Our evidence:**

![PRACH excerpt from UE log](images/task3-prach-ue-log-excerpt.png)

*The PRACH log image is a typeset excerpt transcribed from the terminal output, rather than a direct terminal screenshot. The original UE log is available in the experiment artifacts.*

![Matching PRACH chosen, Wireshark frame 15698](images/task3-prach-tracer-wireshark.png)

**Answers:**

1. UE log **line 1618** shows preambleIndex **48** at frame.slot **245.4**. Wireshark frame **15698** reports RAPID **48**, attempt **0**; the match identifies the PRACH preamble used by the selected successful access chain.
2. No. The UE's own log records **261 PRACH transmissions** during the entire run, including multiple access cycles. Not every UE attempt must be present as an individually decoded gNB tracer event.

Scoring: two screenshots, 4 points; six correct fields, 3 points; two reasonable explanations, 3 points.

### Step 2: Find Msg2 RAR — 10 points

In Wireshark, press `Cmd + F` or `Ctrl + F`. Select `Packet details` and `String`, then search for:

```text
MAC-NR RAR
```

If it is not found, search for `RAPID` and select the packet decoded as `MAC-NR RAR`. Expand the RAR and record:

```text
RAR frame number = 15699
RA-RNTI = 57 (0x0039)
RAPID = 48
Timing Advance = 13 (RAR field)
Temporary C-RNTI = 65424 (0xFF90)
```

Submit one screenshot with the RAR fields expanded, then briefly answer:

1. Does the RAR `RAPID` match the `preambleIndex` from the successful chain in Step 1? What does this indicate?
2. What is the purpose of the `Temporary C-RNTI` assigned by the gNB in the RAR? In which later RRC message should the same RNTI appear again?

**Our evidence:**

![Correct RAR matching the successful UE RNTI](images/task3-rar-wireshark.png)

**Answers:**

1. Yes. RAR frame **15699** has RAPID **48**, matching PRACH frame **15698**. The RAR's Temporary C-RNTI also matches the following RRC exchange.
2. The Temporary C-RNTI identifies the UE's Random Access context and is seen as Context RNTI **65424 (0xFF90)** in Msg3 `RRCSetupRequest` (frame **15705**) and Msg4 `RRCSetup` (frame **15706**).

*Measurement note:* The UE log also prints `received TA command 44` at line 1623, whereas RAR frame 15699 displays Timing Advance **13**. This difference has not been resolved; the captured RAR field is reported as observed. An earlier unrelated RAR in frame 4974 was not used for this successful exchange.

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

```text
RRCSetupRequest frame number = 15705
Context RNTI = 65424 (0xFF90)
ue-Identity type = randomValue
establishmentCause = mo-Signalling
```

Briefly answer below the screenshot:

1. Does the `Context RNTI` match the RAR `Temporary C-RNTI` from Task 3, Step 2? What does this comparison indicate?
2. Can the RRC connection be considered complete when only `RRCSetupRequest` has been observed? Why or why not?

**Our evidence:**

![RRCSetupRequest, Wireshark frame 15705](images/task4-rrcsetuprequest-wireshark.png)

**Answers:**

1. Yes. The Context RNTI **65424 (0xFF90)** matches the Temporary C-RNTI assigned in RAR frame **15699**. This confirms that the RRCSetupRequest belongs to the same UE access context.
2. No. RRCSetupRequest initiates the RRC connection establishment but does not complete it. The UE must receive RRCSetup and complete the subsequent RRC setup procedure.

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

```text
RRCSetup frame number = 15706
Context RNTI = 65424 (0xFF90)
rrc-TransactionIdentifier = 1
Contention Resolution present = Yes
SRB identity = SRB1 (configured; UE log cross-check)
```

Briefly answer below the screenshot:

1. Is this message sent from the UE to the gNB or from the gNB to the UE? What role does it play in the four-step Random Access/RRC Setup procedure?
2. `Contention Resolution` and `RRCSetup` appear in the same downlink message, which also contains SRB1 and `masterCellGroup`. What is the gNB completing or configuring here?

**Our evidence:**

![RRCSetup, Wireshark frame 15706](images/task4-rrcsetup-wireshark.png)

**Answers:**

1. This is a **gNB-to-UE** downlink message (Msg4). It conveys initial RRC setup and is associated with contention resolution.
2. The gNB resolves contention and configures initial signaling bearers and the master cell group. The UE log supports SRB1 configuration; the screenshot does not independently expose every `srb-ToAddModList` subfield.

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
RRCSetupComplete frame number = not captured
Context RNTI = not captured (UE connection context: 0xFF90)
rrc-TransactionIdentifier = not captured (preceding RRCSetup: 1)
selectedPLMN-Identity = not captured
```

Briefly answer below the screenshot:

1. Do this packet's RNTI and transaction ID match the earlier RAR and RRCSetup? What does this prove?
2. Which procedure is completed by `RRCSetupComplete`? Even if it carries a `dedicatedNAS-Message`, can you conclude that 5GC Registration is complete?

**Our evidence and limitation:**

The Wireshark filter `nr-rrc.rrcSetupComplete_element` returned **no packets** in our capture. UE log **line 1630** states `Generating RRCSetupComplete (bytes32)` after `NR_RRC_CONNECTED` at line **1628**, but this does **not** establish successful gNB reception. The gNB logged severe uplink failure for `0xFF90` (BLER approximately **0.96804**) and later removed that UE.

![gNB uplink failure evidence](images/task4-uplink-failure-gnb-log.png)

**Answers:**

1. An RNTI of **0xFF90** and transaction ID **1** are known from the preceding exchange, but the **missing RRCSetupComplete packet cannot itself be verified**. We therefore cannot claim a matching RNTI or transaction ID inside that absent packet.
2. `RRCSetupComplete` finishes the RRC connection setup procedure; a `dedicatedNAS-Message` would not prove that 5GC Registration or PDU Session establishment is complete.

Scoring: screenshot, 2 points; four correct fields, 1 point; two reasonable explanations, 2 points.

### Step 4: Confirm the RRC state — 4 points

Run:

```bash
grep -nE \
'4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```

Submit one UE log screenshot containing all four lines and record their line numbers:

```text
4-Step RA procedure succeeded = line 1625
Received NR_RRCSetup = line 1626
State = NR_RRC_CONNECTED = line 1628
Generating RRCSetupComplete = line 1630
```

Briefly answer below the screenshot:

1. Why is `4-Step RA procedure succeeded` alone insufficient to prove that RRC Connection Setup is complete?
2. What does `State = NR_RRC_CONNECTED` prove? Does it also prove that 5GC Registration and PDU Session establishment are complete?

**Our evidence:**

![UE log showing the RRC state transitions](images/task4-rrc-state-ue-log.png)

**Answers:**

1. Random Access success resolves access contention but does not alone confirm that the RRCSetup message was processed and RRCSetupComplete was generated.
2. `State = NR_RRC_CONNECTED` proves the UE RRC state machine reached the connected state. It does not prove successful gNB reception of RRCSetupComplete, 5GC Registration, or PDU Session establishment.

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

**Our NTN initial access MSC:**

![NTN message sequence chart based on our experiment](images/task5-ntn-msc.png)

```mermaid
sequenceDiagram
    participant UE
    participant gNB
    Note over UE,gNB: LEO 600 km, DL delay 18.885125 ms, Doppler +57.341459 kHz (UE lines 71, 87)
    Note over UE: Initial synchronization PCI 0 (UE line 100)
    gNB-->>UE: MIB (PCAP frame 1)
    gNB-->>UE: SIB1 (PCAP frame 2)
    gNB-->>UE: SIB19 (PCAP frame 18; UE line 110)
    Note over UE: K-offset 40 ms (UE line 113)
    UE->>gNB: Msg1 PRACH preamble 48 (UE line 1618; PCAP 15698)
    gNB-->>UE: Msg2 RAR RAPID 48, Temporary C-RNTI 0xFF90 (PCAP 15699)
    UE->>gNB: Msg3 RRCSetupRequest (PCAP 15705)
    gNB-->>UE: Msg4 RRCSetup / Contention Resolution (PCAP 15706)
    Note over UE: NR_RRC_CONNECTED (UE line 1628)
    UE-->>gNB: RRCSetupComplete generated (UE line 1630; no decoded packet in PCAP)
    Note over gNB: gNB later removes 0xFF90 after uplink failure (gNB lines 3053-3056)
```

*Dashed RRCSetupComplete arrow denotes UE-side generation only; successful delivery to the gNB was not observed.*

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
| Message sequence and message names | MIB/SIB1 → Msg1 PRACH → Msg2 RAR → Msg3 RRCSetupRequest → Msg4 RRCSetup → RRCSetupComplete | Same sequence; SIB19 additionally precedes Random Access. RRCSetupComplete generated by UE, not decoded in PCAP. | Same core procedure, different observed completion | Wireshark frames 1, 2, 18, 15698, 15699, 15705, 15706; UE lines 1628–1630 |
| System information the UE must read | MIB, SIB1 | MIB, SIB1, SIB19 | Different | Wireshark frames 1, 2, 18; UE line 110 |
| Timing relationship between Msg2 and Msg3 | Approx. 4.5 ms (Lab 5 result) | 48 ms (246.1 → 250.9; μ=0, 1 ms/slot) | Different | UE lines 1622 and 1624; K-offset 40 ms at line 113 |
| Number of Msg1 transmissions | 1 in the analyzed Lab 5 run | 261 PRACH transmissions across the whole UE log, encompassing multiple access cycles; successful attempt RAPID 48 | Different in these runs | UE `grep -c` result 261; UE line 1618; Wireshark frame 15698 |
| Source of the timing advance | Terrestrial RAR timing-advance adjustment (Lab 5 RAR TA 0) | SIB19 common TA and drift/K-offset compensation, plus RAR TA field 13. UE log prints TA command 44 (discrepancy unresolved). | Different | Wireshark frames 18 and 15699; UE lines 113 and 1623 |
| Final RRC state | UE `RRC_CONNECTED` | UE `NR_RRC_CONNECTED`, but no decoded RRCSetupComplete; gNB subsequently released UE following UL failure | Same UE state, different observed post-setup outcome | UE line 1628; gNB lines 3053–3056 |

**Our Msg2-to-Msg3 timing evidence:**

![UE log: RAR at 246.1 and Msg3 at 250.9](images/task5-rar-msg3-log.png)

With NTN numerology 0 (1 ms per slot), `246.1` to `250.9` gives `(250 − 246) × 10 + (9 − 1) = 48` slots, or **48 ms**. The cited terrestrial Lab 5 comparison is about **4.5 ms** at numerology 1.

Scoring: six rows completed and correct, 6 points; evidence named for every row, 4 points.

### Step 3: Separate protocol differences from parameter differences — 5 points

Answer briefly below your table:

1. Which rows of your table are differences in the RRC/MAC procedure itself, and which are only differences in parameters, timing, or the radio channel? Justify each answer in one sentence.
2. Both labs end at `RRC_CONNECTED`. Does the state mean the same thing in both? State what it proves and what it does not prove in each case.

**Answers:**

1. **Procedure:** Both use the same basic Random Access/RRC message names and order. **System information:** SIB19 is an NTN-specific addition to the broadcast information, not a replacement for Msg1–Msg4. **Timing between Msg2 and Msg3:** This is a timing/parameter change, including K-offset. **Number of Msg1 transmissions:** This is a run-dependent radio-performance difference, not a new MAC message. **Timing-advance source:** NTN adds common TA/drift compensation from SIB19 to the RAR mechanism. **Final RRC state:** The state name and protocol meaning are unchanged; the observed gNB reception outcome differs.
2. Yes. In both cases `RRC_CONNECTED` is the UE's connected RRC state. It does **not** prove 5GC Registration or PDU Session establishment. In this run the gNB did not decode the generated `RRCSetupComplete` in the PCAP and subsequently released the UE after uplink errors, so complete gNB-side setup is not confirmed.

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

