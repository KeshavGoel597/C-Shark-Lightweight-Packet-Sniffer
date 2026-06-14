# C-Shark: Lightweight Packet Sniffer

## Overview
**C-Shark** is a high-performance, command-line network packet analyzer explicitly built in C using the `libpcap` library. It offers live traffic monitoring, deep packet inspection, and protocol tracking (L2-L7) through a streamlined interface akin to popular network sniffers like Wireshark.

## Features
- **Live Traffic Interception:** Sniffs packets seamlessly from selected network interfaces.
- **Protocol Decoding:** Analyzes and summarizes multiple networking protocols:
  - **L2:** Ethernet, Loopback.
  - **L3:** IPv4, IPv6, ARP.
  - **L4:** TCP, UDP.
  - **L7/Payload Validation:** Specifically identifies HTTP, HTTPS/TLS, and DNS based on destination ports and extracts human-readable payload fragments.
- **BPF Filtering:** Allows the application of standard Berkeley Packet Filters dynamically.
- **Packet Logging:** Records timestamps, payloads, metadata headers, MAC/IP addresses, and Checksums accurately.

## Prerequisites
- GCC Compiler
- `libpcap` Development Library (e.g., `sudo apt install libpcap-dev` on Debian/Ubuntu).

## Build and Run Instructions

To compile and instantly execute the program using the automated Makefile:
```bash
make all
```

Alternatively, to build manually and run:
```bash
# Compile
make cshark

# Run (Requires elevated privileges for live interface binding)
sudo ./cshark
```

## Usage
Upon running `cshark`, the program prompts for interface selection:
1. View the detected active network interfaces.
2. Select your target interface numerically.
3. Configure an optional BPF filter expression (if applicable).
4. Monitor live network traffic natively. Press `Ctrl+C` to terminate the sniffing session safely.