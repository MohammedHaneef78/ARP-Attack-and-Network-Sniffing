# ARP-Attack-and-Network-Sniffing
# Explore Network Sniffing and ARP Attacks

# AIM:

To explore network sniffing and ARP Attacks

## STEPS:

### Step 1:

Install Parrot Security OS either in a partition, VirtualBox or in live mode.



### Step 2:

Investigate the various categories of network security tools available in Parrot OS, such as:

arpspoof
dsniff
Metasploit Framework
Wireshark
Ettercap
tcpdump


### Step 3:
Open the terminal and execute some Parrot OS commands.
```
cat /etc/os-release
ip addr
ip route
ip neigh
ifconfig
```

## ARP Attacks:  
ARP spoofing: A hacker sends fake ARP packets that link an attacker's MAC address with an IP of a computer already on the LAN. 
Boot kali and Windows7 virtual machines.
In windows 7 give the command arp -a
```
ipconfig
arp -a
```
## OUTPUT:



From Parrot OS, identify the active network interface using:
```
ifconfig

```
## OUTPUT:




Examine the ARP neighbor table using:
```
ip neigh
```

## OUTPUT:



Check the routing information using:
```
ip route
```
## OUTPUT:



ARP spoofing concepts and their effects on IP-to-MAC address mappings were studied in an isolated virtual network.


 dsniff:
 
dsniff is a collection of network auditing and traffic analysis tools used to examine network traffic.

Install dsniff using:
```
sudo apt update
sudo apt install dsniff -y
```
Check the available utilities using:
```
dsniff -h
dpkg -L dsniff
```
## OUTPUT:



Metasploit Framework:
Metasploit is a penetration-testing framework used for security testing and vulnerability assessment.

Open Metasploit using:
```
msfconsole
```
## OUTPUT:



Search for FTP-related auxiliary modules using:
```
search type:auxiliary ftp
```
## OUTPUT:


Examine FTP service identification modules.

Wireshark:
Wireshark is a network protocol analyzer used to capture and examine network packets.

Invoke Wireshark using:
```
sudo wireshark
```
## OUTPUT:



Examine the various menus, controls, packet details and protocol information available in Wireshark.

## OUTPUT:


ARP packet:


Ettercap:
Ettercap is a network security tool that supports active and passive network analysis and host discovery.

Open Ettercap using:
```
sudo ettercap -G
```
Explore the following menus:

Sniff
Hosts
Targets
View
Plugins
Examine the graphical interface and network analysis features.

## OUTPUT:


tcpdump:
tcpdump is a command-line network packet analyzer used to capture and examine network traffic.

Check the installed version using:
```
tcpdump --version
```
Examine the available network interfaces using:
```
sudo tcpdump -D
```
## OUTPUT:




Capture ARP packets on the active interface using:
```
sudo tcpdump -i enp0s3 arp
```
Stop packet capturing using Ctrl + C.

## OUTPUT:




## RESULT:
Thus, the network security and network sniffing tools available in Parrot OS, including arpspoof, dsniff, Metasploit, Wireshark, Ettercap and tcpdump, were explored successfully. The concepts of ARP attacks, ARP tables, network interfaces and packet analysis were studied.
