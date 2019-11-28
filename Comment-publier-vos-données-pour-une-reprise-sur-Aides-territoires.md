Ce document s'adresse aux porteurs d'aides qui voudraient mettre en place un système de re-publication automatique de leurs aides sur Aides-territoires.

## Préambule

Il existe actuellement deux façons de procéder :

1. vous pouvez utiliser notre API de publication pour publier directement vos données sur Aides-territoires ;
2. vous pouvez publier vos données dans un fichier au format structuré (json, xml) que nous nous chargerons d'importer régulièrement.

Le premier mode vous offre le plus de souplesse : vous êtes libre de publier / éditer / dépublier vos aides à votre convenance ; cela demande en revanche un développement pour interfacer votre système informatique avec notre API.

Dans le second mode, nous sommes responsables de la récupération, le retraitement, la mise en forme et la publication des données. Dans la mesure ou nous travaillons avec un grand nombre de porteurs d'aides, cette solution réduit fortement notre capacité à publier des données complètes et qualitatives. Par ailleurs, nous serons tributaires de la qualité des données fournies.

## Mode 1. Interfaçage avec notre API de publication

**Note : API en cours de développement, nous contacter pour plus de détails.**

Nous proposons une API de type REST avec plusieurs urls (*endpoints*) vous permettant les actions suivantes :

 * GET — lister votre portefeuille d'aides et leur état (en brouillon ou publiées) ;
 * GET — récupérer le détail d'une aide ;
 * PUT — mettre à jour les données d'une aide existante ;
 * POST — créer une nouvelle aide ;

L'utilisation de l'API nécessite la création préalable d'un compte sur Aides-territoires et d'un jeton d'authentification (*token*) à inclure dans vos requêtes.

Les aides créées sont automatiquement liées à votre compte.

## Mode 2. Publication de vos données

Dans ce mode de fonctionnement, vous êtes responsables de la publication de vos données dans un fichier :

 - dans un format structuré (json ou xml) ;
 - accessible publiquement (via une url) ;
 - contenant des données complètes et qualitatives.

Nous nous chargerons ensuite d'importer ce fichier à intervalle régulier (quotidien, hebdomadaire, mensuel, à définir ensembles) pour re-publier les données sur Aides-territoires.

Dans ce mode, nous sommes tributaires de la qualité des données que vous mettez à notre disposition. Par ailleurs, nous travaillons avec de nombreux porteurs d'aides, aussi plus nous devons déployer d'effort pour re-traiter les données de chaque porteur, plus cela impacte notre capacité à publier des données complètes et qualitatives, et moins nous sommes en mesure d'assurer notre mission de service au public.

Par conséquent, plus le modèle de données que vous mettrez à disposition se rapprochera du notre, mieux nous pourrons traiter vos données.

**Nous contacter pour obtenir un exemple de fichier correspondant au mieux à notre modèle de données actuel.**

Nous avons [compilé une *checklist* de points à vérifier](https://github.com/MTES-MCT/aides-territoires/wiki/Mod%C3%A8le-de-maturit%C3%A9-de-la-mise-%C3%A0-disposition-de-donn%C3%A9es) pour vous aider à vérifier la qualité de publication de vos données.

Nous avons également [référencé des erreurs courantes](https://github.com/MTES-MCT/aides-territoires/wiki/Probl%C3%A8mes-rencontr%C3%A9s-lors-du-scraping-de-donn%C3%A9es), les mesures que nous sommes obligés de prendre pour les contourner, et la manière dont cela impacte la donnée publiée sur Aides-territoires.