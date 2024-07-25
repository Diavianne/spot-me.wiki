# Projet Spot-me

Le projet Spot-me permet de géolocaliser des événements, des bons plans, des bonnes tables pour les partager avec ma communauté. L'application s'adresse au grand public et qui s'adressera majoritairement son téléphone portable mais accessible sur ordinateur de bureau.

## Principales fonctionnalités
Les utilisateurs pourront : 
- Créer un compte (visiteur)
- S'authentifier (utilisateur enregistré)
- Modifier son mot de passe (spoter)
- Ajouter des spots
- Modifier des spots
- Supprimer des spots
- Accéder aux spots des autres utilisateurs (tout le monde)
- Ajouter des favoris
- Retrouver des favoris

## Les acteurs du projet
- Utilisateur non enregistré : un futur utilisateur qui n'a pas encore créé de compte
- Anonyme (utilisateur enregistré) : utilisateur avec un compte existant mais non identifié
- Spoter (enregistré) : un utilisateur authentifié et qui partage des spots

## Divers
- Persona : utilisateur idéal avec son identité, culture, cuisine, objectifs et frustration 
- Benchmark, SWOT, MOSCOW
- Gestion de projet
- à partir du moment où des fonctionnalités sont détaillées : maquettage, charte graphique (couleurs, iconographie, polices)


## Conception et modélisation 

### Dictionnaire de données

#### Entité : spot

| Attribut | Type | Longueur/précision | Obligation | Exemple |
| --- | --- | --- | --- | --- |
| **Nom** | Texte |200 | Oui | Bowling des Dunes |
|Description | Texte | 2000 | Nom | Un super bowling en famille |
| Image | Texte | 60 | Non | exemple-exemple-exemple.png |
| **Latitude** | Décimal | 9,6 | Oui | 48.862725|
| **Longitude** | Décimal | 9,6 | Oui | 2.872722|


#### Entité : catégorie

| Attribut | Type | Longueur/précision | Obligation | Exemple |
| --- | --- | --- | --- | --- |
| **Nom** | Texte |100 | Oui | Restaurant, Cinéma, Musée |




### Modèle Conceptuel des données (MCD)
![image](https://github.com/Diavianne/spot-me/assets/126564806/7e32c49b-365e-4024-bef2-995845adde6f)


### Modele logique des données Relationnel (MDL-R)
![image](https://github.com/Diavianne/spot-me/assets/126564806/3a098357-138b-4c75-9915-1aebbdbbca9a)

### Modele physique des données (MPD)
```sql
CREATE TABLE t_spots(
   spot_name VARCHAR(200),
   spot_lat VARCHAR(50),
   spot_lng VARCHAR(50),
   spot_desc VARCHAR(2000),
   spot_img VARCHAR(50),
   PRIMARY KEY(spot_name, spot_lat, spot_lng)
);
```

## Implémentation de la base de données

### Script DDL de la base de données 
```sql
DROP TABLE IF EXISTS t_spots;

CREATE TABLE t_categories(
	id_category int GENERATED ALWAYS AS IDENTITY,
	category_name varchar(100) NOT NULL,
	CONSTRAINT t_category_pkey PRIMARY KEY(id_category),
	CONSTRAINT t_category_ukey UNIQUE (category_name)

CREATE TABLE t_spots(
   id_spot INT GENERATED ALWAYS AS IDENTITY,
   spot_name VARCHAR(200),
   spot_lat VARCHAR(50),
   spot_lng VARCHAR(50),
   spot_desc VARCHAR(2000),
   spot_img VARCHAR(50),
   CONSTRAINT t_spots_pkey PRIMARY KEY(id_spot),
   CONSTRAINT t_spots_ukey UNIQUE(spot_name, spot_lat, spot_lng),
   CONSTRAINT t_categories_pkey PRIMARY KEY (category_name)
);

```

### Script DML d'initialisation des données
```sql
DELETE FROM t_spots;

INSERT INTO t_spots (spot_name, spot_lat, spot_lng) VALUES('Restaurant Emir', '34.040311', '5.290010');
```
