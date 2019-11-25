Ce document s'adresse aux porteurs d'aides qui voudraient nous permettre de re-publier leurs aides sur Aides-territoires.

## Préambule

Il existe actuellement deux façons de procéder :

1. vous pouvez utiliser notre API de publication pour publier directement vos données sur Aides-territoires ;
2. vous pouvez publier vos données dans un fichier au format structuré (json, xml) que nous nous chargerons d'importer régulièrement.

Le premier mode vous offre le plus de souplesse : vous êtes libre de publier / éditer / dépublier vos aides à votre convenance ; cela demande en revanche un développement pour interfacer votre système informatique avec notre API.

Dans le second mode, nous sommes responsables de la récupération, le retraitement, la mise en forme et la publication des données. Dans la mesure ou nous travaillons avec un grand nombre de porteurs d'aides, cette solution réduit fortement notre capacité à publier des données complètes et qualitatives. Par ailleurs, nous serons tributaires de la qualité des données fournies.

## Interfaçage avec notre API de publication

**Note : API en cours de développement, nous contacter puor plus de détails.**

Nous proposons une API de type REST avec plusieurs urls (*endpoints*) vous permettant les actions suivantes :

 * GET — lister votre portefeuille d'aides et leur état (en brouillon ou publiées) ;
 * GET — récupérer le détail d'une aide ;
 * PUT — mettre à jour les données d'une aide existante ;
 * POST — créer une nouvelle aide ;

L'utilisation de l'API nécessite la création préalable d'un compte sur Aides-territoires et d'un jeton d'authentification (*token*) à inclure dans vos requêtes.

Les aides créées sont automatiquement liées à votre compte.
