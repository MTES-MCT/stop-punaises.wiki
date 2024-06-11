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
- [ ] Se rendre sur le drive afin d'exporter le google sheet en CSV : 
* Certaines adresses contenant des virgules, les fichiers sont exportés en csv en prenant le point-virgule comme délimiteur.
* Il ne doit pas y avoir de lignes vides dans le fichier, ni avant l'entête, ni après l'entête.
* La ligne de l'entête ne doit pas contenir - menu déroulant (voir les fichiers déjà nettoyés pour copier-coller la ligne d'entête )

A vérifier dans le fichier avant :
* dans la colonne Prix facturé, il faut des entiers, donc enlever les centimes, les HT, les TTC, et tous les caractères
* Le nom du biocide sera tronqué à 50 caractères car c'est la longueur du champ en BDD
* Vérifier qu'il n'y a pas de retour à la ligne dans un champ, car cela casse le csv (on parse ligne par ligne), c'est parfois le cas notamment dans la colonne Adresse
* Remplacer le niveau d'infestation par ce qui précède le tiret (autrement, un adjectif simple ; ex : Faible)
* Changer le titre des colonnes pour correspondre à `SignalementImportMapper`

- [ ] Créer un répertoire `data/signalement/signalements_[uuid_entreprise].csv` et déposer le fichier CSV à l'intérieur de ce dossier
  - Si plusieurs entreprises dans la même liste : `data/signalement/signalements.csv`

### 2. Exécution des commandes en local
- [ ] Exécuter la commande `./scripts/upload-s3.sh signalement [uuid_entreprise]` qui va permettre de pousser le fichier sur le bucket.
  - Si plusieurs entreprises dans la même liste : `./scripts/upload-s3.sh signalements-multi`
- [ ] Vérifier que le fichier a bien été poussé `aws s3 ls [BUCKET_URL]/csv/`

### 3. Exécution de la commande Symfony

En local

```bash
make console app="import-signalement [uuid_entreprise]"
```

OU

```bash
make console app="import-signalement"
```

Pour la pré-production et production

```bash
$ scalingo -a [nom-application] run php bin/console app:import-signalement [uuid_entreprise]
```
OU

```bash
$ scalingo -a [nom-application] run php bin/console app:import-signalement
```
