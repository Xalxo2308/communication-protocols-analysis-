# Protocol Inspection in Wireshark

## 1. Laboratory Context

Lab 2 of Communication Protocols (49202) asks students to capture network traffic in the Mininet OSPF topology and inspect Protocol Data Units (PDUs) using Wireshark.

The packet details pane exposes the encapsulated protocol layers and the fields within each layer. Selecting a decoded field also highlights the corresponding bytes in the packet-bytes pane.

## 2. Packet Structure Examined

The protocol stack illustrated in the course material includes:

| Layer | Protocol | Fields of interest |
|---|---|---|
| Data link | Ethernet II | Source MAC, destination MAC, EtherType |
| Network | IPv4 | Source/destination IP, header length, total length, TTL, protocol |
| Transport | UDP | Source port, destination port, length, checksum |
| Application | DNS | Transaction information, query name, query type and response data |

The highest-layer protocol shown in the Wireshark packet list does not mean that lower-layer headers are absent. For example, the DNS packet described below is encapsulated in UDP, IPv4 and Ethernet II.

## 3. Worked Packet Example from the UTS Lab 2 Notes

The supplied Lab 2 notes describe **Frame 18** in their illustrative Wireshark capture as a DNS response.

![Redrawn Wireshark Frame 18 DNS response from the UTS Lab 2 handout](../screenshots/lab2-wireshark-frame18.svg)

| Layer | Field | Handout value |
|---|---|---|
| Ethernet II | Source MAC | aa:d8:55:4b:74:9e |
| Ethernet II | Destination MAC | 52:c4:44:86:73:c6 |
| IPv4 | Source address | 10.1.9.254 |
| IPv4 | Destination address | 10.0.6.1 |
| UDP | Source port | 53 |
| UDP | Destination port | 33295 |
| DNS | Message type | Response |
| DNS | Referenced query name | locationservices.mozilla.com |

The notes further show the UDP source-port field as hexadecimal `0x0035`. The field is 2 bytes (16 bits), and `0x0035` is decimal 53.

**Important:** These values are transcribed from the instructor's example in the supplied Lab 2 document. They are reference data from the handout, not measured results or an original capture produced for this repository.

## 4. How the Packet Was Interpreted in the Lab Notes

The worked packet demonstrates this encapsulation:

```text
Ethernet II
└── IPv4: 10.1.9.254 → 10.0.6.1
    └── UDP: source port 53 → destination port 33295
        └── DNS response
            └── locationservices.mozilla.com
```

The source port 53 indicates DNS traffic using the standard DNS service port. The destination port 33295 is the client-side UDP port in this example. The DNS response is the application-layer content carried by the UDP datagram.

## 5. Reading the Three Wireshark Panes

The course notes describe the Wireshark layout as follows:

| Pane | Information shown | Use in protocol inspection |
|---|---|---|
| Packet list | Frame number, time, source, destination, protocol, length and summary | Select the packet of interest |
| Packet details | Decoded protocol layers and their fields | Expand Ethernet, IPv4, UDP and DNS |
| Packet bytes | Hexadecimal and ASCII representations | Correlate a selected field with its raw bytes |

Selecting a field in the packet details pane highlights its location in the packet bytes pane. The status area reports the field size; the Lab 2 example uses this to identify the UDP source-port field as 2 bytes.

## 6. Protocol Field Interpretation

### Ethernet II

- **Destination address:** MAC address of the receiving interface on the local Ethernet link.
- **Source address:** MAC address of the transmitting interface.
- **Type:** Indicates the payload protocol carried by the Ethernet frame.

### IPv4

- **Source and destination:** Identify the IPv4 endpoints.
- **TTL:** Limits the number of router hops a packet can traverse.
- **Protocol:** Identifies the encapsulated next-layer protocol, such as UDP or TCP.
- **Total length:** Gives the size of the IPv4 packet.

### UDP

- **Source port and destination port:** Identify the UDP endpoints.
- **Length:** Includes the UDP header and UDP payload.
- **Checksum:** Provides error detection as defined by the protocol.

### DNS

- **Transaction ID:** Helps associate a response with its query.
- **Query name and type:** Identify the name and record type being requested.
- **Response information:** Contains the DNS answer or status information, where present.

## 7. Student Evidence Status

The supplied handout provides one worked DNS packet example. No separate student-created `.pcap` / `.pcapng` capture or personal Wireshark screenshot was identified in the available files. Student-specific packet observations should be added only after the original capture is available.

## Source

- *49202 Communication Protocols – Laboratory Notes: Laboratory 2*, 2 March 2023, Wireshark PDU inspection section and Figure 2 (handout page 7).
