# Network Throughput Analysis — Lab 2 and Lab 3

## 1. Laboratory Context

The subject notes describe two complementary ways to examine network performance:

- Wireshark statistics and graphs, including I/O Graphs and TCP stream graphs.
- `iperf3`, which generates test traffic and reports throughput from sender and receiver perspectives.

The lab exercises ask students to measure, repeat and compare performance. The source notes do not contain the student's own numeric throughput results, so no measured Mbps values are stated here.

## 2. Wireshark Performance Tools in Lab 2

The Lab 2 notes describe these Wireshark functions:

| Wireshark menu | Information examined |
|---|---|
| **Statistics → I/O Graph** | I/O throughput as a function of time; graph units can be changed, for example to bytes per second |
| **Statistics → Flow Graph** | Packet exchanges between hosts |
| **Statistics → TCP Stream Graphs** | TCP sequence number, round-trip time, window size or throughput as a function of time |

The handout describes the I/O Graph as a way to plot traffic over time and compare traffic behaviour with the relevant capture interval.

## 3. Lab 3 Throughput Test

The Lab 3 baseline uses h1 as the `iperf3` client and h4 as the server.

On h4:

```bash
iperf3 -s
```

On h1, the handout specifies:

```bash
iperf3 -c h4 -t 30 -O 5 -C reno -Z
```

The run is configured for 30 seconds, excludes the initial 5 seconds from the reported statistics, selects Reno and requests zero-copy transfer. The notes state that the output reports total throughput from the sender and receiver perspectives.

The exercise asks students to repeat the test, record average throughput for each run, examine variation within and between runs, and consider the impact on ping latency.

## 4. Throughput and Related Metrics

| Metric | Meaning in the experiment |
|---|---|
| Sender throughput | Data-transfer rate reported at the sending endpoint |
| Receiver throughput | Data-transfer rate reported at the receiving endpoint |
| Average throughput | Mean of the measured run values, calculated using the same reporting basis |
| Ping latency | Round-trip delay observed by the ICMP ping process |
| UDP packet loss | Proportion of transmitted UDP datagrams not received |
| UDP jitter | Variation in packet arrival timing reported by the test |

The sender and receiver rates may differ, particularly when loss or congestion affects the traffic. The reason for any difference must be established from the actual run output and capture rather than assumed.

## 5. UDP Throughput Exercise

The Lab 3 notes specify a UDP test using the default target bandwidth:

```bash
iperf3 -u -c h4 -t 30 -Z
```

The notes state that the default UDP target bandwidth is **1 Mb/s**. The exercise then increases offered load, with this example command:

```bash
iperf3 -u -c h4 -t 30 -Z -b 10M
```

The exercise asks students to increase the offered bandwidth until packet loss appears, compare client-side and server-side bitrates, and observe ping latency as the offered load increases.

## 6. Measurement Definitions

For a capture-based calculation where the byte count and time interval are known:

```text
Throughput (bit/s) = (bytes transferred × 8) / elapsed time (s)
```

The measurement must state what bytes were counted (for example, frame bytes, IP packet bytes or TCP payload bytes) and the start/end rule used for the interval. This calculated rate should not be mixed with `iperf3`'s application-level summary without explaining the measurement basis.

## 7. Results Status

The lab handout provides the test setup and asks for repeated measurements, but the actual `iperf3` terminal output, ping output and Wireshark performance graph from the student's runs were not present in the available files.

| Required result | Status |
|---|---|
| Reno sender/receiver throughput | Original run output needed |
| Average across repeated Reno runs | Run data needed |
| Ping latency during transfer | Ping output needed |
| UDP 1 Mb/s loss/jitter | UDP run output needed |
| UDP higher-load bitrate/loss | Run output needed |
| Wireshark I/O Graph | Student screenshot or capture needed |

No fabricated values or comparison conclusions are included.

## Source

- *49202 Communication Protocols – Laboratory Notes: Laboratory 2*, 2 March 2023, Section 3.4, “Performance Analysis”.
- *49202 Communication Protocols – Laboratory Notes: Laboratory 3*, 3 March 2021, Section 4.1, “Basic functionality of iperf3”.
