# Principes de la plateforme
## Rôles
Il existe 2 rôles avec une hiérarchie : 
- Admin (a les droits des entreprises + des droits spécifiques)
- Entreprise

Il n'est pas prévu d'avoir de compte employé.
Une entreprise = un seul compte.

## Signalement : intensité de l'infestation
A chaque signalement est associé un niveau d'infestation.
Le niveau d'infestation donne une information sur la criticité de la situation.

| Niveau | Titre | Description | Couleur  |
| :---   | :---  | :---   | :---  |
| 0      | Nulle | Pas d'infestation ou suspicion d'infestation non avérée | success #18753C |
| 1      | Faible | Traces laissées par l'insecte/ Insecte ou larve non visible même en le cherchant | secondaire #E4794A |
| 2      | Moyenne | Insecte ou larve visible avec recherche approfondie/ Traces laissées par l'insecte | warning #B34000 |
| 3      | Elevée | Insecte ou larve visible à l'œil nu sans recherche approfondie / Traces laissées par l'insecte | error #CE0500 |
| 4      | Très élevée | Plusieurs logements connectés / Traces laissées par l'insecte / Insecte ou larve visible à l'œil nu sans recherche approfondie | gris texte #161616 |

## Items
Les éléments principaux de la plateforme sont : 
- Les signalements
- Les entreprises
- Les fiches employés

Chaque élément a un ID unique. 

### Signalements
Les signalements peuvent être de 4 types : 
- à traiter : les signalements déposés par l'usager via le formulaire front
- auto-traitement : les signalements déposés par les usagers qui optent pour l'option "auto-traitement à domicile" -> uniquement visibles par les admin
- historique : les signalements créés par les entreprises dans le BO
- hors périmètre : les signalements déposés par des usagers sur des territoires pas encore ouverts -> uniquement visibles par les admin

![signalements punaises](https://user-images.githubusercontent.com/97226289/201762387-c9fb4daf-a3d3-4981-90cc-1b279af2d806.png)

Un statut pour les signalements usager à traiter :
- nouveau
- en cours
- traité
- terminé

# Ressources
[Voir la maquette du BO 🔗 ](https://xd.adobe.com/view/e8dc7a51-ae64-49a3-bda8-9ea816c79fe5-bd8f/screen/84cf06be-110d-4962-9f3a-a3eadd512eb1)   
[Voir la microcopie 💬 ](https://docs.google.com/spreadsheets/d/1JeIJb1PKFHyAH6LIBxsH0HvYsGFw8KjN/edit#gid=344031466)
