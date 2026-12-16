# Lab 8: Channel Models and KPM Observation (Student Guide)

## 1. Lab Objectives

Lab 7 established the gNB–RIC–KPM xApp pipeline using the rfsimulator's default
"perfect channel," where the UE always receives a full-strength signal. This lab
enables the **channel model** feature built into the OAI rfsimulator on the same
pipeline. You will use telnet to adjust channel quality in real time, then use the
same KPM xApp as in Lab 7 to observe which metrics change as the channel
improves or degrades, and which do not.

The procedure is:

```text
Enable chanmod + telnet       → The gNB/UE rfsimulator starts applying channel models
→ Adjust noise_power_dB via telnet → Channel quality changes
→ KPM measurement (good channel)   → Record a baseline dataset
→ Degrade the channel via telnet   → Channel quality decreases
→ KPM measurement (bad channel)    → Record a second dataset and compare it with the baseline
```

After completing this lab, you should be able to:

1. Use telnet to inspect and modify OAI rfsimulator channel model parameters.
2. Identify which side and which model to modify to affect the transmission
   direction you want to observe.
3. Use KPM MCS distribution histograms to identify evidence of channel quality
   changes in the data plane.
4. Explain why PRB utilization alone cannot determine channel quality or
   throughput, extending the discussion of evidence boundaries in Lab 7.

**This lab assumes you have completed Lab 7**, have a working OAI + FlexRIC
environment, have added the `e2_agent` block to the gNB configuration, and have
already built the KPM xApp.

## 2. Files Produced in This Lab

| File | Purpose |
|---|---|
| `lab8-artifacts/gnb.log` | gNB: E2 Agent, channel model, and telnet initialization. |
| `lab8-artifacts/ue.log` | UE: PDU session establishment and PHY-layer SINR statistics. |
| `lab8-artifacts/xapp-kpm-good.log` | KPM subscription and measurements under good channel conditions. |
| `lab8-artifacts/xapp-kpm-bad.log` | KPM subscription and measurements under bad channel conditions. |

> **My environment note:** I used `~/openairinterface5g-v2.4.0` instead of the example directory `~/openairinterface5g`. My working 5GC used MCC `001`, MNC `01`, TAC `1`, AMF `192.168.70.132`, and gNB IP `192.168.70.129`. The example commands below are retained from the assignment; my actually executed commands used those environment-specific values. My `lab8-artifacts` logs remain on my Ubuntu VM and are not included in this screenshot-only ZIP.

## 3. Prerequisites

### 3.1 Environment requirements

| Item | Requirement | How to check |
|---|---|---|
| Completed Lab 7 | gNB/UE/RIC/KPM xApp all work correctly | Your own Lab 7 results |
| telnet client | Required | `which telnet` |
| OAI `telnetsrv` library | Not built by default; requires a one-time additional build | See Section 3.2 |

### 3.2 One-time build: Add telnetsrv

OAI provides the telnet server as an optional shared library. It is excluded from
the default build to reduce normal build time, rather than because the feature
is unstable. Build it once:

```bash
cd ~/openairinterface5g/cmake_targets
./build_oai --build-lib telnetsrv
```

Confirm that the library was built:

```bash
cd ~/openairinterface5g
ls cmake_targets/ran_build/build/libtelnetsrv.so
```

This command does not modify the `nr-softmodem` or `nr-uesoftmodem` binaries you
already built in Lab 7.

**My result:** `libtelnetsrv.so` was successfully built (741 KB). The initial build failed because `readline/history.h` was missing; installation of `libreadline-dev` resolved it.

![My telnetsrv build result](images/setup-telnetsrv.png)

### 3.3 Prepare configuration copies with channel models

Make new copies instead of editing the configuration files used in Lab 7, so
that the Lab 7 configuration remains available.

**gNB side**:

```bash
cd ~/openairinterface5g
cp ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf \
   ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.chanmod.conf
echo '@include "channelmod_rfsimu.conf"' >> ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.chanmod.conf
```

OAI already includes a channel model configuration file; you do not need to
write one yourself:

```bash
cd ~/openairinterface5g
cat ci-scripts/conf_files/channelmod_rfsimu.conf
```

