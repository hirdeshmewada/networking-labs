# HSRP with BGP

## Overview

This lab demonstrates First Hop Redundancy using Hot Standby Router Protocol (HSRP).

Two routers (R1 and R2) provide gateway redundancy for the LAN.

BGP connectivity is established between the edge routers and upstream router R3.

---

## Topology

![HSRP Topology](topology/HSRP-BGP-topology.png)

---

## Devices Used

| Device | Role |
|---|---|
| PC1 | LAN Host |
| R1 | HSRP Primary Router |
| R2 | HSRP Secondary Router |
| R3 | ISP / BGP Router |

---

## Technologies Implemented

- HSRP
- IP SLA Tracking
- Object Tracking
- BGP
- Static Routing
- Gateway Redundancy

---

## Objective

Configure redundant default gateway using HSRP.

The active router should forward traffic during normal operation.

If WAN connectivity fails, HSRP should automatically failover traffic to the standby router.

---

## Configuration

Configuration files:

- R1
- R2
- R3

Available in:
