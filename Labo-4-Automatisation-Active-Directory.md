# File Sharing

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
Nous créons deux fichiers respectivement nommés création.csv et suppression.csv que nous plaçons ensuite dans le dossier partagé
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
<summary><strong>Association d'un nouveau disque U a notre GPO </strong></summary>
<br>
<img src='https://github.com/TomJcb11/Admin-III/assets/114305455/d7f1451f-b54e-49f8-aa0c-7bf36154f18a'>

<img src='https://github.com/TomJcb11/Admin-III/assets/114305455/7359e5f0-6f34-4526-85a3-9ceb24cf74f1'>


</details>
Nous créons un nouveau disque qu'on nomme HR_Disk et que o
  </li>



<img src='https://github.com/TomJcb11/Admin-III/assets/114305455/de545636-6746-4510-a9d4-5995604ad640'>
<img src='https://github.com/TomJcb11/Admin-III/assets/114305455/f2c744cd-7362-4713-ab70-1b960b555331'>
</ul>

