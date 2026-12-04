# Protocol Inspection Using Wireshark

## Overview

This section documents protocol inspection activities for the Communication Protocols (49202) laboratory work undertaken as part of the Master of Engineering (Telecommunications) program at the University of Technology Sydney (UTS).

Wireshark provides a packet-level view of network communication. During protocol inspection, a selected packet can be examined through its protocol layers and individual header fields. This helps explain how information is structured as it moves through the network stack.

This page provides a framework for recording the protocols and fields examined in the laboratory. Actual packet values and observations should be added only after checking the original capture files or laboratory screenshots.

## Objectives

- Identify protocol layers in captured network packets.
- Inspect packet headers and their fields in Wireshark.
- Understand the roles of Ethernet, IPv4, UDP and DNS.
- Relate individual header fields to the function of each protocol.
- Record packet-level observations accurately and reproducibly.

## Tools

| Tool | Purpose |
|---|---|
| Wireshark | Decode and inspect packet protocols and fields |
| Mininet | Provide the emulated network environment used for traffic generation |

## Protocols in Scope

The protocol inspection scope covers the following protocols:

| Protocol | Layer / role | What to examine |
|---|---|---|
| Ethernet II | Data link | Source and destination MAC addresses; EtherType |
| IPv4 | Network | Source and destination IP addresses; TTL; protocol identifier; other IPv4 header fields |
| UDP | Transport | Source and destination ports; length; checksum |
| DNS | Application | Query name, query type, transaction information and response details, where present |

The protocols shown above describe the inspection topics. The presence of a particular protocol in an individual capture must be confirmed from that capture.

## Wireshark Inspection Workflow

### 1. Open the capture

Open the relevant `.pcap` or `.pcapng` file in Wireshark. Confirm that the selected file belongs to the laboratory exercise being documented.

### 2. Select a packet

Select a packet in the packet list pane. Use the packet details pane to expand the decoded protocol layers and inspect their fields.

### 3. Inspect the protocol layers

Read the packet details from the link layer towards the application layer where those layers are present. Expand each protocol section to view its decoded header fields.

### 4. Correlate fields with packet bytes

Where necessary, use the packet bytes pane to relate the decoded field to the underlying bytes. Do not infer a field value from its position alone; use Wireshark's decoded field selection and confirm the displayed value.

### 5. Record observations

Record the packet number, protocol, relevant field names and displayed values. Include the capture filename so that another reader can identify the source of the observation.

## Protocol Field Reference

The following tables identify useful fields to examine. They are a reference for inspection, not a record of measured values from the laboratory.

### Ethernet II

| Field | Meaning |
|---|---|
| Destination address | MAC address of the intended receiving interface on the local Ethernet link |
| Source address | MAC address of the transmitting interface |
| Type | Identifies the payload protocol carried by the Ethernet frame |

### IPv4

| Field | Meaning |
|---|---|
| Version | IP version indicated by the header |
| Header length | Length of the IPv4 header |
| Total length | Length of the complete IPv4 packet |
| Identification | Value used to identify fragments belonging to the same original packet |
| Flags and fragment offset | Fragmentation-related information |
| Time to Live (TTL) | Hop limit for the IPv4 packet |
| Protocol | Identifies the transport or next-level protocol carried in the payload |
| Header checksum | Error-detection value for the IPv4 header |
| Source address | IPv4 address of the packet source |
| Destination address | IPv4 address of the packet destination |

### UDP

| Field | Meaning |
|---|---|
| Source port | Port number associated with the sending application endpoint |
| Destination port | Port number associated with the receiving application endpoint |
| Length | Length of the UDP header and payload |
| Checksum | Error-detection value for the UDP header and payload, subject to IPv4/IPv6 rules |

### DNS

| Field | Meaning |
|---|---|
| Transaction ID | Identifier used to associate a DNS response with a query |
| Flags | DNS message control and status flags |
| Questions | Number of questions in the DNS message |
| Query name | Domain name being queried |
| Query type | Type of DNS information requested |
| Answers | Number of answer records in the DNS message |
| Response code | Status indicated by the DNS response |

Not every DNS packet contains all of these fields in the same form. Inspect the decoded message type and its available sections before recording an observation.

## Laboratory Observation Record

Complete this table using values from the actual capture:

| Item | Observation |
|---|---|
| Capture filename | To be recorded |
| Packet number | To be recorded |
| Protocol identified | To be recorded |
| Relevant header fields | To be recorded |
| Displayed field values | To be recorded from Wireshark |
| Interpretation | To be written from the inspected packet |

Add further rows for each packet or protocol examined. Do not insert example values as though they were laboratory results.

## Evidence

Store verified screenshots in the repository's central `screenshots/` directory. Useful evidence may include:

- A selected packet showing its expanded Ethernet II and IPv4 details.
- A selected UDP packet showing its transport-layer fields.
- A DNS query or response showing the decoded DNS details, if present in the capture.
- The packet bytes pane when it is needed to support a field-level explanation.

Use filenames that identify the exercise and protocol, for example:

- `protocol-inspection-ethernet.png`
- `protocol-inspection-ipv4.png`
- `protocol-inspection-udp.png`
- `protocol-inspection-dns.png`

These are suggested filenames only; create and add the screenshots when the corresponding genuine evidence is available.

## Scope Boundaries

This section focuses on identifying protocols and understanding their header fields. Wireshark display-filter techniques are documented in `../03-display-filters/`. TCP stream analysis and performance measurements are documented in their respective sections.

## Learning Outcomes

This exercise develops practical understanding of protocol encapsulation and packet structure. Inspecting decoded headers helps connect protocol theory with the information carried in real network packets and provides a basis for further traffic analysis.

## Academic Context

**Subject:** Communication Protocols (49202)  
**Degree:** Master of Engineering – Telecommunications  
**Institution:** University of Technology Sydney (UTS)
