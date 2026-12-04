# Network Traffic Capture Using Wireshark

## Overview

This section documents the network traffic capture component of the Communication Protocols (49202) laboratory work undertaken as part of the Master of Engineering (Telecommunications) program at the University of Technology Sydney (UTS).

The laboratory scope uses Mininet to emulate network communication and Wireshark to capture and inspect packets. This page describes the capture workflow and the information to record when the corresponding laboratory evidence is available.

## Objectives

- Understand the purpose of packet capture in network analysis.
- Use a Mininet-based environment to generate network traffic.
- Select the relevant network interface for packet capture.
- Capture packets with Wireshark.
- Preserve capture files for subsequent protocol inspection and analysis.
- Record the environment and capture settings so that the work can be reproduced.

## Tools and Environment

| Tool | Role |
|---|---|
| Mininet | Emulated network environment and traffic generation |
| Wireshark | Packet capture and inspection |
| VMware | Virtualised laboratory environment, where used |

## Capture Workflow

The following workflow provides a structured record of the laboratory activity. Exact host names, interface names, topology details, commands and traffic-generation parameters should be added from the original lab instructions or notes rather than assumed.

### 1. Prepare the network environment

Start the laboratory virtual machine and initialise the Mininet environment according to the supplied laboratory procedure. Confirm that the emulated hosts and links are available before generating traffic.

### 2. Identify the capture interface

Determine which interface carries the traffic of interest. In a Mininet exercise, this may be a Mininet virtual interface or another interface specified by the lab instructions. Record the actual interface selected.

### 3. Generate traffic

Run the traffic-generation or connectivity tests specified in the laboratory. Record the commands used and the communicating hosts or services. Do not infer the traffic type from the topology alone.

### 4. Capture packets in Wireshark

Select the verified interface in Wireshark and begin capturing before generating the traffic. Stop the capture after the relevant exchange has completed.

### 5. Save the capture

Save the capture in a suitable format such as `.pcapng` or `.pcap`. Use a descriptive filename that identifies the exercise and capture purpose. Retain the original capture where permitted by university requirements.

### 6. Review the capture

Check that packets were recorded and that the capture contains the intended traffic. Detailed protocol-field analysis is documented in the protocol-inspection section.

## Capture Record

Complete this record using the actual laboratory details:

| Item | Laboratory record |
|---|---|
| Virtualisation environment | To be confirmed from lab setup |
| Mininet topology | To be recorded from the lab |
| Source host | To be recorded |
| Destination host | To be recorded |
| Capture interface | To be recorded |
| Traffic-generation command | To be recorded |
| Capture filename | To be recorded |
| Capture date | To be recorded |

## Evidence

Add verified laboratory evidence to the repository's `screenshots/` directory. Suitable evidence may include:

- A screenshot showing the Mininet environment in use.
- A screenshot showing the selected Wireshark capture interface.
- A screenshot of the resulting packet capture.
- The original capture file, if sharing it is permitted and it does not contain sensitive information.

Only add screenshots and capture files that originate from the actual laboratory work. Do not use recreated or illustrative images as if they were experimental evidence.

## Analysis Scope

The captured traffic provides the source material for later exercises covering protocol inspection, Wireshark display filters, TCP stream analysis and network performance. This folder focuses on the capture process; protocol-specific findings and measured results belong in their respective sections.

## Reproducibility Notes

For a reproducible record, include the actual Mininet topology, interface, commands, traffic parameters, Wireshark version and capture filename when these details are available. If a detail was not recorded, leave it explicitly marked as unavailable rather than guessing.

## Academic Context

**Subject:** Communication Protocols (49202)  
**Degree:** Master of Engineering – Telecommunications  
**Institution:** University of Technology Sydney (UTS)
