# Network Throughput Analysis

## Overview

This section documents the network throughput analysis component of the Communication Protocols (49202) laboratory work undertaken as part of the Master of Engineering (Telecommunications) program at the University of Technology Sydney (UTS).

Throughput analysis examines how much data is transferred over a defined period. Wireshark can be used to inspect packet timing, packet lengths and traffic statistics, while a controlled Mininet environment can provide a repeatable setting for network experiments.

This page sets out the measurement approach and record templates. No throughput values or experimental conclusions are asserted here; those must be added from the actual laboratory measurements.

## Objectives

- Understand throughput and related performance metrics.
- Identify the traffic flow and measurement interval being analysed.
- Use Wireshark statistics and I/O graphs to examine traffic over time.
- Calculate throughput from a clearly defined byte count and time interval.
- Distinguish link/network traffic volume from application-level useful data.
- Document measurement conditions and limitations.

## Tools and Environment

| Tool | Purpose |
|---|---|
| Wireshark | Inspect packet lengths, timestamps, conversations and traffic graphs |
| Mininet | Emulate the network environment used for traffic experiments |
| VMware | Virtualised laboratory environment, where applicable |

## Key Performance Metrics

| Metric | Description |
|---|---|
| Throughput | Amount of data transferred over a defined interval, usually expressed in bits per second |
| Goodput | Rate of useful application data delivered, excluding protocol overhead and retransmitted data |
| Latency | Time taken for data to travel between endpoints or for a defined exchange |
| Round-trip time (RTT) | Time for a packet to travel to the remote endpoint and for a response to return |
| Packet loss | Packets that fail to reach the intended destination, as established by the measurement method |

Throughput and goodput are not interchangeable. The measurement layer and byte-counting method must be stated.

## Throughput Calculation

For a defined interval:

`Throughput (bits/s) = (Bytes transferred × 8) / Elapsed time (s)`

For example, the calculation requires two measured inputs: the number of bytes counted at the chosen protocol layer and the elapsed time over which those bytes were transferred. Do not insert estimated values into the laboratory results.

For a rate in megabits per second using decimal units:

`Throughput (Mb/s) = Throughput (bits/s) / 1,000,000`

State whether the byte count represents complete frames, IP packets, TCP payload or application data. Different layers include different amounts of protocol overhead.

## Wireshark Analysis Workflow

### 1. Select the traffic of interest

Open the relevant capture and identify the source and destination endpoints or the TCP stream being measured. Use a display filter where needed to isolate the flow.

### 2. Define the measurement interval

Identify the start and end of the transfer. Use packet timestamps and a consistent rule for selecting the first and last relevant packets.

### 3. Inspect traffic statistics

Use Wireshark statistics, such as **Statistics → Conversations** and **Statistics → I/O Graphs**, to examine traffic volume and behaviour over time.

### 4. Configure the I/O graph

Choose the appropriate display filter, time interval and axis units for the intended analysis. Record the graph configuration, including whether the graph represents packets, bytes or bits per interval.

### 5. Calculate and check the rate

Use the byte count and elapsed time that correspond to the stated measurement layer and interval. Check that the calculation is consistent with the graph and the capture boundaries.

### 6. Record limitations

Note whether the capture began after traffic started, ended before the transfer completed, or may have missed packets. These conditions can affect the calculated rate.

## Useful Display Filters

| Purpose | Example filter |
|---|---|
| Show TCP traffic | `tcp` |
| Show TCP data segments with payload | `tcp.len > 0` |
| Show UDP traffic | `udp` |
| Show packets larger than a selected frame length | `frame.len > 1000` |
| Select a specific TCP stream | `tcp.stream eq 0` |

The stream number and numerical thresholds above are illustrative. Use values appropriate to the actual capture and document why each filter was chosen.

## Measurement Record

Complete this table for each actual throughput test:

| Item | Laboratory record |
|---|---|
| Capture filename | To be recorded |
| Test description | To be recorded |
| Source and destination | To be recorded |
| Protocol or stream | To be recorded |
| Measurement layer | To be specified |
| Start time | To be recorded from capture |
| End time | To be recorded from capture |
| Elapsed time | To be calculated |
| Bytes counted | To be measured |
| Calculated throughput | To be calculated |
| Graph interval and units | To be recorded |
| Limitations | To be documented |

## Comparing Measurements

When comparing multiple runs, keep the test conditions consistent or explicitly record the differences. Relevant conditions may include:

- Network topology and link capacity.
- Traffic direction and endpoints.
- Transfer size and duration.
- Number of concurrent flows.
- Network delay and packet-loss settings, if configured.
- TCP congestion-control algorithm, where applicable.
- Measurement interval and protocol layer.

A comparison is only meaningful when the measurement method and test conditions are understood.

## Evidence

Add genuine laboratory evidence to the repository's `screenshots/` directory. Suitable evidence may include:

- Wireshark I/O Graphs with visible filter and axis settings.
- Conversation statistics for the measured endpoints.
- Packet timestamps supporting the measurement interval.
- A calculation table based on recorded capture values.

Suggested filenames:

- `throughput-io-graph.png`
- `throughput-conversation-statistics.png`
- `throughput-measurement-record.png`

Do not create screenshots or numerical results to fill gaps in the evidence.

## Interpretation Considerations

- A short capture may not represent steady-state performance.
- A capture that starts late or stops early may omit part of the transfer.
- Link-layer frame bytes, IP packet bytes and TCP payload bytes produce different throughput measures.
- Retransmissions and protocol overhead affect the relationship between throughput and goodput.
- Capturing traffic on a busy or overloaded host can affect capture completeness.
- The measurement interval and units must be stated alongside every reported result.

## Learning Outcomes

This exercise develops the ability to measure and interpret data-transfer rates from packet captures. It also reinforces the importance of defining measurement boundaries, accounting for protocol overhead and comparing results under controlled conditions.

## Academic Context

**Subject:** Communication Protocols (49202)  
**Degree:** Master of Engineering – Telecommunications  
**Institution:** University of Technology Sydney (UTS)
