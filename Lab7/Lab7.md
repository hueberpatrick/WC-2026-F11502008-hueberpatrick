# Lab 7: O-RAN Near-RT RIC and xApp

## 1. Lab Objectives

In the earlier 5G labs you connected a UE, a gNB, and the 5G Core. This lab adds
the O-RAN control plane and then uses it to observe live radio measurements.

The procedure is:

```text
E2 Setup          gNB is discovered by the Near-RT RIC
→ E42 Setup       xApp connects to the RIC and discovers the gNB
→ KPM Subscription  xApp asks for periodic measurements
→ KPM Indication    measurement reports arrive at the xApp
→ Idle / DL / UL    measured values follow the traffic direction
```

This lab ends when you have compared KPM values across three traffic
conditions. It does **not** cover RAN control: no xApp in this lab changes the
scheduler or any resource allocation. Task 5 asks you to prove that from your
own evidence.

After this lab you should be able to:

1. Distinguish the E2 and E42 interfaces, and name which component sits at each end.
2. Prove from both sides that E2 Setup completed.
3. Trace one identity value from the gNB configuration to the RIC and to the xApp.
4. Distinguish an advertised capability, a received measurement, and a control action.

## 2. Files Produced in This Lab

All four logs come from the same session.

| File | Purpose |
|---|---|
| `lab7-artifacts/ric.log` | Near-RT RIC: E2 Setup reception, accepted RAN Functions. |
| `lab7-artifacts/gnb.log` | gNB: E2 Agent initialization, E2 Setup transmission and response. |
| `lab7-artifacts/xapp-hw.log` | Hello World xApp: E42 Setup and E2 node discovery. |
| `lab7-artifacts/xapp-kpm.log` | KPM xApp: subscription and measurement reports. |

## 3. Prerequisites

This lab follows the default procedures documented by OAI and FlexRIC, so each
tool runs from its own directory: the OAI gNB and UE from
`cmake_targets/ran_build/build`, and the FlexRIC RIC and xApps from
`openair2/E2AP/flexric`.

**Every code block starts with `cd ~/openairinterface5g` and walks to the
directory it needs.** Copy each block whole and it will work; do not paste
just one line of it.

Logs always go to `lab7-artifacts/` in the OAI root. Because both working
directories are three levels below the root, the log paths inside the blocks
are all `../../../lab7-artifacts/`.

### 3.1 Environment requirements

The commands in this lab are the standard ones from the OAI and FlexRIC
documentation, but they have specific environment requirements. They do not run
on any Linux distribution as-is.

