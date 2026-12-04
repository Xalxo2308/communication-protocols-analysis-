# Wireshark Display Filters — Lab 2

## 1. Purpose

The Lab 2 exercise uses Wireshark display filters to reduce a busy packet list to traffic relevant to a particular host or protocol. A display filter changes which captured packets are shown; it does not remove packets from the saved capture.

## 2. Filters Specified in the Course Notes

The Lab 2 notes give the following exact expressions and examples:

| Expression | Purpose described in the notes |
|---|---|
| `ip.addr == 10.0.3.1` | Show packets whose source or destination IPv4 address is h3 (10.0.3.1) |
| `ip.src == 10.0.3.1` | Show packets originating from h3 |
| `(ip.addr == 10.0.3.1) || ospf` | Show packets involving h3 or packets decoded as OSPF |
| `arp` | Show ARP packets |
| `dns` | Show DNS packets |
| `udp` | Show UDP packets |
| `icmp` | Show ICMP packets |

The h3 address used in these expressions matches the host-facing address shown in the supplied topology sheet.

## 3. Filter Operators in the Notes

The lab handout identifies these operators:

| Operator | Meaning |
|---|---|
| `!` | Negates a filter expression |
| `&&` | Logical AND |
| `||` | Logical OR |
| Parentheses `()` | Group expressions |

For example, `(ip.addr == 10.0.3.1) || ospf` combines an IP-address condition with an OSPF protocol condition.

## 4. Wireshark Expression Builder

![Redrawn Wireshark display-filter expression builder](../screenshots/lab2-display-filter-expression.svg)

Figure 3 in the supplied Lab 2 notes demonstrates the expression builder. The selected field is `tcp.flags.syn`, the relation is `==`, and the boolean value is `1`, resulting in:

```text
tcp.flags.syn == 1
```

This is the filter-builder example shown in the course handout. It is separate from the host and protocol filter expressions listed above.

## 5. Applying a Display Filter

The Lab 2 notes specify entering the expression in the display-filter field and pressing **Enter** to apply it. The packet list then shows only packets matching the expression. The **Expression...** editor can be used to select field names, relations and values when constructing a filter.

## 6. Relationship to the Capture

The filter `ip.addr == 10.0.3.1` is scoped to host h3 in the provided topology. It is useful when examining traffic to or from that host while other devices are communicating in the emulated network.

A filter returning no packets does not necessarily mean the filter is invalid; the selected capture may simply contain no packets matching its conditions.

## 7. Evidence Status

The expressions and builder example above are taken from the supplied Lab 2 instructions. A student-specific filtered packet list or screenshot has not yet been identified in the available files. No claim is made that every listed filter was applied in the student's own capture.

## Source

- *49202 Communication Protocols – Laboratory Notes: Laboratory 2*, 2 March 2023, Section 3.2, “Display Filtering”, and Figure 3 (handout page 8).
