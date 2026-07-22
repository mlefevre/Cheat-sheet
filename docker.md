* build image named `<app>` 
  `docker build -t <app> .`
* démarre conteneur basé sur l'image `<app>`
  `docker run <app>`
* démarrer le container en foreground (branche container sur la console)
  `docker run -it <app>`
* Liste les images actuellement exécutées
  `docker ps`
* exécute `<command>` dans `<imageName>` (`<cmd>` = sh par exemple)
  `docker exec -it <imageName> <command>`
  *exemple* : exécute un terminal dans le conteneur `<name>` : 
	* `docker exec -it <name> /bin/bash`
* liste les images existante (pas uniquement celles pour lesquelles un conteneur tourne)
  `docker image ls`
* affiche les logs du conteneur `<name>`
  `docker logs [-f] <name>`
	* `-f` pour suivre les logs
* affiche les port mappé par le conteneur `<name>`
  `docker port <name>`
* mettre en communication 2 conteneurs
  `docker network connect <network du 1er conteneur> <id du 2nd conteneur>`

## docker compose
* **Démarrage** en utilisant un fichier `docker-compose.yml`présent dans le répertoire local :
  `docker compose up -d`
	* `-d` → mode détaché
* Arrêt  en utilisant un fichier `docker-compose.yml`présent dans le répertoire local :
  `docker compose down`
	* `--remove-orphans`	→ élimine les vieilles images qui ne seraient pas/plus documentées dans le yaml
* **Construire** une (ou plusieurs) image docker en se basant sur le `docker-compose.yml` local
  `docker compose build`
	* `--no-cache` →  sans tenir compte des cache éventuels : * du passé faisons table rase* 
* **liste** les images composant le compose et leurs statuts
  `docker compose ps`
* permet de suivre les **logs** des tous les services lancés par docker compose.
  `docker compose logs -f`

