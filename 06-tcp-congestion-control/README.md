# TCP Performance and Congestion-Control Experiments

## 1. Laboratory Context

The Lab 3 exercise compares TCP behaviour under different congestion-control variants in the UTS Mininet OSPF topology. The handout explicitly names **Reno, Cubic and BBR** and asks students to compare throughput, TCP behaviour and the effect of competing flows.

The course notes provide experiment commands and test conditions, but do not provide the student's own measurement output. This page records the documented experiment design and separates it from the results still needed.

## 2. Algorithms in the Experiment

| Variant | How it is selected in the handout |
|---|---|
| TCP Reno | `-C reno` |
| TCP Cubic | `-C cubic` |
| TCP BBR | `-C bbr` |

The Lab 3 notes identify Cubic as the `iperf3` default in their option summary, but the comparison tasks explicitly select the variants so the test configuration is clear.

## 3. Baseline Test: h1 to h4

The handout starts an `iperf3` server on h4:

```bash
iperf3 -s
```

It starts a continuous ping to h5 and prepares a Wireshark capture on h1. The Reno baseline client command is:

```bash
iperf3 -c h4 -t 30 -O 5 -C reno -Z
```

The test uses:
- h1 as client and h4 as server;
- a 30-second transfer;
- a 5-second initial statistics exclusion;
- TCP Reno;
- zero-copy transfer.

The same command structure is used for the other variants by changing the algorithm argument:

```bash
iperf3 -c h4 -t 30 -O 5 -C cubic -Z
iperf3 -c h4 -t 30 -O 5 -C bbr -Z
```

## 4. Wireshark Analysis

After each run, the lab notes instruct students to stop the Wireshark capture, identify the data-transfer TCP stream and examine its throughput graph.

The handout gives this example filter:

```
tcp.stream eq 1
```

It notes that stream 0 is used by `iperf3` as a control connection to negotiate analysis options, while stream 1 is the data-transfer stream in the described test. The first packet in the selected data stream is identified by the SYN flag. The graph is opened through **Statistics → TCP Stream Graphs → Throughput**.

The notes ask students to qualitatively compare Reno, Cubic and BBR and identify the slow-start portion of the stream graph.

## 5. Path-Distance Experiment

The handout asks students to run the `iperf3` test against servers on other hosts or routers, including a nearby path such as h1 to r1 and more distant paths.

The item to observe is the maximum congestion-window value reported on the client side. The lab connects this observation to path delay and the **bandwidth-delay product**. The actual congestion-window values and path comparisons are not supplied in the notes and must come from the student's runs.

## 6. UDP Load Experiment

The Lab 3 notes also compare TCP behaviour with UDP load. The documented UDP commands are:

```bash
iperf3 -u -c h4 -t 30 -Z
iperf3 -u -c h4 -t 30 -Z -b 10M
```

The first command uses the default UDP target rate of 1 Mb/s. The second requests 10 Mb/s. The lab asks students to increase the offered load until packet loss is observed, compare sender-side and receiver-side bitrate, and monitor ping latency.

## 7. “Protocol Fight” — Competing Flows

The second Lab 3 task creates competing flows:

| Flow | Source | Destination | Traffic |
|---|---|---|---|
| Background TCP flow | h2 | h5 | Long TCP flow (the notes suggest 1000 seconds) |
| Contending UDP flow | h1 | h4 | UDP load increased in 10 Mb/s steps up to 100 Mb/s |
| Follow-up competing TCP flow | h1 | h4 | TCP flow added after the UDP flow is stopped |

The notes then ask students to investigate whether two TCP flows share bandwidth roughly equally and to compare same-algorithm and mixed-algorithm pairs:

- Reno versus Reno
- Cubic versus Cubic
- BBR versus BBR
- Reno versus Cubic
- Reno versus BBR
- Cubic versus BBR

These are the comparisons specified by the lab sheet; no fairness result or algorithm ranking is asserted here.

## 8. Results Record

The following experiment outputs were not present in the available subject files at the time this page was updated:

| Result required | Evidence needed |
|---|---|
| Reno throughput | `iperf3` client/server output |
| Cubic throughput | `iperf3` client/server output |
| BBR throughput | `iperf3` client/server output |
| Maximum congestion window by path | Client output or recorded terminal data |
| TCP stream throughput graphs | Wireshark screenshots or capture files |
| UDP packet loss and jitter | UDP `iperf3` output |
| TCP/UDP interaction | Throughput output and ping observations |
| Competing-flow fairness | Measurements from both TCP flows |

The result section should be completed from the original measurements. A single run should not be treated as proof that one congestion-control variant is universally better.

## Source

- *49202 Communication Protocols – Laboratory Notes: Laboratory 3*, 3 March 2021, Sections 4.1 “Basic functionality of iperf3” and 4.2 “Protocol Fight!”.
