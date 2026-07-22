Système de gestion de repo pour rpm.
C'est le remplaçant de `yum`.

* `dnf repolist` : liste les repo actif
* `dnf list <package>`  : liste les packages `<package>` disponible, `<package>` peut contenir des jokers (plus efficace)
* `dnf list --installed` : liste les packages installés
* `dnf info <package>` : info sur le `<package>`