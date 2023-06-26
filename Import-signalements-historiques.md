### Description
Une commande permet de faire un import d'une liste de signalement rempli saisie dans une feuille excel. 
Ces derniers seront tagués comme étant importés. 

### Pré-requis

Vérfier que le client aws S3 est bien installé

```bash
$ aws --version
aws-cli/1.25.61 Python/3.8.16 Linux/5.15.0-56-generic botocore/1.27.60
```
[Documention installation AWS CLI](https://docs.ovh.com/fr/storage/object-storage/s3/getting-started-with-object-storage/)

Définir la variable d'environnement du bucket de DEV afin de pouvoir exécuter le script shell
```bash
$ export BUCKET_URL=my-bucket-name
```
Il s'agit dans le projet de la variable d'environnement `S3_BUCKET` de `.env.local`

Lors l'import en production, mettre à jour la variable d'environnement

## Étapes
### 1. Préparation
- [ ] Se rendre sur le drive afin d'exporter le google sheet en CSV
- [ ] Créer un répertoire `data/signalement/signalements_[uuid_entreprise].csv` et déposer le fichier CSV à l'intérieur de ce dossier

### 2. Exécution des commandes en local
- [ ] Exécuter la commande ` ./scripts/upload-s3.sh signalement [uuid_entreprise]` qui va permettre de pousser le fichier sur le bucket.
- [ ] Vérifier que le fichier a bien été poussé `aws s3 ls [BUCKET_URL]/csv/`

### 3. Exécution de la commande Symfony

En local

```bash
make console app="import-signalement [uuid_entreprise]"
```

Pour la pré-production et production
```bash
$ scalingo -a [nom-application] run php bin/console app:import-signalement [uuid_entreprise]
```

