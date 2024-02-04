# Login

Pour pouvoir utiliser l'extension (voir [ici](Tester-l'extension) pour l'installation), il faut être identifié avec son compte **hellotipi** et se rendre sur une page du tipi dont on veut sauvegarder des données.

# Téléchargements

Nous allons télécharger différentes sections du site. Tout sera dans le répertoire de téléchargement du navigateur, dans un sous répertoire "hellotipi".

**Important** : laisser la fenêtre de l'extension ouverte jusqu'à la fin des téléchargements.

<img width="725" alt="Screenshot 2024-02-03 at 18 12 34" src="https://github.com/jcfrog/tipibackup/assets/368367/5e4a53b9-3b38-4c2c-b7c0-090131ff247d">


Chaque tipi aura son sous répertoire.

<img width="240" src="https://github.com/jcfrog/tipibackup/assets/368367/4babb899-d7ea-4f8a-884f-4d7d012e9dc9">

Les données enregistrées sont brutes. Au départ on pensait surtout aux images et aux documents. Au final on enregistre aussi les commentaires, les informations techniques des photos, ... tout cela est enregistré au format html et nécessiterait dans un monde idéal une visionneuse dédiée pour une meilleure lisibilité.

Mais au moins on a les données :) 

Chaque section a son sous répertoire.  

<img width="240" src="https://github.com/jcfrog/tipibackup/assets/368367/96355044-33b1-4bd7-b1c0-e3161e7ad2d2">

## Messages

Sous répertoire : **discussions**

Un fichier html est enregistré pour chaque page de la section "Messages" du site.

Attention : ces pages contiennent également les **messages privés** de la personne qui télécharge.

<img width="270" src="https://github.com/jcfrog/tipibackup/assets/368367/d0d57f76-97fd-4152-8635-3dcbf15741a0">

## Nouvelles 

Sous répertoire : **news**

<img width="293" alt="Screenshot 2024-02-04 at 09 18 50" src="https://github.com/jcfrog/tipibackup/assets/368367/61ef85aa-2602-412d-b63d-c021cca40ae0">

Un fichier html est enregistré pour chaque nouvelle du site. Tout ne s'affichera pas forcément bien dans un contexte hors site.

## Albums

Sous répertoire : **albums**

Tous les albums sont listés dans la section "Albums photo" de l'extension. Chaque album peut être téléchargé séparément grace à un bouton de téléchargement (petite flèche verte devant le nom de l'album).

Pensez à choisir l'option qui vous convient pour la définition des photos. 

<img width="451" src="https://github.com/jcfrog/tipibackup/assets/368367/7a9d68c2-bc0e-4f06-9e3e-bc5b155c9ccd">

Chaque album est enregistré dans un sous répertoire.

Dans chaque album on a jusqu'à 4 sous répertoires:

* BD (Basse définition)
* HD (Haute définition)
* html (commentaires de la photos)
* videos

Si une photo s'appelle 585475.jpg, les discussions pour cette photo seront dans html/585475.html

![Screenshot 2024-02-04 at 09 59 34](https://github.com/jcfrog/tipibackup/assets/368367/68106673-9426-4b28-99f1-663ef2a58828)

## Docs

Sous répertoire : **docs**

Les documents sont enregistrés sous leur format original, un fichier texte du même non avec l'extension **.txt** est créé pour les détails du documents.

<img width="234" src="https://github.com/jcfrog/tipibackup/assets/368367/18670821-c949-404e-b21f-e0e8fbeb7713">

## Annuaire

Sous répertoire : **docs**

La page annuaire est enregistrée au format html.

<img width="201" src="https://github.com/jcfrog/tipibackup/assets/368367/23d0cf39-fe29-4443-be4a-def1a50b78a1">

