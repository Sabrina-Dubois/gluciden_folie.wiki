# **CONCEPTION ET MODÉLISATION DE LA BDD**

### 1) Dictionnaire de données
Un dictionnaire des données est une liste structurée qui décrit les caractéristiques de chaque élément de données d'un système, comme son nom, type, format et définition.

#### Entité : recipe
| Attribut      | Type    | Longueur/Précision | Obligatoire | Exemple                     |
|:-------------:|:-------:|:------------------:|:-----------:|:---------------------------:|
| **Nom**       | Texte   | 200                | Oui         | Carrot cake                 |
| Image         | Texte   | 41                 | Oui         | dhgf-qsjbjqkfvk-fjqdbqd.jpg |


#### Entité : catégory
| Attribut      | Type    | Longueur/Précision | Obligatoire | Exemple                     |
|:-------------:|:-------:|:------------------:|:-----------:|:---------------------------:|
| **Nom**       | Texte   | 200                | Oui         | Carrot cake                 |


### 2) MCD : Modèle Conceptuel de Données

Niveau conceptuel, le MCD un diagramme est souvent représenté par une relation entité-association (ERD pour Entity-Relationship Diagram): il est compréhensible par les humains.
Il permet de visualiser les: 
- **_ENTITÉS_** : objets ou concept de l'application
- _**ATTRIBUTS**_ : propriétés des entités
- _**ASSOCIATIONS**_ : liens entre les entités
- _**IDENTIFIANT**_ : attribut unique sans doublon
- _**CARDINALITÉS**_ : lien entre une entité et un association qui précise le minimum et le maximum de fois que l'entité peut être concerné par l'association

<img width="793" alt="MCD Category" src="https://github.com/user-attachments/assets/73665f65-d2d6-4464-9ef1-85cc91198b13">


### 3) MLD : Modèle Logique de Données
Niveau logique, le MLD traduit le MCD en un modèle logique compatible avec un système de gestion de base de données (SGBD) relationnel. Il conserve la structure conceptuelle tout en ajoutant des détails techniques nécessaires pour l'implémentation:
- _**TABLE**_ <- entité du MCD 
- _**COLONNE**_ <- attribut des entités
- _**CLÉS PRIMAIRE**_ <- Identifiant unique
- _**CLÉS ÉTRANGÈRE**_ <- clés primaire d'autres tables pour établir des relations

<img width="809" alt="MLD category" src="https://github.com/user-attachments/assets/9563d2fb-3955-4363-9bd0-39dc464864d2">


### 4) MPD : Modèle Physique de Données
Le MPD est la représentation du modèle logique en termes physiques c'est à dire par un logiciel. Il utilise le code compréhensible pour le SGBD tels que : 
- _**TYPES DE DONNÉES**_ : Types spécifiques pour les colonnes -> VARCHAR, INT
- _**INDEX**_ : Structures de données pour accélérer les requêtes
- _**CONTRAINTES**_ : Règles pour garantir l'intégrité des données -> : NOT NULL, UNIQUE
- _**PARTIONNEMENT**_ : Division des tables pour optimiser les performances
```SQL
CREATE TABLE t_recipes(
	recipe_name VARCHAR(200),
	recipe_picture VARCHAR(41),
	CONSTRAINT t_recipes_pkey PRIMARY KEY(recipe_name)
); 
Create Table t_categories(
       category_name VARCHAR(200),
       CONSTRAINT t_categories_pkey PRIMARY KEY(category_name)
);
Create Table t_recipes_categories(
       recipe_name VARCHAR(200),
       category_name VARCHAR(200),
       CONSTRAINT t_recipes_categories_pkey PRIMARY KEY(recipe_name,category_name),
       CONSTRAINT fk_recipe_name FOREIGN KEY(recipe_name) REFERENCES t_recipes(recipe_name),
       CONSTRAINT fk_category_name FOREIGN KEY(category_name) REFERENCES t_categories(category_name),
);
```

# **BDD**

### 1) DDL : Data Definition Language -> Langage de définition de données
Il permet de définir la structure ou le schéma de la base de données: 
- `CREATE` : Les instructions `CREATE` sont utilisées pour définir le schéma de structure de la base de données :
- `DROP` : suppresion des tables et des bases de données du SGBDR
- `ALTER`: modification de la structure de la base de données
- `TRUNCATE` : suppression de  toutes les lignes de la table et de libérer l'espace contenant la table

```SQL
DROP TABLE IF EXISTS t_recipes;
DROP TABLE IF EXISTS t_categories;
DROP TABLE IF EXISTS t_recipes_categories;

CREATE TABLE t_categories(
   id_category INT GENERATED ALWAYS AS IDENTITY, -- SMALL/BIG
   category_name VARCHAR(100) NOT NULL,
   CONSTRAINT t_id_categories_pkey PRIMARY KEY(id_category),
   CONSTRAINT t_categories_ukey UNIQUE(category_name) 
);

CREATE TABLE t_recipes(
	id_recipe INT GENERATED ALWAYS AS IDENTITY, -- singulier -> réfère à un seul
	recipe_name VARCHAR(200) NOT NULL,
	recipe_picture VARCHAR(80) NOT NULL,
	CONSTRAINT t_id_recipes_pkey PRIMARY KEY(id_recipe), -- pluriel -> représente la collection de tous les id de recipe
	CONSTRAINT t_recipes_ukey UNIQUE(recipe_name)
);

CREATE TABLE t_recipes_categories(
	id_recipe INT,
    id_category INT,
    CONSTRAINT t_recipes_categories_pkey PRIMARY KEY(id_recipe, id_category),  -- Clé primaire composite
    CONSTRAINT t_recipes_fkey FOREIGN KEY(id_recipe) REFERENCES t_recipes(id_recipe),  -- Clé étrangère vers les recettes
    CONSTRAINT t_categories_fkey FOREIGN KEY(id_category) REFERENCES t_categories(id_category)  -- Clé étrangère vers les catégories
);
```

### 2) DML : Data Manipulation Language -> Langage de manipulation de données
Il permet de modifier l'instance de base de données en insérant, modifiant et supprimant ses données. Il est chargé d’effectuer tous types de modifications de données dans une base de données:
- `INSERT` : instruction qui est une requête SQL ->  insertion des données dans la ligne d'un tableau
- `UPDATE` : modifier la valeur d'une colonne du tableau
- `DELETE` : suppression d' une ou plusieurs lignes d'un tableau

```SQL 
INSERT INTO t_recipes (recipe_name, recipe_picture)
	VALUES ('Carrot cake',null);
````
### 3) DCL : Data Control Language -> Langage de contrôle de données
Il est utile pour accorder des « droits et autorisations »: 
- `GRAND SELECT` : donne aux utilisateurs des privilèges d'accès à une base de données.
- `REVOKE` : sauvegarde les autorisations de l'utilisateur

### 4) TCL : Transaction Control Language -> Langage de contrôle des transactions 
Le langage de contrôle des transactions ou les commandes TCL traitent la transaction au sein de la base de données.
- `COMMIT` : enregistre toutes les transactions dans la base de données
- `ROLLBACK` : annule les transactions qui n'ont pas déjà été enregistrées dans la base de données
- `SAVEPOINT` : aide à définir un point de sauvegarde dans une transaction

### 5) DQL : Data Query Language -> Langage de requête de données
Il est utilisé pour récupérer les données de la base de données. Il n'utilise qu'une seule commande :
- `SELECT` : sélectionne l'attribut en fonction de la condition décrite par la clause WHERE.
