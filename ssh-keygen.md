* Remove a known key for an host `<host>`  (dans le fichier ~/.ssh/known_hosts ):
  `ssh-keygen -R <host>`
* create a new key pair 
  `ssh-keygen -t <type> -b <size> -f <filepath>`
	* `ssh-keygen -t ecd` pour une clef de type `ed25519`