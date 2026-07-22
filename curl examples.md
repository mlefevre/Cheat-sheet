

Appel basique : 
`curl <options> <URLs>`

L'url devrait commencer par le protocole (`http://`, `ftp://`...) mais curl est capable d'essayer de le deviner. Par défaut, `http` sera utilisé.
Il est possible de fournir plusieurs url à une seule commande. Elles seront exécuté séquentiellement avec une seule connexion si c'est possible. Ce qui permet d'optimiser les transferts si plusieurs ressources doivent être échangées.

## Exemples
Ci dessous, des exemples d'options pour différents usages de curl.

* Appel REST POST avec un json body (fourni dans le paramètre `data`) : 
  `--header "Content-Type: application/json" --request POST --data '{"key1":"value1", "key2":"value2"}'`

* Appel REST avec une **authentification** basique (username + pwd) : 
  `-u username:password` 

