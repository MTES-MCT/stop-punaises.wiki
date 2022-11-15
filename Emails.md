## Principes
Les emails générés par la plateforme sont envoyés via [Sendinblue](https://my.sendinblue.com/).   
Différentes actions sur la plateforme (FO & BO) déclenchent l'envoi d'email automatiques.

## Emails d'administration
| Email | Déclencheur | Commentaire |
| :--- | :--- | :--- |
| **Création de compte** | Un compte entreprise a été créé par un admin | Lien d'activation dans l'email
| **Activation de compte** | Une entreprise demande l'activation de son compte | Erreur si le compte n'existe pas sur la plateforme
| **Mot de passe oublié** | Une entreprise demande la réinitialisation de son mot de passe | Erreur si le compte n'existe pas sur la plateforme
| **Modification adresse email** | L'adresse email du compte entreprise a été modifiée | /

## Emails pour l'usager
Après le dépôt de signalement sur la plateforme, différents emails sont envoyés à l'usager.   

| Email | Déclencheur | Commentaire |
| :--- | :--- | :--- |
| **Accusé réception** | Dépôt du signalement après le choix "prise en charge pro" par l'usager | / |
| **Envoi protocole auto-traitement** | Dépôt du signalement après le choix "auto-traitement" par l'usager | L'email contient un PDF en PJ (auto-traitement) |
| **Signalement hors périmètre** | Dépôt d'un signalement hors périmètre (territoire non ouvert) | Même email que pour l'auto-traitement
| **Nouveau devis** | Une entreprise envoie un devis | Lien vers page de suivi usager
| **Nouveau message** | Une entreprise contacte l'usager | Lien vers page de suivi usager
| **Suivi post-traitement** | 30 jours après que le signalement a été marqué comme "terminé" | Lien vers page de suivi usager
| **Suivi auto-traitement** | 45 jours après envoi de l'auto-traitement | Lien vers page de suivi usager
| **Devis validé** | L'usager accepte le devis d'une entreprise | PJ avec la préparation du domicile


## Emails pour les entreprises
Des emails sont envoyés aux entreprises en fonction de différents éléments.
Le tableau ci-dessous liste les emails générés par la plateforme et l'action qui les déclenche.

| Email | Déclencheur | Commentaire |
| :--- | :--- | :--- |
| **Nouveau signalement** | Nouveau signalement déposé depuis le formulaire FO | Une entreprise reçoit uniquement les signalements FO sur ses territoires d'intervention

