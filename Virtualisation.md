# Labo 1 : Découverte

## Installation de l'hyperviseur

1. Télécharger le fichier .iso sur [EXSi](https://customerconnect.vmware.com/fr/downloads/details?downloadGroup=ESXI70U3G&productId=974&rPId=94297)
2. Créer une machine virtuelle avec le fichier iso téléchargé


<ul>
  <li>
<details close>
<summary><strong>Début de l'installation</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/4b6f8f2c-645d-4486-939f-2e4a443403ab">
</details>
  </li>

  <li>
<details close>
<summary><strong>Acceptation de la license</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/db21a0af-c0ae-47f2-8fb4-942bffa2dfab">
</details>
  </li>

  <li>
<details close>
<summary><strong>Scan des périphériques de stockage</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/36832924-4342-4b64-897c-3bb87be643de">
</details>
  </li>

  <li>
<details close>
<summary><strong>Disques de stockage disponibles</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/5c1ecdb8-8c20-4b77-acc3-6cc23ceddafa">
</details>
  </li>

  <li>
<details close>
<summary><strong>Choix de la disposition du clavier</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/89fcd837-a581-4afc-be5a-8055d3efeb91">
</details>
  </li>

  <li>
<details close>
<summary><strong>Confirmation de l'installation</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/b5b0168b-50ff-4931-8d6f-6b05e84ca1d9">
</details>
  </li>

  <li>
<details close>
<summary><strong>Installation en cours</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/ca7ff2ef-9099-40b3-bd41-5c407075dd59">
</details>
  </li>

  <li>
<details close>
<summary><strong>Installation terminée</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/faf2f2b2-f3d5-488b-85bf-f18817870485">
</details>
  </li>

</ul>

3. Démarer la machine virtuelle et suivre les étapes d'installations de VMWare EXSi

Note : Si l'installation s'est déroulée correctement, une page contenant l'url d'administration de la machine vous sera montrée au redémarrage de la machine

<ul>
  <li>
<details close>
<summary><strong>EXSi installé et démarré</strong></summary>
<br>
<img src="https://user-images.githubusercontent.com/71380301/218412327-247f69ee-0023-49c7-855e-f67874fea996.png">
</details>
  </li>
</ul>

## Installation des machines clients

1. Rendez-vous sur l'url du panneau d'administration de l'hyperviseur
Note : la version 8 de VMWare EXSi est utilisée


<ul>
  <li>
<details close>
<summary><strong>Dashboard EXSi</strong></summary>
<br>
<img src="https://user-images.githubusercontent.com/71380301/218413143-94da00d9-d861-4d9a-8460-aab62b86c647.png">
</details>
  </li>
</ul>

<p>2.Connectez-vous avec l'utilisateur 'root' et le mot de passe que vous aviez dû insérer à l'installation. Vous devriez arriver normalement sur l'image qui suit. </p>

<ul>
  <li>
<details close>
<summary><strong>Connexion au dashboard</strong></summary>
<br>
<img src="https://user-images.githubusercontent.com/71380301/218413800-054111a8-df82-4d32-8d94-cd25b79a3405.png">
</details>
  </li>
</ul>


<p>3. Avant d'installer les machines, il est nécessaire de se rendre sur le switch virtuel afin de configurer les vlans.
Note : par défaut, il existe déjà deux ports virtuels qui ne seront pas utilisés. A la place, ils vont être créer manuellement.</p>

<ul>
  <li>
<details close>
<summary><strong>Mise en réseau</strong></summary>
<br>
<img src="https://user-images.githubusercontent.com/71380301/218414994-0bd3be3e-17a9-417e-b238-ef0739d04a38.png">
</details>
  </li>

  <li>
<details close>
<summary><strong>Vlan 1</strong></summary>
<br>
<img src="https://user-images.githubusercontent.com/71380301/218415553-7241ad0f-dad2-4df0-9dae-9425f381f5b9.png">
</details>
  </li>

  <li>
<details close>
<summary><strong>Vlan complet</strong></summary>
<br>
<img src="https://user-images.githubusercontent.com/71380301/218415558-2cc45366-e995-4adc-8821-2caa892bf2a1.png">
</details>
  </li>
</ul>

4. (Optionel) Si vous n'avez pas d'iso CentOS, vous pouvez vous rendre à l'adresse suivante [CentOS 7](https://www.centos.org/download/): ou directement télécharger l'ISO : [Direct Download](http://mirror.plusserver.com/centos/7.9.2009/isos/x86_64/CentOS-7-x86_64-Everything-2207-02.iso).

5. Créer votre banque de données. 

<ul>
  <li>
<details close>
<summary><strong>1</strong></summary>
<br>
<img src="https://user-images.githubusercontent.com/71380301/218426647-7b099e0b-2ea1-4da2-913f-6dffeb753fcc.png">
</details>
  </li>

  <li>
<details close>
<summary><strong>2</strong></summary>
<br>
<img src="https://user-images.githubusercontent.com/71380301/218426656-3cf43eaa-6a53-45a8-8938-164d5e299f4d.png">
</details>
  </li>

  <li>
<details close>
<summary><strong>3</strong></summary>
<br>
<img src="https://user-images.githubusercontent.com/71380301/218426659-9e078cd4-d1d4-4c41-9f9a-f767a638b045.png">
</details>
  </li>
  <li>
<details close>
<summary><strong>4</strong></summary>
<br>
<img src="https://user-images.githubusercontent.com/71380301/218426666-8095a358-8242-49a6-8465-e0403295011d.png">
</details>
  </li>
  <li>
<details close>
<summary><strong>5</strong></summary>
<br>
<img src="https://user-images.githubusercontent.com/71380301/218426675-cb4c948a-189b-45b0-92d3-3610232bad4a.png">
</details>
  </li>
  </ul>
Note : cette banque de données sera votre répertoire pour la création de vos VMs et l'importation de vos fichiers ISOs.

6. Mettez votre iso CentOS 7 sur l'hyperviseur.

<ul>
  <li>
<details close>
<summary><strong>6</strong></summary>
<br>
<img src="https://user-images.githubusercontent.com/71380301/218430230-24ab5da3-2697-41da-998a-f8a2cdb2376b.png">
</details>
  </li>
  </ul>

7. Rendez-vous sur l'onglet machine virtuelle de votre hyperviseur et démarrez la création d'une première machine.
Note : cet étape est à répéter en fonction du nombre de machines que vous avez à installer.

<ul>
  <li>
<details close>
<summary><strong>1</strong></summary>
<br>
<img src="https://user-images.githubusercontent.com/71380301/218435891-f0484790-291c-42cd-bf5e-f4aad00e11a4.png">
</details>
  </li>
  <li>
<details close>
<summary><strong>2</strong></summary>
<br>
<img src="https://user-images.githubusercontent.com/71380301/218435896-69dfa01a-d201-4721-9418-1bc352d110c7.png">
</details>
  </li>
  <li>
<details close>
<summary><strong>3</strong></summary>
<br>
<img src="https://user-images.githubusercontent.com/71380301/218435904-52e3ad81-6577-40e5-965c-c9d74490c491.png">
</details>
  </li>
  <li>
<details close>
<summary><strong>4</strong></summary>
<br>
<img src="https://user-images.githubusercontent.com/71380301/218435911-188924cf-747f-47ea-8f9c-cd707c6a0cd3.png">
</details>
  </li>
  <li>
<details close>
<summary><strong>5</strong></summary>
<br>
<img src="https://user-images.githubusercontent.com/71380301/218435956-fc4183d3-6193-4145-a3fd-044961ab05cf.png">
</details>
  </li>
  <li>
<details close>
<summary><strong>6</strong></summary>
<br>
<img src="https://user-images.githubusercontent.com/71380301/218435964-b51f70f3-83c5-49b7-b10c-78aa25860b40.png">
</details>
  </li>
  <li>
<details close>
<summary><strong>7</strong></summary>
<br>
<img src="https://user-images.githubusercontent.com/71380301/218436008-41cb775d-4fab-490e-8d14-3802fa416d7d.png">
</details>
  </li>
  </ul>

8. En raison de problèmes techniques liés à la virtualisation nestée (qui n'est pas quelque chose de recommandé), les machines CentOS ne peuvent démarrer.

## Tâches techniques (L1) : 

* Installation de VMWare EXSi dans une machine virtuelle
* Lancement de deux machines CentOS à partir de l'hyperviseur
* Mise en place d'un switch virtuel pour la configuration de deux vlans
* Mise en place d'une machine client sur l'hyperviseur
* Mise en place d'une machine serveur sur l'hypervisuer

# Labo 2 : ESXI et vCenter

<ul>
<p>Tout d'abord, il faut se rendre dans les paramètres du serveur ESXI en appuyant sur "F2", puis en entrant les bons nom d'utilisateurs et mot de passe pour arriver sur cette interface</p>
 <li>
<details close>
<summary><strong>Paramètres généraux</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/0db878b1-36e9-46c7-8136-96940d7843c8">
</details>
  </li>
</ul>

<ul>
<p>Ensuite, il faut aller dans "Configure Management Network" afin de pouvoir changer la configuration réseau du serveur</p>
  <li>
<details close>
<summary><strong>Gestion des interfaces réseaux et de la configuration réseau</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/4cdefee1-739c-495e-aa4a-766a9265219a">
</details>
  </li>
</ul>


<ul>
<p>Une fois, dans l'interface de configuration réseau, il faut aller dans "IPV4 Configuation" afin de mettre le serveur ESXI dans le bon VLAN</p>
  <li>
<details close>
<summary><strong>Interface</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/cb919d76-d79c-4e3d-90dd-ffbb39d9c19c">
</details>
  </li>
</ul>


<ul>
<p>Ensuite, il faut sauvegarder les paramètres et redémarrer si nécessaire</p>
  <li>
<details close>
<summary><strong>Sauvegarde des paramètres</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/f9aaac00-9b13-434d-935d-643dd60162f9">
</details>
  </li>
</ul>

<ul>
<p>Attention, il est également important de changer le mot de passe administrateur. Pour le changer, il suffit de choisir "Configure Password" dans l'interface des paramètres</p>
  <li>
<details close>
<summary><strong>Changement du mot de passe administrateur</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/9a020af1-ed5e-4abb-8c2d-92079fff80bc">
</details>
  </li>
</ul>

<ul>
<p>Une vois démarré et après s'être connecté, il faut aller dans "Mise en réseau" depuis l'interface principale, puis dans "Groupe de ports", sélectionner "VMs" et mettre l'ID correspondant/choisi.</p>
  <li>
<details close>
<summary><strong>Changement de l'ID VLAN</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/0f2ee232-35ce-442b-881c-bfd263fa6d94">
</details>
  </li>
</ul>

<ul>
<p>Pour pouvoir gèrer le serveur à partir du protocole SSH, celui-ci peut être activé dans l'interface globale, puis aller sur "hôte", "Gèrer", chercher dans les services "TSM-SSH" et lancer le service.</p>
  <li>
<details close>
<summary><strong>Activation du protocole SSH</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/460c616f-6eab-4316-8358-f8feb2006fde">
</details>
  </li>
</ul>

<ul>
<p>Pour vérifier si le service est bien lancé, un test de connexion peut être effectué via une application comme "Putty".</p>
  <li>
<details close>
<summary><strong>Teste de la connexion SSH</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/8ed1134d-5e06-4bd4-bcad-db2812d33ef5">
</details>
  </li>
</ul>

<ul>
  <li>
<details close>
<summary><strong>Connexion SSH effective</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/7d48981d-86c6-4db0-905a-5c8c48ea0025">
</details>
  </li>
</ul>


<ul>
<p>Afin de pouvoir accèder au SAN (Storage Area Network), il faut encore configurer la partie réseau liée au stockage correctement. Pour faire cela, il faut aller dans "Mise en réseau" -> NIC Kernel, puis configurer la connexion au SAN avec la bonne IP</p>
  <li>
<details close>
<summary><strong>Configuration SAN</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/086b64e1-55f6-489f-a0b1-f02bc5b9b02d">
</details>
  </li>
</ul>


<ul>
<p>Toujours dans le même but d'accèder au stockage (distant), il faut encore configurer l'adaptateur de ce stockage avec le protocole iSCSI. Pour réaliser cela, il faut aller dans "Stokage" depuis l'interface principale, puis dans "Adaptateurs" et enfin, sélectionner l'adaptateur "vmhba64"</p>
  <li>
<details close>
<summary><strong>Configuration de l'adaptateur de stockage</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/150b5688-91a2-4c53-b2df-3824530cd7f6">
</details>
  </li>
</ul>


<ul>
  <li>
<details close>
<summary><strong>Configuration de l'adaptateur de stockage</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/2cc43e4f-87ef-4bbc-bf44-4f97e311a981">
</details>
  </li>
</ul>


<ul>
<p>Une fois toute la configuration réseau faite, il faut mettre en place le répertoire virtuelle où sera sauvegarder les fichiers de configurations des VMs en créant une banque de données. A partir de l'interface principale, il faut aller dans "Stockage", puis "Banque de données" et créer une nouvelle banque</p>
  <li>
<details close>
<summary><strong>Première étape de la création de la banque de données</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/92bab1c3-81bc-4d4c-8085-fe284f1fa750">
</details>
  </li>
</ul>


<ul>
<p>Ensuite, il vous est demandé de nommer la nouvelle banque de données et de la lier à un disque physique.</p>
  <li>
<details close>
<summary><strong>Sélection du disque "physique"</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/34a05e3f-ea32-46df-8ee8-78ee0832a18d">
</details>
  </li>
</ul>

<ul>
<p>La troisième étape consiste à choisir le partionnement de l'espace de stockage. Ici, les valeurs par défaut sont laissées.</p>
  <li>
<details close>
<summary><strong>Partionnement de l'espace physique</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/c8992b3c-4312-4dc1-ac1c-c56fa509dff0">
</details>
  </li>
</ul>


<ul>
<p>La dernière étape est la vérification de toutes les valeurs choisies durant les étapes précédentes. Il suffit de cliquer sur "Terminer" pour créer la nouvelle banque de données.</p>
  <li>
<details close>
<summary><strong>Validation de la nouvelle banque de données</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/1bfa2481-5c78-4db1-a3d0-6589226995f3">
</details>
  </li>
</ul>


<ul>
<p>Il est maintenant temps de créer la première machine virtuelle. Pour faire cela, il suffit de se rendre dans l'interface principale, puis aller dans "Machines Virtuelles" et sélectionner "Créer/enregistrer une machine virtuelle.</p>
  <li>
<details close>
<summary><strong></strong>Création d'une machine virtuelle</summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/55318e58-310a-4c47-846d-42643105aed8">
</details>
  </li>
</ul>

<ul>
<p>Maintenant, il faut choisir le type de système d'exploitation qui sera installé de même que son nom et sa compatibilité avec d'autres versions de ESXI.</p>
  <li>
<details close>
<summary><strong>Type de système sur la machine virtuelle</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/7e634ff0-2a10-48d0-b767-b93faebcf49c">
</details>
  </li>
</ul>


<ul>
<p>Juste après, il faut choisir où seront placés les fichiers de la machine virtuelle. Ceux-ci seront mis sur le disque partionné créé aux étapes précédentes.</p>
  <li>
<details close>
<summary><strong>Emplacements des fichiers de la machine virtuelle</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/ec60ba01-d875-4daa-b2c1-3baf89d37720">
</details>
  </li>
</ul>


<ul>
<p>L'avant dernière étape consiste à configurer les composants physiques émulés de la machine virtuelle comme le nombre de processeurs, la quantité de RAM...et surtout placer le fichier "iso" qui contient le système à installer sur la machine virtuelle.</p>
  <li>
<details close>
<summary><strong>Configuration des composants physiques de la machine virtuelle</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/b2f6a160-11d2-4050-80d5-fd289b7738ae">
</details>
  </li>
</ul>

<ul>
  <li>
<details close>
<summary><strong>Choix du fichier "iso"</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/41567f02-ef2f-42de-870e-9e147a6fedf2">
</details>
  </li>
</ul>

<ul>
<p>Comme pour la création de la banque de données, la dernière étape consiste à vérifier l'ensemble de la configuration des étapes précédentes et cliquer sur "Terminer".</p>
  <li>
<details close>
<summary><strong>Dernière étape de la création d'une machine virtuelle</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/181f82a1-0f3f-4f42-94a1-60d4e8f27930">
</details>
  </li>
</ul>



<ul>
<p>Pour commencer l'installation du système, il faut démarrer la machine virtuelle.</p>
  <li>
<details close>
<summary><strong>Démarrage de la machine virtuelle</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/407ab0ae-e0d8-4de5-8328-6c3898f15c82">
</details>
  </li>
</ul>

<ul>
<p>Lors du démarrage de la machine virtuelle sans système installé, le fichier "iso" est lancé pour commencer l'installation du système (ici un système Windows Server. Il vous est demandé de choisir votre langue ainsi que votre fuseau horaire et votre clavier.</p>
  <li>
<details close>
<summary><strong>Première étape d'installation d'un système Windows Server</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/9e55ee11-69d0-47be-b296-0b33bbb1aecd">
</details>
  </li>
</ul>


<ul>
<p>Ensuite, il suffit de cliquer sur "Install now" pour commencer le processus d'installation du système.</p>
  <li>
<details close>
<summary><strong>Début de l'installation du système</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/594f5f99-d667-44ab-8287-deab873613f5">
</details>
  </li>
</ul>

<ul>
<p>Après cela, une fenêtre qui contient les différents systèmes à installer s'ouvre. Ici, il faut choisir "Standard Evaluation (Destkop Experience)" afin d'avoir une interface graphique facilement administrable</p>
  <li>
<details close>
<summary><strong>Choix du système</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/e87f9da1-ad85-4d27-a69b-b2dd977582ad">
</details>
  </li>
</ul>


<ul>
<p>Accepter la license microsoft sans la lire bien sûr. Qui lit ça ?</p>
  <li>
<details close>
<summary><strong>License microsoft</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/fabcdef5-ba24-4990-8b42-a1c570800040">
</details>
  </li>
</ul>

<ul>
<p>La prochaine étape consiste à choisir le type d'installation du système. Vu qu'aucun système n'a été installé précédemment, il faut choisir la première proposition.</p>
  <li>
<details close>
<summary><strong>Type d'installation</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/38507e08-f242-4fc8-ba6e-15df910b8782">
</details>
  </li>
</ul>

<ul>
<p>Ensuite, il faut choisir sur quel disque le système sera installé. Ici, il n'y a qu'un disque qui a été créé lors des étapes précédentes lors de la création de la machine virtuelle.</p>
  <li>
<details close>
<summary><strong>Disque du système</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/0f29d33f-ad3d-46b5-a659-3ea4c384a554">
</details>
  </li>
</ul>

<ul>
<p>L'installation du système commence à cette étape.</p>
  <li>
<details close>
<summary><strong>Installation du système</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/2280120f-6844-441c-ac74-9123928aa188">
</details>
  </li>
</ul>

<ul>
<p>Quand le système est installé, vous pourrez enfin vous connecter.</p>
  <li>
<details close>
<summary><strong>Page de connexion Windows</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/9f5e0d6c-8f75-4706-83cb-8c6b4da8bfd7">
</details>
  </li>
</ul>



<ul>
<p>La première chose à faire quand le système est lancé est d'installer les pilotes VMWares afin d'assurer une compatibilité et une prise en charge maximum du système d'exploitation client.</p>
  <li>
<details close>
<summary><strong>Installation des pilotes VMWares</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/8b4bcab4-d44d-493d-8f2c-ca687c54823c">
</details>
  </li>
</ul>


<ul>
  <li>
<details close>
<summary><strong>Installation des pilotes VMWares</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/ea3820bc-05ad-4c2c-916c-c9de8e77df16">
</details>
  </li>
</ul>


<ul>
  <li>
<details close>
<summary><strong>Installation des pilotes VMWares</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/e57eb131-e71c-4064-82d9-a48932377f6a">
</details>
  </li>
</ul>


<ul>
<p>Après l'installation des pilotes, un redémarrage est nécessaire.</p>
  <li>
<details close>
<summary><strong>Fin de l'installation des pilotes</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/8dad83ec-8b54-46e9-befe-5531be96f5c9">
</details>
  </li>
</ul>


<ul>
<p>Après le démarrage et la connexion au système, il faut aller configurer le réseau sur le système. Pour cela, il faut aller dans "Panneau de configuration", puis "Réseau et Internet", puis "Centre réseau et partage", puis "Modifier les paramètres de la carte". Normalement il existe qu'un seul adaptateur sur le système. Il faut faire un click droit puis aller dans propriéré sur l'adaptateur. Une fois fait, il suffit d'aller dans "Internet Protocol Version 4" et choisir "Propriétés". Ici, vu que le DNS est lui-même, on peut mettre une IP de loopback.</p>
  <li>
<details close>
<summary><strong>Changement d'IP</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/5c605bfc-170f-47d3-942e-b5530e67bf11">
</details>
  </li>
</ul>


<ul>
<p>Ici, c'est un système qui a besoin de plusieurs rôles comme serveur DNS , DHCP et Active Directory. Il faut aller dans l'application "Server Manager" qui s'ouvre automatiquement au démarrage du système. Aller dans "Manage" puis "Add Roles and Features".</p>
  <li>
<details close>
<summary><strong>Début du processus d'ajout de rôles</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/e5afc832-ee51-47ba-adf7-86a9b68ebef0">
</details>
  </li>
</ul>


<ul>
<p>Choisir le type d'installation "Role-based or feature-based installation".</p>
  <li>
<details close>
<summary><strong>Type d'installation</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/0013c00a-9ea4-46b7-9fc2-9d24184dfb99">
</details>
  </li>
</ul>

<ul>
<p>Choisir le serveur où seront installés les rôles énoncés précédemment. Ici c'est le nom et l'ip du serveur local.</p>
  <li>
<details close>
<summary><strong>Choix du serveur où les rôles seront installés</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/3cf3d7a0-59f1-429e-860a-a55d8ab675bb">
</details>
  </li>
</ul>


<ul>
<p>L'étape la plus importante est maintenant. Il faut sélectionner "DNS Server", "DHCP Server" et "Active Directory Domain Services" qui sont les rôles énoncés précédemment.</p>
  <li>
<details close>
<summary><strong>Choix des rôles</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/51f3f86f-b2c0-46bf-a432-1c6e86467ac3">
</details>
  </li>
</ul>


<ul>
  <li>
<details close>
<summary><strong>Choix des rôles</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/da8d6a86-29bd-4ea6-a9d4-aa64ef820d74">
</details>
  </li>
</ul>

<ul>
<p>Maintenant, la confirmation de l'installation des rôles commence.</p>
  <li>
<details close>
<summary><strong>Début de configuration du rôle "Active Directory"</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/f5bdbf59-8cf3-4114-9df5-96e7f2c4ca4d">
</details>
  </li>
</ul>

<ul>
  <li>
<details close>
<summary><strong>Début de configuration du rôle "DNS Server"</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/b893f052-2255-4b6f-b93c-99eea2321830">
</details>
  </li>
</ul>


<ul>
  <li>
<details close>
<summary><strong>Début de configuration du rôle "DHCP Server"</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/e1df12e3-a567-4fe8-9eaa-e9b59cf96cad">
</details>
  </li>
</ul>

<ul>
  <li>
<details close>
<summary><strong>Confirmation des rôles du serveur</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/7c9e2adb-7063-4b8a-9f6d-e8ee226b9858">
</details>
  </li>
</ul>


<ul>
  <li>
<details close>
<summary><strong>Installation des rôles</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/768ef196-ee70-42a7-81f5-cd61c75c7d66">
</details>
  </li>
</ul>

<ul>
  <li>
<details close>
<summary><strong>Installation des rôles</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/4907b8c7-1713-40a8-ab1a-9cfc617ee20f">
</details>
  </li>
</ul>


<ul>
<p>Maintenant, le début de la configuration du rôle "Active Directory" commence. Il faut mettre le nom de domaine principal qui sera utilisé au sein de l'Active Directory.</p>
  <li>
<details close>
<summary><strong>Création de la fôret</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/24512cdc-c774-44b6-8ef9-408ad5547dde">
</details>
  </li>
</ul>

<ul>
<p></p>
  <li>
<details close>
<summary><strong>DC</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/8226bb8b-88ff-4867-a60a-5bea6952f921">
</details>
  </li>
</ul>

<ul>
<p></p>
  <li>
<details close>
<summary><strong>DNS</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/d63e55a1-1794-4cbd-9bea-ad664d6de380">
</details>
  </li>
</ul>


<ul>
  <li>
<details close>
<summary><strong>NetBIOS</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/74b0341f-b984-42a8-a7f1-3ac7b021c9e4">
</details>
  </li>
</ul>


<ul>
  <li>
<details close>
<summary><strong>**</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/c545783e-d986-4e84-b9aa-86983029178e">
</details>
  </li>
</ul>


<ul>
  <li>
<details close>
<summary><strong>**</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/b05c9c7d-b731-484c-8d80-6ab0b4dd537c">
</details>
  </li>
</ul>

<ul>
  <li>
<details close>
<summary><strong>**</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/7a969ccd-63e6-485c-8957-1722446ab49a">
</details>
  </li>
</ul>


<ul>
  <li>
<details close>
<summary><strong>Chemins d'accès</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/67d3b553-95bb-42d6-94f8-cd590c010ca9">
</details>
  </li>
</ul>

<ul>
  <li>
<details close>
<summary><strong>Revue des options choisies</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/d61bf43a-97a8-4da5-a9dc-a2d81a7d388c">
</details>
  </li>
</ul>


<ul>
  <li>
<details close>
<summary><strong>**</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/0fb9a190-d6e5-4131-abe5-5b99cd604241">
</details>
  </li>
</ul>

<ul>
  <li>
<details close>
<summary><strong>**</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/ae151c98-c437-4658-a867-f07bc54d7953">
</details>
  </li>
</ul>

<ul>
  <li>
<details close>
<summary><strong>**</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/192cc6f8-89e3-4b24-852c-de98f336dac5">
</details>
  </li>
</ul>

<ul>
  <li>
<details close>
<summary><strong>**</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/6cadc3cc-cc5d-456a-89ce-ffff36d33dce">
</details>
  </li>
</ul>


# Labo 3 : vCenter clusters et iSCSi