| Item | Requirement | How to check |
|---|---|---|
| Distribution | On OAI's supported list (below) | `cat /etc/os-release` |
| gcc (for building FlexRIC) | **10, 12 or 13; must not be 11** | `gcc --version` |
| CMake | 3.16 or newer | `cmake --version` |
| sudo | Required (package install, FlexRIC install, running gNB/UE) | `sudo -v` |
| Docker and Docker Compose | Required (the Core, and Task 4's iperf3 endpoint) | `docker ps` |

### 3.2 environment setup

These steps are required once per machine. If someone has already prepared your
environment, confirm each one rather than running it blindly.

FlexRIC is a git submodule and is **not** present in a fresh clone:

```bash
cd ~/openairinterface5g
git submodule update --init --recursive
ls openair2/E2AP/flexric | head
```

The last command must list source files. An empty directory means the submodule
was not initialized and nothing later in this lab will build.

Build OAI with the E2 Agent enabled. `-I` installs system packages and is
only needed the first time; omit it on later rebuilds:

```bash
cd ~/openairinterface5g/cmake_targets
./build_oai -I -w SIMU --gNB --nrUE --build-e2
```

Confirm the E2 Agent was actually compiled in:

```bash
cd ~/openairinterface5g
grep '^E2_AGENT' cmake_targets/ran_build/build/CMakeCache.txt
```

You must see `E2_AGENT:STRING=ON`.

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
cmake -S . -B build
cmake --build build -j"$(nproc)"
sudo cmake --install build
```

### 3.3 Confirm the gNB configuration

This lab uses:

```text
ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

Confirm that it contains an `e2_agent` section. A stock OAI checkout does
**not** have one, so this block may need to be added:

```bash
cd ~/openairinterface5g
grep -n -A 4 'e2_agent' ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

The expected content is:

```conf
e2_agent = {
  near_ric_ip_addr = "127.0.0.1";
  sm_dir = "/usr/local/lib/flexric/";
};
```

Do not use `gnb.sa.band78.106prb.rfsim.flexric.conf`. Its Core-network settings
and its RIC address do not match this teaching environment.

### 3.4 Confirm the UE identity matches the Core

Tasks 3 to 5 need a UE with a PDU session, so the UE credentials must match a
subscriber provisioned in your Core database. Check `ue.conf`:

```bash
cd ~/openairinterface5g
grep -n -A 5 'uicc0' targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf
```

The IMSI, key, and OPc must match the subscriber your Core was provisioned
with. If they do not, the UE will reach `RRC_CONNECTED` but will never obtain
`oaitun_ue1`, and no UE-level KPM report will contain useful values.


**Our environment and deviations (experiment notes, not changes to the instructions):** The OAI checkout was `~/openairinterface5g-v2.4.0` rather than `~/openairinterface5g`. GCC 13 was selected explicitly for the FlexRIC build, while system GCC was 15.2; CMake was 4.2.3. `E2_AGENT:STRING=ON` was verified. We appended the specified `e2_agent` stanza, and installed FlexRIC libraries under `/usr/local/lib/flexric/`. Our running Core actually advertised **MCC 001 / MNC 01 / TAC 1**, not the illustrative course-core values **208 / 95 / 40960**. The successful gNB run therefore used command-line overrides **MCC 1, MNC 1, TAC 1**, with AMF IP `192.168.70.132`, host IP `192.168.70.129`; the `gNB_ID` remained `0xe00`. Our `ue.conf` used IMSI `001010000000001` with its matching subscriber credentials, DNN `oai`, SST 1 and no specific SD (`0xffffff`); a `pdu_sessions` request was configured. No secret key or OPc is reproduced here. Earlier failed configurations were corrected before recording the final traffic experiment.

## 4. Start the System and Collect Data

### 4.1 Create the output directory

```bash
cd ~/openairinterface5g
mkdir -p lab7-artifacts
```

Writing logs here, rather than to `/tmp`, avoids a common mistake: both the
gNB and the UE run under `sudo`, so the log files they create are owned by
root. If you later write to the same path without `sudo` (for example,
re-running a command and forgetting to add it), the write will fail with a
permission error.

Start the components in this order. Each terminal stays running.

```text
Core (already running) → Terminal A: RIC → Terminal B: gNB
→ Terminal C: UE → Terminal D: xApps → Terminal E: iperf3
```

### 4.2 Terminal A: Near-RT RIC

From the `openair2/E2AP/flexric` directory:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
stdbuf -oL -eL ./build/examples/ric/nearRT-RIC \
  2>&1 | tee ../../../lab7-artifacts/ric.log
```

### 4.3 Terminal B: gNB with E2 Agent

Open a new terminal, go to `cmake_targets/ran_build/build`, then run:

```bash
cd ~/openairinterface5g/cmake_targets/ran_build/build
sudo -E env RFSIMULATOR=server stdbuf -oL -eL ./nr-softmodem \
  -O ../../../ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf \
  --rfsim \
  --gNBs.[0].plmn_list.[0].mcc 208 \
  --gNBs.[0].plmn_list.[0].mnc 95 \
  --gNBs.[0].tracking_area_code 40960 \
  --gNBs.[0].amf_ip_address.[0].ipv4 192.168.70.132 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NG_AMF 192.168.70.129 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NGU 192.168.70.129 \
  2>&1 | tee ../../../lab7-artifacts/gnb.log
```

The PLMN, TAC and AMF address in the configuration file are OAI's own CI values
and do not match this course's core, so they are overridden on the command line.
Match these to your own core rather than copying them:

| Parameter | Value in the file | This course's core |
|---|---|---|
| MCC / MNC | 208 / 99 | 208 / 95 |
| TAC | 1 | 40960 |
| AMF address | 192.168.71.132 | 192.168.70.132 |
| gNB's own address | 192.168.71.140 | 192.168.70.129 |

Do not override `gNB_ID = 0xe00`; Task 1 uses it.

> The numbers in the "This course's core" column above are only valid for this
> particular course's Core. If you are running this lab against your own Core,
> or the Core has been rebuilt since the last session, re-check the AMF
> address and the gNB's own address yourself (usually found in the Core's
> configuration, or with `docker inspect`). Do not copy the numbers in this
> guide.

Wait until the gNB reports that the E2 Setup Response was received before
continuing.

> If you restart the RIC at any point, restart the gNB afterwards. The gNB
> sends its E2 Setup Request only at startup, so a new RIC process will not
> know about an already-running gNB.

### 4.4 Terminal C: NR UE

The gNB computes the UE's center frequency from its configuration file at
startup and prints it to its own log. **Check this line first — do not copy
any number that has appeared anywhere in this guide.** The value comes from
the configuration file's `absoluteFrequencySSB`, and it will be different if
you use a different configuration file or a different PRB/band setting:

```bash
cd ~/openairinterface5g
grep 'Command line parameters for OAI UE' lab7-artifacts/gnb.log
```

You should see a line like this:

```text
[GNB_APP] Command line parameters for OAI UE: -C 3319680000 -r 106 --numerology 1 --band 78 --ssb 516
```

Copy the number after `-C` and use it in place of `<FROM_GNB_LOG>` below, then
open a new terminal, go to `cmake_targets/ran_build/build`, and run:

