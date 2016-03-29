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
- [OK] Il semble que l’application essaye de twitter automatiquement tous les ajouts d’événements => corrigé, les tweets ne sont pas envoyés si la fonctionnalité n'est pas activée

## Adaptations graphiques :

- [OK] Cacher la sélection français/anglais
- [OK] Cacher les liens vers Github et Facebook
- [OK] Modifier le lien twitter vers le compte de l’Accoord
- [OK] Modifier les textes des différentes pages
- [OK] Adapter le logo, le favicon, l'entête, les couleurs

>Merci de me fournir: [DONE]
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
>  - Un code Google si le suivi des statistiques est souhaité (actuellement intégré via la balise meta google-site-verification)

## Adaptations fonctionnelles :

On considère :

- Region = Quartier (id + nom + un nouveau champ modérateur) 
- City = Équipement (nom, quartier, latitude, longitude + un nouveau champ adresse) 

Fonctionnalités : 

- [OK] À l’arrivée sur la page d’accueil on me demande de sélectionner un quartier.
  S’affiche alors le calendrier du quartier avec la possibilité de filtrer les
  événements sur un équipement particulier. Je peux revenir à la page d’accueil
  pour sélectionner un quartier différent.

- [OK] Lorsqu’un nouvel événement est ajouté, l’email de modération est envoyé uniquement
  au modérateur du quartier correspondant (auparavant c'était envoyé à tous les utilisateurs).

- [OK] Une nouvelle page permet à un utilisateur de modérer ses événements, c’est à dire
  ceux des quartiers dont il est le modérateur.

- [OK] Les actions de modération sur la page d'un événement sont à présent réservées au
  modérateur du quartier concerné.

- [OK] Une nouvelle action "Modifier" est disponible pour le modérateur lors de
  la consultation d'un événement (il n'est plus obligatoire de passer par l'interface d'administration).

- [OK] Une nouvelle action "Supprimer" est disponible pour le modérateur lors de
  la consultation d'un événement (il n'est plus obligatoire de passer par l'interface d'administration).

- [OK] La page d'ajout d'un événement est à présent privé, il faut se connecter pour y accéder.

- [OK] La procédure d'installation indique une commande permettant d'importer les quartiers et équipements (
  utilisation du fichier fournit convertit au format CSV et sans la première colonne ID_LIEU).

>Merci de me fournir: [Done]
>  - Liste des quartiers
>  - Liste des équipements (avec référence vers le quartier)

## Problématiques abordées et adaptations futures à envisager :

- Supprimer toutes les utilisations d'urls "en dur" et utiliser des settings globaux (www.agendadulibre.qc.ca, @agendadulibre.qc.ca, L'Agenda du libre du Québec, *Québec*, ...) => cf. leurs équivalents renommés en dur.
  Ceci est obligatoire si on souhaite avoir plusieurs instances, et/ou pouvoir modifier l'adresse du site.
- Migration vers une version plus récente de Django (actuellement 1.6.5)
- Aucun test unitaire ou fonctionnel => pas de garantie sur le bon fonctionnement
- Des issues non corrigées sur le dépôt d'origine
- Utiliser un module de saisie plus convivial pour les événements
- Permettre l'ajout d'image à un événement

Ces questions ont été transposées dans les **Milestone**, en particulier dans "changement de fond"