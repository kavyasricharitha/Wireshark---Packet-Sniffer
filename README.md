# Wireshark Network Traffic Analysis

## 📌 Project Overview

This project demonstrates practical network traffic analysis using **Wireshark**, an open-source network protocol analyzer.

The objective was to capture live network traffic, apply display filters, inspect packets, and understand different network protocols used in communication.

The analysis was performed on a Windows system using the active Wi-Fi interface.

## 🎯 Objectives

- Capture live network traffic using Wireshark.
- Analyze DNS, ICMP, TCP, and TLS protocols.
- Understand TCP three-way handshake.
- Inspect DNS queries and responses.
- Identify encrypted TLS communication.
- Analyze Protocol Hierarchy and Conversations statistics.
- Document packet-level observations and findings.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Wireshark | Network packet analysis |
| Npcap | Packet capture support |
| Windows | Operating system |
| Wi-Fi Interface | Network traffic capture |
| Command Prompt | Generate ICMP traffic |

## 🔍 Practical Implementation

### 1. Live Packet Capture

- Opened Wireshark.
- Selected the active Wi-Fi interface.
- Started capturing live network traffic.
- Generated traffic through normal system activity and ping testing.

### 2. DNS Analysis

**Display Filter:**
```bash
dns
```

Observed:
- DNS query for `activity.windows.com`.
- Source IP: `192.168.77.123`
- Destination DNS server: `8.8.8.8`
- Destination port: `53`
- Query type: A (IPv4).

The corresponding DNS response was captured, but the inspected response showed zero answer records.

### 3. ICMP Analysis

**Display Filter:**
```bash
icmp
```

Generated ping traffic using:

```bash
ping -n 5 8.8.8.8
```

Observed:
- ICMP Echo Request packets.
- ICMP Echo Reply packets.
- Communication between the local system and `8.8.8.8`.

This demonstrated basic network connectivity testing.

### 4. TCP Analysis

**Display Filter:**
```bash
tcp
```

Observed the TCP three-way handshake:

| Packet | TCP Flag | Description |
|---|---|---|
| 61 | SYN | Client initiates connection |
| 67 | SYN-ACK | Server responds |
| 68 | ACK | Client acknowledges |

This demonstrated how TCP establishes a connection before data transmission.

### 5. TLS Analysis

**Display Filter:**
```bash
tls
```

Observed TLS 1.2 handshake messages:

- Client Hello
- Server Hello
- Certificate
- Server Key Exchange
- Client Key Exchange
- Change Cipher Spec
- Encrypted Handshake Message
- Application Data

The Client Hello packet displayed the SNI:

`v10.events.data.microsoft.com`

Encrypted Application Data was observed, but plaintext application content was not visible.

## 📊 Network Traffic Statistics

### Protocol Hierarchy

| Protocol | Packets | Percentage |
|---|---:|---:|
| IPv4 | 436 | 100% |
| UDP | 15 | 3.4% |
| QUIC | 15 | 3.4% |
| TCP | 421 | 96.6% |
| TLS | 421 | 96.6% |

### Conversations Statistics

- Total displayed packets: 436
- Total bytes: 181 kB
- Packets A → B: 253
- Packets B → A: 183
- Capture duration: 85.642925 seconds

## 🔧 Useful Wireshark Display Filters

| Filter | Purpose |
|---|---|
| `dns` | Display DNS packets |
| `icmp` | Display ICMP packets |
| `tcp` | Display TCP packets |
| `tls` | Display TLS packets |
| `tcp.analysis.retransmission` | Identify TCP retransmissions |
| `dns.id == 0x67a5` | Filter DNS packets by transaction ID |

## 📸 Project Evidence

The project report contains screenshots demonstrating:

1. DNS query and response analysis.
2. ICMP Echo Request and Reply packets.
3. TCP three-way handshake.
4. TLS 1.2 handshake and encrypted Application Data.
5. Protocol Hierarchy statistics.
6. Conversations statistics.

## 📚 Key Learnings

- Practical experience with live packet capture.
- Understanding of DNS query and response behavior.
- Understanding of ICMP communication.
- Knowledge of TCP connection establishment.
- Understanding of TLS encrypted communication.
- Experience using Wireshark display filters.
- Analyzing network traffic statistics.

## ⚠️ Disclaimer

This project was conducted for educational and cybersecurity learning purposes.

Packet capture and network analysis should only be performed on systems and networks that you own or have explicit authorization to inspect.

The observations documented in this project are based on the captured screenshots and do not establish malicious activity.

## 👨‍💻 Author

**Cybersecurity | Network Traffic Analysis**


