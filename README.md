
# Cisco Packet Tracer – Network Infrastructure Simulation

<p align="center">
  <img src="Screenshots/Computer_Training_Center_V1_Basic_Network_TOPOLOGY.png" alt="Computer Training Center Network Topology" width="100%">
</p>

<p align="center">
  <b>Designing, Configuring and Testing a Simulated Network Infrastructure</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cisco-Packet%20Tracer-blue?logo=cisco" alt="Cisco Packet Tracer">
  <img src="https://img.shields.io/badge/Domain-Computer%20Networking-informational" alt="Computer Networking">
  <img src="https://img.shields.io/badge/Project-Network%20Simulation-success" alt="Network Simulation">
</p>

## About the Project

This project demonstrates the design, configuration, and testing of a simulated network infrastructure for a Computer Training Center using **Cisco Packet Tracer**.

The objective was to build a functional network environment, configure essential network services, establish communication between devices, and test connectivity and access to network resources.

The simulation provides practical exposure to networking concepts, infrastructure design, IP addressing, network services, and troubleshooting.

## Project Objectives

- Design a structured network topology.
- Configure IP addressing and network connectivity.
- Implement DHCP for automatic IP address assignment.
- Configure DNS and HTTP services.
- Test communication between network devices.
- Verify web access and investigate failed access scenarios.
- Document network behavior through screenshots and testing evidence.

## Technologies & Concepts

| Technology | Purpose |
|---|---|
| Cisco Packet Tracer | Network design and simulation |
| TCP/IP | Network communication |
| IP Addressing | Device addressing |
| DHCP | Automatic IP configuration |
| DNS | Domain name resolution |
| HTTP | Web server access |
| Routing | Communication between network segments |
| NAT/PAT | Network address translation, where configured |
| ICMP | Connectivity testing |

## Network Topology

The network topology was designed in Cisco Packet Tracer to represent a Computer Training Center environment.

![Network Topology](Screenshots/Computer_Training_Center_V1_Basic_Network_TOPOLOGY.png)

## Implementation & Testing

The project includes configuration and testing evidence for the following:

### 1. DHCP – Automatic IP Assignment

Demonstrates automatic IP address assignment to network devices using DHCP.

![DHCP Configuration](Screenshots/DHCP-AUTOASSIGNIPS.png)

### 2. DNS – Name Resolution

Demonstrates DNS server configuration and domain name resolution.

![DNS Testing](Screenshots/ALW-ACCESS-SERVER-DNSRECORD.png)

### 3. HTTP – Web Server Access

Demonstrates HTTP service configuration and access to the web server.

![HTTP Testing](Screenshots/ALW-ACCESS-SERVER-HTTP.png)

### 4. Connectivity & Communication Testing

ICMP testing and communication checks were performed to verify connectivity between network devices.

![ICMP Testing](Screenshots/Receiving-MessageICMP.png)

### 5. Access Control & Troubleshooting

The simulation also includes successful and unsuccessful access test cases to demonstrate network behavior and troubleshooting.

![Access Test](Screenshots/allowaccessweb.png)

![Failed Access Test](Screenshots/ALW-ACCESS-FAILED.png)

## Project Structure

```text
Network-Infrastructure-Simulation/
│
├── Demo_Video/
│   └── Network_Infrastructure_Demo.mp4
│
├── Documentation/
│   └── Computer_Training_Center_ProjectSummary.pdf
│
├── Packet_Tracer/
│   └── Computer_Training_Center_V1_Basic_Network.pkt
│
├── Screenshots/
│   ├── Computer_Training_Center_V1_Basic_Network_TOPOLOGY.png
│   ├── DHCP-AUTOASSIGNIPS.png
│   ├── ALW-ACCESS-SERVER-DNSRECORD.png
│   ├── ALW-ACCESS-SERVER-HTTP.png
│   ├── Receiving-MessageICMP.png
│   ├── allowaccessweb.png
│   └── ALW-ACCESS-FAILED.png
│
└── README.md
```

## Project Files

- **[Packet Tracer Simulation (.pkt)](Packet_Tracer/Computer_Training_Center_V1_Basic_Network.pkt)**
- **[Project Summary (PDF)](Documentation/Computer_Training_Center_ProjectSummary.pdf)**
- **[Network Infrastructure Documentation (PDF)](Computer_Training_Center_Network_Infrastructure.pdf)**
- **[Video Demonstration (MP4)](Demo_Video/Network_Infrastructure_Demo.mp4)**

## How to Run the Simulation

1. Install Cisco Packet Tracer.
2. Clone or download this repository.
3. Open the `.pkt` file located in the `Packet_Tracer` folder.
4. Explore the network topology and device configurations.
5. Test connectivity and configured services in Simulation or Realtime mode.

## Learning Outcomes

Through this project, I gained practical experience in:

- Network topology design.
- IP addressing and network configuration.
- DHCP and DNS services.
- HTTP server configuration and access testing.
- Network connectivity verification.
- Troubleshooting and documentation of network behavior.

## Author

**Shariq Ghori**

Computer Systems Engineering Graduate  
Interested in Computer Networking, Network Infrastructure, Cybersecurity and Systems Engineering.

- GitHub: [@shariqghori-eng](https://github.com/shariqghori-eng)

---

<p align="center">
  <i>Building practical skills through engineering and network simulations.</i>
</p>
