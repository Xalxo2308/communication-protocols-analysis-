# Communication Protocols Analysis

## Overview

This repository records laboratory activities for **Communication Protocols (49202)** undertaken as part of the Master of Engineering (Telecommunications) program at the University of Technology Sydney (UTS).

The practical work uses a Mininet-emulated OSPF network and Wireshark to examine packet-level communication. The transport-layer exercises use `iperf3` to generate TCP and UDP traffic and compare transport performance under different network conditions.

## Laboratory Environment

- **Network emulation:** Mininet in the UTS-provided virtual machine
- **Routing:** OSPF-based topology with routers r1–r8 and hosts h1–h8
- **Packet analysis:** Wireshark
- **Traffic generation and performance tests:** `iperf3`
- **Transport topics:** TCP, UDP, TCP Reno, TCP Cubic and TCP BBR

## Laboratory Sections

| Section | Subject |
|---|---|
| [01 – Packet Capture](01-packet-capture/README.md) | Mininet OSPF topology, host addressing and Wireshark capture |
| [02 – Protocol Inspection](02-protocol-inspection/README.md) | Ethernet II, IPv4, UDP and DNS packet fields |
| [03 – Display Filters](03-display-filters/README.md) | Wireshark display filters used in the lab notes |
| [04 – TCP Stream Analysis](04-tcp-stream-analysis/README.md) | TCP stream identification, timing and throughput graphs |
| [05 – Throughput Analysis](05-throughput-analysis/README.md) | Application throughput, I/O graphs and `iperf3` measurements |
| [06 – TCP Congestion Control](06-tcp-congestion-control/README.md) | Reno, Cubic and BBR test design and competing traffic flows |

## Network Topology

The diagram below is a simplified vector redraw of the topology in the supplied UTS laboratory topology sheet. It is a topology illustration, not a screenshot of a running Mininet session.

![UTS 49202 Mininet OSPF topology](screenshots/lab-2-ospf-topology.svg)

## Data and Evidence Policy

The repository distinguishes between:

1. **Facts transcribed from the supplied laboratory notes**, such as topology addresses, example packet fields and prescribed test commands.
2. **Student experiment evidence**, such as actual Wireshark captures, terminal output, measured throughput, latency, jitter and packet-loss values.

The supplied course notes contain worked examples and experiment instructions, but the student-specific capture files and measured results have not yet been added. No personal experimental measurements or conclusions are claimed until they can be checked against the original outputs.

## Source Material

The documentation is based on the supplied subject materials:

- *49202 Communication Protocols – Laboratory Notes: Laboratory 2*, dated 2 March 2023.
- *49202 Communication Protocols – Laboratory Notes: Laboratory 3*, dated 3 March 2021.
- *lab_network_topology.pdf*, the OSPF Mininet topology sheet supplied with the laboratory material.

Where an example comes directly from a course handout, it is identified as a handout example rather than as a student-generated result.

---

**Academic context:** Master of Engineering – Telecommunications, University of Technology Sydney.
