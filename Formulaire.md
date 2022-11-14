# Formulaire usager

Les usagers dispose d'un formulaire pour déposer un signalement concernant une infestation de punaise.
Les signalements sont ensuite affichés sur le back-office et pourront être traités par les entreprises (contact de l'usager, envoi d'un devis, etc.).

L'usager saisit son code postal sur la homepage.     
Si le code postal est dans un territoire ouvert -> [voir user flow 1](https://github.com/MTES-MCT/stop-punaises/wiki/Formulaire#1%EF%B8%8F%E2%83%A3-user-flow-territoire-ouvert)         
Si le code postal est dans un territoire non ouvert -> [voir user flow 2](https://github.com/MTES-MCT/stop-punaises/wiki/Formulaire#2%EF%B8%8F%E2%83%A3-user-flow-territoire-non-ouvert)

## 1️⃣ User flow territoire ouvert
- Toutes les questions sont obligatoires, sauf mention contraire
- On vérifie les réponses à chaque passage à l'étape suivante (clic sur le bouton "Suivant")     
- Une barre de progression permet à l'usager de connaître son avancement dans le formulaire   
- Il est possible pour l'usager de revenir en arrière grâce à un lien "retour" en bas de page

Voir [la maquette](https://xd.adobe.com/view/103ca18f-a36a-4e42-820a-831a2f5a67d1-456f/)

### Ecran 1 : avant-propos 
L'usager est informé de l'objectif du formulaire    
Une estimation du temps pour compléter est donnée à titre indicatif.

### Ecran 2 : questions préalables

| Question | Réponses | Type | Commentaire
| :--- | :--- | :---: | :---
|Je vis dans...| Un appartement / Une maison / Autre | Choix unique | /
| Superficie de mon logement | / | Champ texte | Valeur numérique uniquement
| Mon adresse | / | Champ texte + autocomplete | Saisie automatique depuis la BAN. Un lien "Saisir manuellement" permet d'afficher les champs : adresse, CP, Commune. 

### Ecran 3 : questions durée & étendue de l'infestation
Certaines questions ne sont affichées que si l'on répond "oui" à la question précédente.

| Question | Réponses | Type | Commentaire
| :--- | :--- | :---: | :---
| Je pense avoir un problème de punaises de lit depuis... | Moins d'un mois / Entre 1 et 6 mois / Plus de 6 mois | Choix unique |
| L'infestation concerne aussi des logements voisins | Oui / Non | Choix unique | Si oui : critère localisation. Si oui, affichage question suivante
| Combien de logements voisins sont concernés ? | 1 / 2 ou plus / Je ne sais pas | Choix unique | Affichée si oui à question précédente

### Ecran 4 : intro "traces de punaises"
On introduit la partie suivante + pause pour l'usager dans sa saisie.

### Ecran 5 : piqures
Certaines questions ne sont affichées que si l'on répond "oui" à la question précédente.

| Question | Réponses | Type | Commentaire
| :--- | :--- | :---: | :---
| J'ai des piqures de punaises de lit | Oui / Non | Choix unique | Si oui, critère trace. Si oui, affichage questions suivantes
| Un ou une professionnelle de santé a confirmé que ce sont bien des piqures de punaises de lit | Oui / Non | Choix unique | /
| Photos | / | Bouton téléchargement | Formats acceptés : JPEG, PNG, GIF. 3 photos max. 6Mo max par fichier.

### Ecran 6 : déjections
Certaines questions ne sont affichées que si l'on répond "oui" à la question précédente.

| Question | Réponses | Type | Commentaire
| :--- | :--- | :---: | :---
| J'ai trouvé des déjections de punaises | Oui / Non | Choix unique | Si oui, critère trace. Si oui, affichage questions suivantes
| Dans combien de pièces ? | 1 pièce / 2 pièces ou + | Choix unique | /
| Je les vois sur | Le lit / Le canapé ou fauteuil / D'autres meubles / Les murs | Choix multiple | Clic sur les pictogrammes permet de sélectionner
| Photos | / | Bouton téléchargement | Formats acceptés : JPEG, PNG, GIF. 5 photos max. 6Mo max par fichier.

### Ecran 7 : intro "insectes et larves"
On introduit la partie suivante + pause pour l'usager dans sa saisie.

### Ecran 8 : oeufs et larves
Certaines questions ne sont affichées que si l'on répond "oui" à la question précédente.

| Question | Réponses | Type | Commentaire
| :--- | :--- | :---: | :---
| J'ai trouvé des oeufs et larves de punaises | Oui / Non | Choix unique | Si oui, critère recherche insection. Si oui, affichage questions suivantes
| Dans combien de pièces ? | 1 pièce / 2 pièces ou + | Choix unique | /
| Je trouve les oeufs et larves | Facilement / En cherchant bien | Choix unique | Si "facilement" : critère insecte. Si "En cherchant bien" : critère recherche insecte
| Je les vois sur | Le lit / Le canapé ou fauteuil / D'autres meubles / Les murs | Choix multiple | Clic sur les pictogrammes permet de sélectionner
| Photos | / | Bouton téléchargement | Formats acceptés : JPEG, PNG, GIF. 5 photos max. 6Mo max par fichier.

### Ecran 9 : punaises
Certaines questions ne sont affichées que si l'on répond "oui" à la question précédente.

| Question | Réponses | Type | Commentaire
| :--- | :--- | :---: | :---
| Il y a des punaises dans mon logement | Oui / Non | Choix unique | Si oui, critère recherche insection. Si oui, affichage questions suivantes
| Dans combien de pièces ? | 1 pièce / 2 pièces ou + | Choix unique | /
| Je trouve des punaises... | Facilement / En cherchant bien | Choix unique | Si "facilement" : critère insecte. Si "En cherchant bien" : critère recherche insecte
| Je les vois sur | Le lit / Le canapé ou fauteuil / D'autres meubles / Les murs | Choix multiple | Clic sur les pictogrammes permet de sélectionner
| Photos | / | Bouton téléchargement | Formats acceptés : JPEG, PNG, GIF. 5 photos max. 6Mo max par fichier.

### Ecran 10 : coordonnées
| Question | Type | Commentaire
| :--- | :---: | :---
| Nom | Champ texte | /
| Prénom | Champ texte | /
| Numéro de téléphone | champ texte | Vérification format numéro téléphone
| Adresse email | champ texte | vérification format email

### Ecran 11 : affichage de la recommandation personnalisée
Après soumission du formulaire et en fonction des réponses au formulaire, une recommandation personnalisée est affichée. Elle contient : 
- Le niveau d'infestation estimé
- Une recommandation de protocole
     - Si niveau 0 à 1 : on indique que l'auto-traitement peut fonctionner
     - Si niveau 2 à 4 : on recommande fortement l'appel à une entreprise professionnelle
- Des boutons d'action
     - Bouton prise en charge pro
     - Bouton auto-traitement

#### Calcul du niveau d'infestation
Il existe 4 niveau d'infestation.     
Chaque niveau correspond à l'addition d'un ou plusieurs critères, détaillé dans le tableau ci-dessous.     

Niveau d'infestation | Description | Critères
:-- | :-- | :--:
0 - Nulle | Il n'y a pas d'infestation ou la suspicion d'infestation est non avérée. | Aucun
1 - Faible | - Présence de traces laissées par l'insecte (piqûres, excréments, insectes morts, œufs, mues…) - Insecte ou larve non visibles même en cherchant | Traces
2 - Moyenne | - Présence de traces laissées par l'insecte (piqûres, excréments, insectes morts, œufs, mues…) - Insectes ou larves visibles après recherche approfondie | Traces + recherche insecte
3 - Elevée | - Présence de traces laissées par l'insecte (piqûres, excréments, insectes morts, œufs, mues…) - Insectes visibles à l'œil nu | Traces + insectes
4 - Très élevée | - Présence de traces laissées par l'insecte (piqûres, excréments, insectes morts, œufs, mues…) - Insectes visibles à l'oeil nu - Plusieurs logements concernés | Traces + insectes + localisation

_Exemple : un usager indique avoir des piqures (critère : traces) + des œufs de punaises visibles en cherchant bien (critère : recherche insecte) -> Il est alors à un niveau d'infestation 2 - Moyenne_     
➡️ La correspondance question / critère est visible [dans ce tableau](https://docs.google.com/spreadsheets/d/1muH7UN0useZFS3ssCH5b89dFRLZUsy24qf6grAeFpg0/edit#gid=0).

### Ecran 12 : validation du choix usager
En fonction de son choix (prise en charge pro ou auto-traitement), on affiche le message adapté.     
Un message d'explication est affiché afin d'expliquer la suite + un bouton de validation.     
L'usager peut encore revenir en arrière.  

### Ecran 13 : message de confirmation
En fonction de son choix (prise en charge pro ou auto-traitement), on affiche le message de confirmation adapté.     

### Conséquences

Dans les 2 cas : 
- Signalement enregistré et affiché dans le BO pour les admin
- Affichage d'une page de confirmation avec Bouton retour à l'accueil

Si prise en charge pro : 
- Envoi email de confirmation
- Dans le BO, signalement avec statut "nouveau"
- Signalement enregistré dans le BO pour les entreprises : on affiche uniquement le CP de l'usager et on masque le reste des coordonnées

Si auto-traitement : 
- Envoi email explicatif avec protocole en PJ
- Dans le BO, signalement type "auto-traitement" (admin only)

-----

## 2️⃣ User flow territoire non ouvert
- Toutes les questions sont obligatoires, sauf mention contraire
- On vérifie les réponses à chaque passage à l'étape suivante (clic sur le bouton "Suivant")     
- Une barre de progression permet à l'usager de connaître son avancement dans le formulaire   
- Il est possible pour l'usager de revenir en arrière grâce à un lien "retour" en bas de page

Voir [la maquette](https://xd.adobe.com/view/1303319c-92e2-44dd-963c-e7520e5682ef-4650/)

### Ecran 1 : coordonnées
Message d'info pour expliquer que Stop punaises non dispo sur le territoire.     
On propose à l'usager de renseigner ses coordonnées pour recevoir le protocole par email.

| Question | Type | Commentaire
| :--- | :---: | :---
| Nom | Champ texte | /
| Prénom | Champ texte | /
| Adresse email | champ texte | vérification format email

### Ecran 2 : validation du choix usager  
Un message d'explication est affiché afin d'expliquer la suite + un bouton de validation.     
L'usager peut encore revenir en arrière.  

### Ecran 3 : message de confirmation
Message de confirmation d'envoi des instructions

#### Conséquences
- Signalement enregistré et affiché dans le BO pour les admin dans le listing hors périmètre
- Signalement enregistré type "hors périmètre"
- Affichage d'une page de confirmation avec Bouton retour à l'accueil
- Envoi d'un email avec protocole auto traitement + préparation logement en PJ + numéro info logement indigne