# Requis pour importer des données sur Aides-territoires

Cette page donne les détails des données attendues lorsque l'on cherche à intégrer, sur le site d'Aides Territoires, de données provenant d'organismes partenaires.


* _Pour vision d'ensemble, consulter la page : [comment publier vos données pour une reprise sur Aides territoires](https://github.com/MTES-MCT/aides-territoires/wiki/Comment-publier-vos-donn%C3%A9es-pour-une-reprise-sur-Aides-territoires)_

* _Si vous cherchez plutôt à utiliser l'API de présentation des données d'Aides Territoire, nous vous recommandons de consulter cette page : https://aides-territoires.beta.gouv.fr/data/_


## Les données à présenter

Voici une recommandation sur les champs des données à présenter.

| Champs | Format | Description |
| --- | --- | --- |
| `id` | numérique | Identifiant unique |
| `name` | texte, max 180 caractères | Le titre doit commencer par un verbe à l’infinitif pour que l'objectif de l'aide soit explicite vis-à-vis de ses bénéficiaires |
| `description` | texte | Description complète de l'aide et de ses objectifs |
| `eligibility` | texte | Éligibilité |
| `application_url` |  url | Lien vers une démarche en ligne |
| `start_date` | date | Date d'ouverture. À quelle date l'aide est-elle ouverte aux candidatures ? |
| `predeposit_date` | date | Date de pré-dépôt. Quelle est la date de pré-dépôt des dossiers, si applicable ?|
| `submission_deadline` | date | Date de clôture. Quelle est la date de clôture de dépôt des dossiers ? |
| `subvention_rate_lower_bound` | text | Valeur minimale de la subvention |
| `subvention_rate_upper_bound` | text | Valeur maximale de la subvention |
| `contact` | text | Contact |
| `recurrence` | text | Récurrence |
| `project_examples` | text | Exemples de projets réalisables |


