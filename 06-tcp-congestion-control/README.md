# TCP Performance and Congestion-Control Analysis

## Overview

This section documents the TCP performance and congestion-control component of the Communication Protocols (49202) laboratory work undertaken as part of the Master of Engineering (Telecommunications) program at the University of Technology Sydney (UTS).

TCP congestion control regulates the amount of data a sender injects into the network to reduce the likelihood of congestion. Different congestion-control algorithms can respond differently to changing network conditions. A meaningful comparison therefore requires clearly defined test conditions and measurements.

This page provides a framework for documenting the laboratory experiments. The algorithms tested, commands, configuration values and measured results must be entered from the original laboratory work; they are not assumed here.

## Objectives

- Understand the purpose of TCP congestion control.
- Identify the congestion-control algorithms actually used in the laboratory.
- Conduct or document TCP performance tests under defined conditions.
- Examine throughput and other relevant TCP performance indicators.
- Compare results only when test conditions and measurement methods are consistent.
- Interpret the effect of network conditions using packet-level evidence.

## Background

TCP congestion control helps a sender adapt its transmission behaviour to the capacity available in the network. It is distinct from TCP flow control, which uses the receiver-advertised window to prevent a sender from overwhelming the receiver.

Important concepts include:

| Concept | Description |
|---|---|
| Congestion window (cwnd) | Sender-side limit on the amount of unacknowledged data that may be in flight due to congestion control |
| Slow start | TCP congestion-control phase used to increase the sending rate rapidly under defined conditions |
| Congestion avoidance | Behaviour used to increase the congestion window more cautiously |
| Slow-start threshold (ssthresh) | Threshold used by TCP congestion-control algorithms to determine changes in congestion-control behaviour |
| RTT | Round-trip time of a packet and its acknowledgement |
| Loss response | Algorithm behaviour after detecting or inferring packet loss or congestion |
| Retransmission | Re-sending of TCP data when the sender determines that it is necessary |

The exact behaviour depends on the TCP implementation and congestion-control algorithm. Do not assume every algorithm uses identical mechanisms or responds identically to the same network condition.

## Experimental Environment

Document the environment used in the actual laboratory:

| Item | Laboratory configuration |
|---|---|
| Virtualisation environment | To be recorded |
| Network emulator | To be recorded |
| Mininet topology | To be recorded |
| Host operating system and version | To be recorded |
| TCP congestion-control algorithm(s) | To be recorded from the experiment |
| Link bandwidth or capacity | To be recorded if configured |
| Network delay or RTT setting | To be recorded if configured |
| Packet-loss setting | To be recorded if configured |
| Traffic-generation tool and command | To be recorded |
| Capture method | To be recorded |

## Experimental Workflow

### 1. Establish the baseline

Record the network topology, host configuration and baseline conditions before comparing algorithms. Confirm which parameters are held constant across tests.

### 2. Identify the congestion-control configuration

Record the algorithm configured on the sending host for each test. Use the laboratory's actual procedure to verify the active algorithm before generating traffic.

### 3. Generate TCP traffic

Run the traffic workload specified in the laboratory. Record the command, endpoints, transfer size or duration and number of concurrent flows.

### 4. Capture and collect measurements

Use the laboratory's measurement method to collect the relevant performance data. Where packet captures are used, record the capture filename and the stream or endpoints analysed.

### 5. Repeat under comparable conditions

Run each algorithm under the same workload and network conditions when the purpose is a direct comparison. Record any unavoidable differences between runs.

### 6. Analyse and compare

Calculate the performance metrics using a consistent method. Relate differences to the observed network conditions and packet-level evidence without assuming that one algorithm must always perform best.

## Performance Metrics

| Metric | Why it matters |
|---|---|
| Throughput | Indicates the data-transfer rate achieved during the measurement interval |
| Goodput | Indicates the rate of useful application data delivered |
| RTT | Helps describe path delay and its variation |
| Retransmissions | Can indicate data loss or other delivery problems, subject to capture limitations |
| Packet loss | Helps characterise network conditions when measured reliably |
| Congestion-window behaviour | Helps explain how the sender adjusts outstanding data, if the data is available |
| Fairness | Can be considered when multiple flows share a bottleneck |

Only report metrics that were actually collected or can be reliably derived from the available evidence.

## Comparison Record

Use one row per test run:

| Item | Algorithm / Run 1 | Algorithm / Run 2 |
|---|---|---|
| Algorithm name | To be recorded | To be recorded |
| Test duration | To be recorded | To be recorded |
| Workload | To be recorded | To be recorded |
| Network conditions | To be recorded | To be recorded |
| Throughput | To be measured | To be measured |
| RTT | To be measured, if available | To be measured, if available |
| Retransmissions | To be measured, if available | To be measured, if available |
| Other observations | To be recorded | To be recorded |

Add more columns or a separate table if the laboratory tested more than two algorithms. Do not populate this table with estimated or illustrative results.

## Analysis Questions

Use these questions to structure the interpretation after the experimental evidence has been collected:

1. Which congestion-control algorithms were tested, and how was each one verified?
2. Were the topology, traffic workload and network conditions consistent between runs?
3. How did measured throughput or goodput differ between runs?
4. Did RTT, retransmissions or packet loss vary during the tests?
5. Is there packet-level evidence that helps explain the observed differences?
6. What limitations affect the comparison, such as capture completeness, run duration or measurement variability?

A conclusion should distinguish measured evidence from possible explanations. Avoid claiming that an algorithm is universally superior based on a single laboratory run.

## Evidence

Add genuine evidence to the repository's `screenshots/` directory. Depending on what the laboratory actually produced, useful evidence may include:

- The configuration showing the active congestion-control algorithm.
- The traffic-generation procedure or test output.
- Wireshark packet analysis supporting the interpretation.
- Throughput or performance graphs generated from the test.
- A comparison table containing the recorded measurements.

Suggested filenames:

- `congestion-control-configuration.png`
- `congestion-control-test-output.png`
- `congestion-control-throughput-comparison.png`
- `congestion-control-packet-analysis.png`

These filenames are suggestions only. Include only genuine evidence from the laboratory.

## Limitations and Reproducibility

A credible comparison should document the algorithm implementation and operating-system version, topology, bottleneck conditions, traffic workload, number of flows, run duration and measurement method.

Results can vary with network conditions, host processing, TCP implementation and measurement limitations. State these constraints when interpreting the results.

## Learning Outcomes

This exercise develops an understanding of how TCP congestion control influences network performance. It also develops the ability to design a controlled comparison, collect relevant measurements and support conclusions with packet-level and performance evidence.

## Academic Context

**Subject:** Communication Protocols (49202)  
**Degree:** Master of Engineering – Telecommunications  
**Institution:** University of Technology Sydney (UTS)
