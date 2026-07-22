Gére les services. 
Les services sont définit dans `/etc/systemd/system`

* `systemctl list-unit-files --types=service --state=enabled|disabled` →→ Liste les services actifs|inactifs
* `systemd-analyse blame` →→  liste les process lancés au démarrage par systemd et leur temps de démarrage pour savoir lesquels sont les plus lent.