Expect to see two AWGN models, `rfsimu_channel_enB0` (downlink) and
`rfsimu_channel_ue0` (uplink), each with fields such as `noise_power_dB`.

**UE side**: First check whether `ue.conf` already includes another channel
model configuration:

```bash
cd ~/openairinterface5g
grep -n "@include" targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf
```

Expect a line similar to:

```text
@include "channelmod_rfsimu_LEO_satellite.conf"
```

This line is intended for NTN satellite scenarios. It is normally inactive
because channel modeling is disabled. **This lab enables channel modeling, so
this line will conflict with the configuration we are adding**: both declare
the same top-level `channelmod` block. Remove it from the copy before adding
the new include:

```bash
cd ~/openairinterface5g
cp targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf \
   targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.chanmod.conf
sed -i '/@include "channelmod_rfsimu_LEO_satellite.conf"/d' \
   targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.chanmod.conf
echo '@include "channelmod_rfsimu.conf"' >> targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.chanmod.conf
```

**My implementation:** I created both `*.chanmod.conf` copies. Because my OAI build rejected the command-line option for `chanmod`, I added `options = ("chanmod");` to the `rfsimulator` blocks in those copies. The UE's include also required the absolute path to `ci-scripts/conf_files/channelmod_rfsimu.conf` to load successfully. The Lab 7 originals remained unchanged.

![My gNB channel-model configuration](images/setup-gnb-config.png)
![My UE channel-model configuration](images/setup-ue-config.png)

## 4. Start the System

### 4.1 Create the output directory

```bash
cd ~/openairinterface5g
mkdir -p lab8-artifacts
```

### 4.2 Terminal A: Near-RT RIC

Skip this step if the RIC from Lab 7 is still running. Otherwise:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
stdbuf -oL -eL ./build/examples/ric/nearRT-RIC \
  2>&1 | tee ../../../lab8-artifacts/ric.log
```

**My result:** The RIC started on `127.0.0.1:36421` (E2) and `127.0.0.1:36422` (E42), advertising KPM RAN Function ID 2.

![My RIC startup](images/setup-ric.png)

### 4.3 Terminal B: gNB with telnet + channel models

```bash
cd ~/openairinterface5g/cmake_targets/ran_build/build
sudo -E env RFSIMULATOR=server stdbuf -oL -eL ./nr-softmodem \
  -O ../../../ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.chanmod.conf \
  --rfsim --rfsimulator.options chanmod --telnetsrv \
  --gNBs.plmn_list.mcc 208 \
  --gNBs.plmn_list.mnc 95 \
  --gNBs.tracking_area_code 40960 \
  --gNBs.amf_ip_address.ipv4 192.168.70.132 \
  --gNBs.NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NG_AMF 192.168.70.129 \
  --gNBs.NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NGU 192.168.70.129 \
  2>&1 | tee ../../../lab8-artifacts/gnb.log
```

Wait until the log shows `Telnet server: module 4 = channelmod added to shell`
and an E2 Setup Response has been received before continuing.

**My result:** My gNB successfully received `NGSetupResponse` and `E2 SETUP RESPONSE rx`. My OAI version rejected both `--rfsimulator.options` and `--rfsimulator.[0].options`, so I enabled `chanmod` in the configuration copy instead. My telnet module was shown as `rfsimu` rather than the example's `channelmod`.

### 4.4 Terminal C: UE with telnet + channel models

First find the center frequency calculated by the gNB. As in Lab 7, do not copy
an old value:

```bash
cd ~/openairinterface5g
grep 'Command line parameters for OAI UE' lab8-artifacts/gnb.log
```

Copy the number after `-C` into the following command, replacing
`<FROM_GNB_LOG>` with the actual value:

```bash
cd ~/openairinterface5g/cmake_targets/ran_build/build
sudo -E RFSIMULATOR=127.0.0.1 stdbuf -oL -eL ./nr-uesoftmodem \
  -O ../../../targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.chanmod.conf \
  --rfsim -r 106 --numerology 1 --band 78 -C <FROM_GNB_LOG> \
  --rfsimulator.options chanmod --telnetsrv --telnetsrv.listenport 9091 \
  2>&1 | tee ../../../lab8-artifacts/ue.log
