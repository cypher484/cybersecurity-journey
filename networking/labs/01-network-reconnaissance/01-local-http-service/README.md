# Lab 01: Setting Up a Local HTTP Service with Python

## 1. Overview

This lab demonstrates how to create a local HTTP server using Python's built-in HTTP server module and use Nmap to discover and identify the running service.

The objective is to establish a controlled testing environment where a network service is deliberately exposed on a TCP port. This provides an opportunity to practise port scanning, service detection, and basic network reconnaissance.

## 2. Objectives

- Understand how HTTP services operate.
- Create a local HTTP server using Python.
- Verify service availability using `curl`.
- Identify an open TCP port using Nmap.
- Perform service and version detection.
- Interpret Nmap scan results.

## 3. Lab Environment

| Component | Description |
|---|---|
| Operating System | Parrot OS |
| Scanning Tool | Nmap 7.98 |
| Programming Language | Python 3 |
| HTTP Server | Python `http.server` |
| Target IP Address | `127.0.0.1` |
| Target Port | `8000` |
| Scan Type | TCP Connect Scan |

## 4. Tools Used

- **Parrot OS:** Linux distribution used as the testing environment.
- **Python 3:** Used to create a lightweight local HTTP server.
- **Nmap:** Used for port scanning and service detection.
- **cURL:** Used to send HTTP requests and verify the server's response.
- **Terminal:** Used to execute commands and inspect results.

## 5. Practical Implementation

### Step 1: Creating the Lab Directory

A dedicated directory was created to organise the files and documentation for this exercise.

```bash
mkdir -p 01-local-http-service
cd 01-local-http-service
```

### Step 2: Creating a Test Webpage

An HTML file was created to provide content for the local HTTP server.

```bash
echo "<h1>Cypher's Nmap Laboratory</h1><p>Local HTTP testing environment.</p>" > index.html
```

This file serves as the webpage that clients can request from the local server.

### Step 3: Starting the Python HTTP Server

Python's built-in HTTP server module was used to start a simple HTTP server on TCP port `8000`.

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

**Command breakdown:**

| Command / Option | Description |
|---|---|
| `python3` | Launches the Python interpreter. |
| `-m http.server` | Runs Python's built-in HTTP server module. |
| `8000` | Specifies the port on which the server listens. |
| `--bind 127.0.0.1` | Restricts the server to the local loopback interface. |

The server successfully started and began listening for incoming HTTP requests on `127.0.0.1:8000`.

![Python HTTP Server Running](screenshots/python-http-server.png)

*Figure 1: Python HTTP server running on the local machine.*

### Step 4: Verifying the HTTP Service

After starting the server, a second terminal was opened to verify that it was responding to HTTP requests.

The following command was executed:

```bash
curl http://127.0.0.1:8000
```

The command returned the HTML content of the test webpage, confirming that the HTTP service was accessible through the loopback address.

![HTTP Response](screenshots/http-response.png)

*Figure 2: Successful HTTP response from the locally hosted webpage.*

### Step 5: Performing Nmap Service Detection

With the HTTP server running, Nmap was used to scan TCP port `8000` and attempt to identify the service listening on it.

```bash
nmap -sT -sV -p 8000 127.0.0.1 -oN scans-http-service.txt
```

**Command breakdown:**

| Option | Description |
|---|---|
| `-sT` | Performs a TCP Connect scan. |
| `-sV` | Attempts to identify the service and version running on an open port. |
| `-p 8000` | Specifies TCP port 8000 as the scan target. |
| `127.0.0.1` | Specifies the local machine as the target. |
| `-oN` | Saves the scan results in normal, human-readable output format. |

Nmap examined the specified TCP port and reported its state and any service information it could identify.

![Nmap Service Detection](screenshots/nmap-service-detection.png)

*Figure 3: Nmap service detection results for the local HTTP server.*

## 6. Results and Observations

The exercise demonstrated how a locally hosted service can be verified and examined through network scanning.

| Test | Observation |
|---|---|
| HTTP server startup | Successful |
| HTTP request using cURL | Successful |
| Target address | `127.0.0.1` |
| Target TCP port | `8000` |
| Nmap scan | Completed |
| Port state | [Insert actual result] |
| Detected service | [Insert actual Nmap identification] |

**Key observation:**

Starting the Python HTTP server created a listening TCP service on port `8000`. The service could be accessed using cURL and examined using Nmap.

The Nmap results provided information about the state of the port and the service identification returned by the scanner.

## 7. Key Concepts Learned

- **HTTP Server:** A service that handles HTTP requests and delivers web content to clients.
- **Localhost:** A hostname that refers to the local computer. Its IPv4 loopback address is `127.0.0.1`.
- **TCP Port:** A logical communication endpoint used by network applications.
- **TCP Connect Scan:** An Nmap scanning technique that attempts to establish a full TCP connection with a target port.
- **Service Detection:** The process of identifying applications and their versions running on discovered open ports.
- **Loopback Interface:** A virtual network interface that allows a computer to communicate with itself.

## 8. Challenges Encountered

One of the initial challenges was setting up a vulnerable virtual machine for the practical exercise. After encountering configuration and installation difficulties with virtualisation software, the approach was adjusted to use a locally hosted Python HTTP server.

This provided a simpler and controlled environment for demonstrating Nmap's port scanning and service detection capabilities without requiring an additional virtual machine.

## 9. Lessons Learned

This exercise improved my understanding of how network services operate and how Nmap can be used to discover and examine them.

I learned that Python provides a convenient way to create a simple HTTP testing environment without installing a separate web server application.

I also gained practical experience connecting service creation, HTTP request verification, and network reconnaissance.

## 10. Ethical Considerations

All scanning activities in this exercise were conducted against a local service running on my own machine (`127.0.0.1`).

The techniques demonstrated should only be used against systems and networks for which proper authorisation has been obtained.

---

