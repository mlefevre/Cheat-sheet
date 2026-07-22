Outil cli permettant de définir pour une commande plusieurs **alternatives** et permettant de passer facilement de l'une à l'autre.

Cette commande s'exécute en root.

* `--config <cmd>` → **choix interactif** parmi les alternatives définies pour la commande `<cmd>` 
* `--display <cmd>` → affiche les alternatives définies pour `<cmd>`
* `--install <lien> <cmd> <path> <prio>` → ajoute une nouvelle alternative (située à `<path>`) pour la commande `<cmd>` dont le lien symbolique est `<lien>` avec la priorité `<prio>`

*Exemples*
* `sudo update-alternatives --config java`