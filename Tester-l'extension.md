Tipibackup est une extension pour Firefox. Il faut donc installer [Firefox](https://www.mozilla.org/fr/firefox/new/) si ce n'est déjà fait.

Comme elle n'est pas une extension officielle disponible chez Mozilla, il faut pour l'instant télécharger le code et le charger dans votre Firefox comme une extension "locale".

# Télécharger l'extension 

Le code est disponible sur [ce dépôt](https://github.com/jcfrog/tipibackup).

<img width="700" alt="code" src="https://github.com/jcfrog/tipibackup/assets/368367/b7dfc441-cb8d-4fe3-b447-b13e98611178">

Une fois le code téléchargé et dézippé à l'endroit de votre choix, vous devriez avoir un répertoire qui ressemble à ça:

<img width="228" alt="repertoire tipibackup" src="https://github.com/jcfrog/tipibackup/assets/368367/d84e9ae4-fe96-4c5b-90fb-bb5b992ca584">

Repérez bien le fichier _manifest.json_, c'est lui qu'on va être amené à charger.

# Charger l'extension dans Firefox

Rendez vous sur la page de gestion des extensions et thèmes. Le plus simple pour cela est d'utiliser l'icône puzzle de votre barre d'outils.

<img width="410" alt="Screenshot 2024-01-25 at 08 52 53" src="https://github.com/jcfrog/tipibackup/assets/368367/8c6258be-20b2-4652-a779-bb557eb02a16">

Ensuite choisir "Debug add-ons"

<img width="700" alt="debug" src="https://github.com/jcfrog/tipibackup/assets/368367/c48aa933-9be7-467c-9a97-8490cb84f338">

Tip geek : pour un accès direct à cette page, copier cette adresse dans votre barre d'adresse puis validez : about:debugging#/runtime/this-firefox

Enfin charger le fichier _manifest.json_ depuis le répertoire où vous avez mis le code à l'aide du bouton "Load Temporary Add-on..."

<img width="700" alt="load addon" src="https://github.com/jcfrog/tipibackup/assets/368367/c90e88e1-4060-4857-92fc-55b7cef9d7e9">

L'extension est installée mais pour que le bouton soit accessible sur la barre d'outils il faut encore faire une petite manip.

<img width="415" alt="pin" src="https://github.com/jcfrog/tipibackup/assets/368367/80860128-5cfc-4abf-acda-7bd1f2710aa7">





 


