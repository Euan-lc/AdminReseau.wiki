1. Use Vmware to [create a virtual machine](https://github.com/Euan-lc/AdminReseau/wiki/Create-VM-%E2%80%90-VMware-Workstation) using the disc file "VMware-VMisor-Installer-7.0U3n-21930608.x86_64" named esxi with 140GB of storage, 4GB of ram and 2 cores.
2. [Add 48 GB of extra storage ](https://github.com/Euan-lc/AdminReseau/wiki/Add-Storage-Space)to the virtual machine you just created. 
3. Install ESXi on the virtual machine. (Follow the instructions on screen and set root password as Esxi123+)
4. Navigate to the displayed address in a browser.
5. [Add a 48 GB datastore](https://github.com/Euan-lc/AdminReseau/wiki/Create-a-new-datastore) to the machine. 
6. [Create a new port group](https://github.com/Euan-lc/AdminReseau/wiki/Create-a-new-port-group)  for the server and the client.
7. [Create two CentOS virtual machines](https://github.com/Euan-lc/AdminReseau/wiki/Create-virtual-machines) (a client and a server) on the esxi platform using the disc file "CentOS-7-x86_64-Minimal-2009.iso" and install the operating system. 
   <details> <summary> Spécify settings:</summary>
   
   * Lecteur de CD/DVD 1 -> Fichier ISO Banque de données
   * Datastore ISO file -> CD / DVD Media -> Select the CentOS in "datastore1"
   </details>
7. For each: launch the centos virtual machine on the esxi platform and install the operating system (follow instructions on screen).
8. For each: connect to them and get temporary IP address with the command `dhclient -v`.
9. Update using yum update and then install the necessary packages on each machine (lynx browser on the client and httpd on the server).
10. Allow http traffic on the server machine using `firewall-cmd --add-service=http --permanent` then `firewall-cmd --reload`
11. Move the machines into their respective port groups.   
12. Create a third CentOS virtual machine using the same iso as step 7 which will act as a router and install the operating system.
13. [Add two more network adapters](https://github.com/Euan-lc/AdminReseau/wiki/Add-network-adapter) to the router machine, one in each port group.
14. Launch the router and connect to it.
15. [Set a static IP](https://github.com/Euan-lc/AdminReseau/wiki/Set-a-static-IP-on-CentOS-7) on the network cards for the client and server port groups.
16. Install and [configure DHCP](https://github.com/Euan-lc/AdminReseau/wiki/Configure-DHCP) service for both port groups.
17. Allow DHCP traffic with `firewall-cmd --add-service-dhcp --permanent` then `firewall-cmd --reload`
18. Start DHCP service then request new ips on the two other machines.
19. Start httpd.
