## File Sharing

Après avoir créé l'active directory, nous passons maintenant a l'automatisation de celui-ci. Tout d'abord, nous allons nous occuper du **file sharing** pour ensuite se diriger vers les exécutions automatique des différents scripts. 

<ul>
  <li>
<details close>
<summary><strong>Création du groupe de sécurite HR</strong></summary>
<br>
<img src='https://github.com/TomJcb11/Admin-III/assets/114305455/55878b6a-1f28-47a8-ba4f-ae2681aa37e3'>

</details>
Nous créons un groupe de sécurité que nous appelons 'HR'
  </li>

  <li>
<details close>
<summary><strong>Création d'un utilisateur Test "HR-Test"</strong></summary>
<br>

<img src='https://github.com/TomJcb11/Admin-III/assets/114305455/91bfb055-25ee-4df3-8028-e152bbf103b8'>
<img src='https://github.com/TomJcb11/Admin-III/assets/114305455/457e74a1-084b-4a99-b7f8-332432920e91'>

</details>
Par après, nous créons un utilisateur test ainsi qu'un mot de passe pour celui-ci
  </li>

  <li>
<details close>

<summary><strong>Placer un utilisateur dans le groupe de sécurité</strong></summary>
<br>

<img src='https://github.com/TomJcb11/Admin-III/assets/114305455/118d3de6-f536-4998-ac7c-2c2acdbefccc'>

<img src='https://github.com/TomJcb11/Admin-III/assets/114305455/4f3dd85e-5d9f-47b8-8105-b11194e6c4bc'>

</details>
Une fois l'utilisateur créé, nous le mettons dans le groupe de sécurité préalablement créé
</li>
</ul>
Ensuite, il nous faut configurer notre Active directory pour avoir un dossier partagé dont tous les utilisateurs du groupe HR peuvent y modifier le contenu
<ul>
  <li>
<details close>
<summary><strong>Création du dossier partagé "HR_Content" </strong></summary>
<br>

<img src='https://github.com/TomJcb11/Admin-III/assets/114305455/4f6f9489-cb31-4b61-88ea-1d680a28b0a3'>

<img src='https://github.com/TomJcb11/Admin-III/assets/114305455/9763a4b4-7496-4560-b422-4b59ebb5fd1c'>

</details>
Nous créons le dossier partagé "HR_Content" et en allant dans les propriétés du dossier, nous choisissons les personnes ayant accès au partage qui dans notre cas concerne le groupe HR 
  </li>
 <li>
<details close>
<summary><strong>Confirmation du dossier partagé</strong></summary>
<br>
<img src='https://github.com/TomJcb11/Admin-III/assets/114305455/2b455b71-ea3b-4a1f-890d-c5bf300d31be'>
</details>
Nous témoignons bien que le dossier est partagé avec le groupe HR
  </li>

</ul>
Après avoir créé le dossier partagé, nous allons donner les permissions que le groupe HR peut effectuer

<ul>
<li>
<details close>
<summary><strong>Permission sur le dossier partagé</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/48328678-eb6c-4528-af94-37acceeb1fc0">
<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/d5bbfae9-ccf7-4f4a-8a22-e514608bd7b2">
<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/2efa3941-e83a-46e6-819e-d36ec0006a03">
</details>
Nous donnons les différentes permissions au groupe HR qu'on peut choisir entre accepter et refuser


</ul>

Passons maintenant a la création de deux fichiers csv : création.csv et suppression.csv qui va nous permettre d'exécuter nos scripts plus tard 

<ul>

 <li>
<details close>
<summary><strong>Création des deux fichiers</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/60a12516-3351-43e4-b4cc-1e39ec59cc8b">

</details>

  </li>
 <li>
<details close>
<summary><strong>Visualisation du format des fichiers csv</strong></summary>
<br>


Si vous souhaitez inclure le contenu du fichier CSV dans un document Markdown, vous pouvez le faire en utilisant une syntaxe de bloc de code. Voici comment vous pouvez le faire :

```csv
Nom,Prénom,Email,Téléphone,Date de naissance,Adresse,Ville,Code postal,Pays
Dupont,Jean,j.dupont@email.com,123456789,01/01/1980,123 Rue de la Liberté,Paris,75001,France
Martin,Marie,m.martin@email.com,987654321,15/05/1995,456 Avenue des Roses,Lyon,69000,France
Smith,John,j.smith@email.com,5551234567,10/12/1988,789 Main Street,New York,10001,USA
```
</details>
On peut voir le format des deux fichiers csv qui nous permet soit de créer ou alors supprimer
  </li>

</ul>
Nous passons ensuite a la création d'une nouvelle GPO (Group Policy Object) qui crée automatiquement un disque réseau U: associé a notre dossier partagé HR_Content
<ul>
 <li>
<details close>
<summary><strong>Création de la GPO</strong></summary>
<br>
<img src='https://github.com/TomJcb11/Admin-III/assets/114305455/ba0570df-3a04-435d-a09b-ea4663a35f94'>

</details>
Nous créons la GPO qu'on nomme HR_Policy
  </li>
 <li>
<details close>
<summary><strong>Association d'un nouveau disque U a notre dossier partagé </strong></summary>
<br>
<img src='https://github.com/TomJcb11/Admin-III/assets/114305455/d7f1451f-b54e-49f8-aa0c-7bf36154f18a'>

<img src='https://github.com/TomJcb11/Admin-III/assets/114305455/7359e5f0-6f34-4526-85a3-9ceb24cf74f1'>


</details>
Nous créons un nouveau disque qu'on nomme HR_Disk et qu'on associe a notre dossier partagé avec comme action sélectionné en mode "Update" 
  </li>

 <li>
<details close>
<summary><strong>Association de notre groupe de sécurité HR a notre GPO HR_Policy</strong></summary>
<br>

<img src='https://github.com/TomJcb11/Admin-III/assets/114305455/de545636-6746-4510-a9d4-5995604ad640'>
<img src='https://github.com/TomJcb11/Admin-III/assets/114305455/f2c744cd-7362-4713-ab70-1b960b555331'>
</details>
Nous associons notre groupe de sécurité HR a la GPO
  </li>
</ul>

## Exécution automatique du script
Maintenant que les membres de l’équipe HR sont capables d’accéder aux fichiers
creation.csv et suppression.csv et d’en modifier le contenu, donc nous allons paramétrer notre Active Directory pour lancer les script de création et de suppression 

<ul>
 <li>
<details close>
<summary><strong>Création de notre tâche HR_Content_Task </strong></summary>
<br>


<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/a0738db4-38fe-4549-9f0b-df19fb6e2d4f">

</details>
Nous créons la tache qui va nous permettre de lancer nos différents scripts
  </li>
 <li>
<details close>
<summary><strong>Ajout du trigger a notre tâche </strong></summary>
<br>

<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/37ef775c-6d99-45fd-b6fb-2b5ec77e964c">

</details>
Nous ajoutons le trigger qui nous permets de relancer la tâche automatiquement toutes les heures sur base du contenu
des fichiers présents dans le dossier partagé
  </li>
 <li>
<details close>
<summary><strong>Visualisation de notre tâche dans le Task Scheduler </strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/3fdffbd0-4d6b-409f-86df-ec88a5d87afc">

</details>
On voit bien que notre tâche a bien été créé et qu'elle est prête à être exécuter grâce au status "ready"
  </li>
</ul>

