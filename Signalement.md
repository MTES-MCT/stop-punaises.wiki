# Le parcours d'un signalement

![Flow punaises - Parcours du signalement et évolution du statut](https://user-images.githubusercontent.com/97226289/201776518-c66e37ac-0e41-43cd-b28f-bb8857295dea.jpg)


## 1. Dépôt
L'usager complète le [formulaire](https://github.com/MTES-MCT/stop-punaises/wiki/Formulaire) sur le front office.     
En fonction des informations saisies et des choix de l'usager, 3 scénarios sont possibles.

### 1. a. Signalement usager
L'usager choisit l'option [mise en relation avec un professionnel](https://github.com/MTES-MCT/stop-punaises/wiki/Formulaire#cons%C3%A9quences).     
Une fois le signalement validé, il est enregistré est visible dans le BO par les entreprises du territoire concerné et les admin.     
Le signalement est de type **à traiter** et a le statut _nouveau_.   
Il peut désormais être pris en charge par les entreprises : les actions décrites à la [partie 2](#2-prise-en-charge) sont dispo.

### 1. b. Choix auto-traitement
L'usager choisit [l'option auto traitement](https://github.com/MTES-MCT/stop-punaises/wiki/Formulaire#ecran-12--validation-du-choix-usager).     
Une fois le signalement validé, il est enregistré est visible dans le BO par les admin uniquement.     
Le signalement est de type **auto-traitement** avec le statut *en cours*.   

### 1. c. Signalement hors périmètre
L'usager veut saisir un signalement [hors périmètre](https://github.com/MTES-MCT/stop-punaises/wiki/Signalement-hors-perimetre), c'est à dire sur un territoire qui n'est pas encore ouvert.     
Après l'avoir informé qu'il ne peut pas être mis en relation avec des pro sur son territoire, on propose d'envoyer un protocole d'auto-traitement.     
On enregistre les coordonnées de l'usager ainsi que le code postal.     
Le signalement apparaît pour l'admin dans le [listing signalements hors périmètre](https://github.com/MTES-MCT/stop-punaises/wiki/Gestion-des-signalements-BO#listing-des-signalements-hors-p%C3%A9rim%C3%A8tre) avec le type **hors périmètre**.     
Aucune action n'est disponible sur ces signalements depuis le BO, ils servent uniquement à nourrir l'observatoire.

## 2. Prise en charge

Prérequis entreprise : 
- Avoir un compte entreprise actif sur la plateforme
- Avoir le territoire du signalement dans ses territoires d'intervention

### 2. a. Contacter l'usager

**User flow**
1. Accès au nouveau signalement
3. Clic sur "contacter l'usager"
4. Saisie du message (10 caractère minimum)
5. Clic sur "envoyer"

**Conséquences**
- Le statut du signalement passe à "en cours"
- Un email est envoyé à l'usager
⚠️ A DEFINIR : conséquences pour les autres entreprises

### 2. b. Envoi d'une estimation

### 2. c. Refus d'un signalement

**User flow**
1. Accès au nouveau signalement
3. Clic sur "refus du signalement"
4. Saisie du commentaire (raison du refus)
5. Clic sur "valider"

**Conséquences**
- Si d'autres entreprises dispo : 
    - ⚠️ à définir

- Si plus d'entreprises dispo : 
    - Email envoyé à l'usager pour le prévenir et lui proposer l'auto-traitement
    - Statut du signalement passe à "en cours" en attendant la réponse usager (cf. partie 5)

## 3. Devis

### 3. a. Accepter un devis

### 3. b. Refuser les devis

## 4. Marquer le signalement comme traité

## 5. Terminer le signalement

### 5. a. Les signalement de type *à traiter*

### 5. b. Les signalements de type *auto-traitement*

#### Basculer un signalement en *à traiter*

