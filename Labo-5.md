Press F2 and insert your login and password   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/8d29764e-4b8b-4ce6-ae02-86d33bcad162)   


Change the ip to have a different one than the other network, in our case we chose 172.31.203.130       
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/46f66bb1-9956-4243-a57a-07018614d9d7)   

Add Switches       
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/98b72779-f3dd-436d-b450-5966c7676018)
Switch VMs vmnic3   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/4f59fb44-7fb4-40e8-83ee-d23fab0b5fe3)     
Switch SAN vmnic2      
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/1702d453-6c8f-4cab-bdc5-ad8a7e2a2047)   
Switch vMotion vmnic1   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/e1543b34-2f4b-4a4a-8341-cab8b1469e60)   

Delete the port group VM Network    
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/530ecfea-2266-4954-9358-27df86adf785)   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/d5807515-162c-4bf4-b3c8-1345026962e5)   
Add a port group    
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/59062d88-66ad-4594-ad78-bae47e240981)   
Give the new port group VMs the same id as the vlan from the other host which is in this case 230    
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/2d938f2a-5ff9-4a7c-a085-bdacdd51ba80)   
Do the same with SAN   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/e58c1441-7f8d-4437-97cf-fae3ca13786d)   
And vMotion   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/e66815a5-e54c-4c93-a40d-173c566e6a50)   
In "NIC VMkernel" we click on "Ajouter une NIC VMkernel   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/473beaba-9fe6-48bd-82f9-a5c6680d1d9e)   
Create it with "SAN" as the port group and the static ad-hoc ip address   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/9be67724-6d3b-4625-a618-ba135d31caa3)   
Create a iSCSI adapter stockage   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/aea90fa9-92ad-446e-95ec-6388ff868944)   
Configure it like shown below, for the dynamic target, use the .1 of the SAN IPv4 IP and configure CHAP with a name and password      
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/ecf4561c-9bf4-4fdc-bffb-0ca9823f6d9f)

## vCenter   
Change the host file   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/b44ed064-e864-43e5-873a-6281c29e5cbd)   
add the the two last lines   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/40b49112-532b-421b-a581-002857d7768e)   
If the everything is correct, you should arrive on this site [vCenter](https://vcenter.ephec-ti.labo/)     
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/d5f493fa-7378-4298-8f29-01ed52dce06d)   







