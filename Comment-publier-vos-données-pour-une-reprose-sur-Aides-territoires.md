Cette page est consacrée à l'intégration, sur le site d'Aides Territoires, de données provenant d'organismes partenaires.

* _Si vous cherchez plutôt à utiliser l'API de présentation des données d'Aides Territoire, nous vous recommandons de consulter cette page : https://aides-territoires.beta.gouv.fr/data/_

## Les différentes procédures de publication des données

Les données présentées sur le site Aides Territoires proviennent de plusieurs source :

1. La saisie manuelle via le formulaire de publication du site.
1. Des fichiers au format structuré (json, xml) que nous nous chargeons d'importer régulièrement.
1. L’API de publication pour faire le lien automatique entre les données de nos partenaires et les données d’Aides-territoires.

### 1. Saisir manuellement les données

Les porteurs d'aides qui souhaitent référencer manuellement leurs dispositifs doivent se créer un compte sur Aides-territoires et saisir les champs du formulaire en ligne : https://aides-territoires.beta.gouv.fr/aides/publier/


### 2. Importer les données via un fichier json ou xml

L'organisme partenaire publie ses données dans un fichier au format structuré (json, xml) que nous nous chargerons d'importer.

L'équipe technique d'Aides Territoire mets en place le mécanisme d'import qui permet de récupérer les données fournies par le partenaire et de les importer automatiquement dans la base de données.

Le fichier doit :

- Être publié dans un format structuré (json ou xml) ;
- Être accessible publiquement (via une url) ;
- Contenir des données complètes et qualitatives.

Aides-territoires se charge ensuite d'importer ce fichier à intervalle régulier (quotidien, hebdomadaire ou mensuel, en fonction de ce que nous définissons ensemble) pour mettre à jour les données sur Aides-territoires.

Aides-territoires est ici tributaire de la qualité des données que l'organisme partenaire met à disposition. Par ailleurs, nous travaillons avec de nombreux porteurs d'aides, aussi plus nous devons déployer d'effort pour re-traiter les données de chaque porteur, plus cela impacte notre capacité à publier des données complètes et qualitatives, et moins nous sommes en mesure d'assurer notre mission de service au public.

Par conséquent, plus le modèle de données que vous mettrez à disposition se rapprochera du notre, mieux nous pourrons traiter vos données.

- **Nous contacter pour obtenir un exemple de fichier correspondant au mieux à notre modèle de données actuel : aides-territoires@beta.gouv.fr**

- Plus de détails concernant la présentation des données sont disponibles sur cette page : [Format des données publiées sur Aides territoires](https://github.com/MTES-MCT/aides-territoires/wiki/Format-des-donn%C3%A9es-publi%C3%A9es-sur-Aides-territoires)

- Nous avons [compilé une *checklist* de points à vérifier](https://github.com/MTES-MCT/aides-territoires/wiki/Mod%C3%A8le-de-maturit%C3%A9-de-la-mise-%C3%A0-disposition-de-donn%C3%A9es) pour vous aider à vérifier la qualité de publication de vos données.

- Nous avons également [référencé des erreurs courantes](https://github.com/MTES-MCT/aides-territoires/wiki/Probl%C3%A8mes-rencontr%C3%A9s-lors-du-scraping-de-donn%C3%A9es), les mesures que nous sommes obligés de prendre pour les contourner, et la manière dont cela impacte la donnée publiée sur Aides-territoires.


### 3. Utiliser l'API de publication Aides-territoires

L'organisme partenaire est libre de publier / éditer / dépublier les aides.
Cela demande en revanche un développement pour faire l'interface avec l'API de publication.

**Note : API en cours de développement, nous contacter pour plus de détails.**

Nous proposons une API de type REST avec plusieurs urls (*endpoints*) vous permettant les actions suivantes :

 * PUT — mettre à jour les données d'une aide existante ;
 * POST — créer une nouvelle aide ;

L'utilisation de l'API nécessite la création préalable d'un compte sur Aides-territoires et d'un jeton d'authentification (*token*) à inclure dans vos requêtes.

Les aides créées sont automatiquement liées à votre compte.
