# Structured Laboratory Data

The CSV files in this directory contain values transcribed from the supplied UTS Communication Protocols laboratory materials.

| File | Contents | Source |
|---|---|---|
| `mininet-ospf-addressing.csv` | Host interfaces, router links and NAT addressing | [`lab_network_topology.pdf`](../screenshots/lab_network_topology.pdf) |
| `lab2-frame18-dns-example.csv` | Ethernet, IPv4, UDP and DNS fields from Frame 18 | Lab 2, Figure 2, printed page 6 |
| `lab2-display-filters.csv` | Display-filter expressions and descriptions | Lab 2, printed page 8 |
| `lab3-iperf3-test-plan.csv` | Documented `iperf3` tests and requested measurements | Lab 3, Sections 4.1–4.2 |

## Interpreting the data

- The Frame 18 values are from the instructor's Wireshark example in Lab 2.
- The OSPF addresses are transcribed from the supplied topology PDF.
- The display filters are expressions printed in the Lab 2 notes.
- The `iperf3` CSV is a test plan copied from the Lab 3 instructions. It does not contain run results.

The provided files did not contain student-generated `iperf3` output, measured throughput, ping latency, UDP loss or jitter values. Those results have therefore not been entered as if they were measured.