```

The UE uses `--telnetsrv.listenport 9091` because the gNB already occupies the
default telnet port, 9090. Both telnet servers run on localhost and cannot share
the same port.

After startup, **the UE will likely print `RAR reception failed` repeatedly and
fail to connect**. This is expected: with this machine's gain settings, the
default noise values in `channelmod_rfsimu.conf` are too severe to allow a
connection. This demonstrates that the channel model is actually taking effect.
The next step uses telnet to adjust the channel so the UE can connect.

**My result:** I started the UE using the frequency reported by my gNB: `3319680000 Hz`. The channel model was activated in `ue.chanmod.conf` rather than through the unsupported command-line option.

### 4.5 Use telnet to make the channel suitable for connection

Open a new terminal and connect to the gNB's telnet server:

```bash
telnet 127.0.0.1 9090
```

Once connected, enter the following at the telnet prompt, rather than in a
regular bash shell:

```text
channelmod modify 1 noise_power_dB -60
channelmod show current
```

Confirm that `noise` for `model 1 rfsimu_channel_ue0` is now `-60.000000`, then
enter `quit` to leave. If you cannot exit, you may close that terminal window.

Connect to the UE's telnet server in the same way:

```bash
telnet 127.0.0.1 9091
```

```text
channelmod modify 0 noise_power_dB -60
channelmod show current
```

Confirm that `noise` for `model 0 rfsimu_channel_enB0` is now `-60.000000`.

Return to Terminal C. The UE should connect during its next PRACH retry,
usually within a few seconds.

**My result:** Both telnet changes succeeded; the model-owner output was observed on each side. See Task 1 screenshots.

### 4.6 Confirm the UE has a PDU session

```bash
ip -br addr show oaitun_ue1
```

Record the UE IP address; you will need it later.

**My UE IP:** `10.0.0.2/24`.

![My UE PDU session](images/setup-ue-ip.png)

## 5. Submission Format

Every question requires screenshots **and** a brief explanation.

## 6. Task 1: Confirm the Channel Models Are Active — 15 points

The channel configuration defines `rfsimu_channel_enB0` (downlink) and
`rfsimu_channel_ue0` (uplink), but the gNB and UE each use only one model. The gNB
receives uplink signals, so it applies `ue0`; the UE receives downlink signals,
so it applies `enB0`. Reconnect to both telnet servers and inspect the current
state without modifying it:

```bash
telnet 127.0.0.1 9090
```
```text
channelmod show current
```

```bash
telnet 127.0.0.1 9091
```
```text
channelmod show current
```

Record:

```text
Model index in use by the gNB (port 9090, owner = rfsimulator) = 1
Model name = rfsimu_channel_ue0
Current noise_power_dB = -60

Model index in use by the UE (port 9091, owner = rfsimulator) = 0
Model name = rfsimu_channel_enB0
Current noise_power_dB = -60
```

Submit two screenshots: one of the gNB's `channelmod show current` output and
one of the UE's. Both must show the `model owner` line.

**My gNB evidence:**

![My gNB channel model and noise setting](images/task1-gnb-telnet.png)

**My UE evidence:**

![My UE channel model and noise setting](images/task1-ue-telnet.png)

Short answer: The same `channelmod_rfsimu.conf` defines both
`rfsimu_channel_enB0` and `rfsimu_channel_ue0`, but only one model on each side is
marked `owner: rfsimulator`. What does this tell you about how the channel
models are applied to the uplink and downlink directions?

**My answer:** Each RFsim process applies a channel model to the waveform it receives. The gNB owns model 1 (`rfsimu_channel_ue0`) for the uplink received from the UE, while the UE owns model 0 (`rfsimu_channel_enB0`) for the downlink received from the gNB. This lets me change downlink noise at the UE without changing the gNB's uplink noise setting.

Grading: Six fields, 6 points; two screenshots, 6 points; short answer, 3 points.

## 7. Run the Good-Channel KPM Measurement (data collection, not graded)

In Terminal E, start the iperf3 server and look up the addresses, using the same
method as Lab 7, Section 8.2:

```bash
docker exec -d oai-ext-dn iperf3 -s
docker exec oai-ext-dn ss -lntp | grep 5201