```bash
cd ~/openairinterface5g/cmake_targets/ran_build/build
sudo -E RFSIMULATOR=127.0.0.1 stdbuf -oL -eL ./nr-uesoftmodem \
  -O ../../../targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf \
  --rfsim -r 106 --numerology 1 --band 78 -C <FROM_GNB_LOG> \
  2>&1 | tee ../../../lab7-artifacts/ue.log
```

### 4.5 Confirm the UE has a PDU session

In Terminal E:

```bash
ip -br addr show oaitun_ue1
```

Record the UE IP address. Without this interface, Task 4 cannot be completed.


**Results from our data collection:** `oaitun_ue1` was created with IPv4 **10.0.0.2/24**. The external DN was **192.168.70.135:5201**. A 4-packet ping via `oaitun_ue1` succeeded (0% loss, average **31.133 ms**). The final KPM session produced **100 UE-level KPM reports**, including an Idle sample (report 5), a DL sample (35) and a UL sample (85). The iperf3 client summaries were saved in `lab7-artifacts/iperf-dl.log` and `lab7-artifacts/iperf-ul.log`.

![PDU-session interface](images/task4-pdu-session.png)

## 5. Submission Format

For every item, submit the screenshot **and** a short explanation.

## 6. Task 1: E2 Setup and gNB Identity — 25 points

### Step 1: Read the configured identity — 8 points

```bash
cd ~/openairinterface5g
grep -nE 'gNB_ID|mcc =|mnc =|near_ric_ip_addr|sm_dir' ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

Complete the table:

```text
gNB_ID (hexadecimal) = ______
MCC = ______    MNC = ______
Near-RT RIC IP = ______
SM library path = ______
```

The gNB ID is hexadecimal, but the RIC and xApp print it in decimal. Convert it
and include the command and its output in your report:

```bash
printf '%d\n' 0xVALUE
```

```text
gNB_ID in decimal = ______
```

Briefly answer: how do a hexadecimal gNB ID and a decimal RIC Node ID identify
the same gNB?

Scoring: completed table, 3 points; conversion command and output, 2 points;
explanation, 3 points.


**Our result (Task 1, Step 1):**

```text
gNB_ID (hexadecimal) = 0xe00
MCC = 208    MNC = 99  (values in the supplied gNB config file)
Near-RT RIC IP = 127.0.0.1
SM library path = /usr/local/lib/flexric/
```

**Important:** The successful running gNB used **MCC 001 / MNC 01** via CLI overrides. The original configuration file still contains `mcc = 208; mnc = 99`. Thus this table reports the *configured file values*, while the RIC and xApp report the *actual run-time values*.

Hex-to-decimal command and result:

```bash
printf '%d\n' 0xe00
```

```text
3584
```

**Answer:** `0xe00` in hexadecimal and `3584` in decimal are the same numeric gNB identifier, expressed in different bases. Matching values establish the same gNB identity across the gNB configuration, the RIC and the xApp.

![gNB ID and E2 configuration](images/task1-config-gnb.png)

![Conversion and earlier gNB log verification](images/task1-gnb-id-conversion.png)

*The conversion screenshot includes the original 208/95 attempt; final E2 signaling is evidenced separately below using the corrected 001/01 session.*

### Step 2: gNB-side evidence — 8 points

```bash
cd ~/openairinterface5g
grep -naEi 'E2 NODE|E2 AGENT|E2.?SETUP' lab7-artifacts/gnb.log
```

Find and record:

```text
E2 Agent initialization: RIC address and port = ______
Line showing E2 SETUP-REQUEST tx = line ______
Line showing E2 SETUP RESPONSE rx = line ______
```

Submit one screenshot showing both the `tx` and the `rx` line. Briefly answer:
from the gNB's point of view, what do `tx` and `rx` mean here?

Scoring: screenshot, 3 points; three fields, 2 points; explanation, 3 points.


**Our result (Task 1, Step 2):**

```text
E2 Agent initialization: RIC address and port = 127.0.0.1:36421
Line showing E2 SETUP-REQUEST tx = gnb.log line 137
Line showing E2 SETUP RESPONSE rx = gnb.log line 148
```

**Answer:** `tx` means the gNB transmitted the E2 Setup Request to the RIC; `rx` means the gNB received the RIC's E2 Setup Response. The matching response verifies completion from the gNB side.

![gNB and RIC E2 evidence from the corrected run](images/task1-e2-setup-both-sides.png)

### Step 3: RIC-side evidence and why both sides are needed — 9 points

```bash
cd ~/openairinterface5g
grep -naEi 'E2[ _-]SETUP[ _-]REQUEST|Accepting RAN function' lab7-artifacts/ric.log
```

Record:

```text
RIC E2 SETUP-REQUEST rx = line ______
PLMN reported by the RIC = ______
Node ID reported by the RIC = ______
RAN type reported by the RIC = ______
One accepted RAN Function = ______
```

Complete this table:

| E2 Setup event | Which log proves it | What it establishes |
|---|---|---|
| gNB transmits E2 Setup Request | | |
| RIC receives E2 Setup Request | | |
| RIC accepts advertised RAN Function(s) | | |
| gNB receives E2 Setup Response | | |

Briefly answer:

1. Does the Node ID in the RIC log match the decimal value you computed in
   Step 1? What does that match prove?
2. Why is the gNB-side `tx` line alone not sufficient to prove that E2 Setup
   completed?

Scoring: screenshot, 2 points; five fields, 2 points; completed table, 2 points;
two explanations, 3 points.


**Our result (Task 1, Step 3):**

```text
RIC E2 SETUP-REQUEST rx = ric.log line 30
PLMN reported by the RIC = 001.01 (displayed as PLMN 1.1)
Node ID reported by the RIC = 3584
RAN type reported by the RIC = ngran_gNB
One accepted RAN Function = ID 2, ORAN-E2SM-KPM (ric.log line 31)
```

| E2 Setup event | Which log proves it | What it establishes |
|---|---|---|
| gNB transmits E2 Setup Request | `gnb.log`, line 137 | The gNB initiates the E2 association / capability advertisement. |
| RIC receives E2 Setup Request | `ric.log`, line 30 | The RIC receives the request for node 3584, PLMN 001.01. |
| RIC accepts advertised RAN Function(s) | `ric.log`, line 31 (KPM ID 2) | The RIC accepts the KPM capability. |
| gNB receives E2 Setup Response | `gnb.log`, line 148 | E2 Setup completes from the gNB perspective. |

**Answers:**

1. Yes. RIC Node ID **3584** equals `0xe00` converted to decimal, identifying the same gNB as the configuration and the xApp.
2. A `tx` line proves only that a request was sent. The RIC's receipt/acceptance and the gNB's receipt of an E2 Setup Response are required to demonstrate an established E2 setup.

![E2 request, acceptance and response evidence](images/task1-e2-setup-both-sides.png)

## 7. Task 2: E42 Setup and E2 Node Discovery — 15 points

Open Terminal D, go to `openair2/E2AP/flexric`, then build and run the Hello
World xApp:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
cmake --build build --target xapp_hw -j"$(nproc)"

./build/examples/xApp/c/helloworld/xapp_hw \
  2>&1 | tee ../../../lab7-artifacts/xapp-hw.log
```

