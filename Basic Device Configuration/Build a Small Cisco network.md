# Implement Basic Connectivity

A Cisco Packet Tracer lab demonstrating basic switch configuration, Switch Virtual Interface (SVI) management setup, end-device IP addressing, and end-to-end network connectivity verification.

## Objectives

* **Part 1:** Perform a basic configuration on switches S1 and S2
* **Part 2:** Configure IP addressing on PC1 and PC2
* **Part 3:** Configure and verify the switch management interfaces (SVIs)

---

## Addressing Table

| Device | Interface | IP Address | Subnet Mask |
| :--- | :--- | :--- | :--- |
| **S1** | VLAN 1 | `192.168.1.253` | `255.255.255.0` |
| **S2** | VLAN 1 | `192.168.1.254` | `255.255.255.0` |
| **PC1** | NIC | `192.168.1.1` | `255.255.255.0` |
| **PC2** | NIC | `192.168.1.2` | `255.255.255.0` |

---

## Network Topology

<img width="274" height="231" alt="Network Topology" src="https://github.com/user-attachments/assets/cc6b509d-3929-41c1-bf2d-5c47bf046fd7" />

---

## Lab Walkthrough & Verification

### Part 1: Perform Switch Virtual Interface (SVI) Configuration on S1 and S2

> **Q1. Why does a switch need an IP address?**  
> A Layer 2 network switch **does not need an IP address to forward normal network traffic**—it only requires an IP address for **remote management** (SSH/Telnet), **network monitoring** (SNMP/Syslog), and **Layer 3 routing**.

#### Step 1: Configure S1

Configured the hostname (`S1`) and assigned the management IP address (`192.168.1.253/24`) to `VLAN 1`:

```ios
Switch> enable
Switch# configure terminal
Switch(config)# hostname S1
S1(config)# interface vlan 1
S1(config-if)# ip address 192.168.1.253 255.255.255.0
S1(config-if)# no shutdown
S1(config-if)# exit
S1# copy running-config startup-config
```

Verified the interface status from Privileged EXEC mode using `show ip interface brief`:

<img width="664" height="473" alt="S1 show ip interface brief" src="https://github.com/user-attachments/assets/88fad1ff-1b80-427f-96a6-e355670aa03c" />

#### Step 2: Configure S2

Configured the hostname (`S2`), assigned the management IP address (`192.168.1.254/24`) to `VLAN 1`, and saved the running configuration to NVRAM:

```ios
Switch> enable
Switch# configure terminal
Switch(config)# hostname S2
S2(config)# interface vlan 1
S2(config-if)# ip address 192.168.1.254 255.255.255.0
S2(config-if)# no shutdown
S2(config-if)# exit
S2# copy running-config startup-config
```

Verified the `VLAN 1` interface status on S2:

<img width="658" height="89" alt="S2 show ip interface brief" src="https://github.com/user-attachments/assets/12e8cf53-0dcb-4d7d-b44e-fe1e96acf007" />

---

### Part 2: Configure the PCs

#### Step 1: Assign Static IP Addresses to PC1 and PC2

Configured static IPv4 addresses and subnet masks on both end devices via the **Desktop > IP Configuration** tab:

<img width="1134" height="320" alt="PC1 and PC2 IP Configuration" src="https://github.com/user-attachments/assets/7efaf655-aa69-442b-b146-03983e2037b5" />

---

### Part 3: Test and Verify Connectivity

#### Step 1: Ping S1 from PC1

Tested connectivity from the PC command prompt to S1's management IP address:

```bash
ping 192.168.1.253
```

<img width="450" height="250" alt="Ping from PC to S1" src="https://github.com/user-attachments/assets/39460eb0-1300-49cf-9ea3-446d18cf286d" />

#### Step 2: Ping PC1 and PC2 from S1

Verified bidirectional connectivity from S1's CLI to both `PC1` (`192.168.1.1`) and `PC2` (`192.168.1.2`):

<img width="661" height="221" alt="Ping from S1 to PC1 and PC2" src="https://github.com/user-attachments/assets/7712673a-2e6d-4558-98f0-ce5409be9932" />

---

## Summary & Lab Files

All end devices and switches are properly configured and communicating across the local network.

* 📂 **Packet Tracer File:** [Download Lab Activity (.pkt)](./implement-basic-connectivity.pkt) *(replace with your actual `.pkt` filename)*
