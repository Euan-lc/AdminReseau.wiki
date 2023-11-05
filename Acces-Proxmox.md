

# What
Accéser à proxmox et le configurer
# Why
Pour un usage plus facile dans le cas ou vous voulez rallumer.
# How

1. Cliquer sur le lien [https://hyp-01.lssystem.be/](https://hyp-01.lssystem.be/)
2. Entrer votre User name, votre mot de passe et❗Attention❗ pour le realm changer pour `labo`.
3. Lors de votre première connexion à l’hyperviseur Proxmox, repérez dans l’interface une VM ESXi dont l’identifiant est 4[GG]1, avec [GG] l’identifiant de votre groupe. Ce dernier est disponible sur le tableur “nommage et adressage” disponible au format PDF sur Moodle. 
4. Ensuite, connectez-vous sur la VM avec la console. Changez la configuration IP pour lui attribuer l’adresse statique de votre premier hyperviseur (ESX1 mgmt IP). La gateway sera le .254. 
5. Vous pouvez à présent accéder à l’interface de gestion de l’ESXi depuis un navigateur, via cette adresse IP. Les credentials par défaut sont root / Test1234!. Modifiez-les immédiatement. 
6. Ensuite démarrer la VM ESXi