Submit **one** screenshot of the xApp output containing all four items below.
Highlight each one.

| Required item in the screenshot | Points |
|---|---:|
| E42 Setup Request transmission and E42 Setup Response reception | 4 |
| The line reporting the number of connected E2 nodes | 3 |
| The `E2 node 0 info` line, including PLMN and RAN type | 3 |
| The line listing supported RAN Function IDs | 2 |

Record:

```text
Connected E2 nodes = ______
nb_id reported by the xApp = ______
Supported RAN Function IDs = ______
```

Briefly answer below the screenshot:

1. Does the xApp `nb_id` match the RIC Node ID from Task 1? Which three places
   does this one configured value now appear in?
2. The xApp connects to the RIC, not to the gNB. Why? Name the interface at
   each end.

Scoring: screenshot with four items, 12 points; two explanations, 3 points.


**Our result (Task 2):**

```text
Connected E2 nodes = 1
nb_id reported by the xApp = 3584
Supported RAN Function IDs = 2, 3, 142, 143, 144, 145, 146, 148
```

`xapp-hw.log`: E42 Setup Request `tx` **line 22**, Response `rx` **line 23**, Connected Nodes **line 25**, E2 node information **line 26**. The Hello World output identifies PLMN **001 / 01** (`mcc 1`, `mnc 1`, two-digit MNC) and RAN type `ngran_gNB`. The supported function IDs are shown in the full output.

**Answers:**

1. Yes. `nb_id = 3584` matches the RIC Node ID and the `gNB_ID = 0xe00` in the gNB config. The same identity is seen in **the gNB config, the RIC log, and the xApp log**.
2. The xApp uses **E42** to connect to the Near-RT RIC and discover/sub­scribe to E2 nodes; the **gNB connects to the RIC over E2**. The RIC mediates discovery, subscriptions and reports instead of requiring a separate direct xApp–gNB connection.

![Hello World xApp, E42 request/response and supported RAN functions](images/task2-e42-hello-world.png)

![Focused E42 and node identity lines](images/task2-e42-fields.png)

## 8. Run One KPM Measurement Session (data collection, not graded)

Task 3 and Task 4 both analyse the **same log**, produced by the single run in
this section. Collect the data first, then answer the questions.

