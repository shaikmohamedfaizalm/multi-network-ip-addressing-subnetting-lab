# Multi-Network IP Addressing and Subnetting Lab

## Project Overview

This project demonstrates practical IPv4 addressing and subnetting concepts using a multi-router network topology and virtual Windows client machines.

The network diagram represents two network environments:

- SUREN NETWORK
- SANSBOUND

Multiple floor-based LAN segments and routers are illustrated in the topology. Static IP addresses, subnet masks, and default gateways are configured on five Windows XP virtual client machines.

The client network configurations were inspected using the Windows `ipconfig` command.

## Project Objectives

- Understand IPv4 addressing and subnetting.
- Configure static IP addresses on virtual client machines.
- Apply different subnet masks and CIDR prefixes.
- Configure default gateway addresses.
- Identify network and broadcast addresses.
- Understand multi-router network topology.
- Practise basic client-side network configuration and verification.

## Project Classification

**Type:** Hands-on Networking Lab / Virtual Network Simulation

**Environment:** QEMU virtual machines

**Client Operating System:** Windows XP

## Network Topology

The topology contains two network environments.

### 1. SUREN NETWORK

| Floor | PCs shown | Router |
|---|---:|---|
| 1st Floor | 10 | R1 |
| 2nd Floor | 100 | R2 |
| 3rd Floor | 150 | R3 |

Main network label: `12.0.0.0/8`

### 2. SANSBOUND

| Floor | PCs shown | Router |
|---|---:|---|
| 1st Floor | 50 | R5 |
| 2nd Floor | 200 | R6 |

Main network label: `129.70.0.0/16`

Router R4 is shown as the central connecting router in the topology.

**Note:** The diagram illustrates the network design. The supplied evidence does not include router configuration or routing verification.

## IP Addressing Table

The following values are taken from the Windows client configuration screenshots.

| Client | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| Win-5 | 129.70.0.2 | 255.255.0.0 | 129.70.0.1 |
| Win-4 | 129.70.1.2 | 255.255.255.192 | 129.70.1.1 |
| Win-3 | 12.0.0.2 | 255.0.0.0 | 12.0.0.1 |
| Win-2 | 12.0.1.2 | 255.255.255.128 | 12.0.1.1 |
| Win-1 | 12.0.1.130 | 255.255.255.240 | 12.0.1.129 |

## Subnetting Details

| Client | CIDR | Network Address | Broadcast Address |
|---|---|---|---|
| Win-5 | /16 | 129.70.0.0 | 129.70.255.255 |
| Win-4 | /26 | 129.70.1.0 | 129.70.1.63 |
| Win-3 | /8 | 12.0.0.0 | 12.255.255.255 |
| Win-2 | /25 | 12.0.1.0 | 12.0.1.127 |
| Win-1 | /28 | 12.0.1.128 | 12.0.1.143 |

## Technologies and Concepts

- IPv4 Addressing
- Subnetting
- CIDR Notation
- Subnet Masks
- Default Gateway
- Static IP Configuration
- Multi-Router Network Topology
- QEMU Virtualization
- Windows XP
- Windows Command Prompt

## Implementation Summary

1. Prepared a virtual networking environment with Windows XP client machines.
2. Identified the two network environments in the network topology.
3. Assigned IPv4 addresses to five virtual client machines.
4. Configured the corresponding subnet masks.
5. Configured default gateway addresses.
6. Opened Windows Command Prompt on each client.
7. Executed `ipconfig` to inspect the assigned network parameters.

## Configuration Verification

The Windows `ipconfig` command was used to inspect:

- IPv4 address
- Subnet mask
- Default gateway

IP configuration screenshots are available in the screenshots directory.

## Screenshots

### Network Topology

![Network Topology](topology/network-topology.png)

### Client IP Configuration

| Client | Screenshot |
|---|---|
| Win-1 | ![Win-1](screenshots/win1-ip-configuration.png) |
| Win-2 | ![Win-2](screenshots/win2-ip-configuration.png) |
| Win-3 | ![Win-3](screenshots/win3-ip-configuration.png) |
| Win-4 | ![Win-4](screenshots/win4-ip-configuration.png) |
| Win-5 | ![Win-5](screenshots/win5-ip-configuration.png) |

## Technical Observations

The captured client configurations use different subnet masks within the broader network ranges shown in the topology.

Some of these address ranges overlap when interpreted as independent routed subnets.

A non-overlapping subnet plan should be validated before treating the design as a complete routed network implementation.

The available screenshots demonstrate client IP configuration, but do not establish successful end-to-end connectivity or routing between all networks.

## Learning Outcomes

Through this lab, I practised:

- IPv4 address assignment.
- Subnet mask identification.
- CIDR prefix understanding.
- Network and broadcast address calculations.
- Default gateway configuration.
- Reading client network settings using `ipconfig`.
- Understanding multi-router network diagrams.
- Identifying subnet overlap during network design review.

## Project Evidence

The original project evidence is available in:

`documentation/original-project-evidence.pdf`

## Future Improvements

The following are suggested improvements and are not claimed as completed:

- Review and correct overlapping subnet allocations.
- Configure router interfaces.
- Implement suitable routing between network segments.
- Verify connectivity using `ping` and `tracert`.
- Inspect routing tables.
- Document successful end-to-end connectivity tests.

---

**Project Category:** Networking / IPv4 / Subnetting

**Project Type:** Hands-on Virtual Lab
