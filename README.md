# Deploying-a-honeypot-server

This lab documents the deployment, configuration, and analysis of both SSH and HTTP honeypots within a controlled cybersecurity laboratory environment. It explains the underlying purpose of honeypots, examines the components involved—including Cowrie, Tanner, Snare, Redis, and the PHP sandbox—and details the technical workflow used to simulate attacker behavior, capture telemetry, and evaluate system responses. The intent is to provide a clear, comprehensive description for readers who may not be familiar with these systems while maintaining a high level of technical accuracy.


Introduction to Honeypot Technologies

A honeypot is a system intentionally designed to attract cyber attackers. Unlike production servers, honeypots serve no legitimate user-facing purpose. Instead, they exist to:
- observe real attack methods
- collect malicious files or payloads
- capture reconnaissance activity
-understand attacker behavior and tooling

This project deployed medium-interaction honeypots, which provide realistic attacker behavior logging while reducing potential damage.

Environment Overview

The environment includes:
- A virtual SSH honeypot based on Cowrie
- An HTTP honeypot stack based on Tanner and Snare
- A Redis database backend for event storage
- A PHP sandbox for handling dynamic scripted requests
- Local and NAT-based networking to simulate external exposure
- Security testing tools including Nikto
  
This environment offered a realistic attacker–defender simulation where network exposure, service misconfigurations, and vulnerable endpoints could be safely examined.

SSH Honeypot Deployment (Cowrie)

Purpose of an SSH Honeypot

SSH honeypots capture activity directed at systems accessible through the Secure Shell protocol. Cowrie, the honeypot used in this lab, supports:
- Logging all authentication attempts
- Recording attacker commands
- Capturing file download attempts
- Simulating a fake filesystem to trick attackers into believing they are on a real system
  
These capabilities make Cowrie highly effective for studying brute-force attempts and attacker post-authentication behavior.

System Setup and Validation

Cowrie was deployed and configured so that multiple services could run in tandem. Validation steps included:

- Ensuring the SSH listener was active
- Verifying database connectivity
- Confirming Cowrie's virtual shell environment was functioning
Screenshots were taken to show system processes and listening ports.

<img width="723" height="431" alt="Image" src="https://github.com/user-attachments/assets/b816ac5d-3803-4d1f-95b2-539a87ac1be7" />

Database Logging

Cowrie relies on a database to store structured logs of every attacker interaction. By recording events externally, the honeypot can preserve data even when the attacker attempts to delete their artifacts.
Logs include:

- Credential attempts
- Commands typed by the attacker
- Names and contents of uploaded files
- File download URLs and actions
- Session metadata (timestamps, IP addresses, etc.)
 
This enables complete session reconstruction and facilitates deeper threat analysis.

Simulated Attacker Behavior

To demonstrate honeypot functionality, simulated attacker actions were performed:

- An attempt was made to download a malicious script
- Execution failed due to Cowrie’s restricted environment
- The simulated attacker attempted to remove evidence and disconnect
  
Despite these actions, Cowrie preserved full details of the script and associated activity, highlighting the value of deceptive systems for capturing attacker intent.

HTTP Honeypot Deployment (Tanner, Snare, Redis, PHP Sandbox)

Purpose of an HTTP Honeypot

HTTP honeypots are designed to capture malicious traffic targeting web applications. Common attacks observed in such environments include:

- Local File Inclusion (LFI)
- Remote File Inclusion (RFI)
- Cross-Site Scripting (XSS)
- Directory traversal attempts
- Command injection payloads
  
In this lab, the honeypot was formed using:
- Snare, which listens for HTTP requests on the public-facing port
- Tanner, which processes and analyzes captured payloads
- Redis, which stores event data
- A PHP sandbox, which supports the execution environment required for some attacks
  
Service Validation

Proper functioning of the honeypot stack was confirmed by verifying that:

- Snare was actively listening on the configured network port
- Tanner was receiving and processing events
- Redis was storing attacker request metadata
- The PHP sandbox was available for scripted interactions

<img width="724" height="435" alt="Image" src="https://github.com/user-attachments/assets/f3d94aab-8eab-42ab-9f16-296554768d04" />

 
Only when all services operated together could the honeypot accurately capture and replay web-based attack sessions.

Local File Inclusion (LFI) Testing

Local File Inclusion is an attack technique where an attacker manipulates a web application parameter to read local files on the server ( /etc/passwd).

The lab simulated an LFI attack:

- A crafted payload was sent to the honeypot
- Tanner recorded the payload and produced a replayable session
- Output from the simulated attack was captured and saved

This confirmed that the honeypot could detect and log malicious file access attempts.

<img width="754" height="437" alt="Image" src="https://github.com/user-attachments/assets/db98191d-4dc4-4569-9a95-48eec670233a" />

<img width="732" height="468" alt="Image" src="https://github.com/user-attachments/assets/4b0c5998-b515-4010-a790-061519e31a51" />

Detection of External Malicious Resource Loading

One observed attack pattern involved attempting to load an external resource via a malicious URL:
/read/attach_file.html?page=http://cirt.net/
This behavior is associated with Remote File Inclusion (RFI), where attackers try to execute scripts hosted on remote servers.
The honeypot successfully captured and logged this event, demonstrating its ability to detect and analyze attempts to access external malicious content.

Network Exposure and Attack Simulation

Firewall and NAT Configuration
To expose the honeypots to simulated external network traffic, firewall and NAT rules were configured. The system provided feedback confirming the rules were successfully applied. This step was important because it  enabled realistic attack paths.

<img width="726" height="434" alt="Image" src="https://github.com/user-attachments/assets/91bb9525-9dc9-4a28-b426-5686250bd2ab" />

Vulnerability Scanning with Nikto
Nikto, a widely used web server vulnerability scanner, was used to probe the HTTP honeypot. These scans provided data on:

- Detected server banners
- Known vulnerability signatures
- Path probing and directory enumeration
- Misconfigurations typical attackers might exploit


<img width="716" height="411" alt="Image" src="https://github.com/user-attachments/assets/3ecf4bd4-3d1f-4bff-80b1-bbb0de7e8b2a" />
 
Additionally, the lab involved modifying the web server header to "Apache" and verifying Nikto's detection of the new banner.

Attacker Behavior Analysis and Threat Intelligence Capture

Process Enumeration Attempts

During simulated compromise of the honeypot environment, attackers attempted to enumerate system processes. The honeypot logged attempted reconnaissance of services such as:

- NGINX
- MySQL
- Erlang
  
This shows how attackers often investigate system components to determine further exploitation paths.

<img width="717" height="408" alt="Image" src="https://github.com/user-attachments/assets/861ea898-437c-4a78-9958-a599eceacce4" />

Snare Statistics and Command Trends

Tanner and Snare provide statistical summaries of attacker input, including:

- Most frequently attempted payloads
- Common attack patterns
- Total number of events captured
- Success rates of different attack types
  
These statistics offer insight into whether attackers are using automated tools, custom payloads, or known exploit kits.

<img width="736" height="308" alt="Image" src="https://github.com/user-attachments/assets/37ba4ca4-bca7-420f-b273-fb96e2ad42d3" />


Brute-Force Credential Attempts

The honeypot captured numerous SSH login attempts. Among the most common username/password combinations was:
root / secret
This aligns with common brute-force patterns observed in real-world attack traffic.

<img width="719" height="438" alt="Image" src="https://github.com/user-attachments/assets/79a8482e-0add-440e-bb3b-8b1dee5ba4ad" />
