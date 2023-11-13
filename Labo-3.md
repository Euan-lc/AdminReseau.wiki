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



## 2. Gestion de domaine

1. 

## 3. Scripting

1. [Based on a CSV whose structure you define and document, automatically create Active Directory user accounts](https://github.com/Euan-lc/AdminReseau/wiki/Script-NewADUsers.ps1)
2. [Based on a CSV whose structure you define and document, automatically disable AD user accounts](https://github.com/Euan-lc/AdminReseau/wiki/Script-DisableADUsers.ps1)
3. [Easily unlock the account of a user who has exceeded the number of incorrect login attempts]()
4. [On the basis of a CSV whose structure you define and document, automatically modify user account information]()