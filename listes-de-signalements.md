
# Listes de signalements 
Il existe plusieurs listes de signalements, en fonction du rôle et avec des infos différentes.
| Liste | Description | Entreprise | Admin
| :--- | :--- | :--- | :---  
| Données historiques | Les signalements saisis par les entreprises depuis le BO sur des interventions antérieures | Ses données | Données de toutes les entreprises
| Signalement usagers | Les signalements saisis depuis le FO par les usagers. | Signalements à traiter sur ses territoires d'intervention | Signalement à traiter + auto-traitement sur tous les territoires
| Signalement hors périmètre | Les signalements déposés sur les territoires non ouvert | Pas d'accès | Tous les signalements
| Signalements ERP & transport | Les signalements sur les ERP et transport, tous territoires | Pas d'accès | Tous les signalements


## Données historiques

### Accès :
- Entreprise : 
     - En cliquant sur l'item "Historique" dans le menu
     - En cliquant sur le widget dans le dashboard

- Admin : 
     - En cliquant sur l'item "Historique" dans le menu
     - En cliquant sur le widget dans le dashboard

### Recherche
Ci-dessous la liste des champs de recherche disponible, par rôle.

| Champ | Type | Entreprise | Admin
| :--- | :--- | :---: | :---: 
| Recherche sur le nom de l'occupant, l'ID du signalement | Saisie libre | O | O
| Recherche sur nom de la commune et CP | Autocomplete | O | O
| Niveau d'infestation | Dropdown | O | O
| Nom de l'entreprise | Dropdwon | N | O

### Résultats (tableau)
Concernant les résultats de recherche, on affiche : 
- Nombre de résultats trouvés
- Résultats sous forme de tableau classés par ID (dernier créé en premier)
- 20 résultats par page puis pagination

Dans le tableau, les info suivantes sont dispo. Sauf mention contraire, elles sont affichés pour tous les rôles : 
- ID
- Date de création du signalement
- Type d'intervention sous forme de label (traitement, diagnostic, les deux)
- Date de l'intervention
- Niveau d'infestation sous forme de label -> chaque niveau a sa couleur
  - 0 : couleur success #18753C
  - 1 : couleur secondaire #E4794A
  - 2 : couleur warning #B34000
  - 3 : couleur error #CE0500
  - 4 : couleur gris texte #161616
