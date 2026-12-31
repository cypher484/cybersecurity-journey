# Lab 02: TCP Port Scanning with Nmap

## 1. Overview

This lab explores TCP port scanning using Nmap on a local Parrot OS environment.

The exercise focuses on identifying open and closed TCP ports, scanning individual ports, examining multiple ports, and scanning a specified range of ports.

A locally hosted Python HTTP server was used to create a known open port, providing a controlled environment for practical network reconnaissance.

## 2. Objectives

- Understand the purpose of TCP port scanning.
- Identify open and closed TCP ports using Nmap.
- Perform scans against individual ports.
- Scan multiple specified ports.
- Perform TCP port range scanning.
- Interpret Nmap port states and service labels.
- Save scan results for documentation and analysis.

## 3. Lab Environment

| Component | Description |
|---|---|
| Operating System | Parrot OS |
| Scanning Tool | Nmap 7.98 |
| Target IP Address | `127.0.0.1` |
| HTTP Service | Python `http.server` |
| Listening Port | TCP 8000 |
| Scan Technique | TCP Connect Scan (`-sT`) |

## 4. Tools Used

- **Parrot OS:** Operating system used for the practical exercise.
- **Nmap:** Network scanning tool used to identify TCP port states.
- **Python 3:** Used to run a local HTTP server and provide a known open port.
- **Terminal:** Used to execute scanning commands and examine results.

## 5. Practical Implementation

### Step 1: Preparing the Testing Environment

A local HTTP server was started using Python's built-in HTTP server module.

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

The server was configured to listen on TCP port `8000` and bind specifically to the loopback address `127.0.0.1`.

This provided a known open port that could be identified during the scanning exercise.

### Step 2: Scanning a Single TCP Port

The first scan targeted TCP port `8000` to determine whether the local HTTP service was accessible.

```bash
nmap -sT -p 8000 127.0.0.1
```

**Command breakdown:**

| Option | Description |
|---|---|
| `-sT` | Performs a TCP Connect scan. |
| `-p 8000` | Specifies TCP port 8000 as the target port. |
| `127.0.0.1` | Specifies the local machine as the target. |

**Observed output:**

```text
PORT     STATE SERVICE
8000/tcp open  http-alt
```

Nmap identified TCP port `8000` as open and associated it with the service label `http-alt`.

This confirmed that the local HTTP server was accepting TCP connections on the specified port.

![Single Port Scan](screenshots/01-single-port-scan.png)

*Figure 1: Nmap identifying TCP port 8000 as open.*

### Step 3: Saving the Scan Results

The single-port scan was repeated with the `-oN` option to save the output in normal text format.

```bash
nmap -sT -p 8000 127.0.0.1 -oN tcp-8000-scan.txt
```

The scan completed successfully and produced the same result, identifying port `8000` as open.

The output file provides a record of the scan that can be reviewed later.

### Step 4: Scanning Multiple TCP Ports

To compare different port states, a second scan was performed against ports `8000` and `8001`.

```bash
nmap -sT -p 8000,8001 127.0.0.1
```

**Observed output:**

```text
PORT     STATE  SERVICE
8000/tcp open   http-alt
8001/tcp closed vcom-tunnel
```

**Analysis:**

- **Port 8000:** Identified as open because the Python HTTP server was listening on it.
- **Port 8001:** Identified as closed because no service was listening on that port.

Nmap also displayed `vcom-tunnel` as the service label for port 8001. This is a service name associated with the port in Nmap's service database; it does not establish that an application with that name is running.

This scan demonstrated the difference between an open TCP port and a closed TCP port.

![Multiple Port Scan](screenshots/02-open-and-closed-ports.png)

*Figure 2: Nmap identifying one open port and one closed port.*

### Step 5: Scanning a Range of TCP Ports

A wider scan was performed against the first 1,000 TCP ports on the local machine.

```bash
nmap -sT -p 1-1000 127.0.0.1
```

**Observed output:**

```text
All 1000 scanned ports on localhost (127.0.0.1) are in ignored states.
Not shown: 1000 closed tcp ports (conn-refused)
```

**Analysis:**

Nmap examined ports `1` through `1000` and reported that all 1,000 ports were closed.

The Python HTTP server was listening on port `8000`, which was outside the selected scanning range. Therefore, it was not included in this scan.

This demonstrated the importance of selecting an appropriate port range when performing network reconnaissance.

![TCP Port Range Scan](screenshots/03-first-1000-ports.png)

*Figure 3: Nmap scanning the first 1,000 TCP ports and reporting them as closed.*

## 6. Results and Observations

The following table summarises the results obtained during the exercise.

| Scan | Target Ports | Observed Result |
|---|---|---|
| Single-port scan | 8000 | Open |
| Multiple-port scan | 8000, 8001 | 8000 open, 8001 closed |
| Port range scan | 1–1000 | All 1,000 ports closed |

### Key Observations

1. Nmap successfully identified the locally hosted HTTP service on TCP port `8000`.
2. Port `8001` was closed because no service was listening on it.
3. The first 1,000 TCP ports were all reported as closed.
4. The selected scanning range determines which ports Nmap examines.
5. Nmap's service labels are not necessarily confirmation of the exact application running on a port.

## 7. Key Concepts Learned

### TCP Port Scanning

TCP port scanning is a network reconnaissance technique used to examine TCP ports on a target system and determine their states.

### Open Port

An open port indicates that an application or service is accepting connections on that port.

### Closed Port

A closed port indicates that the target is reachable, but no application is listening on the specified port.

### Filtered Port

A filtered port indicates that packet filtering or a firewall prevents Nmap from determining whether the port is open or closed.

### TCP Connect Scan

The `-sT` option instructs Nmap to perform a TCP Connect scan, which attempts to establish a complete TCP connection with the target port.

### Port Range Scanning

Nmap allows multiple ports or a range of ports to be specified using the `-p` option.

For example:

```bash
nmap -sT -p 1-1000 127.0.0.1
```

This examines TCP ports 1 through 1000.

## 8. Challenges Encountered

One important observation during the exercise was that the initial port range scan did not detect the locally hosted HTTP service.

This happened because the scan covered ports `1–1000`, while the HTTP service was running on port `8000`.

The experience highlighted the importance of understanding scan parameters and selecting suitable port ranges when performing network reconnaissance.

## 9. Lessons Learned

Through this exercise, I gained practical experience using Nmap to examine TCP ports on a local system.

I learned how to:

- Scan individual TCP ports.
- Examine multiple ports within one command.
- Scan a specified range of ports.
- Interpret open and closed port states.
- Understand Nmap service labels.
- Save scan results for later analysis.

The exercise also reinforced the importance of understanding the target environment before interpreting scan results.

## 10. Ethical Considerations

All scanning activities were performed against a local service running on my own machine using the loopback address `127.0.0.1`.

Port scanning should only be conducted against systems and networks for which proper authorisation has been obtained.

---
