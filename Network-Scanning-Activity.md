## Deliverable 1:
-O | Operating system detection

-sV | Version detection

-F | Fast scan

-T4 | Reduces packet timeout speed (timing template)

--version-light | Makes the scan faster by reducing probes


## Deliverable 2:
What is the IP?
What ports were open?
What services were running on open ports?
What is the OS?
How many filtered ports were there?
How many closed ports were there?

### 10.0.17.46
135, 139, 445
msrpc, netbios-ssn, microsoft-ds?
Windows 10
97
0
<img width="509" height="85" alt="{72018DA4-3A59-4B86-98B9-A1818CE380AB}" src="https://github.com/user-attachments/assets/3d31128b-dd2f-4445-a3ca-2506365d2c5f" />

<img width="246" height="272" alt="{0E0C3D42-A3D4-4A45-9548-31E86C2A879B}" src="https://github.com/user-attachments/assets/3c489674-7029-4285-9bd5-4e7ef718730f" />

### 10.0.17.47
80,3389
Http, ms-wbt-server
Windows 10
98
0

<img width="486" height="66" alt="{46FC2D3D-52B3-4151-AD94-129A0EC700C4}" src="https://github.com/user-attachments/assets/2de93863-9992-4bb8-820c-0875cd3e2f6a" />

<img width="266" height="285" alt="{C4829627-33B5-44B1-A3F5-4670AF3445D9}" src="https://github.com/user-attachments/assets/897c9496-4699-436c-bd7f-99ef8c3ef250" />

### 10.0.17.48
None
none
Not available
0
100 filtered ports
<img width="436" height="82" alt="{AE05E7F8-08E8-4D5D-BB31-95288E90762E}" src="https://github.com/user-attachments/assets/60cf8ca9-5c6f-4bc2-9a46-ca5bdde59798" />

<img width="252" height="289" alt="{C1A8191F-1797-485F-9609-A7C0A8C640C4}" src="https://github.com/user-attachments/assets/a93ef93d-8ba8-4c14-b7d2-5b6282ec8849" />

## Deliverable 3:
1. 
<img width="605" height="204" alt="{B21C1AB5-9BAB-44B0-AD5F-6F592FFDF014}" src="https://github.com/user-attachments/assets/4c53b9b4-85d9-4ea8-8857-9b811f66cb5b" />

2. 
<img width="506" height="432" alt="{E7C7F2D7-EEB3-427C-BABF-DA6835FFC6C0}" src="https://github.com/user-attachments/assets/f3b5e6eb-fb15-4628-b379-c2273097f51f" />

<img width="329" height="221" alt="{B612AFAB-CDD2-4B0D-85B0-86EBEA76BBA6}" src="https://github.com/user-attachments/assets/c40f4090-5e18-4f6d-914e-f17ca5111961" />


## Deliverable 4:
<img width="606" height="11" alt="{56D550C6-02E3-482B-95D9-D3AC044A151B}" src="https://github.com/user-attachments/assets/0956c8c3-0476-463f-928d-fcd959f13b7e" />

If there is a handshake, the port is open. If there isn’t then it is closed.

**Can you find the netcat traffic in your capture? What port does it appear on, and what protocol is it using?**

It seems to use everything?

**If you were a defender reviewing this capture without knowing a scan had occurred, what would alert you that a scan was happening? List at least two indicators.**

The amount of packets coming from one source.
The amount of ICMP packets.

**Export a screenshot of the packet capture timeline. What does the traffic volume tell you about how "loud" an NMap scan is?**
<img width="274" height="49" alt="{F4CD0F43-EDDC-49EB-A083-79EF51DBAAF3}" src="https://github.com/user-attachments/assets/78660e61-6d04-4402-b3e9-76862590955f" />

It is very loud.

## Deliverable 5:
**From what you saw, what do you believe are the top 3 security risks on the scanned systems? How would you begin to address these vulnerabilities?**
- All of them were on Windows 10.
- RDP was open on .47 which could be bad in the case somebody unauthorized used it to remote in and cause damage. Close RDP when you are done with it.
- .46 has port 139 open which is used for legacy file and printer sharing, which is also insecure. The port needs to be closed and they need to get a new printer.


**How does network scanning help both attackers and defenders? What does this tell you about regular security audits?**
It helps attackers know which ports are open to abuse/find a way in.
It helps defenders know which ports are open which they need to protect/close if needed.

**What are the key differences between “Quick scan plus” and “Intense scan plus UDP”, and when would you use each in a real world scenario?**
Quick scan plus is good for getting the general vibe of a machine, intense scan plus UDP is good for getting every bit of information possible about the machine, save for actually logging into the machine and looking at yourself.

**Why do you think some ports show as “filtered” instead of “open” or “closed”? What does this tell you about network configuration?**
They allow some traffic through, but not all. Either a filter or a firewall of some sort is picking what goes through and what does not.

**Why is it important to only scan networks and systems you have permission to scan? What could be the consequences of doing so unauthorized?**
They could try to figure out who you are or think you are a threat if they are lenient about it. You could also get hit with a lawsuit.