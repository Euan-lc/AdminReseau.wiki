1. Accéder à proxmox, start la macine virtuelle
2. Accéder à ESXi, en notant l'adresse ip qui est noté sur la console dans proxmox.
3. Modifier hostname et iqn
   <details>
   <summary>Instruction</summary>

   1. Dans le GUI de votre ESX, rendez-vous dans Manage -> Service et démarrez le service TSH SSH.
   2. Établissez une connexion SSH à votre hôte ESX.
   3. Changez le nom d'hôte en utilisant la commande suivante : `esxcli system hostname set --host=[hostname]`
   4. Changez le nom IQN de votre ESX en utilisant la commande suivante : `esxcli iscsi adapter set -A vmhba64 -n iqn.1998-01.com.vmware:[hostname]:1013172761:64`
   5. Arrêtez le service TSH SSH.

   *Remplacez [hostname] par le nom de votre ESX.*
   </details>

4. [Configurer]() le réeaux de l'ESXi
5. [Configurer]()  le stockage distant
6. [Installer le serveur Windows]() sur votre ESXi
7. Etapes suivantes
8. Installer un poste Client windows 
9. Installer un poste monitoring Linux
10. [Question](https://github.com/Euan-lc/AdminReseau/wiki/Questions)


preuve c fait

on voit dans l'image le DC a gauche, le client a droite. La machine du client est bien enregistrer dans l'active directory et a recu une adresse ip dynamiquement dans le domaine blaze.lab
![image](https://github.com/Euan-lc/AdminReseau/assets/116933854/590864e4-cacb-4044-81da-6d71a4b2cd3e)
