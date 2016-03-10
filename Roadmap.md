# ROADMAP
Suite à notre réunion de ce jour, voici la roadmap de ce premier sprint et les différents éléments à me fournir.

## Adaptations techniques :

- Validation de la procédure d'installation en développement
- Validation de la procédure d'installation en production => tu pourras alors réaliser le déploiement initial
- Figer les dépendances Python du projet

## Adaptations graphiques :

- Cacher la sélection français/anglais
- Cacher les liens vers Github et Facebook
- Modifier le lien twitter vers le compte de l’Accoord

>Merci de me fournir: **TODO**
>  - Logo / entête souhaité
>  - Image favicon.ico
>  - Les modifications de couleur souhaitées
>  - Les textes à modifier par page (Accueil, Proposer un événement, Fils RSS et iCal, À propos, Statistiques)
>  - L'adresse email pour le lien Contact

## Adaptations fonctionnelles :

- Les "Régions" correspondent aux « Équipements"
- Lors de l'ajout d'un événement, seule la ville Nantes sera proposée
- Ajout d'une page d'accueil qui permet de sélectionner un équipement afin d’être redirigé vers son calendrier
- Page d’ajout d’un événement : protéger ce formulaire (accès via un compte utilisateur) et supprimer le captcha

> Question : Il semble que l’application essaye de twitter automatiquement tous les ajouts d’événements. Souhaites-tu conserver cette fonctionnalité ? Si non il faut la désactiver.

## Si le budget du premier sprint nous le permet :
  - Ajout de la notion de quartier associé à un équipement
  - Pouvoir sélectionner et afficher tous les événements d'un quartier depuis la page d'accueil
  - Le calendrier possédera alors deux filtres : par quartier et par équipement

>Merci de me fournir: **TODO**
>  - Liste des quartiers
>  - Liste des équipements (avec référence vers le quartier)

## Problématiques abordées :

- La version de Django est assez vieille (1.6.5)
- Aucun test unitaire ou fonctionnel => pas de garantie sur le bon fonctionnement
- Dépendances non fixées
- Des issues non corrigées sur le dépôt d'origine
