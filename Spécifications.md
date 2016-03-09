# Cahier des charges projet agenda

### Versions
v0.1 - 2016.02.08 VCO 

# Objet
Disposer de 4 mini sites web (1 par grand quartier) sous forme Calendaire pour publier des informations sur les animations proposées.

# Contexte 
La communication de l'Accoord sur l'été pour l'animation socioculturelle est complexe. Il est envisagé un fonctionnement en 2 phases :
  * __Phase 1__: parution au 1er juin de 4 supports Animation SC "print" par Grand Quartier, reprenant les principaux éléments
	* programme des sorties d'été
	* 4/5 rendez-vous et temps forts principaux
	* Week-end escapade
  * __Phase 2__ : publication de 4 mini-sites sous forme calendaire. 
  
L'outil recherché concerne la __phase 2__. Il doit permettre de construire 4 mini-sites web par grand Quartier, pouvant être mis à jour régulièrement, dynamique et permettant des impressions noir & blanc spécifiques par les professionnels pour les usagers. Il doit reprendre la charge graphique de l'été de manière automatique à l'impression.

# Fonctionalités attendues
## Fonctionalités majeures (fonctions d'usage)
* En tant que `équipement accoord` je dois pouvoir saisir l'annonce d'une animation prévue sur l'été pour qu'elle soit publiée. (F = 0)
* En tant que `professionnel accoord` ou `usager`, je peux imprimer (N&B) une animation ou un calendrier (voire une partie du calendrier) pour un usager qui en ferait la demande (F = 0)
* En tant que `Coordinateur Grand Quartier (CGQ)` je peux confirmer ou infirmer la publication d'un événement proposé (modération a priori) pour garantir le niveau de qualité des animations et contrôler le déploiement des moyens. Cette file de modération me permet de contrôler l'alimentation faite par les quartiers. (F = 0)
* Cet outil reprend la charte graphique de l’été de manière automatique à l’écran (F=0) et lors d’une impression (F=1).
* En tant qu'administrateur, je peux modifier la charte graphique. (F=2)
* En tant qu'utilisateur, je peux alimenter de façon dynamique l'outil au cours de l'été (actualiser une animation prévue ; désactiver une animation annulée ; ajouter des animations en cours) pour que le calendrier soit toujours à jour (F=0)
* En tant que `visiteur`, je peux filtrer la liste des animations par `équipement` et/ou par `grand quartier` pour affiner ma recherche (F=0)
* En tant que `visiteur`, je peux m'abonner (rss, ical) au calendrier du filtre que j'ai choisi pour être informé automatiquement (F=0)
* En tant que `visiteur`, je peux afficher les statistiques des animations (nombre d'animation par équipement) (F=3)

> les données au format `code` correspondent au vocabulaire spécifique Accoord.

## Fonctions complémentaires (fonctions d'estime)
* En tant qu'utilisateur, je peux géolocaliser mon animation pour qu'elle soit affichée sur une carte. Cette géolocalisation permet une cartographie OSM des animations en cours, reliée au filtre positionné. (F=3)
* En tant qu'utilisateur, je peux associer des mots clés à mon événement pour obtenir un niveau supplémentaire de filtre. (F=4)
* En tant que visiteur, je peux afficher un nuage des mots-clé pour en sélectionner un. (F=4)
* En tant que visiteur, je peux filtrer les événements par mot clé. Le résultat affiche la liste des événements & une carte des événements futurs & passés (code couleur) (F=4)
* Le flux des événements peut aussi être produit en webcal (F=5)
* Les données d'événement peuvent s'afficher aux formats OSM, GeoJSON (F=4)

Ces fonctions correspondent au fonctionnel de la version ruby (FR) non existantes dans la version python.

## Fonctions techniques
* En tant qu'administrateur, je peux sauvegarder le contenu du site (de nuit, sur un temps restreint)
* En tant qu'administrateur, je peux réinstaller l'architecture d'ensemble (script / mode opératoire fourni et testé)
* En tant qu'utilisateur, je dispose de temps de réponse rapides (comparables à l'agenda du libre fr)
* En tant qu'administrateur, je peux masquer la page de proposition d'événement ou la soumettre à autorisation (login/pwd) ou bien la proposer (situation de départ) (F=1)

> La notation des fonctions concerne la Flexibilité, qui va de `F=0` : non négociable à `F=5` : totalement optionnel.

# Données 
Le contenu des 4 livrets « print » sont saisis par le siège  début juin / Les informations complémentaires du programme d’été de chaque centre (RDV et animations demandant une co-construction avec les usagers plus longue) sont saisis par les CSC pour le 20 juin.

# Architecture proposée
L'architecture proposée consiste à reprendre l'outil "agenda du libre" (http://www.agendadulibre.org/ ou http://www.agendadulibre.qc.ca). Compte tenu de la faible maîtrise de ruby par l'écosystème Nantais, c'est la base python qui est préférée.

## Architecture technique
Le(s) site(s) seraient implantés sur une machine virtuelle Debian ; soit la machine existante (vtech - Wheezy), soit une machine dédiée (? - Jessie). Ils seraient joignables par une URi dédiée, sous domaine du site principal (soit http://agenda.accoord.fr ; soit http://agenda-nord.accoord.fr s'il faut quatre URi).

Une page d'introduction pourrait permettre de sélectionner le quartier qui intéresse le visiteur. La fonctionnalité de "Portée de l'événement", disponible dans la version FR de l'Agenda du libre, pourrait servir à indiquer les événements de portée Nantaise.

Les libellés sont évidemment tous à réécrire.

# Echéances
Les outils doivent être disponibles (testés, fonctionnels, vides) le **01/06/2016** au plus tard.

## Proposition à construire
La proposition commerciale à construire prend la forme de 2 devis cumulatifs :

### Installation de base
Cette prestation concerne : 
* L'adaptation de l'outil à l'Accoord, c'est à dire :
	* la personnalisation graphique
	* l'amélioration de l'interface de saisie (éditeur de texte riche + insertion d'image ; aspect graphique des champs) 
	* l'amélioration de l'interface générale (bootstrap ?)
* l'installation, l'intégration (paramétrage du serveur compris), la création de la page d'accueil et des 4 sites.

Cette prestation vise à répondre à l'ensemble "fonctions d'usage + fonctions techniques". Elle vise à être un _minimum_ (temps + budget) pour répondre au besoin.

### Evolution de l'outil
Cette prestation concerne le développement des fonctions d'estime :
* géolocalisation
* tags 
* orgas

Chacune de ces trois fonctions doit être optionnable séparément.

# Propriété intellectuelle
La licence de départ étant AGPL, le code sera soumis à la même licence. On prévoit de forker le projet github (https://github.com/mlhamel/agendadulibre), et de construire deux branches : l'une pour les modifications du code ; l'autre pour les éléments de personnalisation. Les modifications du code seraient reproposées une fois le projet terminé (pull request). L'Accoord et Makina Corpus seraient simplement crédités au fichier AUTHORS et sur github.

# Intervenants
- vincent.correze@accoord.fr
- sylvain.boureliou@makina-corpus.com
- marc.saboureau@makina-corpus.com
