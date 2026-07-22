Outil d'archivage et de compression.

* Créer une archive (= concaténer différents fichiers en un seul)
  → `tar -cf <filename>.tar <source>`
* Créer une archive et la compresser : 
	* `tar -czf <filename>.tar.gz <source>`  ← compression par défaut en utilisant gunzip
	* `tar -cJf <filename>.tar..xz <source>`  ← compression en utilisant **xz** (beaucoup plus efficace mais beaucoup plus lent)
* Décompresser une archive :
  `tar -xf <filename>.tar`   (si l'archive est comprimée, la décompression sera faite automatiquement en **tenant compte du suffixe** de l'archive)
* Décompresse une archive dans un répertoire spécifique: 
  → `tar -xf <filename>.tar -C <dir>`