### 8.1 Build the KPM monitoring xApp

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
cmake --build build --target xapp_kpm_moni -j"$(nproc)"
```

### 8.2 Prepare the traffic generator

In Terminal E, start the iperf3 server inside the external DN container and find
its current address:

```bash
docker exec -d oai-ext-dn iperf3 -s
docker exec oai-ext-dn ss -lntp | grep 5201

EXT_DN_IP=$(docker inspect -f \
  '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' oai-ext-dn)
echo "$EXT_DN_IP"
```

`LISTEN` on port `5201` means the server is ready. Do not assume a fixed
address: the container may receive a different IP after a Core restart. Use the
value `echo` printed in every command below.

Then store the UE address in a variable as well. The UE must already be
running with an `oaitun_ue1` interface, from Sections 4.4 and 4.5:

```bash
UE_IP=$(ip -br addr show oaitun_ue1 | awk '{print $3}' | cut -d/ -f1)
echo "$UE_IP"
```

```text
External DN IP = ______
UE IP = ______
```

> **Both variables exist only in the terminal that set them.** The `iperf3`
> commands in Section 8.3 must run in that **same terminal** (Terminal E). If
> you switch terminals, or see `Unable to connect to server`, check with
> `echo "$UE_IP" "$EXT_DN_IP"` and re-run the two commands above if needed.

### 8.3 Run the 100-second measurement

In Terminal D, start the KPM xApp:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric

XAPP_DURATION=100 stdbuf -oL -eL \
  ./build/examples/xApp/c/monitor/xapp_kpm_moni \
  2>&1 | tee ../../../lab7-artifacts/xapp-kpm.log
```

Then follow this timeline in Terminal E:

| Time after the xApp starts | Action | Sample |
|---|---|---|
| 0 – 15 s | Do nothing | **Idle** |
| about 15 s | `iperf3 -B $UE_IP -c $EXT_DN_IP -R -t 30` | **DL** |
| when it finishes | wait a few seconds | — |
| about 55 s | `iperf3 -B $UE_IP -c $EXT_DN_IP -t 30` | **UL** |
| until 100 s | let the xApp finish | — |

`-R` is reverse mode: the external DN sends data to the UE, which is
**downlink**. Without `-R`, the UE sends to the external DN, which is
**uplink**.

**Save both iperf3 summaries**; Task 4 needs them.

### 8.4 Searching the log afterwards

```bash
cd ~/openairinterface5g
grep -n 'SUBSCRIPTION' lab7-artifacts/xapp-kpm.log
grep -n -A 10 'UE ID type' lab7-artifacts/xapp-kpm.log | less
```

> Run this section once. If something goes wrong and you need to repeat it,
> **redo 8.2 and 8.3 together**, not just the xApp, or the three conditions
> will not line up in time. Rename the old
> `lab7-artifacts/xapp-kpm.log` first so the two runs do not mix.


**Our traffic session:** KPM xApp monitored **100** sequential UE-level reports. We used the same PDU session and E2 connection for the three traffic conditions. `iperf3 -R` produced DL traffic; normal `iperf3` produced UL traffic. The recorded traffic log summaries are referenced in Task 4.

## 9. Task 3: KPM Subscription and Indication — 20 points

This task analyses `lab7-artifacts/xapp-kpm.log`, produced in Section 8.

### Step 1: Subscription evidence — 10 points

Find lines equivalent to:

```text
[xApp]: E42 RIC SUBSCRIPTION REQUEST tx RAN_FUNC_ID 2 ...
[xApp]: SUBSCRIPTION RESPONSE rx
```

Record:

```text
RAN_FUNC_ID used = ______
Which Service Model is that ID? = ______
```

Submit one screenshot containing both lines. Seeing more than one
request/response pair is normal: the example xApp subscribes to more than one
report style.

Briefly answer: in Task 1 the RIC accepted this RAN Function during E2 Setup.
What does the subscription here add that E2 Setup did not already prove?

Scoring: screenshot, 4 points; two fields, 2 points; explanation, 4 points.


**Our result (Task 3, Step 1):**

```text
RAN_FUNC_ID used = 2
Which Service Model is that ID? = ORAN-E2SM-KPM
Subscription Request tx = xapp-kpm.log line 26
Subscription Response rx = xapp-kpm.log line 27
```

**Answer:** E2 Setup acceptance establishes that the gNB advertises and the RIC accepts the **KPM service model as a capability**. A successful xApp subscription additionally establishes that the xApp has requested and the RIC accepted an ongoing KPM measurement stream. Only subsequent indications prove real measurements were delivered.

![KPM subscription and arriving indications](images/task3-subscription-and-indications.png)

### Step 2: KPM Indication evidence — 10 points

Find one **UE-level** report containing:

```text
KPM ind_msg ...
UE ID type = ...
DRB.UEThpDl = ...
DRB.UEThpUl = ...
```

The xApp also prints long reports beginning with `CARR.PDSCHMCSDist[...]`.
Those are cell-level MCS-distribution reports. They are valid KPM data, but do
not use them for this lab.

