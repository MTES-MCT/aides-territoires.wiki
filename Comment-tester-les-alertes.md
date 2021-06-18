
### En local

1. On utilise `django.core.mail.backends.console.EmailBackend` pour afficher l'email dans la console.
    - Vérifier dans `env.local` que la config `EMAIL_BACKEND` n'est pas redéfinie

2. Désactiver les alertes par précaution, par exemple en faisant ceci :

    ```
    python3 manage.py shell_plus
    Alert.objects.update(validated=False)
    ```

3. Dans l'admin, retrouver l'alerte qu'on veut envoyer et :
    - Cocher la checkbox 'confirmée'
    - Modifier la date de dernière alerte de manière à ce que de nouvelles aides aient été publiées depuis. 

4. Envoyer les alertes:

    ```
    python3 manage.py send_alerts
    ```

### En staging

1. Dans l'admin scalingo (scalingo>NomDeLappReview>Environnement) ne garder dans la variable d'environnement `EMAIL_WHITELIST` que l'adresse email à laquelle on veut envoyer une alerte:
    ```
    EMAIL_WHITELIST=monNom@test.com
    ```

2. Dans le terminal se connecter à l'app review : 

    ```
    scalingo --app nomDeLapp run bash
    ```
3. Lancer le shell (scalingo n'accepte pas la commande shell_plus)

    ```
    python3 manage.py shell
    ```

4. Par précaution passer toutes les alertes en statut "non confirmée"

    ```
    from alerts.models import * 
    Alert.objects.update(validated=False)
    ```

5. Dans l'admin, retrouver l'alerte qu'on veut envoyer et :
    - Cocher la checkbox 'confirmée'
    - Modifier la date de dernière alerte de manière à ce que de nouvelles aides aient été publiées depuis. 

6. Sortir du shell et lancer l'envoi des alertes

    ```
    exit()
    python3 manage.py send_alerts
    ```