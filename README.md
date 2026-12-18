# 🌐 Advanced Networking (SDN, NFV & Security) - Study Roadmap

**Total:** 5 Modules x 9 hours = 45 hours | **Suggested duration:** 6 weeks

---

## 🎯 CLO / CO Mapping

| Module | Topic | CLO / CO | Level |
|--------|-------|----------|-------|
| 1 | Introduction to Computer Networking | CLO1 / CO1 | Comprehend |
| 2 | Network Management | CLO2 / CO2 | Evaluate |
| 3 | Software Defined Networks | CLO3 / CO3 | Analyze |
| 4 | Network Functions Virtualization | CLO4 / CO4 | Comprehend |
| 5 | Security + QoS/QoE | CLO5 / CO5 | Comprehend |

---

## 📅 Weekly Plan

| Week | Focus |
|------|-------|
| 1 | Module 1 (Part A: Models, Addressing, Routing) |
| 2 | Module 1 (Part B: Congestion, DHCP, DNS) + Module 2 |
| 3 | Module 3 (SDN planes) |
| 4 | Module 3 (SDN security, cloud overlay) + Module 4 (NFV) |
| 5 | Module 4 (Virtualization: VLAN, VPN, IPSec, MPLS) + Module 5 |
| 6 | Revision, numericals, past papers, mini project |

---

## 📘 Module 1: Introduction to Computer Networking (9 hrs)

### 1.1 Network Models
- [ ] OSI model (7 layers) and functions of each layer
- [ ] TCP/IP model (4/5 layers)
- [ ] OSI vs TCP/IP comparison
- [ ] Encapsulation / Decapsulation
- [ ] PDU names (Data, Segment, Packet, Frame, Bits)

### 1.2 Addressing
- [ ] IPv4 structure and header format
- [ ] **Classful:** Class A, B, C, D, E (ranges, default masks)
- [ ] **Classless (CIDR):** notation, prefix length
- [ ] Subnetting and VLSM (numericals)
- [ ] Supernetting / route aggregation
- [ ] IPv6 basics (format, types)
- [ ] NAT (basic idea)

### 1.3 Routing Protocols
- [ ] Routing vs forwarding
- [ ] **Unicast:** Distance Vector (RIP), Link State (OSPF), Path Vector (BGP)
- [ ] Bellman-Ford and Dijkstra in routing context
- [ ] Count-to-infinity, split horizon, poison reverse
- [ ] **Multicast:** IGMP, multicast trees, DVMRP, MOSPF, PIM

### 1.4 Congestion Control
- [ ] Congestion vs flow control
- [ ] Open-loop vs closed-loop
- [ ] Leaky bucket and token bucket
- [ ] TCP congestion control: slow start, congestion avoidance, fast retransmit/recovery
- [ ] RED (Random Early Detection)

### 1.5 Host Configuration
- [ ] **DHCP:** DORA process, lease, relay agent
- [ ] **DNS:** hierarchy, resolvers, recursive vs iterative, record types (A, AAAA, MX, CNAME, NS)

**✅ Practice:** subnetting numericals, draw the DHCP DORA flow, TCP slow start graph

---

## 📗 Module 2: Network Management (9 hrs)

### 2.1 SNMP
- [ ] Manager, Agent, MIB
- [ ] **SMI** (Structure of Management Information)
- [ ] **MIB** (OID tree structure)
- [ ] ASN.1 and BER (basic idea)
- [ ] SNMP messages: GET, GETNEXT, SET, TRAP
- [ ] SNMPv1 vs v2c vs v3 (security differences)

### 2.2 FCAPS Model
- [ ] **Configuration Management**
- [ ] **Fault Management**
- [ ] **Performance Management**
- [ ] **Accounting Management**
- [ ] (Security Management: FCAPS ka last part)

### 2.3 Evaluation (CO2 = Evaluate)
- [ ] Compare management techniques (SNMP vs CLI vs NETCONF)
- [ ] Case study: fault detection and trap handling

**✅ Practice:** draw the MIB tree, SNMP request/response flow, compare FCAPS areas

