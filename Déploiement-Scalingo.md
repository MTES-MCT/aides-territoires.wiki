Ce document aborde l'installation de Aides-territoires sur Scalingo.

## Variables d'environnement

Les variables d'environnement sont définies dans la plateforme Scalingo via l'interface web.

Pour plus d'information : https://doc.scalingo.com/platform/app/environment

Nous maintenons dans le fichier `.env.scalingo.example`, une liste de ces variables.
Ce fichier sera bien utile s'il faut installer une instance Scalingo "from scratch".

### Tester les configurations Scalingo depuis une machine locale

Pour récupérer en local les variables déjà mises en place sur Scalingo, on peut faire ceci :

    # Ceci va écraser le fichier `.env.scalingo`
    # scalingo -app aides-territoires env > .env.scalingo


Si le fichier `.env.scalingo` est présent, il sera alors utilisé comme source pour charger les variables d'environnement.

On peut utiliser l'options `--settings core.settings.scalingo`, par exemple comme ceci :

    ./manage.py shell --settings core.settings.scalingo
    ./manage.py runserver 0:8000 --settings core.settings.scalingo


### À propos des alias de variables

Scalingo permet d'utiliser des alias comme ceci :

    DATABASE_URL=$SCALINGO_POSTGRESQL_URL

Nous évitons de le faire, parce que cette notation n'est pas possible quand on veut utiliser le fichier dotenv `.env.scalingo` comme source pour charger les variables d'environnent.


## Base de données

Lors de l'installation initiale de la base de données, il faut faire ceci :

    scalingo --app aides-territoires pgsql-console
    aides_terri=> CREATE extension pg_trgm;


## Copie de la base de donnée vers Scalingo

Notes : Il faut utiliser postgresql-client > 11

Le principe : 

- Faire un dump d'un DB qui est déjà bien fournie en données - par exemple le site de prod.
- Récupérer ce fichier dump
- Faire un tunnel vers la DB Scalingo
- Faire une restore de la DB


Faire un dump de la DB depuis la prod

    ssh <host-with-full-db>
    pg_dump -U aides -h localhost --clean --if-exists --format c --dbname aides --no-owner --no-privileges --no-comments --exclude-schema 'information_schema' --exclude-table-data=django_session --file /tmp/dump.pgsql
    exit

Sur un terminal séparé de la machine locale, ouvrir un tunnel

    export SCALINGO_POSTGRESQL_URL=<SCALINGO_POSTGRESQL_URL>
    scalingo -a aides-territoires db-tunnel SCALINGO_POSTGRESQL_URL


Depuis un autre terminal de la machine locale, récupérer le dump et faire un restore.
Attention cette commande `pg_restore` peut prendre plusieurs minutes.

    scp <host-with-full-db>:/tmp/dump.pgsql .
    export DATABASE_URL=postgresql://<username>:<password>@127.0.0.1:10000/<db>
    pg_restore --clean --if-exists --no-owner --no-privileges --no-comments --dbname $DATABASE_URL /tmp/dump.pgsql

## Copie d'une app de la base de données et insertion de la copie dans la base de données de Scalingo

1) Dump d’une app de la Base de données de production
(exemple avec l’app projects)

    dumpdata projects --settings=core.settings.production > /tmp/projects.json

2) Récupérer le 

    scp <host>:/tmp/projects.dump /tmp/projects.json
 
3) Connexion au One-off-container Scalingo

    scalingo --app aides-territoires run bash

4) Upload du dump vers le One-Off-Container
(le fichier uploadé sera stocké dans le dossier /tmp/uploads)

    scalingo --app aides-territoires run --file /tmp/projects.json bash

5) Injection du dump dans la Bdd Scalingo

    ./manage.py loaddata /tmp/uploads/projects.json


## Faire un clean de la DB de staging

Il est possible de recréer la DB de staging. Ça peut-être utile, par exemple quand il y a des soucis avant de faire une restauration de la DB de prod.

1. Supprimer la DB de staging dans l'interface Scalingo
2. Pour l'appli aides-terr-staging : Modifier la variable d'environnement PARENT_DATABASE_URL :
- Il faut qu'elle ait la même valeur que SCALINGO_POSTGRESQL_URL (`echo SCALINGO_POSTGRESQL_URL` depuis le one-off-container)
- La SCALINGO_POSTGRESQL_URL est automatiquement mise à jour au moment où on crée le addons Postgresql
- La variable PARENT_DATABASE_URL est utilisé pour créer les données des review app

3. Pour l'appli aides-terr-pp-staging : Modifier la variable d'environnement DATABASE_URL.
- Il faut qu'elle ait la même valeur que SCALINGO_POSTGRESQL_URL de l'appli aides-terr-staging

4. Redémarrer les containers des deux appli : aides-terr-staging et aides-terr-pp-staging


## Restaurer la DB de prod

1. Se connecter à un one-off container de staging:

scalingo --app aides-terr-staging run bash

2. Lancer le script de restauration

`bash scripts/restore_db_from_prod.sh`

3. Dans l'admin staging, modifier la valeur de "Site" :

`staging.aides-territoires.incubateur.net/`

## À propos de pathlib

Dans les fichiers `settings.scalingo` nous utilisons la librairie standard python `pathlib` pour manipuler les répertoires.
Il faut savoir que `unipath` ne fonctionne pas bien sur Scalingo.


## À propos de PROJECT_DIR

Nous avons cette variable d'environnement pour indiquer à Scalingo où trouver les fichiers d'installation :

    PROJECT_DIR=src


Pour plus de détail : https://doc.scalingo.com/platform/getting-started/common-deployment-errors#project-in-a-subdirectory

## À propos de Pipefile et packages.json

Les fichiers Pipefile et packages.json doivent se trouver dans du `PROJECT_DIR`.

Remarque : actuellement, nous pour un symlink pour rendre `Pipefile` et `Pipefile.lock` disponible à deux endroit :
- À la racine du projet pour l'installation classique de Aides-territoire
- Dans le sous-dossier `src` pour l'installation Scalingo

## À propos des fichiers d'installation Scalingo

Voici une liste de fichiers utiles à connaitre quand on s'intéresse à l'installation Scalingo:

- `.buildpacks` : https://github.com/MTES-MCT/aides-territoires/blob/master/src/.buildpacks
- `Aptfile` : https://github.com/MTES-MCT/aides-territoires/blob/master/src/Aptfile
- `Procfile` : https://github.com/MTES-MCT/aides-territoires/blob/master/src/Procfile
- `Pipefile` : https://github.com/MTES-MCT/aides-territoires/blob/master/src/Pipefile
- `packages.json` : https://github.com/MTES-MCT/aides-territoires/blob/master/src/packages.json
- `core/wsgi_scalingo.py` : https://github.com/MTES-MCT/aides-territoires/blob/master/src/core/wsgi_scalingo.py
- `core.settings.scalingo` : https://github.com/MTES-MCT/aides-territoires/blob/master/src/core.settings.scalingo
- `scripts/postdeploy.sh` : https://github.com/MTES-MCT/aides-territoires/blob/master/src/scripts/postdeploy.sh