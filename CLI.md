Command Line Interface → différents outils en ligne de commande

* [[dnf]] : Système de gestion de paquet.
* findmnt : trouve un **file system** en fournissant un *point de montage* ou un *device* :
	* `-S` : spécifie le device
		* /dev/sda1
		* /dev/dm-8
	* `-T` : spécifie le point de montage
	* `--evaluate --fstab` : reprend le contenu du fichier  `/etc/fstab` (en plus lisible)
* [[Git]]
* last : Qui était connecté quand ?
	* `-6` : les 6 derniers utilisateurs connectés
	* `--time-format=iso --since 2026-07-21 --until 2026-07-22` :  les utilisateurs connecté le 22 juillet 2026
	* `last | grep reboot` : récupère tous les redémarrages
* [[rename]]
* réseau
	* [[curl examples]]
	* [[scp]]
	* [[netcat]] : swiss knife for network inspection
	* `netstat -aplut` → liste les ports ouverts
	* `nslookup <url>` → info sur la résolution (dns) de l'url fournit
* [[scp]] : copie depuis `<source>` vers `<dest>` sur ssh
* [[sed]]: Editeur de texte non interactif
* sha256
	* `sha256sum <file>` : génère signature SHA256 d'un fichier `<file>`
	* `sha256sum -c <file>` : compare les signatures contenues dans le `<file>` avec les fichiers listés dans le `<file>`.
	  La structure du fichier doit être la suivante :`<signature sha256> <filename>` 
* [[ssh-keygen]]
* systemd
	* [[journalctl]] : explore les logs de systemd
	* [[systemctl]] : gère les services.
* [[tar]]
* [[update-alternatives]] : outil permettant de définir des alternatives pour une commande
* yum → [[dnf]]