Submit one screenshot showing `KPM ind_msg` and at least two KPI values.
Briefly answer:

1. What does the arrival of a KPM Indication prove that a Subscription
   Response alone does not?
2. Which two KPI values did you pick, and what does each measure?

Scoring: screenshot, 4 points; two explanations, 6 points.


**Our result (Task 3, Step 2):**

`xapp-kpm.log` **line 30** is the first `KPM ind_msg`, and **line 31** identifies UE type `gNB` with `amf_ue_ngap_id = 4`; the report contains:

```text
DRB.UEThpDl = 0.05 [kbps]
DRB.UEThpUl = 0.86 [kbps]
RRU.PrbTotDl = 0 [%]
RRU.PrbTotUl = 0 [%]
```

**Answers:**

1. A Subscription Response only confirms that the request was accepted. A KPM Indication proves that the monitoring chain delivered an actual measured UE-level report to the xApp.
2. `DRB.UEThpDl` measures UE downlink DRB throughput, and `DRB.UEThpUl` measures UE uplink DRB throughput; the first report's values were approximately **0.05 kbps DL** and **0.86 kbps UL**.

![First UE-level KPM indication with KPIs](images/task3-first-ue-report.png)

## 10. Task 4: Idle, DL and UL Comparison — 25 points

All three samples come from the **one** xApp run in Section 8, so the
subscription and the reporting period are identical across them.

### Step 1: The three-condition table — 10 points

Select one representative UE-level report per condition and complete:

| Condition | `DRB.UEThpDl` | `DRB.UEThpUl` | `RRU.PrbTotDl` | `RRU.PrbTotUl` | Report number |
|---|---:|---:|---:|---:|---:|
| Idle | | | | | |
| DL (`-R`) | | | | | |
| UL (no `-R`) | | | | | |

Scoring: completed table with three conditions, 7 points; report numbers
identified, 3 points.


**Our completed table (Task 4, Step 1; all reports from one KPM run):**

| Condition | `DRB.UEThpDl` | `DRB.UEThpUl` | `RRU.PrbTotDl` | `RRU.PrbTotUl` | Report number |
|---|---:|---:|---:|---:|---:|
| Idle | 0.00 kbps | 0.00 kbps | 0% | 0% | 5 |
| DL (`-R`) | 24830.20 kbps | 174.46 kbps | 23% | 3% | 35 |
| UL (no `-R`) | 95.07 kbps | 12523.71 kbps | 0% | 51% | 85 |

Log evidence: Idle report **5**, lines **74–83**; DL report **35**, lines **404–413**; UL report **85**, lines **954–963**. These reports were selected because they represent the three distinct traffic phases; throughput/PRB direction also corroborates the assignment.

![Three UE-level KPM reports](images/task4-idle-dl-ul-kpm.png)

### Step 2: Downlink evidence — 6 points

Submit one screenshot of a UE-level KPM report taken during the DL run, plus
the matching iperf3 summary. Briefly explain which values show that the
direction is downlink.


**Our result (Task 4, Step 2 – Downlink):** KPM report **35** (`xapp-kpm.log` lines **404–413**) shows **DRB.UEThpDl = 24830.20 kbps** and **RRU.PrbTotDl = 23%**, compared with **DRB.UEThpUl = 174.46 kbps** and **RRU.PrbTotUl = 3%**. This clearly identifies the high-throughput direction as **downlink**.

The matching reverse-mode `iperf3` summary shows **21.5 Mbit/s sender**, **21.1 Mbit/s receiver**, and **154 TCP retransmissions** (receiver received **75.5 MBytes**).

![Downlink KPM report, report 35](images/task4-idle-dl-ul-kpm.png)

![Downlink iperf3 summary](images/task4-iperf-dl.png)

### Step 3: Uplink evidence — 6 points

Submit one screenshot of a UE-level KPM report taken during the UL run, plus
the matching iperf3 summary. Briefly explain which values show that the
direction is uplink.


**Our result (Task 4, Step 3 – Uplink):** KPM report **85** (`xapp-kpm.log` lines **954–963**) shows **DRB.UEThpUl = 12523.71 kbps** and **RRU.PrbTotUl = 51%**, versus **DRB.UEThpDl = 95.07 kbps** and **RRU.PrbTotDl = 0%**. The dominant traffic direction is therefore **uplink**.

The matching normal-mode `iperf3` summary shows **10.0 Mbit/s sender**, **8.59 Mbit/s receiver**, and **86 TCP retransmissions** (receiver received **32.8 MBytes**).

![Uplink KPM report, report 85](images/task4-idle-dl-ul-kpm.png)

![Uplink iperf3 summary](images/task4-iperf-ul.png)

### Step 4: Comparison — 3 points

Compare the three rows. State which KPI changed most clearly in each direction.

Two results are expected and are not errors:

