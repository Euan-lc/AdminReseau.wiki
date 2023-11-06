# What
Access and configure proxmox
# Why
The proxmox is the baremetal hypervisor which is running our Esxi instance. You must therefore use the proxmox interface to manage our Esxi instance.
# How

1. The interface is available at this adress :[https://hyp-01.lssystem.be/](https://hyp-01.lssystem.be/)
2. Enter your lab login information and❗Attention❗ change the realm to `labo`.
3. In the left navigation panel, under datacenter select hyp-03 and then in the right panel double click on the element labeled esx301. You are now on our Esxi instance's interface.

On the first connection :
1. Connect to the Esxi instance using the console tab on the left of the interface.
2. Enter F2 to edit the system settings. Login using the root access (root, 69Blaz342o).
3. Navigate to configure management network using the arrow keys.
4. Select IPv4 configuration and set the IP to the static address of your first hypervisor (172.31.203.30/24). Set the gateway to 172.31.203.254.
5. Exit the configuration.

