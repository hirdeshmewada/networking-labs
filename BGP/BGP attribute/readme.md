# BGP Path Attributes Lab

> A hands-on Cisco GNS3 lab demonstrating how BGP selects the best path using various BGP attributes such as Weight, Local Preference, AS Path, MED, and more.

---

## 📖 Overview

Border Gateway Protocol (BGP) is the routing protocol that powers the Internet.

When multiple routes to the same destination exist, BGP uses **Path Attributes** to determine the best route.

This repository contains a series of progressively advanced labs that demonstrate each attribute individually before combining them into real-world enterprise scenarios.

---

## 🎯 Objectives

- Understand how BGP selects the best path.
- Configure eBGP neighbors.
- Observe the BGP Best Path Selection Algorithm.
- Modify routing decisions using BGP attributes.
- Verify routing changes using Cisco IOS commands.
- Simulate enterprise routing policies.

---
# BGP Path Attributes Lab

## Topology Diagram

![BGP Topology](./bgp.png)


## Lab Screenshot

![GNS3 BGP Configuration](./Screenshot%202026-12-29%20170906.png)


## 🖥️ Lab Topology

```
                     AS 4
                      R4
                       |
               40.40.40.0/24
                       |
                  +---------+
                  |   R1    |  AS 1
                  +---------+
                 /           \
      10.10.10.0/24       20.20.20.0/24
              /                 \
         +---------+         +---------+
         |   R2    |         |   R3    |
         |  AS 2   |         |  AS 3   |
         +---------+         +---------+
```

---

## 📌 IP Addressing

| Device | Interface | IP Address | AS |
|---------|-----------|------------|----|
| R1 | Fa0/0 | 10.10.10.1 | AS1 |
| R1 | Gi1/0 | 20.20.20.1 | AS1 |
| R1 | Fa2/0 | 40.40.40.2 | AS1 |
| R2 | Fa0/0 | 10.10.10.2 | AS2 |
| R3 | Fa0/0 | 20.20.20.2 | AS3 |
| R4 | Fa0/0 | 40.40.40.1 | AS4 |

---

# 📚 Lab Roadmap

## Lab 1 — BGP Neighbor Establishment

- Configure eBGP
- Verify BGP adjacency
- Advertise networks
- Verify routing table

---

## Lab 2 — Weight Attribute

Topics

- Cisco Proprietary Attribute
- Highest Weight Wins
- Local Router Only
- Verification

Commands

```bash
show ip bgp
show ip bgp summary
show ip route
```

---

## Lab 3 — Local Preference

Topics

- Exit Path Selection
- Highest Local Preference Wins
- Influences Entire AS

---

## Lab 4 — AS Path

Topics

- Shortest AS Path Wins
- AS Path Prepending
- Traffic Engineering

---

## Lab 5 — Origin Attribute

Topics

- IGP
- EGP
- Incomplete

---

## Lab 6 — MED (Multi Exit Discriminator)

Topics

- Lower MED Preferred
- Multiple Links Between ASes
- Enterprise WAN Design

---

## Lab 7 — Communities

Topics

- Community Tags
- ISP Policies
- Route Filtering

---

## Lab 8 — Route Maps

Topics

- Match
- Set
- Permit
- Deny
- Policy Based Routing

---

# 🔍 BGP Best Path Selection

```
Received Multiple Routes
          │
          ▼
Highest Weight
          │
          ▼
Highest Local Preference
          │
          ▼
Locally Originated
          │
          ▼
Shortest AS Path
          │
          ▼
Lowest Origin
          │
          ▼
Lowest MED
          │
          ▼
eBGP over iBGP
          │
          ▼
Lowest IGP Metric
          │
          ▼
Oldest Path
          │
          ▼
Lowest Router ID
          │
          ▼
Best Path Installed
```

---

# 🔧 Useful Verification Commands

```bash
show ip bgp

show ip bgp summary

show ip bgp neighbors

show ip route

show ip route bgp

show ip bgp <network>

show running-config | section bgp
```

---

# 📂 Repository Structure

```
BGP-Attributes-Lab/
│
├── configs/
│   ├── R1.cfg
│   ├── R2.cfg
│   ├── R3.cfg
│   └── R4.cfg
│
├── diagrams/
│   ├── topology.png
│   └── bgp-best-path.png
│
├── labs/
│   ├── 01-BGP-Neighbors.md
│   ├── 02-Weight.md
│   ├── 03-Local-Preference.md
│   ├── 04-AS-Path.md
│   ├── 05-Origin.md
│   ├── 06-MED.md
│   ├── 07-Communities.md
│   └── 08-Route-Maps.md
│
└── README.md
```

---

# 🎓 Learning Outcomes

After completing this repository, you will be able to:

- Configure eBGP from scratch.
- Explain the BGP Best Path Selection Algorithm.
- Implement routing policies using BGP attributes.
- Perform BGP troubleshooting.
- Design enterprise and ISP routing policies.
- Understand real-world traffic engineering techniques.

---

# 🛠️ Lab Environment

- GNS3
- Cisco IOS
- Dynamips
- VPCS
- Wireshark (Optional)

---

# 👨‍💻 Author

**Hirdesh Mewada**

- 💼 Network Engineer | Cloud & DevOps Enthusiast
- 🌐 Learning Enterprise Networking, Service Provider Technologies, Cloud Networking, and Network Automation.

---

## ⭐ Support

If you found this repository helpful:

- ⭐ Star the repository
- 🍴 Fork it
- 📢 Share it with fellow networking enthusiasts

Happy Learning! 🚀
