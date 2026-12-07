# Implement Basic Connectivity

Objectives
Part 1: Perform a Basic Configuration on S1 and S2
Part 2: Configure the PCs
Part 3: Configure the Switch Management Interface

Addressing Table

|Device | Interface | Ip Address | Subnet Mask |
| --- | --- |--- | --- |
| S1 | VLAN 1| 192.168.1.253 | 255.255.255.0 |
| S2 | VLAN 2 | 192.168.1.254 | 255.255.255.0 |
|PC 1 | NIC | 192.168.1.1 | 255.255.255.0 |
|PC 2 | NIC | 192.168.1.2 | 255.255.255.0 |

Topology

<img width="274" height="231" alt="image" src="https://github.com/user-attachments/assets/cc6b509d-3929-41c1-bf2d-5c47bf046fd7" />

Instructions

Part 1: Perform Switch Virtual Interface (SVI) Configuration on S1 and S2

Q1. Why does a `switch` need an IP address
A `network switch` **does not need an Ip address to forward normal network traffic**-- it only needs an IP address for **remote management, monitoring, and Layer 3 routing**

Step 1: Configure S1 with a hostname (S1)

I  have configured the IP address and Subnet Mask of **S1**--`192.168.1.253 and 255.255.255.0`

From the `Privilege EXEC Mode` use the command `sh ip int brief` to confirm the configuration

<img width="664" height="473" alt="image" src="https://github.com/user-attachments/assets/88fad1ff-1b80-427f-96a6-e355670aa03c" />

Note: Save the configuration file to NVRAM. Enter `copy running-config startup-config` command to save the configuration.

Step 2: Configure S2

Similar to step 1 I have configured the IP address and Subnet Mask of **S2** -- `192.168.1.254 255.255.255.0`

<img width="658" height="89" alt="image" src="https://github.com/user-attachments/assets/12e8cf53-0dcb-4d7d-b44e-fe1e96acf007" />

Part 2: Configure the PCs

Step 1: Configure both PCs with IP addresses

<img width="1134" height="320" alt="image" src="https://github.com/user-attachments/assets/7efaf655-aa69-442b-b146-03983e2037b5" />

Step 2: Test connectivity from the PCs

Using the `ping` command and the IP address for S1.

```ping
ping 192.168.1.253
```

<img width="450" height="250" alt="image" src="https://github.com/user-attachments/assets/39460eb0-1300-49cf-9ea3-446d18cf286d" />

From S1 to PC 1 and PC 2

<img width="661" height="221" alt="image" src="https://github.com/user-attachments/assets/7712673a-2e6d-4558-98f0-ce5409be9932" />

I have connected the PCs and Switches successfully

Check the file here: 






