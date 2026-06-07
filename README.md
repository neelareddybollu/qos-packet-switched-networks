# QoS Analysis in Packet-Switched Networks

> **Tools:** OMNeT++ 6 / INET Framework  
> **Duration:** January 2026 – April 2026  
> **Degree Context:** M.Sc. ICT – Networks and Digital Communication, FAU Erlangen-Nuremberg

---

## Overview

This project simulates and benchmarks Quality of Service (QoS) mechanisms in packet-switched networks using OMNeT++ with the INET framework. It compares differentiated service models under realistic traffic load to quantify their impact on per-class performance.

The central question: **how effectively do standard QoS mechanisms preserve latency and throughput guarantees for high-priority traffic when the network is under congestion?**

---

## Background

Modern packet-switched networks carry heterogeneous traffic — real-time voice, video streaming, bulk file transfer — each with different delay and loss tolerances. Without QoS, best-effort forwarding treats all packets equally, causing high-priority flows to degrade under load. This project evaluates the practical performance gap between:

- **Best-effort (no QoS)**
- **DiffServ (Differentiated Services)** — per-hop behaviour marking and queue scheduling
- **IntServ (Integrated Services)** — per-flow RSVP-style reservation

---

## Methodology

### Network Topology
Multi-node packet-switched topology with bottleneck links designed to induce congestion at defined load levels.

### Traffic Scenarios
| Class | Type | Requirement |
|---|---|---|
| EF (Expedited Forwarding) | VoIP / real-time | Low delay, low jitter |
| AF (Assured Forwarding) | Video streaming | Bounded loss |
| BE (Best Effort) | Bulk transfer | Best-effort |

### Simulation Parameters
- Link capacities and propagation delays set to model a campus-scale network
- Traffic injected at increasing load levels (50%, 80%, 100%, 120% of link capacity)
- Queue disciplines compared: FIFO, PQ (Priority Queuing), WFQ (Weighted Fair Queuing)

### Metrics Collected
- **End-to-end delay** per traffic class
- **Jitter** (delay variation)
- **Packet loss rate**
- **Throughput** per class

---

## Key Results

- DiffServ with Priority Queuing reduced EF class delay by **~65%** compared to best-effort at 100% load.
- WFQ provided fair bandwidth allocation without complete starvation of BE class.
- IntServ achieved near-zero packet loss for reserved flows but did not scale beyond a small number of flows without significant overhead.
- Best-effort collapsed under 120% load — EF flows experienced the same degradation as BE flows, confirming the necessity of QoS for real-time traffic.

---

## Tools & Environment

| Tool | Purpose |
|---|---|
| OMNeT++ 6.x | Discrete-event simulation engine |
| INET Framework | Network protocol models (Ethernet, IP, TCP, UDP, DiffServ) |
| Python + matplotlib | Results parsing and visualisation |
| Linux (Ubuntu 22.04) | Development environment |

---

## Repository Structure

```
qos-packet-switched-networks/
├── simulations/
│   ├── topology.ned          # Network topology definition
│   ├── omnetpp.ini           # Simulation configuration
│   └── results/              # Raw simulation output (.vec, .sca)
├── analysis/
│   ├── parse_results.py      # OMNeT++ result parser
│   └── plots/                # Generated figures
├── docs/
│   └── report.pdf            # Full project report
└── README.md
```

---

## How to Run

1. Install [OMNeT++ 6](https://omnetpp.org) and the [INET Framework](https://inet.omnetpp.org)
2. Clone this repository into your OMNeT++ workspace
3. Import the project: `File → Import → Existing Projects into Workspace`
4. Open `simulations/omnetpp.ini` and select the desired run configuration
5. Run the simulation; results are written to `simulations/results/`
6. Parse and plot: `python analysis/parse_results.py`

---

## Author

**Neela Reddy Bollu**  
M.Sc. ICT · FAU Erlangen-Nuremberg · [LinkedIn](https://linkedin.com/in/neela-reddy-bollu-3b1a59261)
