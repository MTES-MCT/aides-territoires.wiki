- sans lxc
- testé sous MacOS et Ubuntu

## Prérequis

Installer : 
- python 3
- git
- flite (pour le générateur de captchas)
- pipenv
- postgres
- postgresql-contrib
- npm
- gettext (sous Ubuntu : `apt install -y gettext`)
- geckodriver
- sassc


## Cloner le repository

```
git clone https://github.com/MTES-MCT/aides-territoires.git

// ou en ssh
git clone git@github.com:MTES-MCT/aides-territoires.git
```

Et rentrer dans le dossier du projet
```
cd aides-territoires

// tout va se passer dans le dossier `/src`
cd src
```

## Installation des dépendances python

(Dans le dossier `/src`)

```
// installer les packages du Pipfile.lock
pipenv sync --dev

// pour s'assurer que tous les packets ont bien été installés
pipenv run pip freeze
```

## Variables d'environment

- Dupliquer le fichier `.env.example` et renommer en `.env.local`
- modifier `ALLOWED_HOSTS` : `.aides-territoires.localhost,aides.francemobilites.fr,aides.localhost,francemobilites.aides-territoires.localhost,127.0.0.1`
- rajouter en bas du fichier `/etc/hosts` (ouvrir avec sudo) : `127.0.0.1 aides-territoires.localhost francemobilites.aides-territoires.localhost`

## PostgreSQL (base de données)

Avoir un postgres qui tourne en local ([Postgres.app](https://postgresapp.com/) par exemple).

```
// ajouter les extensions (pg_trgm, unaccent, btree_gin) à postgres ? Elles viendront avec le dump

// créer un utilisateur
psql -c "CREATE USER aides WITH CREATEDB PASSWORD 'aides';" -U postgres

// si la db 'aides' existe déjà, le mieux est de la supprimer
dropdb aides

// créer la base de donnée (vide pour l'instant)
psql -c "CREATE DATABASE aides OWNER aides;" -U postgres
```

Importer le dump de la base de donnée
```
pg_restore --clean --if-exists --no-owner --no-privileges --no-comments -d aides /tmp/dump.pgsql
```

Pour réparer des potentiels soucis de privilèges...
```
psql -d aides -c 'GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO aides;'
psql -d aides -c 'GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO aides;'
psql -d aides -c 'GRANT ALL PRIVILEGES ON ALL FUNCTIONS IN SCHEMA public TO aides;'
// voire même
psql -d aides -c 'REASSIGN OWNED BY <user> TO aides;'
// to get <user>, do psql > 'select current_user;'
```

Lancer les migrations (si le dump de la base de donnée est ancien)
```
pipenv run python manage.py migrate
```

## Setups additionnels

(Toujours dans le dossier `/src`)

### Pre-commit hooks
Lancer la commande `pre-commit install` pour activer les pre-commits.

Notes : 
- il est possible de faire une vérification de l'ensemble des fichiers avec `pre-commit run --all-files`
- il est possible d'ignorer les pre-commit hooks en ajoutant le paramètre `--no-verify` à la commande `git commit`

### Traductions

(Voir le README. En voie de suppression)

```
make makemessages
pipenv run python manage.py compilemessages
```

### Frontend assets

Si sass n'est pas déjà installé de manière globale: 
```
npm install -g sass  // si il y a des soucis de permissions : https://stackoverflow.com/a/60791736
```

```
npm install
```

## S'assurer que les tests passent

```
pipenv run py.test
```

Si les tests ne passent pas (problème d'extension postgresql), consulter [la documentation d'onboarding](https://github.com/MTES-MCT/aides-territoires/blob/master/ONBOARDING.md#lancement-des-tests).

## Lancer l'application
```
make runserver
```

ce qui équivaut à 

```
pipenv run python manage.py runserver aides-territoires.localhost:8000
```
(il est possible de changer le domaine ou le port utilisé en modifiant la valeur de `LOCAL_PATH` dans `.env.local`)

L'application est disponible sur http://127.0.0.1:8000/ ou http://aides-territoires.localhost:8000/

## Lancer l'appliation pour les minisites (pages personnalisées) :

```
make runserver_pp
```

qui équivaut à 

```

pipenv run python manage.py runserver francemobilites.aides-territoires.localhost:8001 --settings minisites.settings.local
```

La version dev du minisite sera alors accessible à l'adresse http://127.0.0.1:8001/ ou http://francemobilites.aides-territoires.localhost:8001/

(il est possible de changer le domaine ou le port utilisé en modifiant la valeur de `LOCAL_PATH_PP` dans `.env.local`)

## Autres commandes utiles

```
// lancer le shell Django
pipenv run python manage.py shell

// créer un superuser (Il pourra se connecter à l'admin. Note : si il y a eu un restore, on peut aussi se connecter avec un utilisateur existant)
python manage.py createsuperuser --email admin@example.com

// se connecter à l'admin
http://aides-territoires.localhost:8000/admin/
```
