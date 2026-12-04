# Communication Protocols Analysis

## Overview

This repository records laboratory work and supporting technical analysis for **Communication Protocols (49202)**, completed as part of the Master of Engineering (Telecommunications) program at the University of Technology Sydney (UTS).

The laboratory material covers a Mininet-emulated OSPF network, packet capture and protocol inspection with Wireshark, display filtering, TCP stream analysis, application throughput measurements, and TCP congestion-control experiments using `iperf3`.

## Laboratory Environment

- Network emulation: Mininet
- Routing: OSPF
- Packet analysis: Wireshark
- Traffic generation and performance testing: `iperf3`
- Transport protocols: TCP and UDP
- TCP variants in the Lab 3 test plan: Reno, Cubic and BBR

The UTS virtual-laboratory notes describe VMware-based setup for Intel systems and UTM for Apple Silicon systems. The exact virtual-machine configuration used for an individual run should be recorded with that run.

## Laboratory Sections

| Section | Contents |
|---|---|
| [01 – Packet Capture](01-packet-capture/README.md) | Mininet topology, interface addressing and Wireshark capture |
| [02 – Protocol Inspection](02-protocol-inspection/README.md) | Ethernet II, IPv4, UDP and DNS packet fields |
| [03 – Display Filters](03-display-filters/README.md) | Wireshark display-filter expressions from Lab 2 |
| [04 – TCP Stream Analysis](04-tcp-stream-analysis/README.md) | TCP stream identification, timing and throughput graphs |
| [05 – Throughput Analysis](05-throughput-analysis/README.md) | Wireshark statistics and `iperf3` throughput tests |
| [06 – TCP Congestion Control](06-tcp-congestion-control/README.md) | Reno, Cubic, BBR, UDP load and competing-flow tests |

## Network Topology

The image below is the topology diagram supplied with the laboratory materials. It shows hosts h1–h8, routers r1–r8, the additional r1–r5 link and the NAT gateway r9.

![UTS Mininet OSPF network topology](screenshots/lab-ospf-topology.png)

## Structured Data

The `data/` directory contains tables transcribed from the laboratory sources:

- [Mininet OSPF addressing](data/mininet-ospf-addressing.csv)
- [Lab 2 Frame 18 DNS example](data/lab2-frame18-dns-example.csv)
- [Lab 2 display filters](data/lab2-display-filters.csv)
- [Lab 3 iperf3 test plan](data/lab3-iperf3-test-plan.csv)

The source and status of each item are recorded in [data/README.md](data/README.md). Course-handout examples and experiment instructions are not presented as personal test results.

## Figures and Evidence

The `screenshots/` directory contains selected figures extracted from the supplied UTS laboratory materials, including the Wireshark packet-inspection example and display-filter editor. Their source and page references are listed in [screenshots/README.md](screenshots/README.md).

The repository does not currently include a student-generated packet capture, personal `iperf3` terminal output or measured throughput/latency results. Those values are not inferred from the lab instructions.

## Source Material

The repository documentation is based on these supplied subject materials:

- *49202 Communication Protocols – Virtual Laboratory Overview & Instructions*, 17 February 2025.
- *49202 Communication Protocols – Laboratory Notes: Laboratory 2*, 2 March 2023.
- *49202 Communication Protocols – Laboratory Notes: Laboratory 3*, 3 March 2021.
- `lab_network_topology.pdf`, supplied OSPF network topology diagram.

Only selected figures and factual details needed to explain the laboratory work are included here. The full course handouts are not reproduced in this repository.

---

**Academic context:** Master of Engineering – Telecommunications, University of Technology Sydney.
