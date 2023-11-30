## Gestion de l’AD avec la console ADUC

Dans le Server Manager du serveur Windows, depuis le menu “Tools” qui se situe en haut a droite, on ouvre la
console “Active Directory Users and Computer". Cela nous permettra de gérer les objets de l'AD.
<details close>
<summary> Image </summary>
<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/a0ab5cb3-42f7-4a93-8efa-752cca4d96ca">
</details>

Ensuite créons nos trois Organizational Units qui sera plus pratique a l'avenir pour leurs structures hièrarchiques
<ul>
  <li>
<details close>
<summary><strong>Création des OU (Organizational Units)</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/89c72708-f540-46a3-afe5-d969ccd1a11d">
<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/d5c80c32-43a1-4657-b159-c182df854397">
</details>
  </li>
</ul>
Par après dans l'OU "Utilisateurs", il faudra créer un nouvel utilisateur vous représentant et un nouveau groupe "étudiants" dans "Groupes".

<ul>
  <li>
<details close>
<br>
<summary><strong>Création de l'utilisateur</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/fa3a4fae-1101-459b-9df7-b636f7b42c20">
</details>
  </li>
</ul> 

<ul>
  <li>
<details close>
<summary><strong>Assignation l'utilisateur au groupe</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/63ea149a-71e6-48a9-a7a1-4c0280766d0d">
</details>
  </li>
</ul>

Maintenant, on va ajouter un ordinateur dans le domaine pour se faire Il faudra aller dans les propriétés de l'ordinateur cible et y changer son nom et l'inclure dans le domaine. Par la même occasion on lui donnera un nom.
Ensuite on redémarre pour que les changements soient pris en compte. Ceci nous permettra d'apercevoir le nouvel ordinateur en question. Plus qu'a le déplacer en cliquant dessus, choisir l'option "Move" et de sélectionner l'OU "Ordinateurs" que nous avons créé auparavant.

Une fois que tout ça est fait, on va vérifier si on arrive a se connecter a notre session administrator sur l'ordinateur en question 

 <ul>
  <li>
<details close>
<summary><strong>Vérification de la connexion</strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/5aa34eb8-4c04-466a-87cd-772a8eaa15cb">
<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/650a082b-3902-4772-8323-ebcf0d680a88">
</details>
  </li>

</ul>

## Gestion de domaine

On va s'aider des GPO pour mettre en place une stratégie unifiée pour les paramètres NTP et
pour une politique de complexité de mots de passe

<ul>
  <li>
<details close>
<summary><strong>Ouverture du GPO </strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/0caa889c-4bc9-4b9a-9a39-f6d7201d34c3">
</details>
On effectue la commande afin d'ouvrir Group Policy Management
  </li>
<li>
<details close>
<summary><strong>Création du GPO </strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/0020957e-5b25-442b-a12c-a41068adecfb">
<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/19da2d0c-a7cb-466d-be5f-36ebdb0e7434">

</details>
On va créer une nouvelle GPO pour les paramètres NTP
  </li>

  <li>
<details close>
<summary><strong>Activation du NTP client </strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/eb48ca90-05d5-41e4-93a9-c9dbe0b4cd20">
</details>
Cela permettra après de le configurer via "Configure Windows NTP client"
  </li>

  <li>
<details close>
<summary><strong>Configuration du NTP client </strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/8727f384-b537-49c7-94bd-5f2dac1d16f7">
</details>
Cela permettra de configurer le Windows NTP client
  </li>
</ul>

Par la même occasion, on créer une autre GPO qui part du même principe que les étapes précédentes qu'on nommera Password Settings mais on fera une modification au niveau de la politique de mots de passes pour une meilleure sécurité.

<ul>
  <li>
<details close>
<summary><strong>Modification de la Paswword policy </strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/1ad7b0cc-8b9b-45f5-b680-ed9755fbcead">
</details>
C'est ici qu'on modifie la complexité des mots de passe
  </li>
  <li>
<details close>
<summary><strong>Vérification de l'installation </strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/95b754d1-a415-4a43-965f-45a8f299190a">
<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/b674ec30-dc62-43d9-bce1-be3d6647d246">
</details>
On vérifie si les GPO ont bien été crées et sont mis à jour
  </li>
</ul>


## Automatisation

Pour faciliter les opérations de gestion des utilisateurs liées à l’Active Directory, on va
écrire et mettre en œuvre des scripts permettant d’automatiser une série de tâches
d’administration système. 
Dans notre cas, on utilisera du PowerShell qui est un langage spécifique a Windows afin d'écrire nos scripts

<ul>
<li>
<details close>
<summary> Script en PowerShell </summary>
 <img src="https://github.com/TomJcb11/Admin-III/assets/114305455/852f0b99-4eb0-4ce8-8f75-ea5ee92abc1a">

</details>
Ce script permet de gérer tout ce qui est utilisateur
</li>

</ul>

Evidemment après avoir réalisés nos scripts, on créera une tâche automatisée sur le serveur pour que le
script de création des utilisateurs tourne automatiquement toutes les heures. Ce script devra
automatiquement récupérer le CSV à un emplacement défini et créer les
utilisateurs définis par ce CSV.

Pour ce faire, on va ouvrir Task Scheduler pour permettre aux tâches de fonctionner
<ul>
 <li>
<details close>
<summary><strong>Ouverture du Task Scheduler </strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/77e5de22-af97-4527-afb6-ea882bedb518">
</details>
On effectue cette commande afin d'ouvrir le planificateur de tâches

  </li>

 <li>
<details close>
<summary><strong>Création d'une nouvelle tâche </strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/f121394c-15aa-4160-9409-42eb2cb3a7ec">
<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/1eb7b2ce-850c-4648-b1d1-bce4c5ed41b1">
</details>
Ici on va créer la tâche qui permet de lancer notre script automatiquement

  </li>
 <li>
<details close>
<summary><strong>Assignation du script a la tâche </strong></summary>
<br>
<img src="https://github.com/TomJcb11/Admin-III/assets/114305455/391a790a-25ce-4ed4-9fab-faa8174779df">
</details>
On précise le chemin de notre script dans l'onglet "Actions" pour que notre script soit bien exécuter lors de la tâche
  </li>



</ul>