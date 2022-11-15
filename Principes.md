
## Principes de la plateforme
### Rôles
Il existe 2 rôles avec une hiérarchie : 
- Admin (a les droits des entreprises + des droits spécifiques)
- Entreprise

Il n'est pas prévu d'avoir de compte employé.
Une entreprise = un seul compte.

### Items
Les éléments principaux de la plateforme sont : 
- Les signalements
    - à traiter
    - auto-traitement
    - historique
    - hors périmètre
- Les entreprises
- Les fiches employés

Chaque élément a un ID unique. 

----

## Les signalements

Les signalements peuvent être de 4 types.     
Chaque type de signalement à ses propres spécificités.

### Les signalements à traiter 
Il s'agit des signalements déposés par l'usager via le formulaire.     
Ils sont visibles par les entreprises intervenant sur le territoire du signalement et par les admin.

Infos du signalement : 
- ID
- Date de création 
- Statut (nouveau / en cours / traité / fermé / refusé)
- Un niveau d'infestation estimé
- Un statut d'infestation (résolue ou non)
- Les infos de l'intervention
- Coordonnées de l'usager

Actions possibles : 
- Afficher
- Contacter l'usager
- Envoyer un devis (entreprise uniquement)
- Refuser
- Marquer comme traité
- Supprimer (admin uniquement)
 
### Les signalements auto-traitement
Il s'agit des signalements déposés par les usagers qui optent pour l'option "auto-traitement à domicile".     
Ils sont uniquement visibles par les admin.

Infos du signalement : 
- ID
- Date de création 
- Statut (en cours / fermé)
- Un niveau d'infestation estimé
- Un statut d'infestation (résolue ou non)
- Les infos de l'intervention
- Coordonnées de l'usager

Actions possibles (admin uniquement) : 
- Afficher
- Supprimer
- Basculer en "à traiter"

### Les signalement historiques
Il s'agit des signalements créés par les entreprises dans le BO.
L'entreprise voit les signalements de son entreprise.     
L'admin voit tous les signalements de toutes les entreprises.     
Ils sont dans une liste à part.

Infos du signalement : 
- ID
- Date de création 
- Le statut fermé
- Un niveau d'infestation estimé
- Les infos de l'intervention
- Coordonnées de l'usager

Actions possibles : 
- Afficher
- Créer
- Editer
- Supprimer

### Les signalements hors périmètre
Il s'agit des signalements déposés par des usagers sur des territoires pas encore ouverts.     
Ils sont uniquement visibles par les admin et sont dans une liste à part.

Infos du signalement : 
- ID
- Date de création
- Coordonnées de l'usager

Actions possibles (admin uniquement) : 
- Afficher
- Supprimer


### Niveau de l'infestation
A chaque signalement est associé un niveau d'infestation.
Le niveau d'infestation donne une information sur la criticité de la situation.

| Niveau | Titre | Description | Couleur  |
| :---   | :---  | :---   | :---  |
| 0      | Nulle | Pas d'infestation ou suspicion d'infestation non avérée | success #18753C |
| 1      | Faible | Traces laissées par l'insecte/ Insecte ou larve non visible même en le cherchant | secondaire #E4794A |
| 2      | Moyenne | Insecte ou larve visible avec recherche approfondie/ Traces laissées par l'insecte | warning #B34000 |
| 3      | Elevée | Insecte ou larve visible à l'œil nu sans recherche approfondie / Traces laissées par l'insecte | error #CE0500 |
| 4      | Très élevée | Plusieurs logements connectés / Traces laissées par l'insecte / Insecte ou larve visible à l'œil nu sans recherche approfondie | gris texte #161616 |

----

## Ressources
[Voir la maquette du BO 🔗 ](https://xd.adobe.com/view/e8dc7a51-ae64-49a3-bda8-9ea816c79fe5-bd8f/screen/84cf06be-110d-4962-9f3a-a3eadd512eb1)   
[Voir la microcopie 💬 ](https://docs.google.com/spreadsheets/d/1JeIJb1PKFHyAH6LIBxsH0HvYsGFw8KjN/edit#gid=344031466)
