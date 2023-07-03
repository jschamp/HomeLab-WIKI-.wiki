# Welcome to my Homelab. 
Everything below is a combination of everything I have done and have tried

## But Why Do All This?
The goal originally was to mock a enterprise because I found it interesting and this is what I did. Starting off, My first Server I bought that started it all was in 2020 at during my 18th birthday senior year of high school. I was debating Drafting and IT. My first server was the single thing that sparked my passion for homelabbing including all the projects I have ever done. This GitHub is suppose to be a way for you to understand a part of me and hopefully you leave understanding my passion for IT and my willingness to learn new things and always willing to experiment. 

Topology as of April 2023
![image](https://user-images.githubusercontent.com/130694974/231845735-f4b922a1-bf6f-4a33-9ef2-f5925b50c4ea.png)


## Server Hardware
My hardware I am lucky to have:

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
* * * 




















































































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

