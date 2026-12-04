# TCP Stream Analysis — Lab 2 and Lab 3

## 1. Laboratory Context

The supplied Communication Protocols laboratory notes use Wireshark to examine packet exchanges and TCP performance. Lab 2 introduces packet timing and reference timestamps. Lab 3 uses `iperf3` to generate long TCP transfers, then uses Wireshark's TCP stream analysis and throughput graph.

## 2. Lab 3 Test Arrangement

The documented baseline experiment uses:

| Role | Mininet node | Purpose |
|---|---|---|
| TCP client | h1 | Starts the `iperf3` test |
| TCP server | h4 | Accepts the `iperf3` connection |
| Latency monitor | h1 pinging h5 | Observes ICMP latency while traffic traverses shared links |
| Packet capture | h1 | Captures the test traffic in Wireshark |

The server is started on h4:

```bash
iperf3 -s
```

The lab then starts a continuous ping to h5 and prepares Wireshark on h1 before launching the TCP transfer.

## 3. TCP Reno Baseline Command

The Lab 3 handout specifies this client command for its baseline Reno experiment:

```bash
iperf3 -c h4 -t 30 -O 5 -C reno -Z
```

The options mean:

| Option | Meaning in this test |
|---|---|
| `-c h4` | Run as client and connect to the server on h4 |
| `-t 30` | Run the test for 30 seconds |
| `-O 5` | Omit the first 5 seconds from reported test statistics |
| `-C reno` | Select the TCP Reno congestion-control variant |
| `-Z` | Use the zero-copy data-transfer mechanism |

The notes state that the final lines of `iperf3` output summarise throughput from the sender and receiver perspectives.

## 4. Identify the Data Stream

After the test:

1. Stop the Wireshark capture.
2. Apply the display filter:

   ```
   tcp.stream eq 1
   ```

3. The Lab 3 notes explain that TCP stream 0 is a control connection used by `iperf3` to negotiate analysis options. Stream 1 is identified in the supplied procedure as the data-transfer stream for this experiment.
4. Select the first packet in the data stream (the SYN packet).
5. Open **Statistics → TCP Stream Graphs → Throughput**.

The stream index is capture-specific. The handout's stream number 1 belongs to its described experiment; inspect the actual capture before assuming the same index in another run.

## 5. Slow Start and TCP Stream Graph

The lab asks students to identify the part of the throughput graph where TCP slow start is operating. The first five seconds are omitted from the `iperf3` summary using `-O 5`, but the Wireshark capture is still intended to include the start of the flow so that the early connection behaviour can be examined.

The lab notes request qualitative comparison of Reno, Cubic and BBR stream behaviour. They do not provide student-specific graph traces or measured throughput values.

## 6. Packet Timing from Lab 2

Lab 2 documents a separate Wireshark timing technique:

- Select the packet to use as the reference event.
- Press **Ctrl+T**, or use **Edit → Set/Unset Time Reference**.
- The selected packet is shown as `*REF*` and subsequent packet times are displayed relative to it.
- Repeat the operation to clear the reference time.

This provides a way to calculate the elapsed time between events in a packet exchange without manually subtracting absolute capture timestamps.

## 7. Stream Analysis Record

No student-generated TCP capture or throughput graph was present in the available subject files when this page was updated. The following are the measurements and observations to be filled from the original experiment output, not assumed results:

| Measurement | Student result |
|---|---|
| Capture filename | Not yet supplied |
| Observed TCP stream index | Not yet verified |
| Client/server endpoints | Not yet verified from capture |
| SYN / SYN-ACK / ACK visible | Not yet verified |
| Throughput graph | Not yet supplied |
| Slow-start interval | Not yet measured from graph |
| Sequence/ACK observations | Not yet supplied |
| Retransmission indications | Not yet checked |
| TCP variant | Reno / Cubic / BBR as confirmed per run |

## Source

- *49202 Communication Protocols – Laboratory Notes: Laboratory 2*, 2 March 2023, Section 3.3, “Measuring Time”.
- *49202 Communication Protocols – Laboratory Notes: Laboratory 3*, 3 March 2021, Section 4.1, “Basic functionality of iperf3”.
