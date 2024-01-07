# Labo 5   

## Configure a second host   
<details>
<summary>Go to Proxmox and press F2 and insert your login and password on the second host</summary>  
  
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/8d29764e-4b8b-4ce6-ae02-86d33bcad162) 

</details>
<details>  
<summary>Change the ip to have a different one than the other network, in our case we chose 172.31.203.130</summary> 
      
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/46f66bb1-9956-4243-a57a-07018614d9d7)   

</details>

## Adding vSwitches   

<details>
<summary>Connect to the Esxi of the second host and click on "Ajouter un commutateur virtuel standard"</summary> 
         
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/98b72779-f3dd-436d-b450-5966c7676018)

</details>
<details>
<summary>Add a Switch called VMs using the uplink vmnic3</summary>   

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/4f59fb44-7fb4-40e8-83ee-d23fab0b5fe3)     

</details>
<details>
<summary>Add a Switch called SAN using the uplink vmnic2</summary>      

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/1702d453-6c8f-4cab-bdc5-ad8a7e2a2047)   

</details>
<details>
<summary>Add a Switch called vMotion using the uplink vmnic1</summary>   

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/e1543b34-2f4b-4a4a-8341-cab8b1469e60)   

</details>

## Adding a new portgroup   

<details>
<summary>Delete the port group VM Network</summary> 
   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/530ecfea-2266-4954-9358-27df86adf785)   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/d5807515-162c-4bf4-b3c8-1345026962e5)  

</details>
<details> 
<summary>Click on "Ajouter un groupe de ports" to add a new portgroup</summary>  
 
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/59062d88-66ad-4594-ad78-bae47e240981)   

</details>
<details>
<summary>Give the new port group the name VMs and the same id as the vlan from the other host which is in this case 230</summary>    

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/2d938f2a-5ff9-4a7c-a085-bdacdd51ba80)   

</details>
<details>
<summary>Do the same with SAN</summary>
   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/e58c1441-7f8d-4437-97cf-fae3ca13786d)   
And vMotion   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/e66815a5-e54c-4c93-a40d-173c566e6a50)   

</details>

## Adding a new "NIC VMkernel"

<details>
<summary>In "NIC VMkernel" click on "Ajouter une NIC VMkernel"</summary>   

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/473beaba-9fe6-48bd-82f9-a5c6680d1d9e)   

</details>
<details>
<summary>Create it with "SAN" as the port group and the static ad-hoc ip address</summary>   

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/9be67724-6d3b-4625-a618-ba135d31caa3)   

</details>

## Adding a new Storage   

<details>
<summary>Create a iSCSI adapter stockage</summary>   

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/aea90fa9-92ad-446e-95ec-6388ff868944)   

</details>
<details>
<summary>Configure it like shown below, for the dynamic target, use the .1 of the SAN IPv4 IP and configure CHAP with a name and password</summary>      

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/ecf4561c-9bf4-4fdc-bffb-0ca9823f6d9f)

</details>

## Access vCenter   

<details>
<summary>Change the host file of your computer to access the vCenter</summary>   

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/b44ed064-e864-43e5-873a-6281c29e5cbd)   

</details>
<details>
<summary>add the the two last lines</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/40b49112-532b-421b-a581-002857d7768e)   

</details>
<details>
<summary>If the everything is correct, you should arrive on this site <a href="https://vcenter.ephec-ti.labo/" target="_blank">Vcenter</a></summary>   

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/d5f493fa-7378-4298-8f29-01ed52dce06d)   

</details>
<details>
<summary>Click on "LANCER VSPHERE CLIENT" and log in with the proxmox ids</summary>   

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/557c1955-d341-47b9-895d-feb0ddf0083d)   

</details>

### Create a new cluster and add the hosts   

<details>
<summary>Click on "Labo" -> "ACTIONS" -> "Nouveau cluster"</summary>   

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/4db19c5c-f6d3-4e42-a3e5-341a68168c2e)   

</details>
<details>
<summary>Give him a name, in our case our group number and activate "vSphere DRS" and "vSphere HA"</summary>   

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/672bb2b5-ef72-40b8-8dc4-5eeb991fc6e3)   

</details>
<details>
<summary>Go to the newly created cluster and add new hosts</summary>   

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/8c078b24-2150-427d-aa13-4f276f3b46cc)   

</details>
<details>
<summary>Add the ip, username and password from the esxi hosts</summary>   

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/10b39938-deae-46d5-93a7-6591005ecb67)   

</details>
<details>
<summary>Select both hosts and click "OK"</summary>    
  
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/29ae4616-3e14-46e7-92e0-1b69c3b45d9c)  
Click on "SUIVANT"   
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/f3bc59de-dfb5-4123-8137-4ba5184ded36)   
And then "TERMINER"    
![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/8da8d616-389f-433f-8216-8a38ce7f3e56)   

</details>

## Activate vMotion on the VMkernel "Management Network"   

<details>
<summary>Click on the latest host and go to "Configurer" -> "Adaptateurs VMkernel" -> Click on the three dots -> Click on "Modifier"</summary>   

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/5671727c-c8e0-4e35-8412-dda88d4915d5)   

</details>
<details>
<summary>Select "vMotion" and click on "OK"</summary>   

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/7fec4228-bf53-43a8-9955-0c1c5e48a7b5)

</details>
<details>
<summary>You will then see that for the other one the vMotion square is grayed out</summary>   

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/734b4382-4db5-4950-9a2c-85e0eaf9ce19)   

</details>
<details>
<summary>To fix that you need to go to your first esxi host, for us on 172.31.203.30. Go to "NIC VMkernel" and click on "vmk1" with the group port vMotion</summary>     

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/fd832737-b9fd-4266-be87-19bc36cc5c2f)   

</details>
<details>
<summary>Click on "Actions" -> "Supprimer"</summary>   

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/4e476c32-dfdc-4483-bf86-785ac46c031e)   

</details>
<details>
<summary>You should then see on the "vSphere client" that you can select the vMotion square for the first host</summary>   

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/471dc4cd-d6f1-45e3-b7b7-35726f1f3ecb)   

</details>

## Verify if you can move the VMs   

<details>
<summary>To verify that you are able to move the VMs between the hosts, go to one of your machines and click on "Migrer"</summary>   

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/0b44f091-1665-453f-9320-31f8c63f1737)   

</details>
<details>
<summary>Select "Modifier uniquement la ressource de calcul" and click "Next"</summary>   

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/2c68ca38-0bba-48ba-8d6a-48ee2306bec8)    

</details>   

 

 
 






   









