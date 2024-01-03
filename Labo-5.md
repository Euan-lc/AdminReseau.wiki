## Configure a second host   
<details>
<summary>Go to Proxmox and press F2 and insert your login and password on the second host</summary>  
  
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/8d29764e-4b8b-4ce6-ae02-86d33bcad162) 

</details>
<details>  
Change the ip to have a different one than the other network, in our case we chose 172.31.203.130       
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/46f66bb1-9956-4243-a57a-07018614d9d7)   
</details>
<details>
Connect to the Esxi of the second host and add Switches          
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/98b72779-f3dd-436d-b450-5966c7676018)
</details>
<details>
Switch VMs vmnic3   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/4f59fb44-7fb4-40e8-83ee-d23fab0b5fe3)     
</details>
<details>
Switch SAN vmnic2      
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/1702d453-6c8f-4cab-bdc5-ad8a7e2a2047)   
</details>
<details>
Switch vMotion vmnic1   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/e1543b34-2f4b-4a4a-8341-cab8b1469e60)   
</details>
<details>
Delete the port group VM Network    
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/530ecfea-2266-4954-9358-27df86adf785)   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/d5807515-162c-4bf4-b3c8-1345026962e5)  
</details>
<details> 
Add a port group    
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/59062d88-66ad-4594-ad78-bae47e240981)   
</details>
<details>
Give the new port group VMs the same id as the vlan from the other host which is in this case 230    
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/2d938f2a-5ff9-4a7c-a085-bdacdd51ba80)   
</details>
<details>
Do the same with SAN   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/e58c1441-7f8d-4437-97cf-fae3ca13786d)   
And vMotion   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/e66815a5-e54c-4c93-a40d-173c566e6a50)   
</details>
<details>
In "NIC VMkernel" we click on "Ajouter une NIC VMkernel   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/473beaba-9fe6-48bd-82f9-a5c6680d1d9e)   
</details>
<details>
Create it with "SAN" as the port group and the static ad-hoc ip address   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/9be67724-6d3b-4625-a618-ba135d31caa3)   
</details>
<details>
Create a iSCSI adapter stockage   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/aea90fa9-92ad-446e-95ec-6388ff868944)   
</details>
<details>
Configure it like shown below, for the dynamic target, use the .1 of the SAN IPv4 IP and configure CHAP with a name and password      
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/ecf4561c-9bf4-4fdc-bffb-0ca9823f6d9f)
</details>
## vCenter   
<details>
Change the host file   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/b44ed064-e864-43e5-873a-6281c29e5cbd)   
</details>
<details>
add the the two last lines   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/40b49112-532b-421b-a581-002857d7768e)   
</details>
<details>
If the everything is correct, you should arrive on this site [vCenter](https://vcenter.ephec-ti.labo/)     
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/d5f493fa-7378-4298-8f29-01ed52dce06d)   
</details>
<details>
Click on "LANCER VSPHERE CLIENT" and log in with the proxmox ids   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/557c1955-d341-47b9-895d-feb0ddf0083d)   
</details>
<details>
Click on "Labo" -> "ACTIONS" -> "Nouveau cluster"   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/4db19c5c-f6d3-4e42-a3e5-341a68168c2e)   
</details>
<details>
Give him a name, in our case our group number and activate "vSphere DRS" and "vSphere HA"   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/672bb2b5-ef72-40b8-8dc4-5eeb991fc6e3)   
</details>
<details>
Go to the newly created cluster and add new hosts   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/8c078b24-2150-427d-aa13-4f276f3b46cc)   
</details>
<details>
Add the ip, username and password from the esxi hosts   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/10b39938-deae-46d5-93a7-6591005ecb67)   
</details>
<details>
Select both hosts and click "OK"    
  
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/29ae4616-3e14-46e7-92e0-1b69c3b45d9c)  
Click on "SUIVANT"   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/f3bc59de-dfb5-4123-8137-4ba5184ded36)   
And then "TERMINER"    
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/8da8d616-389f-433f-8216-8a38ce7f3e56)   
</details>
<details>
Click on the latest host and go to "Configurer" -> "Adaptateurs VMkernel" -> Click on the three dots -> Click on "Modifier"   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/5671727c-c8e0-4e35-8412-dda88d4915d5)   
</details>
<details>
Select "vMotion" and click on "OK"   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/7fec4228-bf53-43a8-9955-0c1c5e48a7b5)
</details>
<details>
You will then see that for the other one the vMotion square is grayed out   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/734b4382-4db5-4950-9a2c-85e0eaf9ce19)   
</details>
<details>
To fix that you need to go to your first esxi host, for us on 172.31.203.30. Go to "NIC VMkernel" and click on "vmk1" with the group port vMotion     
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/fd832737-b9fd-4266-be87-19bc36cc5c2f)   
</details>
<details>
Click on "Actions" -> "Supprimer"   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/4e476c32-dfdc-4483-bf86-785ac46c031e)   
</details>
<details>
You should then see on the "vSphere client" that you can select the vMotion square for the first host   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/471dc4cd-d6f1-45e3-b7b7-35726f1f3ecb)   
</details>
<details>
You can then verify that you are able to move the VMs between the hosts by going to one of your machines and click on "Migrer"   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/0b44f091-1665-453f-9320-31f8c63f1737)   
</details>
<details>
Select "Modifier uniquement la ressource de calcul" and click "Next"   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/2c68ca38-0bba-48ba-8d6a-48ee2306bec8)    
</details>   

 

 
 






   









