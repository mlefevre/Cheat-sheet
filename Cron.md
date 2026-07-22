Une tâche cron s'exécute dans le dossier home de son utilisateur 
    ⇒ ! si l'utilisateur n'a pas de home, la tâche ne pourra pas s'exécuter car la première instruction sera un cd vers ce home folder inexistant.
Chaque utilisateur possède sa propre liste cron.
> [!info]
Les **logs** d'exécution sont disponibles dans `/var/log/cron/` (pour RHEL)
### CLI
Interaction avec la liste cron de l'utilisateur connecté à partir de la ligne de commande : 
* `crontab -l` → liste les tâches cron configuré pour l'utilisateur connecté
* `crontab -e` → permet d'ajouter une nouvelle tâche cron.
* `crontab -u <user>` → permet de modifier/consulter le cron de l'utilisateur `<user>`

### Syntaxe
````
minute - hour - day of the month -  month - day of the week
````

valeurs autorisées
• minute: 0-59
• hour: 0-23
• day of the month: 1-31
• month: 1-12 | JAN-DEC
• day of the week: 0-6 | SUN-SAT

### Exemples

* `50 1 * * * systemctl restart alfresco.service`
  → exécution à 1h50 tous les jours de l'année.
* `30 10 1 */6 * /srv/updateIamPwd/getAllBosUsers.sh; /srv/updateIamPwd/updateIAMPassword.sh bosUsers` 
  → exécution à 10h30 le premier jours du mois une fois tous les 6 mois.
