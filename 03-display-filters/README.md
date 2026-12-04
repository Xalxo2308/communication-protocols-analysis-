# Wireshark Display Filters — Lab 2

## 1. Purpose

The Lab 2 exercise uses Wireshark display filters to focus on packets relevant to a particular host or protocol. A display filter changes which captured packets are shown; it does not remove packets from the saved capture.

## 2. Host and Protocol Filters in the Lab Notes

The Lab 2 notes give these expressions:

| Display filter | Purpose described in the notes |
|---|---|
| `ip.addr == 10.0.3.1` | Show packets whose source or destination address is h3 |
| `ip.src == 10.0.3.1` | Show packets originating from h3 |
| `(ip.addr == 10.0.3.1) || ospf` | Show packets involving h3 or packets decoded as OSPF |
| `arp` | Show ARP packets |
| `dns` | Show DNS packets |
| `udp` | Show UDP packets |
| `icmp` | Show ICMP packets |

The address 10.0.3.1 is the h3 host address in the supplied OSPF topology.

## 3. Operators

The lab handout identifies the following operators:

| Operator | Meaning |
|---|---|
| `!` | Negates a filter expression |
| `&&` | Logical AND |
| `||` | Logical OR |
| Parentheses `()` | Group expressions |

## 4. Wireshark Expression Builder

The original figure below is **Figure 3** from the supplied Lab 2 notes (printed page 8). The selected field is `tcp.flags.syn`, the relation is `==`, and the Boolean value is `1`.

![Wireshark display-filter expression editor from UTS Lab 2](../screenshots/lab2-display-filter-editor.png)

The resulting expression shown in the figure is:

```text
tcp.flags.syn == 1
```

This is the expression-builder example from the course handout. It is separate from the h3 and protocol filters listed earlier.

## 5. Applying a Display Filter

The lab notes specify entering the expression in Wireshark's display-filter field and pressing **Enter**. The packet list then shows packets matching the expression. The **Expression...** editor can be used to select a field name, relation and value.

A valid filter can return no packets if the selected capture contains no matching traffic.

## 6. Filter Data

The expressions above are recorded in [lab2-display-filters.csv](../data/lab2-display-filters.csv), with each filter's purpose and source noted.

## 7. Student Evidence

The displayed expression-editor screenshot is the example supplied in the UTS handout. A separate screenshot of a filter applied to a student-run capture was not included in the available uploads.

## Source

- *49202 Communication Protocols – Laboratory Notes: Laboratory 2*, 2 March 2023, Section 3.2, “Display Filtering”, and Figure 3 (printed page 8).
