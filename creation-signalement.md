# Créer un signalement

### Prérequis
Avoir un compte entreprise OU admin actif sur la plateforme
NB : l'admin aura un champ supplémentaire à renseigner

### User flow
1. J'accède au listing des signalements
2. Je clique sur le bouton "créer un signalement"
  a. Clic que le bouton "créer un signalement" sur le dashboard
3. Accès au formulaire
4. Je remplis l'onglet Logement : les infos sont obligatoires sauf mention contraire
5. Je clique sur "suivant"
6. Accès à l'onglet Intervention
7. Je sélectionne le type d'intervention -> en fonction du type d'intervention, on ne me propose pas de renseigner les mêmes champs
8. Je remplis les champs affichés : ils sont obligatoires sauf mention contraire
9. Je clique sur le bouton "valider"

#### Champs logement
- Adresse du logement (adresse, CP, commune) : autocomplete
- Type de logement (appartement / maison) : dropdown
  - Si immeuble : localisation de l'infestation (logement ou parties communes) : dropdown
- Construit avant 1949 (oui, non, non renseigné) : bouton radio
- Nom de l'occupant
- Prénom de l'occupant
- Téléphone de l'occupant : facultatif
- Email de l'occupant : facultatif

#### Champs intervention
- Type d'intervention (diagnostic / traitement / les deux) : dropdown

_Tout type d'intervention : _
- Date intervention
- Nom de l'agent qui est intervenu : dropdown avec les employés de l'entreprise créés sur le BO
- Niveau d'infestation (cf. MTES-MCT/histologe#18 )
- Nb pièces traitées
- Délai entre les interventions (en jours)
- Prix facturé

_Si intervention "diagnostic" OU "les deux", on ajoute : _
- Type de diagnostic : visuel / canin

_Si intervention "traitement" OU "les deux", on ajoute : _
- Type de traitement : vapeur / froid / tente chauffante / aspiration / biocide
  - Si biocide : nom du biocide utilisé
- Visite post traitement (O / N)
- Date visite post traitement


#### Champ supplémentaire Admin
Dans l'étape intervention, l'admin a un champ supplémentaire "Entreprise" = dropdown avec les entreprises créées dans la plateforme.

### Conséquences
- Création du signalement
- Redirection vers le listing des signalements
- Success message

### Ressources
- [Voir la maquette 🔗 ](https://xd.adobe.com/view/e8dc7a51-ae64-49a3-bda8-9ea816c79fe5-bd8f/screen/84cf06be-110d-4962-9f3a-a3eadd512eb1)
- [Voir la microcopie 💬 ](https://docs.google.com/spreadsheets/d/1JeIJb1PKFHyAH6LIBxsH0HvYsGFw8KjN/edit#gid=344031466)