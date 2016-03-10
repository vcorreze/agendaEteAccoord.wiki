# ROADMAP
Suite à notre réunion de ce jour, voici la roadmap de ce premier sprint et les différents éléments à me fournir.

## Adaptations techniques :

- [OK] Revue des settings de base
- [OK] Figer les dépendances Python du projet
- [OK] Ne pas twitter les événements si le module est désactivé
- [OK] Pouvoir désactiver le captcha du formulaire d'événément (désactivé par défaut)
- [OK] Validation de la procédure d'installation en développement
- [OK] Validation de la procédure d'installation en production
- [OK] Plein de mentions à corriger dans le code : www.agendadulibre.qc.ca, @agendadulibre.qc.ca, L'Agenda du libre du Québec, *Québec*, ...

## Adaptations graphiques :

- [OK] Cacher la sélection français/anglais
- [OK] Cacher les liens vers Github et Facebook
- [OK] Modifier le lien twitter vers le compte de l’Accoord
- Adapter le logo, le favicon, l'entête, les couleurs, les textes des différentes pages

>Merci de me fournir: **TODO**
>  - Logo / entête souhaité
>  - Image favicon.ico
>  - Les modifications de couleur souhaitées
>  - Les textes à modifier par page : 
>    - Accueil : http://agendadulibre.qc.ca
>    - Proposer un événement : http://agendadulibre.qc.ca/event/new/
>    - Fils RSS : http://agendadulibre.qc.ca/event/feeds/
>    - À propos : http://agendadulibre.qc.ca/about/
>    - Statistiques : http://agendadulibre.qc.ca/event/stats/
>    - Aide pour l'ajout d'un événement : http://agendadulibre.qc.ca/event/help/
>    - Confirmation de l'ajout d'un événement : http://agendadulibre.qc.ca/event/help/
>  - L'adresse email pour le lien Contact
>  - Un code Google si suivi des statistiques souhaités (actuellement intégré ainsi : <meta name="google-site-verification" content="rz4d48R0H-Yiap5gO405faHZiTN-MiLNkkmlbhjsNSY" />)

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

## Problématiques abordées et adaptations futures à envisager :

- Supprimer toutes les utilisations d'urls "en dur" et utiliser des settings globaux (www.agendadulibre.qc.ca, @agendadulibre.qc.ca, L'Agenda du libre du Québec, *Québec*, ...) => cf. leurs équivalents renommés en dur.
  Ceci est obligatoire si on souhaite avoir plusieurs instances, et/ou pouvoir modifier l'adresse du site.
- Migration vers une version plus récente de Django (actuellement 1.6.5)
- Aucun test unitaire ou fonctionnel => pas de garantie sur le bon fonctionnement
- Des issues non corrigées sur le dépôt d'origine