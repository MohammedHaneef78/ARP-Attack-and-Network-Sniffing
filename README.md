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

<img width="1070" height="652" alt="image" src="https://github.com/user-attachments/assets/db726904-b87d-46b9-8def-7571e202d851" />



From Parrot OS, identify the active network interface using:
```
ifconfig

```
## OUTPUT:

<img width="1920" height="922" alt="ifconfig_4" src="https://github.com/user-attachments/assets/766eaf95-99a9-43a2-afa8-49281486a727" />




Examine the ARP neighbor table using:
```
ip neigh
```

## OUTPUT:

<img width="506" height="172" alt="image" src="https://github.com/user-attachments/assets/067c27d2-7701-44ca-82ff-1703955e81ef" />


Check the routing information using:
```
ip route
```
## OUTPUT:
<img width="587" height="117" alt="image" src="https://github.com/user-attachments/assets/e87ae97e-24ee-4580-bf74-dbcbfbeba8e1" />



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

<img width="1920" height="922" alt="new" src="https://github.com/user-attachments/assets/ee1fbe36-4ebf-4c4f-bf34-c4ee7a572ee2" />


Metasploit Framework:
Metasploit is a penetration-testing framework used for security testing and vulnerability assessment.

Open Metasploit using:
```
msfconsole
```
## OUTPUT:

<img width="1920" height="922" alt="msfconsole" src="https://github.com/user-attachments/assets/2120451c-0713-4f39-9649-3483cf8fe462" />


Search for FTP-related auxiliary modules using:
```
search type:auxiliary ftp
```
## OUTPUT:
<img width="1920" height="922" alt="ftp" src="https://github.com/user-attachments/assets/bb9e7c08-1a1d-4bac-a92e-bd708abaaa9e" />


Examine FTP service identification modules.

Wireshark:
Wireshark is a network protocol analyzer used to capture and examine network packets.

Invoke Wireshark using:
```
sudo wireshark
```
## OUTPUT:
<img width="1917" height="1017" alt="image" src="https://github.com/user-attachments/assets/8301d012-257c-44a7-8673-87d9cfb8b323" />



Examine the various menus, controls, packet details and protocol information available in Wireshark.

## OUTPUT:
<img width="1917" height="1017" alt="image" src="https://github.com/user-attachments/assets/9b602308-26cc-4675-af0f-024358bc6536" />


ARP packet:

<img width="1917" height="1016" alt="image" src="https://github.com/user-attachments/assets/26f862f1-c635-4e03-a856-88947412037f" />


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
<img width="1920" height="922" alt="ettercap" src="https://github.com/user-attachments/assets/9bb1b0f5-fbc7-4227-972f-8d24f9e9a97e" />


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

<img width="1920" height="922" alt="new1" src="https://github.com/user-attachments/assets/50911864-c398-4f84-ac74-ecb56af58d45" />


Capture ARP packets on the active interface using:
```
sudo tcpdump -i enp0s3 arp
```
Stop packet capturing using Ctrl + C.

## OUTPUT:

<img width="910" height="312" alt="image" src="https://github.com/user-attachments/assets/bdb39f46-f298-4470-a381-345951b0a154" />




## RESULT:
Thus, the network security and network sniffing tools available in Parrot OS, including arpspoof, dsniff, Metasploit, Wireshark, Ettercap and tcpdump, were explored successfully. The concepts of ARP attacks, ARP tables, network interfaces and packet analysis were studied.
