## 1. AD management using the ADUC console

1. Access your Active Directory object manager

   <details>
   Go to the Tools menu in the top right-hand corner of the navigation bar. Then in this menu. Click on "Active Directory Users and Computer".

   ![image](https://github.com/Euan-lc/AdminReseau/assets/114523210/7f338ddf-e976-4d6a-9b1e-8f0d4f0795f5)
   </details>

2. [Create](https://github.com/Euan-lc/AdminReseau/wiki/Create-a-new-Organizational-Units) 3 Organizational Units 

   * utilisateurs
   * groupes
   * ordinateurs

3. [Create](https://github.com/Euan-lc/AdminReseau/wiki/Create-a-new-user-in-a-Windows-server) a new user with your first and last name.

4. [Create](https://github.com/Euan-lc/AdminReseau/wiki/Create-a-new-group-in-a-Windows-server) a group called "étudiants.

5. Add the user to the group.

   <details>

   1. Right-click on your user.

   2. Add to a group

   3. Enter the group's name
   
   ![image](https://github.com/Euan-lc/AdminReseau/assets/114523210/629f144e-6573-4a46-a5c7-b3ec9a7ae081)

   4. Vous pouvez verifiez si votre utilisateur est bien dans le groupe. Clicker pour voir les propriétés de votre groupe et regardez dans l'onglet "Members"

   ![image](https://github.com/Euan-lc/AdminReseau/assets/114523210/bb7878ac-7017-4893-ac82-844becf55861)

   </details>

6. Configure the AD server as your DNS server. You should then be able to find it in the server's ADUC console. Move it to the "computers" OU.

   <details>

   1. Configure the AD server as a DNS server in the Windows client. Go to the "Network and Internet" status settings.

   2. Click on "Change adapter option" and go to the "Ethernet" properties. You must have administrator rights.

   3. Go to the "Internet Protocol Version 4" properties and enter the IP address of your DNS server in the Active Directory.
   
   ![image](https://github.com/Euan-lc/AdminReseau/assets/114523210/e1a8a055-2301-422a-9c53-cd3a49b1fa8a)

   4. You should then be able to find it in the server's ADUC console in the "Computers" folder. Move it to the "computers" OU.
   
   ![image](https://github.com/Euan-lc/AdminReseau/assets/114523210/ac1c4417-4bac-4ed4-91de-e13795f3c9f3)

   </details>


## 2. Gestion de domaine

### With the help of GPO, set up a unified strategy for the NTP parameters and for a password complexity policy.   

#### Set up a unified strategy for the NTP parameters

   1. In the "Server Manager", click on "Tools" and on "Group Policy Management".
   <details>
   
   ![Capture d’écran 2023-11-13 141257](https://github.com/Euan-lc/AdminReseau/assets/115147258/8c045085-a213-48de-8f9a-1475141ef696)
   
   </details>
   
   2. In the "Group Policy Management", click on "Group Policy Objects", select "Default Domain Policy" => right click => "Edit".
   <details>

   ![Capture d’écran 2023-11-13 141212](https://github.com/Euan-lc/AdminReseau/assets/115147258/77be2783-1357-4d9f-a35a-b3c07a3e0674)

   </details>
   
   3. In the "Group Policy Management Editor", go to "Time Providers" using this route => "Computer Configuration/Policies/Administrative Templates: Policy definitions/System/Windows Time Service/Time Providers"

  4. In "Time Providers" go to "Enable Windows NTP Client" and "Enable Windows NTP Server" tick "Enable" and then click on "Apply" => "OK". Once this is done click on "Configure Windows NTP Client". Configure it like the image shown below then click "Apply" => "OK".   

   <details>

   ![Capture d’écran 2023-11-13 140718](https://github.com/Euan-lc/AdminReseau/assets/115147258/75aa3225-3a37-43aa-a6d5-719870921207)

   </details>

#### Set up a unified strategy for a password complexity policy   

   1. In the "Group Policy Management Editor", go to "Password Policy" using the image shown below and Edit your policy as you wish.   

   <details>
   
   ![Capture d’écran 2023-11-13 140547](https://github.com/Euan-lc/AdminReseau/assets/115147258/c9c6bebe-3bf6-4430-a0d8-10cd76ae53a1)

   </details>

### RDP
1. In the server manager, under local server, click on remote desktop.
2. Set it to enabled.
3. Under tools, select Local Security Policy.
4. Navigate to Local Policies > User Rights Assignments and select "Allow log on through remote directory services"

<details>
![image](https://github.com/Euan-lc/AdminReseau/assets/116933854/61d55ecb-7dd9-4c1a-b231-f04456abc053)
</details>

5. Add the "Etudiants" group.
6. You should now be able to connect to machines on this network using rdp if you are in the "Etudiants" security group.

<details>
<summary>proof it works</summary>

<img width="491" alt="rdp_DC" src="https://github.com/Euan-lc/AdminReseau/assets/116933854/363e3114-88c5-4b58-8f4e-9232140e4a4b">

</details>

## 3. Scripting

1. [Based on a CSV whose structure you define and document, automatically create Active Directory user accounts](https://github.com/Euan-lc/AdminReseau/wiki/Script-NewADUsers.ps1)
2. [Based on a CSV whose structure you define and document, automatically disable AD user accounts](https://github.com/Euan-lc/AdminReseau/wiki/Script-DisableADUsers.ps1)
3. [Easily unlock the account of a user who has exceeded the number of incorrect login attempts](https://github.com/Euan-lc/AdminReseau/wiki/Script-UnlockUser.ps1)
4. [On the basis of a CSV whose structure you define and document, automatically modify user account information](https://github.com/Euan-lc/AdminReseau/wiki/Script-ModifyUser.ps1)

## 4. Automatisation

1. Open "Task scheduler" from the start menu.
2. Click on "Create task..." in the right most pane.

<details>

![image](https://github.com/Euan-lc/AdminReseau/assets/116933854/89aaa0d2-9d98-4227-bf73-4dd838191f56)

</details>

3. Configure the task.
3.a. Set the task to run whether the user is logged on or not.
3.b. Make it run with the highest privileges.
3.c. Make sure the account used has administrative access.
3.d. Give the task a name.

<details>

![image](https://github.com/Euan-lc/AdminReseau/assets/116933854/cc97abc7-5e30-47b5-9262-d1cd15f429b6)

</details>

4. Set the trigger.

<details>

4.a. Go to the "Triggers" tab and click on "New..." in the bottom left.

4.b. Set the task to begin on startup and repeat every hour indefinetely.

![image](https://github.com/Euan-lc/AdminReseau/assets/116933854/30186cda-4051-4028-a9b1-efff81c92b5c)

</details>

5. Add an action
<details>

5.a. Go to the "Actions" tab and click on "New...".

5.b. Set the action to "start a program"

5.c. Set the "Program/Script" to `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe` (this tells the task to run powershell)

5.d. Set "Add arguments" to the path to the script and it's arguments. In our case that would be `C:\Scripts\NewADUsers.ps1 -path 
C:\Scripts\NewUsers.csv -exportFolder C:\Scripts\`

5.e. Set "Start in" to `C:\Scripts`

5.f Click "OK" twice and enter the credentials for the account you specified in step 3 then validate.

![image](https://github.com/Euan-lc/AdminReseau/assets/116933854/9ccc7ada-d526-4ab1-945b-e2afe4373f27)

</details>
