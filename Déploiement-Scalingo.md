## Installer Aides-territoires sur Scalingo

## Variables d'environnement

Les variables d'environnement sont définies dans la plateforme Scalingo via l'interface web.

Nous maintenons dans le fichier `.env.scalingo.example`, une liste de ces variables.
Ce fichier sera bien utile s'il faut installer une instance Sacalingo "from scratch".

### Tester les configuration Scalingo depuis une machine locale

Pour récupérer en local les variables déjà mises en place sur Scalingo, on peut faire ceci :

    # Ceci va écraser le fichier `.env.saclingo`
    # scalingo -app aides-territoires env > .env.scalingo


Si le fichier `.env.scalingo` est présent, il sera alors utilisé comme source pour charger les variables d'environnement.

On peut utiliser l'options `--settings core.settings.scalingo`, par exemple comme ceci :

    ./manage.py shell --settings core.settings.scalingo
    ./manage.py runserver 0:8000 --settings core.settings.scalingo


### À propos des alias


Remarques 
DATABASE_URL=$SCALINGO_POSTGRESQL_URL


### Base de données

Lors de l'installation initiale de la base de données, il faut faire ceci :

    scalingo --app aides-territoires pgsql-console
    aides_terri=> CREATE extension pg_trgm;

## À propos de pathlib

Dans les fichiers `settings.scalingo` nous utilisons la librairie standard python `pathlib` pour manipuler les répertoires.
Il faut savoir que `unipath` ne fonctionne pas bien sur Scalingo.

