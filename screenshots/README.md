# Laboratory Figures and Evidence

This directory contains the supplied figures and screenshots used to explain the Communication Protocols (49202) laboratory work.

## 1. OSPF Network Topology

[Open the supplied Mininet OSPF network topology (PDF)](lab_network_topology.pdf)

The PDF shows hosts h1–h8, routers r1–r8, the additional r1–r5 connection and NAT gateway r9. It is the topology source for the addressing table in [01 – Packet Capture](../01-packet-capture/README.md).

## 2. Wireshark Packet Inspection

![Wireshark packet inspection example](lab2-wireshark-capture.png)

Source: *49202 Communication Protocols – Laboratory Notes: Laboratory 2*, Figure 2, printed page 6. This is the course handout's Wireshark example, including Frame 18 and its decoded packet fields.

## 3. Wireshark Display-Filter Expression Editor

![Wireshark filter expression editor](Wireshark%20filter%20expression%20editor.png)

Source: *49202 Communication Protocols – Laboratory Notes: Laboratory 2*, Figure 3, printed page 8. The figure shows the expression `tcp.flags.syn == 1`.

## 4. Evidence Scope

The topology PDF and Wireshark images are supplied subject figures, not screenshots captured from a student-run Mininet session. They are included as referenced illustrations of the topology and Wireshark techniques described in the laboratory notes.

The available materials do not include the following student-generated experiment outputs:

| Evidence | Status in the supplied files |
|---|---|
| Personal Mininet terminal screenshot | Not found |
| Personal Wireshark `.pcap` / `.pcapng` capture | Not found |
| Personal display-filter result screenshot | Not found |
| Personal TCP stream throughput graph | Not found |
| Personal `iperf3` terminal output | Not found |
| Measured throughput, RTT, UDP loss or jitter | Not found |

No student measurements are inferred from instructor examples or experiment instructions.

## 5. Source Files

The original topology PDF is retained in this directory as `lab_network_topology.pdf`. The Lab 2 screenshot names are recorded exactly as they appear in the repository.
