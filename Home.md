# Welcome to my Homelab. 
Everything below is a combination of everything I have done and have tried

## But Why Do All This?
The goal originally was to mock a enterprise because I found it interesting and this is what I did. Starting off, My first Server I bought that started it all was in 2020 at during my 18th birthday senior year of high school. I was debating Drafting and IT. My first server was the single thing that sparked my passion for homelabbing including all the projects I have ever done. This GitHub is suppose to be a way for you to understand a part of me and hopefully you leave understanding my passion for IT and my willingness to learn new things and always willing to experiment. 

Topology as of April 2023
![image](https://user-images.githubusercontent.com/130694974/231845735-f4b922a1-bf6f-4a33-9ef2-f5925b50c4ea.png)

## Networking Equipment
* Cisco 2951
* HP 2900-48G
* Pfsense firewall running on a HP ProLiant DL360P G8

## My Proxmox Cluster
* Custom Server running Proxmox with the follow specs
  * SUPERMICRO MBD-X10DAL-I-O
  * E5-2697v4 x 2 (36 cores)
  * Samsung 32 DDR4 2133Mhz DIMM ECC x 4 (128GBs)
* Dell r720 running Promox
  * e5-2667v2
  * 128GB kit of ram

# So What Kind of Projects?

# Hypervisors
I did not originally settle using Proxmox. I have went thorough my fair share of Hypervisors and Operating Systems. Just the basic outline, I started with a regular windows 10 desktop with VMware workstation installed. After those days I learned the Hyper V Server 2019 was a thing and free. Switched over right away after testing and fell in love with it temporary. After Hyber V I wanted something more enterprise felling and decided to test drive Wmware Esxi 8. Now I had nothing against Esxi however I was not a fan of the subscription charge when all I wanted to do was learn and started looking into other hyper visors. A youtube channel named Lawrence Systems had a video comparing XCP-NG and Proxmox and not I did not go with Proxmox first and instead it was XCP-NG. I wish at the time I had the networking knowledge I do know but for some strange reason the networking was just to hard for my head to wrap around it however Proxmox was everything I was asking for and why I still use it. 

# Linux
I will start from the beginning. My first little project was with Ubuntu. I decided with my first server that I wanted to host Minecraft and I heard that Linux was better then windows and it indeed was. I began the adventure learning Linux with Minecraft as the reason. Today, I am still hosting Minecraft for my friends and was my first taste into networking since port forwarding was new to me at the time. 

One of the other projects I seeked out to complete was Pi-Hole as my DNS instead of my router. I have a Pi-Hole in each of my VLANs with Gravity Sync running to basally make them act as one. Now this for now is the extent of my Linux sections but I do plan on expanding this by getting more into docker or kubernetes for there abilities. Now onto the Windows section.

# Windows
The first thing I did in Windows in my homelab as I think most would is Active Directory. I wanted to mock an enterprise with what I could. I ran a Domain Name Homelab.Joshua.______ fill in the blank. I have been joining Systems to the Domain as needed. Some of those needed are from my other Windows Projects. The biggest one at the time was getting my first understand about network shares. Simple I know but it was still my first time experimenting. I created my first share to be able to pass applications exes around since I got annoyed at reinstalling them. I used the File Server Function in Windows Server to create my first ever network share and it saved a lot of time. After that little experiment I used windows NFS share ability to attach my own ISO Library since I learned that it was easier then what I thought was the only way to do it of downloading and uploading directly into Proxmox. After working a little with Northeast I decided that I wanted to get my own PXE and system imagining server working and I did. I don't use them as much as I should but got them working and found it valuable time used since I really needed something quicker then what I was doing. I used FOG-Server by the way for linux since I seen on Reddit that it was good. I will throw it in here because it is Windows but I have a running Windows 11 test machine to see the new updates. 

# Security
I began invested with linux and started dabbling with Kali Linux since I thought it seemed cool. Now I had my fun with it however I still to this day have not completed my goal which was to be a good computer hacker but time with help. I have however done what every other entry hacker does. Hack the box and Vulnhub. Now that mostly is all I have done for Hacking but I still think the experience is valid. 

After learning about Kali and its power, I decided to look into some other tools in the Security world and have tried a few. Now the one I have spent the most time with is Nessus Essentials. I used to test my Active Directory with a non credentialed scan for vulnerabilities using a simple basic scan to see what it would pick up. I have yet to go fix the basic configuration issues from Windows but this helped spark my idea of I could see myself fixing miss configurations.

# Networking

My first major networking choice I mad was turning my Cisco 1 class where I felt that I could really ably what I was doing and use some of that to benefit my homelab. I bought a Cisco 2951 and already had a HP 2900-48G in my bedroom since I needed a switch and I love overkill. My first thing I did with my Cisco 2951 was simple. Router on The Stick, WAN/NAT, IP Routing both Static and Dynamic, and ACLs. I still wish I could attempted Virtual Router Redundancy Protocol (VRRP) or OSPF but I did not order more then one router. After 1 week in my security class I decided that I wanted to purchases a HP server and convert it into a Pfsense box and I did. I use that thing because the idea of packet filter, Web Blocking/Monitoring, Certificates Authority, Self Signed Certs, and the normal firewall rules it all interested my and really wanted to have the chance to learn firewalls and how they work but having one. I would like to get my Minecraft server onto the DMZ but I do not have the dedicated machine yet to need to isolate that server from the rest of my network.

## Now hopefully I have not bored you to death but this really is my way of showing that IT is something I genuinely enjoy. I hope you also take away that I find anything IT fun and challenging. I do not like leaving stones upturned and I for sure refuse to not understand how something works. I know some of this may be basic but I use it as I find ideas to try and practise. 





















































































My HeimDall:
![Heimdall](https://user-images.githubusercontent.com/130694974/231847214-f5a09e47-33c4-46ab-bf76-60383b7e0153.png)

## Custom Server
My Newest Server is my custom built server complete in Summer 2022. Its a little bit more complicated compared to my dell server.
Its serving as two zones is what I called it. Zone 1 is my Mock Enterprise and Zone 2 is my Security Testing. My Mock enterprise zone has an Active Directory Server running that I use for testing. It also has its own file server so I can easily pass files from one machine to the next. I have a FogServer. Its basically a snapshot machine for automation of VMs. I have a NTP Server running with a Pi-Hole with Gravity Sync Running. I have a DNS server placed in each VLAN in case I unplug a Ethernet cable in one VLAN. The other DNS server can supply DNS request to the other. The other half of my Custom Server is my security lab. I have a kali-linux and ParrotOS running for me to play with the tools and learn some of the hacking tools. I have Docker running as well encase I want to spin anything up quickly. A Windows 10 VM for [intentional vulnerable machines (https://www.vulnhub.com/)](https://www.vulnhub.com/) and a Pi-Hole.

![Proxmox](https://user-images.githubusercontent.com/130694974/231849426-3ad76365-d516-44ae-801b-fdf06573a254.png)

## PFsense
Now my PFsense is acting as an Network-based firewall. Its primary job is to control access from my local network and my homelab network. I don't want those hacking tools getting out. Its mostly a basic configuration. I have port forwarded the GUI for easy access. It's acting as my CA for Self Signing Certs. I asign certs to everything that I can. 

## Routing and Switching
My Router is my DHCP server and is running router-on-the-stick. It has a ACL to only allow traffic from the 10.10.x.x/16 networks. Its been configured to allow PXE booting and has is a NAT router for me.

## Why do I do this.
I found after getting my first server on my 18 birthday(yes that is what I wanted). I was hooked after that and I found a passion for IT. I uses this homelab for me to learn anything and everything. I find that homelabing is always a way for me to further my education and knowledge of different areas. In a way, I used this homelab to exercise my passion of IT.

## What is Next?
The next fewprojects on my list is getting my grafana dashboard working and getting a wifi setup going. I would like to setup the VPN on my pfsense firewall but I am yet to have a reason to need it. Thinking about getting in clusters with kubernetes. Also attempting to get my Proxmox Backup Server working.

