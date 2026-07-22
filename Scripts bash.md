
>[!tip] Astuce
>Toujours commencer par le Shebang → #! ]

# Variables
### Definition

* aString="string"
* aInt=42
* anArray=("Frodo" "Pippin" "Sam" "Merry")

### Access
* Array 
	* →le 3e élément du tableau → `${anArray[2]}`
	* → Tout le tableau `${anArray[@]}`

# Scripts
### Conditions
Les conditions sont utilisées par les if, while, until ...
Elles sont utilisés dans `[[ condition ]]` , `test(condition)` ou `[ condition ]`

* `-e` ou `-f` ou `-a` : `true` si le fichier existe
* `-d` :  `true` si le dossier existe
* `-s` :  `true` si le fichier existe et n'est pas vide
* `-x` : `true` si le fichier existe et est exécutable
* `-z` : `true` si la string est vide
*  `<string>` : `true` si la string est non vide

### if .. else

````
if [ condition ];  then
    block
else
   block
fi
````

### for
````
for i in {1..5}; do
   block
done
````
### while
````
while [ condition ]; do
   block
done
````
