Petites recettes *vite fait bien fait* en SQL

* Vider une db = supprime toutes les tables
  >[!danger]
>!!! pas de confirmation ⇒ vérifier très attentivement l'environnement !!!
````sql
DROP SCHEMA public CASCADE;
CREATE SCHEMA public;
GRANT ALL ON SCHEMA public TO postgres;
GRANT ALL ON SCHEMA public TO public;
````

````sql
INSERT INTO tablename (col1, col2, col3)
VALUES (val1, val2, val3)
````

