# Laboratory Figures and Experimental Evidence

## Topology Figure

### UTS Mininet OSPF topology

![Simplified redraw of the supplied OSPF topology](lab-2-ospf-topology.svg)

This is an original vector redraw based on the topology data in the supplied `lab_network_topology.pdf`. It shows the eight host-facing subnets, router ring, additional r1–r5 link and r9 NAT connection. It is a schematic redraw, not a screenshot of a running Mininet session.

## Student-Generated Experimental Evidence

The available subject files included course laboratory notes and a topology sheet, but no student-generated Wireshark capture file, Wireshark screenshot or `iperf3` run output was identified.

The following evidence is therefore still outstanding:

| Evidence | Relevant section | Current status |
|---|---|---|
| Wireshark capture showing packets from the Mininet lab | 01 / 02 | Not supplied |
| Selected packet with Ethernet/IPv4/UDP/DNS details | 02 | Only the instructor's handout example is available |
| Applied h3 display filter and matching packet list | 03 | Not supplied |
| TCP data-stream throughput graph | 04 / 06 | Not supplied |
| `iperf3` terminal output for Reno, Cubic and BBR | 05 / 06 | Not supplied |
| UDP loss/jitter and competing-flow results | 05 / 06 | Not supplied |

## What Can Be Added from the Original Lab Work

The most useful original files are:

- Wireshark capture files (`.pcapng` or `.pcap`) from the UTS Mininet VM.
- Screenshots of Wireshark packet details and display filters.
- Terminal output from the actual `iperf3` runs.
- Screenshots of the Wireshark I/O Graph or TCP Stream Graphs.
- The student's recorded throughput, ping latency, jitter and packet-loss measurements.

Before publishing, remove any credentials, tokens or unrelated personal information from screenshots and capture files. Keep the original capture if permitted by the university requirements.

## Provenance

Course-handout examples and the redrawn topology are labelled as such in the relevant README files. They are not presented as student-generated experimental evidence.
