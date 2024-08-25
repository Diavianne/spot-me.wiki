Le chef d'oeuvre n'est pas un concours de start-up, pas une innovation, pas non plus un produit fini, pas même un MVP. C'est un prototype.

# Projet Spot-me

Le projet Spot-me permet de géolocaliser des événements, des bons plans, des bonnes tables pour les partager avec une communauté. L'application s'adresse au grand public et qui utilisera majoritairement son téléphone portable. Cependant l'application sera utilisable avec un ordinateur de bureau.

## Principales fonctionnalités
- Créer un compte (Utilisateur non enregistré)
- S'authentifier (Utilisateur enregistré)
- Modifier son mot de passe (spoter)
- Ajouter des spots (spoter)
- Modifier des spots (spoter)
- Supprimer des spots (spoter)
- Consulter ses propres spots (spoter)
- Accéder aux spots des autres utilisateurs (tout le monde)
- Ajouter des spots en favoris (spoter)
- Retrouver ses spots favoris (spoter)

## Acteurs (rôles)
- Utilisateur non enregistré : un futur utilisateur qui n'a pas encore créé de compte
- Utilisateur enregistré : un utilisateur enregistré qui n'est pas authentifié
- Spoter (enregistré) : un utilisateur authentifié et qui partage ses spots

## Divers
- Persona : utilisateur idéal avec son identité, culture, objectifs et frustrations
- Benchmark, SWOT, MOSCOW
- Gestion de projet
- A partir du moment où des fonctionnalités sont détaillées : maquette, charte graphique, police

## Conception et modélisation de la base de données

### Dictionnaire des données

#### Entité : spot

| Attribut | Type | Longueur/précision | Obligatoire | Exemple |
| --- | --- | --- | --- | --- | 
| **Nom** | Texte | 200 | Oui | Bowling des dunes |
| Description | Texte | 2000 | Non | Un super bowling en famille |
| Image | Texte | 41 | Non | sdfsdf-sd-5654564-sg-5654sdg-s565.png |
| **Latitude** | Décimal | 9,6 | Oui | 48.862725 |
| **Longitude** | Décimal | 9,6 | Oui | 2.287592 |

#### Entité : catégorie

| Attribut | Type | Longueur/précision | Obligatoire | Exemples |
| --- | --- | --- | --- | --- | 
| **Nom** | Texte | 100| Oui | Restaurant, Cinéma, Bar |

### Modèle Conceptuel des Données (MCD)
![mcd](https://github.com/user-attachments/assets/377bbdf4-021e-40b5-b9eb-4a9ecc96e52c)

### Modèle Logique des Données Relationnel (MLD-R)
![mld](https://github.com/user-attachments/assets/cae7c625-f47d-497a-a8d9-c65cd1cfa663)

### Modèle Physique des Données (MPD)
```sql
CREATE TABLE t_categories (
   category_name VARCHAR(100),
   CONSTRAINT t_categories_pkey PRIMARY KEY (category_name)
);

CREATE TABLE t_spots (
   spot_name VARCHAR(200),
   spot_lat DECIMAL(9,6),
   spot_lng DECIMAL(9,6),
   spot_desc VARCHAR(2000),
   spot_img VARCHAR(41),
   category_name VARCHAR(100),
   CONSTRAINT t_spots_pkey PRIMARY KEY (spot_name, spot_lat, spot_lng),
   CONSTRAINT t_spots_categories_fkey FOREIGN KEY (category_name) REFERENCES t_categories(category_name) 
);
```

## Implémentation de la base de données

### Script DDL de mise en place de la base de données
```sql
DROP TABLE IF EXISTS t_spots;
DROP TABLE IF EXISTS t_categories;

CREATE TABLE t_categories (
   id_category INT GENERATED ALWAYS AS IDENTITY,
   category_name VARCHAR(100) NOT NULL,
   CONSTRAINT t_categories_pkey PRIMARY KEY (id_category),
   CONSTRAINT t_categories_ukey UNIQUE (category_name)
);

CREATE TABLE t_spots (
	id_spot INT GENERATED ALWAYS AS IDENTITY,
	spot_name VARCHAR(200) NOT NULL,
	spot_lat DECIMAL(9,6) NOT NULL,
	spot_lng DECIMAL(9,6) NOT NULL,
	spot_desc VARCHAR(2000),
	spot_img VARCHAR(41),
	spot_category_id INT,
	CONSTRAINT t_spots_pkey PRIMARY KEY (id_spot),
	CONSTRAINT t_spots_ukey UNIQUE (spot_name, spot_lat, spot_lng),
	CONSTRAINT t_spots_categories_fkey 
		FOREIGN KEY (spot_category_id) 
		REFERENCES t_categories(id_category) 
);
```

### Script DML d'initialisation des données
```sql
DELETE FROM t_spots;

INSERT INTO t_spots (spot_name, spot_lat, spot_lng) VALUES 
 ('Tour Eiffel', 48.8584717, 2.2936171),
 ('Musée du Louvre', 48.8606111, 2.3350637);
```