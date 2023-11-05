# What
Access and configure proxmox
# Why
For easier use in case you want to turn it back on.
# How

1. Click on the link [https://hyp-01.lssystem.be/](https://hyp-01.lssystem.be/)
2. Enter your User name, password and❗Attention❗ for the realm change to `labo`.
3. When you first connect to the Proxmox hypervisor, look for an ESXi VM in the interface whose identifier is 4[GG]1, with [GG] your group identifier. This can be found in the "Naming and addressing" spreadsheet available as a PDF file on Moodle. 
4. Next, connect to the VM using the console. Change the IP configuration to the static address of your first hypervisor (ESX1 mgmt IP). The gateway will be .254. 
5. You can now access the ESXi management interface from a browser, via this IP address. The default credentials are root / Test1234! Change them immediately. 
6. Then start the ESXi VM
