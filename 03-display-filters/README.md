# Wireshark Display Filters

## Overview

This section documents the use of Wireshark display filters in the Communication Protocols (49202) laboratory work undertaken as part of the Master of Engineering (Telecommunications) program at the University of Technology Sydney (UTS).

Display filters help narrow the packets shown in Wireshark without changing the underlying capture file. They support focused investigation of protocol traffic, packet fields and communication behaviour.

This page provides a reference for commonly useful display-filter expressions. The examples are syntax illustrations; they are not claims that particular addresses, ports or packets appeared in the laboratory captures.

## Objectives

- Understand the purpose of Wireshark display filters.
- Distinguish display filters from capture filters.
- Filter packets by protocol, address, port and header field.
- Combine conditions using logical operators.
- Apply filters to investigate specific packet exchanges.
- Record the filter expression and the reason it was used.

## Display Filters and Capture Filters

| Filter type | When it is applied | Effect |
|---|---|---|
| Capture filter | Before or during packet capture | Controls which packets are captured and saved |
| Display filter | After packets have been captured | Controls which captured packets are currently displayed |

A display filter does not delete packets from the original capture. Clearing the display filter shows the full captured packet list again.

## Display Filter Workflow

1. Open the relevant `.pcap` or `.pcapng` file in Wireshark.
2. Select the display-filter bar above the packet list.
3. Enter a valid Wireshark display-filter expression.
4. Apply the filter and review the matching packets.
5. Check the packet details pane to confirm why a packet matched.
6. Record the exact expression and the purpose of the filter.
7. Clear the filter when you need to return to the complete capture.

Wireshark normally indicates whether the expression is syntactically valid. A valid filter can still return no packets if no captured packet matches it.

## Common Protocol Filters

| Purpose | Example display filter |
|---|---|
| Show Ethernet frames | `eth` |
| Show IPv4 packets | `ip` |
| Show IPv6 packets | `ipv6` |
| Show TCP packets | `tcp` |
| Show UDP packets | `udp` |
| Show DNS packets | `dns` |
| Show ICMP packets | `icmp` |

These expressions select packets that Wireshark has dissected as the specified protocol.

## Address and Port Filters

The following examples use documentation-only IP addresses or common protocol port numbers. Replace example values with values confirmed in the actual capture.

| Purpose | Example display filter |
|---|---|
| Match packets involving an IPv4 address | `ip.addr == 192.0.2.10` |
| Match packets from an IPv4 source | `ip.src == 192.0.2.10` |
| Match packets to an IPv4 destination | `ip.dst == 192.0.2.10` |
| Match TCP traffic on a port | `tcp.port == 443` |
| Match UDP traffic on a port | `udp.port == 53` |
| Match packets involving a MAC address | `eth.addr == 00:11:22:33:44:55` |

The example IPv4 address and MAC address are placeholders, not laboratory observations.

## DNS Filters

| Purpose | Example display filter |
|---|---|
| Show all DNS packets | `dns` |
| Show DNS queries | `dns.flags.response == 0` |
| Show DNS responses | `dns.flags.response == 1` |
| Match a DNS query name | `dns.qry.name == "example.com"` |

A DNS query and its response are separate messages. Confirm the query/response indicator and transaction details in the packet before interpreting the exchange.

## TCP Filters

| Purpose | Example display filter |
|---|---|
| Show TCP packets | `tcp` |
| Show packets with the SYN flag set | `tcp.flags.syn == 1` |
| Show initial SYN packets without ACK | `tcp.flags.syn == 1 and tcp.flags.ack == 0` |
| Show TCP retransmission analysis events | `tcp.analysis.retransmission` |
| Show duplicate TCP acknowledgements | `tcp.analysis.duplicate_ack` |
| Show packets from a selected TCP stream | `tcp.stream eq 0` |

The stream index in the final example is illustrative. Use the stream number assigned by Wireshark in the actual capture.

## Logical and Comparison Operators

Display filters can combine conditions to narrow the packet list.

| Operator | Meaning | Example |
|---|---|---|
| `and` or `&&` | Both conditions must be true | `ip and tcp` |
| `or` or `||` | Either condition can be true | `dns or icmp` |
| `not` or `!` | Excludes packets matching a condition | `not arp` |
| `==` | Equal to | `tcp.dstport == 443` |
| `!=` | Not equal to | `udp.dstport != 53` |
| `>`, `<`, `>=`, `<=` | Numeric comparison | `frame.len > 1000` |

Use parentheses when combining several conditions so that the intended grouping is clear. Wireshark display-filter syntax has its own rules; it is not interchangeable with command-line capture-filter syntax.

## Filter Record

Record the filters actually used in the laboratory:

| Item | Laboratory record |
|---|---|
| Capture filename | To be recorded |
| Filter expression | To be recorded exactly |
| Reason for applying the filter | To be recorded |
| Matching packet numbers | To be recorded from Wireshark |
| Observation | To be written from the capture |

Add a separate record for each significant filter. Do not report an expected result as an observed result.

## Evidence

Add genuine screenshots to the repository's `screenshots/` directory. Useful evidence may include:

- The Wireshark display-filter bar showing the applied expression.
- The packet list after the filter has been applied.
- A selected matching packet with the relevant decoded field expanded.

Suggested filenames include:

- `display-filter-protocols.png`
- `display-filter-address-port.png`
- `display-filter-dns.png`
- `display-filter-tcp.png`

These are suggested filenames only. Add screenshots only when they have been captured from the actual laboratory work.

## Learning Outcomes

This exercise develops the ability to isolate relevant traffic within a packet capture, use protocol fields to build targeted queries and make packet analysis more efficient. Display filters also provide a repeatable way to focus later TCP stream and performance investigations.

## Academic Context

**Subject:** Communication Protocols (49202)  
**Degree:** Master of Engineering – Telecommunications  
**Institution:** University of Technology Sydney (UTS)
