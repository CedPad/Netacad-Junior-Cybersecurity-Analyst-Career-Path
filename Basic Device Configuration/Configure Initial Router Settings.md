# Configure Initial Router Settings

Objectives

Part 1: Verify the Default Router Configuration.

Part 2: Configure and Verify the Initial Router Configuration

Part 3: Save the Running Configuration File

Instructions

Part 1: Verify the Default Router Configuration

Step 1: Establish a console connection to R1.

Using the `Console` cable I have establish a connection of PCA to R1.

To establish connection choose `RS 232` from **PCA** and `Console` from **R1**.

<p align="left">
  <img width="297" 
  alt="PCA to R1" 
  src="https://github.com/user-attachments/assets/63d04efe-23b1-4f42-92e4-08f52e0b98e3" />
</p>

Step 2: Enter privileged mode and examine the current configuration.

Enter the command:
```
sh running-config

```

Q1. What is the router's hostname?

```
Answer: The hostname is Router
```

Q2. How many Fast Ethernet interface does the Router have?

```
Answer: The router has no Fast Ethernet Interface
```

Q3. How many Gigabit Ethernet interface does the Router have?

```
Answer: It has GigabitEthernet0/0/0 and GigabitEthernet0/0/1.
```

Q4. How many Serial interface does the router have?

```
Answer: It has Serial0/1/0 and Serial0/1/1.
```

Q5. What is the range of values shown for the vty lines?

```
Answer: The range value is 0 to 4 (line vty 0 4)
```

Use the command: 
```
sh startup-config
```

Q6. Why does the router respond with the **start-config is not present** message?

```
Answer: Because there is no configuration has been save to NVRAM yet.
```



