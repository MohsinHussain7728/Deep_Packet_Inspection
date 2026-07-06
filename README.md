# 🚀 Deep Packet Inspection (DPI) Engine

A high-performance **Deep Packet Inspection (DPI) Engine** implemented in **C++17** for analyzing network traffic from PCAP files. The engine performs **flow-based packet inspection**, **application identification**, and **rule-based traffic filtering** using a scalable **multi-threaded Reader → Load Balancer → Fast Path architecture**.

The project extracts **TLS Server Name Indication (SNI)** and **HTTP Host headers** to classify encrypted and unencrypted traffic into popular applications such as **YouTube, Google, Facebook, GitHub, Spotify, Discord, Telegram, Netflix, TikTok**, and more.

---



# 📌 Project Overview

Deep Packet Inspection (DPI) is a network traffic analysis technique that inspects packet headers and payloads beyond basic routing information.

This project simulates the architecture of modern enterprise DPI systems by implementing:

- High-speed packet processing
- Five-Tuple based flow tracking
- TLS SNI extraction
- HTTP Host extraction
- Application identification
- Rule-based packet filtering
- Multi-threaded processing pipeline
- PCAP input and output support

The engine reads packets from a PCAP file, processes them through a multi-threaded architecture, applies filtering rules, and writes the allowed traffic into a new PCAP file.

---



# 📌 Project Overview

Deep Packet Inspection (DPI) is a network traffic analysis technique that inspects packet headers and payloads beyond basic routing information.

This project simulates the architecture of modern enterprise DPI systems by implementing:

- High-speed packet processing
- Five-Tuple based flow tracking
- TLS SNI extraction
- HTTP Host extraction
- Application identification
- Rule-based packet filtering
- Multi-threaded processing pipeline
- PCAP input and output support

The engine reads packets from a PCAP file, processes them through a multi-threaded architecture, applies filtering rules, and writes the allowed traffic into a new PCAP file.

---



# 🏗️ Architecture

```
                    Input PCAP
                         │
                         ▼
                  PCAP Reader Thread
                         │
                         ▼
                Load Balancer Threads
                         │
             ┌───────────┴───────────┐
             ▼                       ▼
      Fast Path Worker        Fast Path Worker
             │                       │
             ├── Packet Parsing      │
             ├── Flow Tracking       │
             ├── TLS SNI Extraction  │
             ├── HTTP Host Parsing   │
             ├── Rule Matching       │
             └── Statistics          │
                     │
                     ▼
              Output Packet Queue
                     │
                     ▼
                 Output PCAP File
```



### Packet Processing Workflow

```
Read Packet
      │
      ▼
Parse Ethernet/IP/TCP/UDP Headers
      │
      ▼
Create Five-Tuple
      │
      ▼
Flow Lookup
      │
      ▼
Extract TLS SNI / HTTP Host
      │
      ▼
Identify Application
      │
      ▼
Apply Blocking Rules
      │
      ▼
Forward / Drop Packet
      │
      ▼
Generate Statistics
```


---

# 💻 Technologies Used

| Category | Technology |
|----------|------------|
| Language | C++17 |
| Compiler | GCC / MinGW |
| Multithreading | C++ Standard Library (`std::thread`) |
| Synchronization | Mutex, Condition Variable, Atomic Variables |
| Networking | Ethernet, IPv4, TCP, UDP |
| Protocol Parsing | TLS, HTTP, DNS |
| Data Structures | Hash Maps, Queues, Vectors |
| Packet Format | PCAP |
| Packet Analysis | Wireshark |

---

# 📂 Project Structure

```
Packet_analyzer/
│
├── include/
│   ├── packet_parser.h
│   ├── pcap_reader.h
│   ├── sni_extractor.h
│   └── types.h
│
├── src/
│   ├── main_working.cpp
│   ├── dpi_mt.cpp
│   ├── packet_parser.cpp
│   ├── pcap_reader.cpp
│   ├── sni_extractor.cpp
│   └── types.cpp
│
├── test_dpi.pcap
├── output.pcap
├── README.md
└── generate_test_pcap.py
```

---

# ⚙️ Build & Run

## Compile (Single Thread)

```bash
g++ -std=c++17 -O2 -I include -o dpi_simple.exe \
src/main_working.cpp \
src/pcap_reader.cpp \
src/packet_parser.cpp \
src/sni_extractor.cpp \
src/types.cpp
```

Run

```bash
./dpi_simple.exe test_dpi.pcap output.pcap
```

---

## Compile (Multi-Threaded)

```bash
g++ -std=c++17 -pthread -O2 -I include -o dpi_engine.exe \
src/dpi_mt.cpp \
src/pcap_reader.cpp \
src/packet_parser.cpp \
src/sni_extractor.cpp \
src/types.cpp
```

Run

```bash
./dpi_engine.exe test_dpi.pcap output.pcap
```

---

# 📖 Example Usage

### Normal Execution

```bash
./dpi_engine.exe test_dpi.pcap output.pcap
```

---

### Block an Application

```bash
./dpi_engine.exe test_dpi.pcap output.pcap --block-app YouTube
```

---

### Block Multiple Applications

```bash
./dpi_engine.exe test_dpi.pcap output.pcap \
--block-app YouTube \
--block-app TikTok
```

---

### Block an IP

```bash
./dpi_engine.exe test_dpi.pcap output.pcap \
--block-ip 192.168.1.50
```

---

### Block a Domain

```bash
./dpi_engine.exe test_dpi.pcap output.pcap \
--block-domain facebook
```

---

# 📊 Sample Output

```
=========================================================
               DPI ENGINE v2.0
=========================================================

Opened PCAP file: test_dpi.pcap

[Reader] Processing packets...

=========================================================
               PROCESSING REPORT
=========================================================

Total Packets : 77
Forwarded     : 74
Dropped       : 3

Thread Statistics
-----------------
LB0 dispatched : 53
LB1 dispatched : 24
FP0 processed  : 53
FP1 processed  : 0
FP2 processed  : 0
FP3 processed  : 24

Application Breakdown
---------------------
HTTPS         39
Unknown       16
DNS            4
YouTube        1
GitHub         1
Facebook       1
Spotify        1
Google         1
```

---

# 🔮 Future Improvements

The following features can further enhance the DPI engine:

- Live packet capture using **libpcap**
- QUIC / HTTP3 support
- REST API for remote management
- Real-time web dashboard
- SQLite logging
- Intrusion Detection System (IDS)
- GeoIP based filtering
- Machine Learning based traffic classification
- Plugin architecture for protocol detection
- DPDK integration for high-speed packet processing

---