- Adresse : CP et commune 
- Entreprise (nom de l'entreprise) -> **Uniquement pour les admin**


Des actions sont disponibles dans la dernière colonne du tableau : 
- Afficher le signalement (icône flèche)
- Archiver le signalement -> **Uniquement pour les admin**

### Ressources
- [Voir la maquette Admin🔗 ](https://xd.adobe.com/view/2b4d3ce7-960a-41ba-b226-bbcd83297f51-7e1e/screen/2643b2c0-bc4a-4a6a-93a3-aa55eea7da77)
- [Voir la maquette Entreprise🔗 ](https://xd.adobe.com/view/e8dc7a51-ae64-49a3-bda8-9ea816c79fe5-bd8f/screen/7ffad580-8440-4bb1-9296-6bda9a193e7c)
- [Voir la microcopie 💬 ](https://docs.google.com/spreadsheets/d/1JeIJb1PKFHyAH6LIBxsH0HvYsGFw8KjN/edit#gid=344031466)

_____

## Signalements usagers

### Pour l'entreprise :
#### Accès : 
- En cliquant sur l'item "Signalements" dans le menu
- En cliquant sur le widget dans le dashboard

#### Recherche
| Champ | Type | Options | 
| :--- | :--- | :--- |   
| Recherche sur la date de dépôt| Date picker | /  
| Recherche sur nom de la commune et CP | Autocomplete | /  
| Niveau d'infestation | Dropdown | Toutes / 0 - Nulle / 1 - Faible / 2 - Moyenne / 3 - Elevée / 4 - Très élevée 
| Statut du signalement | Dropdown | Tous / Nouveau / En cours / Traité / Fermé / Refusé 

#### Résultats (tableau)
Concernant les résultats de recherche, on affiche : 
- Nombre de résultats trouvés
- Résultats sous forme de tableau classés par ID (dernier créé en premier)
- 20 résultats par page puis pagination

Dans le tableau, les info suivantes sont dispo : 
- ID
- Date de création du signalement
- Adresse : CP et commune 
- Niveau d'infestation sous forme de label -> chaque niveau a sa couleur
    - 0 : couleur success #18753C
    - 1 : couleur secondaire #E4794A
    - 2 : couleur warning #B34000
    - 3 : couleur error #CE0500
    - 4 : couleur gris texte #161616
- Statut du signalement (texte avec pastille) 
    - Nouveau : le signalement vient d'être déposé et l'entreprise ne l'a pas pris en charge
    - En cours : l'entreprise a fait une action
    - Traité : l'entreprise a marqué le signalement comme traité
    - Fermé : le signalement est fermé (plusieurs motifs possibles)
    - Refusé : l'entreprise a refusé le signalement

Des actions sont disponibles dans la dernière colonne du tableau : 
- Afficher le signalement (icône flèche)


### Pour l'admin :
La liste comprend les signalements à traiter, ainsi que les signalements en auto-traitement.
#### Accès : 
- En cliquant sur l'item "Signalements" dans le menu
- En cliquant sur le widget dans le dashboard

#### Recherche
| Champ | Type | Options |
| :--- | :--- | :--- | 
| Recherche sur la date de dépôt| Date picker | /  
| Recherche sur nom de la commune et CP | Autocomplete | / 
| Territoire | Dropdown | Tous / Liste des territoires
| Type de signalement | Dropdwon | A traiter / auto-traitement 
| Niveau d'infestation | Dropdown | Toutes / 0 - Nulle / 1 - Faible / 2 - Moyenne / 3 - Elevée / 4 - Très élevée  
| Etat de l'infestation | Dropdown | Tous / Résolu / Non résolu 
| Statut du signalement | Dropdown | Tous / Nouveau / En cours / Traité / Fermé / Refusé 
| Motif de clôture | Dropdown | Tous / Problème résolu / Estimations refusées / Arrêt usager 

#### Résultats (tableau)
Concernant les résultats de recherche, on affiche : 
- Nombre de résultats trouvés
- Résultats sous forme de tableau classés par ID (dernier créé en premier)
- 20 résultats par page puis pagination

Dans le tableau, les info suivantes sont dispo : 
- ID
- Date de création du signalement
- Adresse : CP et commune 
- Type : à traiter / auto-traitement
- Niveau d'infestation sous forme de label -> chaque niveau a sa couleur
    - 0 : couleur success #18753C
    - 1 : couleur secondaire #E4794A
    - 2 : couleur warning #B34000
    - 3 : couleur error #CE0500
    - 4 : couleur gris texte #161616
- Statut du signalement (texte avec pastille) 
    - Nouveau : le signalement vient d'être déposé et l'entreprise ne l'a pas pris en charge
    - En cours : l'entreprise a fait une action
    - Traité : l'entreprise a marqué le signalement comme traité
    - Fermé : le signalement est fermé (plusieurs motifs possibles)
    - Refusé : l'entreprise a refusé le signalement
- Procédure pour les signalements à traiter (sous forme de progression) : 
    - Contact usager (20%)
    - Estimation envoyée (40%)
    - Estimation acceptée (60%)
    - Estimation refusée (100%) -> ferme le signalement
    - Intervention faite (80%)
    - Confirmation usager (100%)
- Procédure pour les signalements auto-traitement (sous forme de progression)
    - Protocole envoyé (33%)
    - Feedback envoyé (66%)
    - Confirmation usager (100%) 

Des actions sont disponibles dans la dernière colonne du tableau : 
- Afficher le signalement (icône flèche)
- Archiver le signalement 
_____

## Signalements hors périmètre

La liste des signalements hors périmètre est disponible uniquement pour l'admin. Elle regroupe tous les signalements déposés sur les territoires pas encore ouverts.

[Voir maquette](https://xd.adobe.com/view/2b4d3ce7-960a-41ba-b226-bbcd83297f51-7e1e/screen/4cba8f33-4940-4ea3-a9d4-b937be6d6533/)

![image](https://user-images.githubusercontent.com/97226289/202683118-1f505798-1406-49c0-a767-9fb2a90ca102.png)


Titre de  la page : **Signalements hors périmètre**

### Accès :
- En cliquant sur l'item "hors périmètre" dans le menu
- En cliquant sur le widget dans le dashboard

### Recherche
Ci-dessous la liste des champs de recherche disponible.

- Recherche sur le CP
- Recherche sur le territoire -> liste déroulante avec choix unique
- Date de dépôt -> date picker

### Résultats (tableau)
Concernant les résultats de recherche, on affiche :
- Nombre de résultats trouvés
- Résultats sous forme de tableau classés par ID (dernier créé en premier)
- 20 résultats par page puis pagination

Dans le tableau, les info suivantes sont dispo (on peut les trier en cliquant sur l'en-tête)
- ID
- Date de création du signalement
- Adresse : Code postal
- Territoire : numéro de département

### Actions
- Afficher : dans une modale
- Archiver

## Signalements ERP et transports

La liste des signalements ERP et transport est disponible uniquement pour l'admin. Elle regroupe tous les signalements déposés pour les problèmes dans les lieux publics et transports, tous territoires confondus.


Titre de  la page : **Signalements ERP et transports**

### Accès :
- En cliquant sur l'item "ERP & Transports" dans le menu
- En cliquant sur le widget dans le dashboard

### Recherche
Ci-dessous la liste des champs de recherche disponible.
- Recherche sur le CP
- Recherche sur le territoire -> liste déroulante avec choix unique
- Date de dépôt -> date picker
- Type -> liste déroulante : ERP / Transports / Tous

### Résultats (tableau)
Concernant les résultats de recherche, on affiche :
- Nombre de résultats trouvés
- Résultats sous forme de tableau classés par ID (dernier créé en premier)
- 20 résultats par page puis pagination

Dans le tableau, les info suivantes sont dispo (on peut les trier en cliquant sur l'en-tête)
- ID
- Date de création du signalement
- Type : ERP ou Transport
- Nom : 
    - Si ERP : le nom de l'établissement
    - Si Transport : le type (métro / tram / train / autre)
- Commune : CP + nom de commune
- Territoire : numéro de département

### Actions
- Afficher : dans une modale -> on affiche les éléments renseignés dans le formulaire
