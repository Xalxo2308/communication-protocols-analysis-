# Laboratory Figures and Experimental Evidence

## 1. Mininet OSPF Topology

![Simplified redraw of the supplied OSPF topology](lab-2-ospf-topology.svg)

This is an original vector redraw based on the addressing and links in the supplied `lab_network_topology.pdf`. It is a topology schematic, not a screenshot of a running Mininet session.

## 2. Wireshark Packet Inspection — Lab 2 Handout Example

![Redrawn Wireshark Frame 18 DNS response](lab2-wireshark-frame18.svg)

This vector figure is a redrawn representation of **Figure 2** in the supplied *49202 Communication Protocols – Laboratory Notes: Laboratory 2* (2 March 2023, handout page 7). The handout's Frame 18 example shows an Ethernet II / IPv4 / UDP packet carrying a DNS response. The displayed packet fields are copied from the course example; this is not a student-created capture.

## 3. Wireshark Display-Filter Builder — Lab 2 Handout Example

![Redrawn Wireshark display-filter expression editor](lab2-display-filter-expression.svg)

This vector figure is a redrawn representation of **Figure 3** in the same Lab 2 handout (handout page 8). It illustrates selecting the TCP SYN flag field, the equality relation and boolean value 1 to construct `tcp.flags.syn == 1`. It documents the expression-builder example; it does not claim that this exact filter was used in a personal experiment.

## 4. Student-Generated Experimental Evidence

The available subject files include the UTS laboratory handouts and topology sheet. They do not include a student-generated `.pcap` / `.pcapng` file or student-run `iperf3` output.

The following personal experiment evidence is not yet represented in this repository:

| Evidence | Relevant section | Status |
|---|---|---|
| Wireshark capture from the student's Mininet run | 01 / 02 | Not located in the available Library files |
| Student screenshot of the actual packet list and protocol details | 02 | Not located |
| Student screenshot of applied display filters and resulting packets | 03 | Not located |
| TCP stream throughput graph from a student run | 04 / 06 | Not located |
| `iperf3` terminal output for Reno, Cubic and BBR | 05 / 06 | Not located |
| UDP loss/jitter and competing-flow results | 05 / 06 | Not located |

## 5. Provenance and Academic Integrity

Course-handout figures are identified as handout examples and are redrawn here as vector illustrations for readability. They are not labelled as student-generated screenshots or experimental results.

Student-generated captures, screenshots and measurements should only be added when their original files are available and their contents can be verified. Do not publish credentials, tokens or unrelated sensitive information.
