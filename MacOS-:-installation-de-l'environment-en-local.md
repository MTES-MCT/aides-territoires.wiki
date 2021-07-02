# Aides-territoires : installation de l'environment en local (sous MacOS)

(sans lxc)

## Cloner le repository

```
git clone https://github.com/MTES-MCT/aides-territoires (TODO: switch to ssh)
cd aides-territoires
```

## Installation des dépendences

```
// install pipenv
brew install pipenv

// installer les packages du Pipfile
pipenv install
```

## PostgreSQL

Avoir un postgres qui tourne en local ([Postgres.app](https://postgresapp.com/) par exemple).

```
// .travis.yml > before_script (setup psql)
psql --version
psql -c 'SELECT version();' -U postgres
psql -d template1 -c 'CREATE EXTENSION IF NOT EXISTS pg_trgm;' -U postgres
psql -d template1 -c 'CREATE EXTENSION IF NOT EXISTS unaccent;' -U postgres
psql -c "CREATE USER aides WITH CREATEDB PASSWORD 'aides';" -U postgres

// créer la base de donnée
psql -c "CREATE DATABASE aides OWNER aides;" -U postgres
```

Permet d'avoir un search_vector unaccented (taken from https://stackoverflow.com/a/47248109/4293684 )
```
psql -d aides -c 'CREATE TEXT SEARCH CONFIGURATION french_unaccent( COPY = french ); ALTER TEXT SEARCH CONFIGURATION french_unaccent ALTER MAPPING FOR hword, hword_part, word WITH unaccent, french_stem;'
```

Importer le dump de la base de donnée
```
psql -h localhost -U aides -d aides -f data.sql
```

## Setups additionels

```
// se mettre dans le dossier src
cd src

// si il reste des migrations (le dump de la base de donnée est peut-être ancien)
pipenv run python manage.py migrate

// traductions (voir le README)
make makemessages
pipenv run python manage.py compilemessages (?)

// Assets
npm install
npm install -g sass
pipenv run python manage.py compress (--force ?)
```

## Variables d'environment

- Dupliquer .env.example et renommer en .env.local
- modifier `ALLOWED_HOSTS` : `.aides-territoires.local,aides.francemobilites.fr,aides.local,francemobilites.aides-territoires.local,127.0.0.1`
- rajouter en bas du fichier `/etc/hosts` (ouvrir avec sudo) : `127.0.0.1 aides-territoires.local francemobilites.aides-territoires.local`


## S'assurer que les tests passent

Prérequis : installer geckodriver.

```
pipenv run py.test
```

## Lancer l'application

```
pipenv run python manage.py runserver
```

L'application est disponible sur http://127.0.0.1:8000/ ou http://aides-territoires.local:8000/
