# Créer une migration
Du type
`$this->addSql('UPDATE territoire SET active = 1 WHERE zip = \'69\'');`

# Mettre à jour JavaScript
Dans le fichier `assets/controllers/form_signalement_front.js`
Ajouter le zip du département dans la variable `OPEN_TERRITORIES`

# Contenu
Réfléchir à mettre à jour le fichier `templates/front/index.html.twig`

# Mettre à jour les fixtures (optionnel)
- Ouvrir le territoire
- Ajouter des entreprises, des employés et des utilisateurs associés