1. [Access proxmox](https://github.com/Euan-lc/AdminReseau/wiki/Acces-Proxmox), start the virtual machine
2. Access ESXi: type the ip in a web browser, it should be 172.31.230.30 if not you can find it on the proxmox interface, and enter your username and password. The root user's password is 69Blaz342o.
3. Modify hostname and iqn
   <details>
   <summary>Instructions</summary>

   1. In your ESX GUI, go to Manage -> Service and start the TSH SSH service.
   2. Establish an SSH connection to your ESX host. (in a cmd interface type ssh [user]@172.31.230.30
   3. Change the hostname using the following command: `esxcli system hostname set --host=esx301`.
   4. Change the IQN name of your ESX using the following command: `esxcli iscsi adapter set -A vmhba64 -n iqn.1998-01.com.vmware:esx301:1013172761:64`
   5. Stop the TSH SSH service.
   </details>

4. Configure ESXi network
   <details>
   <summary>Configurations </summary>

   * In the ESXi network configuration, find the Port Group "VMs". By default, its ID is 250. Replace this ID with the VLAN ID assigned to you (230).

   ![image](https://github.com/Euan-lc/AdminReseau/assets/114523210/6bd6fc4e-ee0c-4efa-88e2-23e22e56bd9c)

   * Next, go to the "VMkernel NICs" tab (which correspond +/- to the network interfaces of your ESX hypervisor). Configure the VMKernel attached to the PortGroup SAN with the IP address in the "ESX1 SAN IP" column.
   
   ![image](https://github.com/Euan-lc/AdminReseau/assets/114523210/2b2a9ab5-ddc8-47f1-aaf6-2968d6b2f6fb)

   </details>

5. Configure remote storage
   <details>
   <summary>Configurations </summary>

   * Go to the "Storage" menu on your ESXi, and to the "Adapters" tab. You'll an iSCSI adapter.
   
   ![image](https://github.com/Euan-lc/AdminReseau/assets/114523210/b34fa9ce-2bec-4c58-9eb4-d9810fb3f4a7)

   * Change "CHAP authentication" to CHAP. Your login is your group ID and the password is superIscsiSecret.

   ![image](https://github.com/Euan-lc/AdminReseau/assets/114523210/25c679d1-9c61-408d-8a4e-034e02e1c65d)

   * Change the adapter's "dynamic discovery" so that it points to the IP address corresponding to TrueNAS. This is the IP .1 of your ESXi SAN IP subnet.
   
   ![image](https://github.com/Euan-lc/AdminReseau/assets/114523210/0e2a5e71-e754-4b1c-b9d4-e4076f68f074)

   </details>

6. [Create](https://github.com/Euan-lc/AdminReseau/wiki/Create-virtual-machines) a Windows Server on your ESXi
   <details>
   <summary>Specify the following parameters: </summary>
   
   * OS -> Microsoft Windows 2000 Server      
   * CPU -> 2 cores
   * RAM -> 2 GB RAM
   * Hard disk -> 50GB
   * SCSI controller 0 -> LSI Logic SAS
   * Network adapter 1 -> Adapter type -> E1000

   </details>
7. [Install Windows server]()
   <details>
   <summary>Instructions</summary>

   * Click on the now created Windows Server in "Machines Virtuelles".
   * Power the VM by clicking "Mettre sous tension"
   * After a while "Boot Managers" will appear. Select "EFI VMware Virtual SATA CDROM DRIVE" and press enter.
   * When you see the "windows server operating system setup" select "Windows Server 2022 Standard Evaluation (Desktop Experience).
   * When choosing the instalation type, select "Custom" to keep the parameters entered earlier and install it on the chosen disk.   

   </details>
8. [Configure the windows server]().
   <details>
   <summary>Configurations</summary>
   
   ### Install VMware Tools :      
   * Click on your newly installed VM. Click on "Actions" then "SE invité" and finally "Installer VMware Tools".
   * When you go to your file explorer a new disk has been created. Select the disk and click on a file called "setup64.exe". Keep the defaults installation options.     
   
   ### Change the server's name :      
   * Go to "server manager" and click on "Change" then give it the desired name.

   ### Configure the right time zone :   
   * In "Server Manager" select "Local Server" on the left and in properties change "Time zone" by clicking on the text to it's right.

   ### Give the server a Static IP :   
   * In "Server Manager" select "Local Server" on the left and in properties click the text on the right of "Ethernet" then on "Properties" and finally on "Internet Protocol Version 4 (TCP/IPv4)" to enter the desired IP.
   
   ### Configure the roles and feature :   
   * In "Server Manager" select "All Servers", right click on your server and click on "Add Roles and Features". Don't change the default parameters and click accept. When you reach "Server Roles" you'll need to check 3 Roles. First Check "Active Directory Domain Services" then "DHCP Server" then "DNS Server" and finish by clicking "Add Features" to register those choices.
   * Skip the next steps until you reach "Confirmation". Check the "Restart the destination server automatically if required" and finally press "Install".   

   </details>
9. [Promote the server as Domain Controller]()
   <details>
   <summary>Instructions</summary>

   * Once the ADDS role is installed in the server, you will see a notification flag next to the Manage menu. Select "Promote this server into a domain controller".

   #### Deployment Configuration :
   * Select "Add a new forest" and choose any name for the "root domain name" ending with '.lab'.

   #### Domain Controller Options : 
   * Check "Domain Name Systemem (DNS) server" and "Global Catalog (GC)" in the 'Specify domain controller capabilities' then at the bottom insert your password.
   - DNS Option : Uncheck "Create DNS delegation" if it wasn't.

   #### Additional Options : 
   * Insert any NetBIOS domain name.

   #### Prerequisites Check : 
   * The domain controller is now ready to be set up, click on "Next" until you can click on "Install". Your system will be rebooted automatically for the changes to take effect.

   </details>

8. [Create](https://github.com/Euan-lc/AdminReseau/wiki/Create-virtual-machines) a Windows Client workstation 
   <details>
   <summary>Specify the following parameters: </summary>

   * OS -> Microsoft Windows Server 2022 (64 bits)   
   * CPU -> 2 cores
   * RAM -> 4 GB RAM
   * Hard disk -> 50GB
   * SCSI controller 0 -> LSI Logic SAS
   * Network adapter 1 -> Adapter type -> E1000

   </details>
9. [Create](https://github.com/Euan-lc/AdminReseau/wiki/Create-virtual-machines) a Linux monitoring station.
   <details>
   <summary>Specify the following parameters: </summary>
   
   * OS -> Ubuntu Linux (64 bits)
   * CPU -> 2 cores
   * RAM -> 2GB RAM
   * Hard disk -> 16GB

   </details>
10. [Question](https://github.com/Euan-lc/AdminReseau/wiki/Question-Labo-2)


En conclusion, nous pouvons justifier qu'on voit dans l'image le DC a gauche, le client a droite. La machine du client est bien enregistrer dans l'active directory et a recu une adresse ip dynamiquement dans le domaine blaze.lab
![image](https://github.com/Euan-lc/AdminReseau/assets/116933854/590864e4-cacb-4044-81da-6d71a4b2cd3e)
