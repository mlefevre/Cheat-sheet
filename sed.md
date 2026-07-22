Editeur de texte non interactif.
* `sed 's/old/new/g' <file>` : remplace toutes les occurrences de 'old' par 'new' dans le contenu de `<file>`
	* `g` → pour la recherche globale
	* `I` → pour la recherche case insensitive

==Remarque sur les /== : le caractère n'est pas réservé !
⇒ `sed 's$old$new$' <file>`  fonctionnerait tout aussi bien ⇒ ce qui permet d'utiliser des / dans les string à chercher/remplacer (utile pour les paths)