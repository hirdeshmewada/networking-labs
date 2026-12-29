# HSRP + eBGP + IP SLA - High Availability Lab

## Intelligent Failover using Reachability Tracking


## Lab Overview

This lab demonstrates an enterprise high-availability network design using:

- HSRP (Hot Standby Router Protocol)
- eBGP routing
- IP SLA monitoring
- Object Tracking
- HSRP Priority Tracking

The objective is to provide a redundant default gateway for LAN users while automatically failing over when upstream connectivity becomes unavailable.


---

# Topology

![HSRP Topology](./HSRP-topology.png)


## Network Design

```
                    ISP
                 AS 65000
                     |
                     |
                    R3
               Loopback0
                8.8.8.8/32
                  /    \
                 /      \
              eBGP      eBGP
               /          \
              /            \
            R1              R2
          Active          Standby
              \            /
               \          /
                \        /
                  SW1
                   |
                  PC1

```


---

# Device Roles


| Device | Role | Description |
|---|---|---|
| PC1 | LAN Host | User device using HSRP virtual gateway |
| R1 | Active Router | Primary HSRP gateway |
| R2 | Standby Router | Backup HSRP gateway |
| R3 | ISP Router | Provides external reachability |


---

# IP Addressing


## LAN Network

| Device | Interface | IP Address |
|---|---|---|
| PC1 | Ethernet | 10.10.10.100/24 |
| R1 | G0/0 | 10.10.10.1/24 |
| R2 | G0/0 | 10.10.10.2/24 |
| HSRP Virtual IP | - | 10.10.10.254 |


PC1 uses:

```
Default Gateway: 10.10.10.254
```


---

## R1 - R3 eBGP Connection

| Device | Interface | IP Address | AS |
|---|---|---|---|
| R1 | G1/0 | 30.0.0.2/30 | 65001 |
| R3 | G1/0 | 30.0.0.1/30 | 65000 |


---

## R2 - R3 eBGP Connection

| Device | Interface | IP Address | AS |
|---|---|---|---|
| R2 | G1/0 | 40.0.0.2/30 | 65002 |
| R3 | G2/0 | 40.0.0.1/30 | 65000 |


---

## ISP Loopback

| Device | Interface | IP Address |
|---|---|---|
| R3 | Loopback0 | 8.8.8.8/32 |


---

# HSRP Configuration Design


## HSRP Parameters

| Parameter | Value |
|---|---|
| HSRP Group | 10 |
| Virtual IP | 10.10.10.254 |
| R1 Priority | 120 |
| R2 Priority | 100 |
| Preempt | Enabled |


## Normal Operation


```
             PC1
              |
              |
       10.10.10.254
        HSRP Virtual IP
              |
              |
          R1 Active
              |
              |
             ISP

```


R1 forwards user traffic because it has higher HSRP priority.


R2 remains in standby state and monitors R1.


---

# IP SLA and Tracking Design


## Purpose

IP SLA continuously monitors reachability to the ISP loopback address:

```
8.8.8.8
```


Probe:

```
ICMP Echo
Frequency: 5 seconds
```


Flow:

```
IP SLA
   |
   |
Track Object
   |
   |
HSRP Priority Change
   |
   |
Failover Decision

```


---

# R1 Configuration Concept


```cisco
ip sla 1
 icmp-echo 8.8.8.8 source-interface GigabitEthernet1/0
 frequency 5

ip sla schedule 1 life forever start-time now


track 1 ip sla 1 reachability


interface GigabitEthernet0/0

 standby 10 ip 10.10.10.254
 standby 10 priority 120
 standby 10 preempt
 standby 10 track 1 decrement 50

```


---

# R2 Configuration Concept


```cisco
interface GigabitEthernet0/0

 standby 10 ip 10.10.10.254
 standby 10 priority 100
 standby 10 preempt

```


---

# eBGP Design


BGP is used between enterprise edge routers and ISP router.


Topology:

```
        AS 65000
           R3
          /  \
         /    \
     AS65001  AS65002
        R1     R2

```


Purpose:

- Exchange routes dynamically
- Provide redundant ISP connectivity
- Maintain reachability during failures


---

# Failover Scenarios


## Scenario 1: Active Router Failure


Before:

```
PC1
 |
R1 (Active)
 |
ISP

```


Failure:

```
R1 goes down

```


After:

```
PC1
 |
R2 (Active)
 |
ISP

```


Traffic continues using the same gateway:

```
10.10.10.254

```


---

## Scenario 2: ISP Reachability Failure


Example:

R1 loses reachability to:

```
8.8.8.8

```


Process:


```
IP SLA detects failure

        ↓

Track object changes state

        ↓

HSRP priority decreases

        ↓

R2 becomes Active

        ↓

Traffic continues

```


---

# Verification Commands


## HSRP

```cisco
show standby brief
```


## IP SLA

```cisco
show ip sla statistics
```


## Tracking

```cisco
show track
```


## BGP

```cisco
show ip bgp summary
```


## Routing

```cisco
show ip route


```


---

# Key Takeaways


✅ HSRP provides first-hop redundancy.

✅ Virtual IP allows users to keep the same default gateway.

✅ IP SLA monitors real network reachability.

✅ Object tracking connects network health with HSRP decisions.

✅ BGP provides dynamic route exchange with ISP.

✅ Combining HSRP + IP SLA creates intelligent automatic failover.


---

# Lab Files

```
HSRP.gns3          → GNS3 topology project
HSRP-topology.png  → Network topology screenshot
HSRP-lab.png       → Lab screenshot
readme.md          → Documentation
```


---

# Author

**Hirdesh Mewada**

Networking Labs Portfolio