- Values in the opposite direction are not zero. TCP acknowledgements, HARQ
  feedback and control signalling all use the other direction.
- UL throughput is lower than DL. This gNB uses a TDD configuration with more
  downlink than uplink resources.

Do not expect the KPM throughput and the iperf3 throughput to be numerically
equal. They are measured at different layers over different time windows.


**Our comparison (Task 4, Step 4):** Idle throughput and PRB usage were essentially zero. During DL traffic, DL throughput rose to **24.83 Mbit/s** with **23% DL PRBs**; during UL traffic, UL throughput rose to **12.52 Mbit/s** with **51% UL PRBs**. The clearest changes were **`DRB.UEThpDl` and `RRU.PrbTotDl` for DL** and **`DRB.UEThpUl` and `RRU.PrbTotUl` for UL**. The lower measured UL throughput is consistent with the DL-heavy TDD resource configuration. Small opposite-direction throughput is expected from acknowledgements and control signaling; throughput measured by iperf3 and KPM is not directly equal because of layer and sampling-window differences.

## 11. Task 5: Assemble the Procedure and Find Its Boundary — 15 points

### Step 1: Draw the full MSC — 7 points

Draw a Message Sequence Chart with **three** lifelines, in this order:

```text
KPM xApp        Near-RT RIC        gNB (E2 Agent)
```

Include these messages in the correct order and direction:

1. E2 Setup Request
2. E2 Setup Response
3. E42 Setup Request
4. E42 Setup Response
5. RIC Subscription Request (RAN_FUNC_ID 2)
6. RIC Subscription Response
7. RIC Indication carrying a KPM report (mark that it repeats periodically)

Label every message with your own evidence: a log file and a line number.
You may draw by hand or use Mermaid, draw.io, or another tool.

Scoring: correct order, 3 points; correct directions and endpoints, 2 points;
evidence labelled on every message, 2 points.


**Our MSC (Task 5, Step 1):**

```mermaid
sequenceDiagram
    participant X as KPM xApp
    participant R as Near-RT RIC
    participant G as gNB E2 Agent
    G->>R: E2 Setup Request - gnb.log line 137, ric.log line 30
    R-->>G: E2 Setup Response - gnb.log line 148
    X->>R: E42 Setup Request - xapp-hw.log line 22
    R-->>X: E42 Setup Response - xapp-hw.log line 23
    X->>R: RIC Subscription Request, KPM ID 2 - xapp-kpm.log line 26
    R-->>X: RIC Subscription Response - xapp-kpm.log line 27
    loop Periodic indications - 100 reports
        G-->>R: KPM measurement path via E2
        R-->>X: RIC Indication - xapp-kpm.log lines 30 and 404 and 954
    end
    Note over X,G: Hypothetical RIC Control Request from xApp via RIC to gNB - NOT observed
```

*The gNB-to-RIC KPM arrow indicates the protocol-level delivery path. The supplied positive observation is the KPM indication at the xApp, not a separate gNB-side KPM indication log line. RIC Control Request is explicitly hypothetical and was not sent.*

**Evidence:** `gnb.log:137,148`; `ric.log:30–31`; `xapp-hw.log:22–26`; `xapp-kpm.log:26–31,404,954`.

![Relevant E2 and KPM sequence log lines](images/task5-e2-e42-kpm-lines.png)

### Step 2: Separate capability, data and control — 5 points

Complete this table. Every row needs a specific log line as evidence.

| Claim | True in this lab? | Your evidence |
|---|---|---|
| The gNB supports the KPM Service Model | | |
| The RIC knows this gNB exists | | |
| An xApp receives KPM measurements from this gNB | | |
| An xApp changed the gNB scheduler | | |


**Our completed table (Task 5, Step 2):**

| Claim | True in this lab? | Your evidence |
|---|---|---|
| The gNB supports the KPM Service Model | Yes | `ric.log` line **31**, acceptance of RAN Function **2**; supported IDs in `xapp-hw.log` line **27** (line number from observed full output; the short grep screenshot shows identity at line 26) |
| The RIC knows this gNB exists | Yes | `ric.log` line **30**: PLMN **001.01**, Node ID **3584**, `ngran_gNB` |
| An xApp receives KPM measurements from this gNB | Yes | `xapp-kpm.log` lines **30–31**, first UE-level indication and UE ID; report **35** at line **404** |
| An xApp changed the gNB scheduler | No evidence of control in this session | No `RIC CONTROL REQUEST` or `CONTROL REQUEST tx` matches in the checked `xapp-kpm.log`, `xapp-hw.log`, `ric.log`, and `gnb.log` (terminal grep evidence) |

*Note: The absent-control claim necessarily uses a documented negative search across the logs rather than a positive line number. This is a limitation of the requested evidence format, not a fabricated log entry.*

### Step 3: The message that never appeared — 3 points

On your MSC from Step 1, mark the position where a **RIC Control Request**
would appear if an xApp were controlling the gNB. Use a dashed arrow or a note
to show that it did not occur in your run.