EXT_DN_IP=$(docker inspect -f \
  '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' oai-ext-dn)
echo "$EXT_DN_IP"

UE_IP=$(ip -br addr show oaitun_ue1 | awk '{print $3}' | cut -d/ -f1)
echo "$UE_IP"
```

> These two variables are available only in the terminal where you set them.
> Run the `iperf3` commands in Sections 7 and 9 in that same terminal.

In Terminal D, start the KPM xApp. If you already built `xapp_kpm_moni` in Lab 7,
you can skip rebuilding it and simply confirm that the file is still present:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
ls build/examples/xApp/c/monitor/xapp_kpm_moni || \
  cmake --build build --target xapp_kpm_moni -j"$(nproc)"

XAPP_DURATION=40 stdbuf -oL -eL \
  ./build/examples/xApp/c/monitor/xapp_kpm_moni \
  2>&1 | tee ../../../lab8-artifacts/xapp-kpm-good.log
```

Then follow this schedule in Terminal E:

| Time after xApp startup | Action |
|---|---|
| 0–8 seconds | Do nothing |
| At about 8 seconds | `iperf3 -B $UE_IP -c $EXT_DN_IP -R -t 25` (DL, about 25 seconds) |
| Until 40 seconds | Let the xApp exit on its own |

**Save the iperf3 results summary from this run**; you will need it for Task 2.

**My actual measurement:** I automated the xApp/iperf3 timing in a single Ubuntu terminal. External DN IP was `192.168.70.135`, UE IP `10.0.0.2`, and the 25-second good-channel iperf3 receiver average was **9.85 Mbits/sec**.

![My good-channel iperf3 result](images/task2-iperf-good.png)

## 8. Task 2: Good-Channel KPM Evidence — 20 points

Analyze `lab8-artifacts/xapp-kpm-good.log`. Find a **UE-level** report containing
fields such as `DRB.UEThpDl` and `RRU.PrbTotDl`. Choose one from the middle of the
iperf3 run, when the values are stable; avoid the transition periods of about
two seconds at either end. Also find the SINR for that period in the UE log:

```bash
grep 'SINR' lab8-artifacts/ue.log | tail -1
```

Record:

```text
SINR in the UE log = not available (no actual SINR entry in my captured UE log) dB
Peak DRB.UEThpDl received by KPM during this period = 17245.41 kbps
Corresponding RRU.PrbTotDl = 58 %
Corresponding DRB.RlcSduDelayDl = 8376.32 µs
```

Submit two screenshots: the selected KPM report and the SINR line in the UE log.

**My KPM evidence:** The log-based peak extraction returned the figures above. A sample during active DL (report 16) was `DRB.UEThpDl = 12909.97 kbps`, `RRU.PrbTotDl = 56 %`, and `DRB.RlcSduDelayDl = 41836.77 µs`. The peak corresponds to another report; the relevant peak output is shown below. The complete `ue.log` and `xapp-kpm-good.log` are on my VM, not inside this ZIP.

![My good-channel KPM output, beginning](images/task2-kpm-good-1.png)
![My good-channel KPM output, continuation](images/task2-kpm-good-2.png)
![My measured peak values](images/task4-peaks.png)

**My missing SINR evidence:** Neither `grep 'SINR'` nor a case-insensitive `sinr|snr` search produced a SINR reading in the UE log. A broader search showed RSRP information but no measured SINR. I have not substituted an invented SINR value.

![My UE PHY log search result](images/task2-sinr-search.png)

Short answer: What channel quality would you expect from this SINR value? Is
that expectation consistent with the throughput and PRB utilization reported
by KPM?

**My answer:** I cannot interpret a measured SINR because my UE log did not output one. I did configure the good AWGN model to `noise_power_dB = -60`, and my KPM output recorded a peak downlink throughput of `17245.41 kbps` at `58 %` PRB utilization. These are consistent with a working downlink, but do not establish a numeric SINR.

Grading: Four fields, 6 points; two screenshots, 6 points; short answer, 8 points.

## 9. Degrade the Channel and Measure Again (data collection, not graded)

Connect to the UE's telnet server and increase the downlink channel noise to
degrade the channel:

```bash
telnet 127.0.0.1 9091
```
```text
channelmod modify 0 noise_power_dB -5
channelmod show current
```

Confirm that `noise` is now `-5.000000`, then leave telnet. **Change only the UE
side this time**. Leave the gNB side (uplink) at the `-60` value set in
Section 4.5.

Run another measurement:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
XAPP_DURATION=30 stdbuf -oL -eL \
  ./build/examples/xApp/c/monitor/xapp_kpm_moni \
  2>&1 | tee ../../../lab8-artifacts/xapp-kpm-bad.log
```

| Time after xApp startup | Action |
|---|---|
| 0–6 seconds | Do nothing |
| At about 6 seconds | `iperf3 -B $UE_IP -c $EXT_DN_IP -R -t 15` (DL, about 15 seconds) |
| Until 30 seconds | Let the xApp exit on its own |

**Save the iperf3 results summary from this run as well.**

**My result:** I changed only UE model 0 to `-5 dB`. My 15-second bad-channel iperf3 receiver average was **6.71 Mbits/sec**, compared with **9.85 Mbits/sec** in the good condition (approximately **31.9 % lower**). The test durations differ, so I compared rates rather than total bytes.

![My bad-channel telnet setting](images/task3-bad-telnet.png)
![My bad-channel iperf3 result](images/task3-iperf-bad.png)

## 10. Task 3: Bad-Channel KPM Evidence and Comparison — 30 points

Analyze `lab8-artifacts/xapp-kpm-bad.log` and compare it with the good-channel
data from Task 2.

### Basic comparison table — 14 points

Use the same method as Task 2: select one report from the stable period and
check the corresponding SINR in the UE log. Complete the table:

| Metric | Good channel (Task 2) | Bad channel |
|---|---|---|
| `noise_power_dB` set via telnet | -60 | -5 |
| SINR in the UE log | Not available in my UE log | Not available in my UE log |
| Peak `DRB.UEThpDl` | 17245.41 kbps | 8814.86 kbps |
| `RRU.PrbTotDl` | 58 % | 60 % |
| `DRB.RlcSduDelayDl` | 8376.32 µs | 233922.51 µs |

Submit a screenshot of a bad-channel KPM report and a screenshot of the
bad-channel SINR in the UE log.

**My evidence:** The bad-channel KPM log contains UE-level reports (e.g. report 16: `DRB.UEThpDl = 7970.00 kbps`, `RRU.PrbTotDl = 73 %`, `DRB.RlcSduDelayDl = 334003.59 µs`). The peak-selection script found `8814.86 kbps` with `60 %` PRB and `233922.51 µs` RLC SDU delay. There is no corresponding SINR log screenshot because the UE log did not record SINR.

![My bad-channel KPM output, beginning](images/task3-kpm-bad-1.png)
![My bad-channel KPM output, continuation](images/task3-kpm-bad-2.png)
![My good/bad peak extraction](images/task4-peaks.png)

### Shift in the MCS distribution — 16 points

`CARR.PDSCHMCSDist[BinX=..][BinY=..][BinZ=..]` contains **cumulative counters**.
They accumulate from RIC/gNB startup and are not reset for each measurement.
When comparing the two logs, looking only at which total is larger is
insufficient. Look for bins whose counts are much higher in the bad-channel log
than in the good-channel log.

Find the **last complete set** of `CARR.PDSCHMCSDist` entries in each log, from
`BinZ=0` through `BinZ=28`. `BinX` is fixed and can be ignored:

```bash
grep "PDSCHMCSDist" lab8-artifacts/xapp-kpm-good.log | tail -29
grep "PDSCHMCSDist" lab8-artifacts/xapp-kpm-bad.log | tail -29
```

Record:

```text
Good channel: bin with the largest count (BinZ) = not available, approximate count = not available
Bad channel: bin with the largest count (BinZ) = not available, approximate count = not available
In the bad-channel log, which bins have counts at least ten times those of the same bins in the good-channel log?
List the bin numbers: not determinable from the captured logs
```

Submit one screenshot highlighting the same low-MCS bin, or neighboring
low-MCS bins, in both the good-channel and bad-channel results.

**My evidence and limitation:** `grep "PDSCHMCSDist"` returned **no lines** from either KPM output log. The installed FlexRIC measurement-name catalogue includes `CARR.PDSCHMCSDist.BinX.BinY.BinZ`, but this only proves the name is listed; it does not prove that my gNB advertised, subscribed to, or delivered this measurement. I therefore cannot supply a real MCS histogram or a valid bin-to-bin numerical comparison from this run.

![My empty MCS searches for both logs](images/task3-mcs-empty.png)
![My measurement catalogue entry](images/task3-mcs-catalogue.png)

Short answer: Did the bin with the largest count change under bad channel
conditions? If it did not, what does that mean? Where should you look for the
actual evidence of channel degradation?

**My answer:** I cannot determine whether the most-populated bin changed because the MCS distribution was not present in my KPM logs. Even if the largest cumulative bin stayed unchanged, that would not mean the channel had not degraded: the counters also include transmissions from before the noise change. The proper comparison would examine increases in the same low-MCS bins between the two observations, together with the SINR trend. In my available data, the measured throughput decrease and longer RLC SDU delay provide performance evidence, but they are not substitutes for the required MCS histogram.

Grading: Comparison table, 14 points (2 points for each of the five bad-channel
metric values, plus 4 points for the correct overall trend); MCS distribution
entries, 10 points; short answer, 6 points.

## 11. Task 4: Why PRB Utilization Alone Cannot Explain the Throughput Drop — 20 points

Using the peak `DRB.UEThpDl` and corresponding `RRU.PrbTotDl` recorded in Tasks 2
and 3, calculate the average data rate carried per 1% PRB utilization:

```text
Good channel: DRB.UEThpDl ÷ RRU.PrbTotDl = 17245.41 / 58 = 297.33 kbps per 1% PRB utilization
Bad channel: DRB.UEThpDl ÷ RRU.PrbTotDl = 8814.86 / 60 = 146.91 kbps per 1% PRB utilization
Ratio (good ÷ bad) ≈ 2.02 times
```

![My calculation inputs from real KPM measurements](images/task4-peaks.png)

Short answers:

1. What incorrect conclusion might someone draw by looking only at
   `RRU.PrbTotDl`, given that the good-channel and bad-channel values are
   actually very close?

   **My answer:** Since PRB utilization was 58% in the good condition and 60% in the bad condition, I might incorrectly conclude that downlink performance was almost unchanged. In reality, my peak downlink throughput fell from 17245.41 kbps to 8814.86 kbps.

2. Which field or fields contain the evidence that distinguishes the two
   channel conditions?

   **My answer:** My measured `DRB.UEThpDl` and `DRB.RlcSduDelayDl` distinguish their performance, and the telnet `noise_power_dB` setting confirms the experimental change. SINR and MCS would directly support a PHY-layer interpretation, but those values were not available in my captured logs.

3. Which conclusion from Lab 7 is being demonstrated again here in a different
   situation?

   **My answer:** A single KPI cannot explain overall RAN performance. As in my Lab 7 traffic comparison, I must interpret resource utilization together with throughput and other relevant measurements.

Grading: Three calculation fields, 6 points; the three short answers are worth
5, 4, and 5 points respectively, for a total of 14 points.

## 12. Task 5: What This Experiment Demonstrates, and What It Does Not — 15 points

Complete the table. Each row requires one line of concrete evidence, such as a
log entry, a numerical value, or command output.

| Statement | Supported by this experiment? | Your evidence |
|---|---|---|
| Increasing `noise_power_dB` degrades the quality of the downlink signal received by the UE | **Partially supported**: the experiment shows degraded downlink performance, but not a measured UE SINR | UE telnet model 0 changed from `-60` to `-5` dB (`task1-ue-telnet.png`, `task3-bad-telnet.png`); iperf3 DL receiver throughput fell from `9.85` to `6.71 Mbits/sec` (`task2-iperf-good.png`, `task3-iperf-bad.png`). |
| This experiment proves that a weaker signal in the real world will always cause exactly the same proportional drop in throughput | **No** | These measurements represent only two RFsim/AWGN settings. The observed throughput ratio `9.85/6.71 ≈ 1.47` is specific to my run and is not a universal physical law. |
| `RRU.PrbTotDl` alone can determine whether channel quality is good or bad | **No** | KPM peaks show very similar PRB utilization (`58%` vs `60%`) but different DL throughput (`17245.41` vs `8814.86 kbps`) (`task4-peaks.png`). |
| This AWGN channel model simulates real-world multipath fading | **No** | The telnet output identifies model 0 as `type AWGN` (`task1-ue-telnet.png`); the present experiment varies added noise, not a validated real-world multipath profile. |

Short answer: Besides `noise_power_dB`, which parameter names appear in the
help text for `channelmod modify`? Why were they not used in this experiment?

**My answer:** I did not capture the `channelmod modify` help text in my screenshots, so I cannot verify its exact set of supported parameter names for this OAI build. My `channelmod show current` output displays other model properties such as `path loss`, `max path delay`, `max Doppler`, `ricean fact`, `angle of arrival`, `channel offset`, and `forget factor`; these are visible properties, **not a verified list of modifiable parameters**. I left them unchanged to isolate the effect of `noise_power_dB` on the downlink AWGN model.

Grading: Four rows at 3 points each, 12 points total; short answer, 3 points.

## 13. Total

| Task | Points |
|---|---:|
| Task 1: Confirm the channel models are active | 15 |
| Task 2: Good-channel KPM evidence | 20 |
| Task 3: Bad-channel KPM evidence and comparison | 30 |
| Task 4: Why PRB utilization alone cannot explain throughput | 20 |
| Task 5: What this experiment demonstrates, and what it does not | 15 |
| **Total** | **100** |

## 14. Clean Up

Stop the components in reverse order: xApp, UE, gNB, then RIC. The Core can
continue running. If you return to Lab 7 afterward, use the original Lab 7
configuration files rather than the `*.chanmod.conf` copies created here;
otherwise, the channel models will remain in effect in subsequent experiments.

## 15. When It Doesn't Work: Problems Caused by Environment Differences

1. **`unknown option: --rfsimulator.options`, followed by immediate exit.**
   The correct option is `--rfsimulator.[0].options`, including `[0]`, rather
   than `--rfsimulator.options`. Omitting `[0]` is not silently ignored; the
   program treats it as an unknown option near the end of startup and exits.

2. **The gNB and UE telnet servers need different ports.** Both run on
   localhost and default to `9090`. The UE must use
   `--telnetsrv.listenport 9091`, or another available port, to avoid a conflict.

3. **Configuration conflict: `channelmod = {...}` appears twice in the same
   configuration.** If the original
   `@include "channelmod_rfsimu_LEO_satellite.conf"` was not removed from
   `ue.chanmod.conf`, it and the newly added
   `@include "channelmod_rfsimu.conf"` both declare the top-level `channelmod`
   block, causing a configuration parsing conflict. Section 3.3 handles this;
   follow the same procedure if you created your own configuration copy.

4. **The UE repeatedly prints `RAR reception failed`, and `oaitun_ue1` never
   appears.** This is expected, as explained in Section 4.4; the program has
   not crashed. First lower `noise_power_dB` on both the gNB and UE via telnet
   (Section 4.5). The UE should connect on its next PRACH retry. If it still
   cannot connect, check that you modified the correct side and model:
   downlink changes belong on **model 0** through the **UE** telnet server
   (9091); uplink changes belong on **model 1** through the **gNB** telnet
   server (9090). Changing an unused model produces no error, but does not
   affect the connection.

5. **The log prints `library libtelnetsrv_gnb.so is not loaded`.** This is
   normal. The gNB has no dedicated telnet extension module, and its absence
   does not affect channel modeling or telnet operation. Ignore this message.

6. **`telnet: command not found`.** Most teaching machines do not have the
   telnet client installed by default. This is the client used to connect to
   the server, separate from the `telnetsrv` server library built earlier.
   Install it with your distribution's package manager, for example
   `apt install telnet` on Debian/Ubuntu.

7. **Other issues, such as gcc versions, ports left occupied, sudo passwords,
   and changing container IP addresses**, are the same as in Lab 7. Refer to
   the corresponding sections of the Lab 7 guide.
