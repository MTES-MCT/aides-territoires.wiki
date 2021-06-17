
### En local

1. On utilise `django.core.mail.backends.console.EmailBackend` pour afficher l'email dans la console.
2. Vérifier dans env.local EMAIL_BACKEND
3. Désactiver les alertes par précaution, par exemple en faisant ceci :

    ```
    python3 manage.py shell_plus
    Alert.objects.update(validated=False)
    ```

4. Dans l'admin, retrouver l'alerte qu'on veut envoyer et changer
    - Activer l'alerte
    - Mettre la date de dernier envoie dans le passer

5. Envoyer les alertes:

    ```
    python3 manage.py send_alerts
    ```

