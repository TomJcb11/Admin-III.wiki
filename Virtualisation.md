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
  <li>
<details close>
<summary><strong>Changement subnet</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/0db878b1-36e9-46c7-8136-96940d7843c8">
</details>
  </li>
</ul>

<ul>
  <li>
<details close>
<summary><strong>Changement IP</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/71380301/4cdefee1-739c-495e-aa4a-766a9265219a">
</details>
  </li>
</ul>

# Labo 3 : vCenter clusters et iSCSi