---

## 📙 Module 3: Software Defined Networks (9 hrs)

### 3.1 SDN Fundamentals
- [ ] Traditional vs SDN architecture
- [ ] Why SDN? (limits of traditional networks)
- [ ] Separation of control and data plane

### 3.2 SDN Planes
- [ ] **Data Plane:** switches, flow tables, OpenFlow basics
- [ ] **Control Plane:** controllers (ONOS, OpenDaylight, Ryu), southbound API
- [ ] **Application Plane:** northbound API, apps (routing, firewall, load balancer)

### 3.3 SDN Security
- [ ] Attack vectors (controller DoS, flow table overflow, MITM, API abuse)
- [ ] **SDN Hardening** techniques
- [ ] Authentication, authorization, TLS for controller channel

### 3.4 Cloud Networking
- [ ] Overlay model (VXLAN, GRE)
- [ ] Network model for cloud computing
- [ ] Multi-tenancy

**✅ Practice:** draw the SDN 3-plane diagram, list OpenFlow flow entry fields, **Mininet + Ryu lab** (hands-on)

---

## 📕 Module 4: Network Functions Virtualization (9 hrs)

### 4.1 NFV
- [ ] Concepts and motivation
- [ ] Benefits and requirements
- [ ] **ETSI NFV Reference Architecture:** VNF, NFVI, MANO (NFVO, VNFM, VIM)
- [ ] Management and orchestration
- [ ] Functionality and infrastructure
- [ ] SDN vs NFV comparison

### 4.2 Network Virtualization
- [ ] **VLAN:** 802.1Q tagging, trunk/access ports, inter-VLAN routing
- [ ] **VPN:** types (site-to-site, remote access)
- [ ] **IPSec:** AH, ESP, transport vs tunnel mode, IKE
- [ ] **MPLS:** labels, LSR, LER, LSP, MPLS VPN
- [ ] Network Virtualization architecture and benefits

**✅ Practice:** NFV architecture diagram, IPSec modes comparison table, MPLS label forwarding example

---

## 📓 Module 5: Security, QoS and QoE (9 hrs)

### 5.1 Security
- [ ] Security requirements (CIA triad, authentication, non-repudiation)
- [ ] Threats to SDN
- [ ] SDN security solutions
- [ ] **NFV security** and its techniques (VNF isolation, hypervisor security, MANO security)

### 5.2 QoS (Network Design Implications)
- [ ] QoS architectural framework (IntServ, DiffServ)
- [ ] **SLA** (Service Level Agreement)
- [ ] IP performance metrics (delay, jitter, packet loss, throughput)

### 5.3 QoE
- [ ] QoE strategies
- [ ] QoE measurements (MOS, subjective vs objective)
- [ ] **QoE/QoS mapping models**

**✅ Practice:** IntServ vs DiffServ table, QoS vs QoE differences, SLA example

---

## 🧪 Hands-on Mini Projects

| # | Project | Tools |
|---|---------|-------|
| 1 | Simple SDN topology with custom flow rules | Mininet + Ryu |
| 2 | SNMP monitoring of a device | Net-SNMP / Wireshark |
| 3 | Subnetting calculator | Java (apna favourite!) |
| 4 | DHCP/DNS packet analysis | Wireshark |

---

## 📝 Exam Strategy

- **High-weight diagrams:** OSI/TCP-IP, SDN 3-plane, ETSI NFV architecture, MIB tree
- **Numericals:** subnetting/VLSM, token bucket, TCP congestion window
- **Comparison tables:** SDN vs NFV, IntServ vs DiffServ, SNMP versions, AH vs ESP
- **Revision cycle:** Day 1 learn → Day 3 revise → Day 7 revise again

---

## 📊 Progress Tracker

| Module | Status | Confidence (1-5) |
|--------|--------|------------------|
| 1. Networking Intro | ⬜ | |
| 2. Network Management | ⬜ | |
| 3. SDN | ⬜ | |
| 4. NFV | ⬜ | |
| 5. Security & QoS/QoE | ⬜ | |
