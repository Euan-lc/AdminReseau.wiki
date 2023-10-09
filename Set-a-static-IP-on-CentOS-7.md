# What
Set a static IP address on a network adapter in CentOS 7 using nmtui.
# Why
For a machine to always be accessible via the same IP address it needs to have the IP address on one of it's interfaces be static.
# How
1. Locate the name of the NIC (Network Interface Card) to which you need to give a static IP.
<details>
<summary>On the ESXi host client...</summary>
<br>
a. Click on Virtual machines in the navigation pane on the left.
b. 
</details>
2. On the CentOS machine command line type `nmtui`, select edit and then the appropriate NIC.
3. Navigate to the IPv4 Configuration dropdown, hit enter and set it to Manual.
4. Type in the IP address you want to give it as well as the default gateway and a dns server.
<details>
<summary>Interface</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/116933854/e70e61f9-3f08-4e1c-8985-8b1fda6019d2)

</details>

5. Click on the escape key twice so as to be back to the first menu and select activate and then hit enter on both NICs.
6. Back in the CLI enter `systemctl restart network.service`