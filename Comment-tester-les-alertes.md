
### En local

1. On utilise `django.core.mail.backends.console.EmailBackend` pour afficher l'email dans la console.
    - Vérifier dans `env.local` que la config `EMAIL_BACKEND` n'est pas redéfinie

2. Désactiver les alertes par précaution, par exemple en faisant ceci :

    ```
    python3 manage.py shell_plus
    Alert.objects.update(validated=False)
    ```

3. Dans l'admin, retrouver l'alerte qu'on veut envoyer et changer
    - Cocher la checkbox 'confirmée'
    - Modifier la date de dernière alerte de manière à ce que de nouvelles aides aient été publiées depuis. 

4. Envoyer les alertes:

    ```
    python3 manage.py send_alerts
    ```