Briefly answer: which log line proves that KPM data reached the xApp, and which
**absent** event proves that no RAN control took place? Explain why the absence
of that event is legitimate evidence in this lab.


**Our answer (Task 5, Step 3):**

The first actual KPM report is shown by **`xapp-kpm.log` line 30** (`1 KPM ind_msg`), and the immediately following UE report header at **line 31** identifies `amf_ue_ngap_id = 4`. The downlink and uplink reports at lines **404** and **954** demonstrate measurement delivery under traffic.

A **RIC Control Request** would be initiated by an xApp toward the RIC and carried onward over E2 toward the gNB. This is marked as a **hypothetical, absent event** in our MSC, not an actual transmitted message. A case-insensitive search across `xapp-kpm.log`, `xapp-hw.log`, `ric.log` and `gnb.log` for `RIC CONTROL REQUEST` / `CONTROL REQUEST tx` yielded **`No RIC Control Request found`**. In combination with the monitoring-only xApp and the successful receipt of KPM Indications, that negative evidence supports the scoped claim that no RAN-control action was observed during this recorded lab session. It does not prove that RAN control is impossible in general.

![Negative RIC Control Request search](images/task5-control-request-absence.png)

## 12. Total

| Task | Points |
|---|---:|
| Task 1: E2 Setup and gNB identity | 25 |
| Task 2: E42 Setup and E2 node discovery | 15 |
| Task 3: KPM subscription and indication | 20 |
| Task 4: Idle, DL and UL comparison | 25 |
| Task 5: Full procedure and its boundary | 15 |
| **Total** | **100** |

## 13. Clean Up

Stop the components in reverse order: xApp, UE, gNB, RIC. The Core may stay
running.

## 14. When It Doesn't Work: Problems Caused by Environment Differences

The commands in this lab are the standard ones from OAI and FlexRIC
documentation, and should run as-is in a clean environment. But if your
machine also has other software installed, the following issues are the most
common. Work through them from top to bottom:

1. **gcc version mismatch.** Distributions such as Ubuntu 22.04 ship gcc 11 by
   default, and FlexRIC explicitly rejects gcc-11 (see Section 3.1). Switch
   compiler as described in section 1.1.1 of the FlexRIC README. **After
   switching, you must `rm -rf build` before re-running `cmake`**, or CMake
   will reuse the compiler cached from the previous run and the switch will
   have no effect.

2. **A leftover process is holding a port.** This usually happens when a
   previous gNB or UE was not shut down, and the new one fails to start with
   `Address already in use` (typically UDP `2152`). Check for leftover
   processes before starting:

   ```bash
   pgrep -af 'nr-softmodem|nr-uesoftmodem'
   ```

   If something is still running, stop it with `sudo pkill -f nr-softmodem` /
   `sudo pkill -f nr-uesoftmodem` and try again.

3. **The container IP is different from last time.** Docker assigns
   `oai-ext-dn`'s IP (and other containers') at startup, and it can change
   after the Core restarts or the container is rebuilt. This guide already
   handles that with the `$EXT_DN_IP` and `$UE_IP` variables (see Section 8.2),
   but if you split the commands across terminals, the variables will not
   follow you — re-run `echo` to confirm they are still set.

4. **`sudo` asks for a password.** On most teaching machines `sudo` is not
   passwordless. Be ready to type your password when starting the gNB, the UE,
   or running `cmake --install`. If a command appears to hang with no output,
   check whether it is waiting for a password rather than assuming it is
   frozen.

5. **E2 Setup, E42 Setup, and the KPM subscription all look fine, but
   `ping`/`iperf3` do not work at all.** If your machine also runs other
   software that modifies the Linux routing table, iptables, or nftables rules
   (container networking platforms, VPNs, virtualization environments, and
   similar), downlink packets returning to the host can be routed incorrectly
   instead of being delivered to the local `oaitun_ue1` interface. In this
   case, the control plane (E2/E42/subscription) will look completely normal,
   because none of that traffic uses this path — only the actual user-plane
   data fails. A first check:

   ```bash
   ip route get <the UE's IP address>
   ```

   If the result does not point to `oaitun_ue1`, or you know the host is
   running other network management tools (Kubernetes, container networking,
   a VPN client, etc.), this usually requires a change to the host's routing
   rules — it is not an OAI or FlexRIC problem. Ask your TA or system
   administrator for help; do not modify the system's routing configuration
   yourself.

6. **SELinux/AppArmor blocks a socket or the tun interface.** A few
   distributions enable stricter mandatory access control by default, which
   can prevent the rfsimulator socket from being created, or block creation of
   `oaitun_ue1`. If you see a permission-related `Permission denied` in a log
   even though you are sure you used `sudo`, check `dmesg | grep -i avc` or
   `journalctl -b | grep -i apparmor` for related entries.
