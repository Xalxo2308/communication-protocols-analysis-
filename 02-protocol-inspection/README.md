# Protocol Inspection in Wireshark

## 1. Laboratory Context

Lab 2 of Communication Protocols (49202) uses Wireshark to inspect Protocol Data Units (PDUs) captured in the Mininet OSPF network.

The packet details pane shows the protocols encapsulated within a selected frame. Selecting a decoded field also highlights the corresponding bytes in the packet-bytes pane.

## 2. Protocol Layers in the Lab Example

| Layer | Protocol | Fields visible or discussed |
|---|---|---|
| Data link | Ethernet II | Source MAC, destination MAC, EtherType |
| Network | IPv4 | Source/destination IP, header length, total length, TTL, protocol |
| Transport | UDP | Source port, destination port, length, checksum |
| Application | DNS | Transaction information, query name, query type and response data |

## 3. Wireshark Packet Inspection Example

The original Wireshark figure below is **Figure 2** from the supplied Lab 2 notes (printed page 6). It shows the packet list, decoded packet details and raw packet bytes.

![Wireshark packet inspection figure from UTS Lab 2](../screenshots/lab2-wireshark-capture.png)

The handout identifies **Frame 18** as a DNS response. Its field values are listed below.

| Layer | Field | Value shown in the handout |
|---|---|---|
| Ethernet II | Source MAC | aa:d8:55:4b:74:9e |
| Ethernet II | Destination MAC | 52:c4:44:86:73:c6 |
| IPv4 | Source address | 10.1.9.254 |
| IPv4 | Destination address | 10.0.6.1 |
| UDP | Source port | 53 |
| UDP | Destination port | 33295 |
| DNS | Message type | Response |
| DNS | Referenced query name | locationservices.mozilla.com |
| Frame | Length | 397 bytes |

The handout also shows the UDP source-port field as `0x0035`. It is a 2-byte (16-bit) value equivalent to decimal 53.

**Source distinction:** The screenshot and packet values are reproduced from the supplied UTS lab handout. They are not labelled as a personal Wireshark capture.

The structured values are also available in [lab2-frame18-dns-example.csv](../data/lab2-frame18-dns-example.csv).

## 4. Packet Encapsulation

The handout example can be represented as:

```text
Ethernet II
└── IPv4: 10.1.9.254 → 10.0.6.1
    └── UDP: source port 53 → destination port 33295
        └── DNS response
            └── locationservices.mozilla.com
```

## 5. Wireshark Panes

| Pane | Information shown | Use |
|---|---|---|
| Packet list | Frame number, time, source, destination, protocol, length and summary | Select a frame |
| Packet details | Decoded protocol layers and fields | Inspect Ethernet, IP, UDP and DNS |
| Packet bytes | Hexadecimal and ASCII representation | Relate a selected field to raw bytes |

The Lab 2 example uses the packet-bytes pane to show the selected UDP source-port field and its 2-byte length.

## 6. Protocol Field Interpretation

### Ethernet II

- Destination address: MAC address of the receiving interface on the local Ethernet link.
- Source address: MAC address of the transmitting interface.
- Type: Identifies the payload protocol carried by the frame.

### IPv4

- Source and destination: Identify the IPv4 endpoints.
- TTL: Limits the number of router hops the packet can traverse.
- Protocol: Identifies the encapsulated next-layer protocol.
- Total length: Gives the size of the IPv4 packet.

### UDP

- Source and destination ports: Identify the UDP endpoints.
- Length: Includes the UDP header and payload.
- Checksum: Provides error detection as defined by the protocol.

### DNS

- Transaction ID: Helps associate a response with its query.
- Query name and type: Identify the requested name and record type.
- Response information: Contains answer or status information, where present.

## 7. Student Capture Evidence

The supplied material provides a worked DNS packet example. A separate student-created capture file was not included in the available uploads. Student-specific packet observations should only be added when the original capture is available.

## Source

- *49202 Communication Protocols – Laboratory Notes: Laboratory 2*, 2 March 2023, Figure 2 and accompanying PDU inspection text (printed page 6).
