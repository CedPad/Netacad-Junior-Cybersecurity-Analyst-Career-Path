# Configure Secure Shell (SSH)


## 🎯 Objectives

- **Part 1:** Secure plain-text passwords on the switch.
- **Part 2:** Encrypt communications by configuring SSH.
- **Part 3:** Verify SSH implementation and disable Telnet access.

---

## Network Topology

The topology consists of one Cisco switch (S1) connected to a PC (PC1), which is used to configure and verify remote management access.

<p align="center">
  <img src="https://github.com/user-attachments/assets/d1f6d646-7903-416d-b3e1-bbd053a84ab1"
       width="400"
       alt="Network Topology" />
</p>

### 📋 Addressing Table

|  Device | Interface |   IP Address  |   Subnet Mask   |
| :-----: | :-------: | :-----------: | :-------------: |
|  **S1** |   VLAN 1  |  `10.10.10.2` | `255.255.255.0` |
| **PC1** |    NIC    | `10.10.10.10` | `255.255.255.0` |

---

#  Lab Walkthrough & Verification

## 🔹 Part 1: Secure Passwords

### Step 1: Establish an Initial Telnet Connection

Using the command prompt on **PC1**, I established an initial remote connection to **S1** via Telnet. The VTY and privileged EXEC passwords were both configured as `cisco`.

**Command:**

```bash
telnet 10.10.10.2
```
<p align="center">
  <img src="https://github.com/user-attachments/assets/958abedb-d7dd-40b1-ad98-1f97ad874cf0"
       width="600"
       alt="Initial Telnet access from PC1 to S1" />
</p>

### Step 2: Encrypt Plain-Text Passwords

After remotely accessing **S1**, I enabled password encryption using the `service password-encryption` command to prevent passwords from appearing as plain text in the running configuration.

**Cisco IOS Commands:**

```ios
S1> enable
S1# configure terminal
S1(config)# service password-encryption
```

### Step 3: Verify Password Encryption

I used the `show running-config` command to verify that the configured passwords were encrypted.

<p align="center">
  <img src="https://github.com/user-attachments/assets/824ad808-2423-44dc-a40d-9e1ab2562495"
       width="600"
       alt="Verify password encryption" />
</p>

---

## 🔹 Part 2: Encrypt Communications

> [!IMPORTANT]
> **Security Note:** Telnet is insecure because it transmits data, including usernames and passwords, in plain text. SSH provides encrypted communication and is the preferred protocol for secure remote device management.

### Step 1: Configure the IP Domain Name and Generate RSA Keys

I configured the switch domain name as `netacad.pka` and generated a 1024-bit RSA key pair, which is required to enable SSH.

**Cisco IOS Commands:**

```ios
S1(config)# ip domain-name netacad.pka
S1(config)# crypto key generate rsa
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/04c3efc1-2858-40e4-af56-72119085598d"
       width="600"
       alt="Configure IP domain name and generate RSA keys" />
</p>

### Step 2: Create a Local User Account

I created a local user account named `administrator` with the password `cisco`. This account will be used to authenticate SSH connections.

**Cisco IOS Command:**

```ios
S1(config)# username administrator secret cisco
```

### Step 3: Configure VTY Lines for SSH-Only Access

I reconfigured the VTY lines (`0 15`) to use local authentication and allow SSH connections only. I also removed the previous VTY line password.

**Cisco IOS Commands:**

```ios
S1(config)# line vty 0 15
S1(config-line)# login local
S1(config-line)# transport input ssh
S1(config-line)# no password cisco
S1(config-line)# exit
```
<p align="center">
  <img src="https://github.com/user-attachments/assets/bbfa34a7-0b74-453d-9384-a9043f0b0eb3"
       width="600"
       alt="Configure local user and SSH-only VTY lines" />
</p>

---

## 🔹 Part 3: Verify SSH Implementation

### Step 1: Test SSH Connectivity

From **PC1**, I tested the SSH connection using the local administrator account.

**Command:**

```bash
ssh -l administrator 10.10.10.2
```

### Step 2: Verify Telnet Restriction

I also attempted to establish a Telnet connection to verify that the switch no longer accepts Telnet access. The connection was refused, confirming that SSH-only remote access was configured.

### Step 3: Save the Configuration

After successfully verifying SSH connectivity, I saved the running configuration to NVRAM to preserve the changes.

**Cisco IOS Command:**

```ios
S1# copy running-config startup-config
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/4f6a9dd8-1cb5-4766-96c6-533041e527f7"
       width="600"
       alt="Verify SSH login and save configuration" />
</p>

---

## 📂 Activity File

Download the Cisco Packet Tracer activity file:

- 📥 [Download Configure SSH.pka](https://raw.githubusercontent.com/CedPad/Netacad-Junior-Cybersecurity-Analyst-Career-Path/main/Basic%20Device%20Configuration/Documents/Configure%20SSH.pka)
