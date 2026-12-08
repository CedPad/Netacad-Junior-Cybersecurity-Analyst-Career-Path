# Configure Initial Router Settings

## 🎯 Objectives

- **Part 1:** Verify the Default Router Configuration.
- **Part 2:** Configure and Verify the Initial Router Configuration.
- **Part 3:** Save the Running Configuration File.

---

## 📝 Instructions

### Part 1: Verify the Default Router Configuration

**Step 1: Establish a console connection to R1.**

I used a **Console cable** to establish a connection between PCA and R1.

To establish the connection, I selected `RS 232` from **PCA** and `Console` from **R1**.

<p align="left">
  <img width="297" 
  alt="PCA to R1" 
  src="https://github.com/user-attachments/assets/63d04efe-23b1-4f42-92e4-08f52e0b98e3" />
</p>

**Step 2: Enter privileged EXEC mode and examine the current configuration.**

I entered the following command to view the router's current running configuration:

```bash
show running-config
```

**Questions and Answers:**

**Q1. What is the router's hostname?**

```text
Answer: The router's default hostname is Router.
```

**Q2. How many Fast Ethernet interfaces does the router have?**

```text
Answer: The router does not have any Fast Ethernet interfaces.
```

**Q3. How many Gigabit Ethernet interfaces does the router have?**

```text
Answer: The router has two Gigabit Ethernet interfaces: GigabitEthernet0/0/0 and GigabitEthernet0/0/1.
```

**Q4. How many Serial interfaces does the router have?**

```text
Answer: The router has two Serial interfaces: Serial0/1/0 and Serial0/1/1.
```

**Q5. What is the range of values shown for the VTY lines?**

```text
Answer: The VTY line range is from 0 to 4 (line vty 0 4).
```

Next, I used the following command to check the startup configuration:

```bash
show startup-config
```

**Q6. Why does the router respond with the "startup-config is not present" message?**

```text
Answer: The router displays this message because no configuration has been saved to NVRAM yet.
```

---

### Part 2: Configure and Verify the Initial Router Configuration

**Step 1: Configure the initial settings on R1.**

The following table shows the initial configurations that I needed to apply to the router:

| Configuration | Required Setting |
|---|---|
| Hostname | R1 |
| Message of the Day (MOTD) | Unauthorized access is strictly prohibited. |
| Privileged EXEC password (encrypted) | `itsasecret` |
| Console password | `letmein` |

I configured the initial settings on R1 using the following commands:

```bash
Router(config)# hostname R1
R1(config)# banner motd # Unauthorized access is strictly prohibited. #
R1(config)# enable secret itsasecret
R1(config)# line console 0
R1(config-line)# password letmein
R1(config-line)# login
R1(config-line)# end
```

After completing the configuration, I used the `service password-encryption` command to encrypt the console password in the configuration file.

I then used `do show running-config` to verify the applied settings, including the encrypted passwords and the configured MOTD banner.

<img width="666" height="298" alt="Initial Router Configuration" src="https://github.com/user-attachments/assets/1f2c387a-178b-48c5-b6af-8efd76954016" />

**Step 2: Optional – Save the startup configuration file to flash.**

Flash storage provides an additional backup for the router's startup configuration. If the NVRAM becomes corrupted, the saved configuration in flash can be used to restore the router's settings.

To save the startup configuration file to flash, I used the following command:

```bash
copy startup-config flash
```

The following image shows the process of copying the startup configuration file to flash storage.

<img width="640" height="394" alt="Saving Startup Configuration to Flash" src="https://github.com/user-attachments/assets/187d9ef7-fe5b-48d8-84d3-db78070a21f5" />


## 📂 Activity File

Download the Cisco Packet Tracer activity file:

- 📥 [Download Configure Initial Router Settings.pka](https://raw.githubusercontent.com/CedPad/Netacad-Junior-Cybersecurity-Analyst-Career-Path/main/Basic%20Device%20Configuration/Documents/Configure%20Initial%20Router%20Settings.pka)
