[Pour référence](https://www.gnu.org/software/make/manual/html_node/Quick-Reference.html)
[Conventions](https://www.gnu.org/software/make/manual/html_node/Makefile-Basics.html)

* Inclure un autre fichier (en préambule) : `-include <filename>`
  *exemple* : `-include .env`
* Définition d'un paramètre : `<PARAM_NAME>=<param_value>`
* appel à un paramètre : `${PARAM_NAME}`