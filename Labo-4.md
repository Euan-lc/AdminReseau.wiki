# Labo 4   

# File sharing 
## Creation of the group "HR" and addition of users to the group
<details>
<summary>On the windows server, go to "Active directory Users and computers"</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/4513d27f-5e04-469e-9e7b-686de6fbecc1)

</details>
<details>
<summary>In "groupes" click on the icon to create a new group</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/0d4ef0b7-52df-4d46-9807-92755f6e585d)

</details>
<details>
<summary>Name the group "HR" and select "Global" for the group scope and "Security" for the group type</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/d11f1cc1-eeca-471f-874d-829fb8c244c6)

</details>
<details>
<summary>In "utilisateurs", click on the icon shown on screen to add a user to the group after selecting the user</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/ddf0dd09-899a-4fda-8646-da5f67cd96b2)

</details>
<details>
<summary>Write "HR" in "Enter the object names to select, and click check names to verify if the group exist</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/86d9990a-2cff-4b00-b747-47e6497314b0)

</details>
<details>
<summary>If everything went accordingly you'll see this pop up</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/ae25ce33-2782-4064-b386-132d3d5954df)

</details>
<details>
<summary>You can double check by going into the properties of the user and click on "member of", the group should appear</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/9f723a46-d255-49bc-a9b3-4fb28cdcdc9a)   

</details>      

## Creation of the new folder "Shared Folder"      

<details>        
<summary>In the C: disk, create a new folder called "Shared Folder"</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/0e7af242-6ea2-43de-b449-2b141caf6220)

</details>
<details>
<summary>Right click the "Shared Folder" and click on "properties" => "Advanced Sharing" in the "Sharing" tab</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/b334a834-8a6d-477b-87a8-fd5f5bf0000d)

</details>
<details>
<summary>Write "HR" for the share name and click on "Permissions"</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/9cd7a2d8-4146-45dd-b951-9adf34e03b1e)

</details>
<details>
<summary>In permissions, select the group "HR" and give it "Full Control"</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/49442fcc-f221-4f27-9281-b88686d900fe)   
  
</details>  
<details>
<summary>Write "HR" for the share name and click on "Permissions"</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/9cd7a2d8-4146-45dd-b951-9adf34e03b1e)

</details>
<details>
<summary>Connect to the User added to the "HR" group, go in the file explorer and click on "Network". A message should appear to enable file sharing, click on the message. A pop up will appear on screen to ask for permissions to unlock the feature. Use the Administrator credentials to allow access</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/d7b705b5-005b-483d-9d93-65bd1d6bf8e4)
 
</details>   

## Creation of the two .csv files   

<details>    
<summary>In "Shared Folder", create two .csv files called "creation" and "suppression"</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/79cb8d7b-b97c-4d47-ade5-0b96b23cec56)   

</details>
   
## Creation of a new GPO called "Create U: for HR"   

<details>   
<summary>Click on "Group Policy Management" in the server manager</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/ef11bef4-0f2b-48e3-85a7-b79c06357ae6)

</details>
<details>
<summary>Right click on "utilisateurs" and click on "Create a GPO in this domain, and Link it here..."</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/eaf56d4d-9bdd-42ad-947f-581ebd4eddb0)

</details>
<details>
<summary>Write "Create U: for HR" as the name of this GPO and click "OK"</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/c4b7cbd5-0003-4d15-af56-123b2b492dac)

</details>
<details>
<summary>Right click the newly created GPO and click on "Edit", you'r now in the "Group Policy Management Editor". Go to "Preferences" => "Windows Settings" => "Drive Maps" and create a new "Mapped Drive"</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/ddb7253d-93c4-4f72-b5ed-3a3cf6db582c)

</details>
<details>
<summary>Configure the "General" tab as shown in the screen below</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/93fdad8b-5af4-4908-aa21-ef2ccdfbd426)

</details>
<details>
<summary>Configure the "Common" tab as shown below and click on "Targeting"</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/f13d89cd-c7b2-4ee5-a957-5d6076178432)

</details>
<details>
<summary>In the "Targeting Editor" click on "New Item" => "Organizational Unit"</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/c7f4c162-5f90-476a-a20d-eb74376b7dcb)

</details>
<details>
<summary>Select the folder "utilisateurs"</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/16ad7778-e894-4810-b7ff-55f4bdd91f86)

</details>
<details>
<summary>Click "OK"</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/ecc37027-324e-4fe1-baa6-d8235894bd13)

</details>
<details>
<summary>Click once more on "OK" to confirm the changes made</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/c14468b3-5a86-4bc0-8922-2dc55d84f586)

</details>
<details>
<summary>Log into a user with the group "HR" and the disk U: should appear</summary>

![image](https://github.com/Euan-lc/AdminReseau/assets/115147258/42621834-8890-41ba-a469-0c11def1974d)

</details>

# 3. Execution automatique

See [Labo 3](https://github.com/Euan-lc/AdminReseau/wiki/Labo-4) point 4. Change 5.e to C://SharedFolder.

Do the same for the second script.


