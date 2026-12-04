# TCP Stream Analysis Using Wireshark

## Overview

This section documents TCP stream analysis for the Communication Protocols (49202) laboratory work undertaken as part of the Master of Engineering (Telecommunications) program at the University of Technology Sydney (UTS).

TCP provides reliable, ordered delivery of a byte stream between endpoints. Wireshark can identify TCP conversations, follow an individual stream and expose packet-level details such as sequence numbers, acknowledgements, flags, retransmissions and timing information.

This page describes an analysis workflow and the observations to record. Stream identifiers, packet values and conclusions must be taken from the actual laboratory capture.

## Objectives

- Identify TCP conversations within a packet capture.
- Follow a selected TCP stream in Wireshark.
- Understand the TCP connection establishment and termination process.
- Inspect sequence numbers and acknowledgement numbers.
- Examine TCP flags, advertised receive-window information and timing.
- Identify Wireshark TCP analysis indications where present.
- Support conclusions with packet numbers and capture evidence.

## Tools

| Tool | Purpose |
|---|---|
| Wireshark | Identify TCP conversations and inspect stream packets |
| Mininet | Provide the emulated networking environment, where used in the laboratory |

## TCP Stream Analysis Workflow

### 1. Open the capture

Open the relevant laboratory capture in Wireshark. Confirm the capture filename and check that it contains the TCP communication being investigated.

### 2. Identify TCP traffic

Use the display filter:

`tcp`

Review the packet list and identify a conversation between the relevant endpoints. Confirm endpoint addresses and port numbers from the packet details or conversation statistics.

### 3. Follow the TCP stream

Select a packet belonging to the conversation and use Wireshark's **Follow → TCP Stream** feature. This displays the reassembled stream data in the order represented by the TCP conversation and distinguishes the two directions.

Record the stream number assigned by Wireshark. The stream number is specific to the capture and should not be assumed in advance.

### 4. Inspect connection establishment

Where the capture includes the beginning of the connection, examine the TCP three-way handshake:

1. SYN – the initiating endpoint requests a connection.
2. SYN-ACK – the receiving endpoint acknowledges the request and supplies its own initial sequence number.
3. ACK – the initiating endpoint acknowledges the response.

A capture may begin after a connection has already been established. In that case, do not claim to have observed the complete handshake.

### 5. Inspect sequence and acknowledgement numbers

Examine the TCP sequence and acknowledgement fields. These fields help explain the ordering of bytes in the stream and the receiver's acknowledgement of data.

Wireshark may display relative sequence numbers by default. Record whether the displayed values are relative or absolute when that distinction matters.

### 6. Examine TCP behaviour

Inspect relevant flags, advertised window information, packet timing and Wireshark TCP analysis indications. Investigate retransmissions, duplicate acknowledgements or out-of-order indications only when they are present in the capture.

### 7. Inspect connection termination

Where the end of the connection is captured, examine FIN and ACK exchanges. A connection may also be terminated using RST. Record the packets that support the interpretation.

## Useful Display Filters

| Purpose | Example filter |
|---|---|
| Show TCP packets | `tcp` |
| Select a stream | `tcp.stream eq 0` |
| Show packets with SYN set | `tcp.flags.syn == 1` |
| Show packets with FIN set | `tcp.flags.fin == 1` |
| Show packets with RST set | `tcp.flags.reset == 1` |
| Show retransmission indications | `tcp.analysis.retransmission` |
| Show duplicate ACK indications | `tcp.analysis.duplicate_ack` |
| Show out-of-order indications | `tcp.analysis.out_of_order` |

The stream number `0` is an example only. Replace it with the stream number identified in the actual capture. TCP analysis filters show Wireshark's analysis indications; each indication should be checked against surrounding packets before drawing a conclusion.

## TCP Concepts Examined

| Concept | What to examine |
|---|---|
| Connection establishment | SYN, SYN-ACK and ACK sequence |
| Sequence number | Position of data bytes in the TCP stream |
| Acknowledgement number | Next byte expected by the acknowledging endpoint |
| TCP flags | Connection control and state-related information |
| Receive window | Receiver-advertised amount of data it is prepared to accept |
| Retransmission | Re-sending of data when TCP determines it is needed |
| Duplicate ACK | Repeated acknowledgement of the same next expected byte |
| Out-of-order segment | Segment observed outside the expected sequence order |
| Connection termination | FIN/ACK exchange or reset behaviour |

## TCP Stream Observation Record

Complete this table using the actual capture:

| Item | Laboratory observation |
|---|---|
| Capture filename | To be recorded |
| TCP stream index | To be recorded |
| Source endpoint | To be recorded from capture |
| Destination endpoint | To be recorded from capture |
| Connection handshake visible? | Yes / No / Partial |
| Stream data observed | To be described |
| Sequence and ACK details | To be recorded |
| Retransmission or other analysis indications | To be recorded if present |
| Connection termination visible? | Yes / No / Partial |
| Interpretation | To be supported by packet evidence |

## Interpretation Considerations

- A packet capture may not include the entire lifetime of a TCP connection.
- Packet loss on the capture interface can make the recorded sequence incomplete.
- Wireshark analysis labels are useful indicators, but they should be interpreted with surrounding packet context.
- A TCP stream can contain encrypted application data. Following a stream does not by itself decrypt TLS or other encrypted payloads.
- A retransmission indication should not automatically be treated as proof of a particular network fault; consider capture location, timing and other packet evidence.

## Evidence

Store genuine screenshots in the repository's `screenshots/` directory. Useful evidence may include:

- A TCP conversation selected in the packet list.
- The Follow TCP Stream window.
- The TCP handshake, if captured.
- Expanded TCP header fields showing sequence and acknowledgement information.
- Any retransmission or duplicate-ACK indication that is genuinely present.

Suggested filenames:

- `tcp-stream-follow.png`
- `tcp-handshake.png`
- `tcp-sequence-acknowledgement.png`
- `tcp-analysis-events.png`

Use only screenshots taken from the actual laboratory capture.

## Learning Outcomes

This exercise develops practical understanding of TCP as a reliable byte-stream protocol. Following streams and examining packet-level behaviour connects TCP theory with observed communication, and provides a foundation for network performance and congestion-control analysis.

## Academic Context

**Subject:** Communication Protocols (49202)  
**Degree:** Master of Engineering – Telecommunications  
**Institution:** University of Technology Sydney (UTS)
