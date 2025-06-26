# 🗃️ Base de Données – EasyGroup

Ce document décrit la structure de la base de données relationnelle utilisée dans le projet EasyGroup. Elle est conçue pour garantir l'intégrité des données et permettre une évolution future sans rupture.

---

## 🧱 Modèle relationnel

La base est composée de **7 tables** :

- `user`
- `list`
- `list_share`
- `person`
- `draw`
- `group`
- `group_person`

---

## 📋 Détail des tables

### 👤 Table `user`
Contient les comptes utilisateurs.

| Champ        | Type                   | Contraintes                     |
|--------------|------------------------|----------------------------------|
| id           | int                    | PK, auto-incrémenté             |
| email        | varchar(255)           | NOT NULL, UNIQUE                |
| first_name   | varchar(255)           | facultatif                      |
| last_name    | varchar(255)           | facultatif                      |
| password     | varchar(255)           | NOT NULL                        |
| cgu_date     | date                   | date d'acceptation CGU          |
| is_activated | boolean                | NOT NULL                        |
| created_at   | datetime(6)            | NOT NULL, défaut: now()         |
| updated_at   | datetime(6)            | NOT NULL, défaut: now()         |
| role         | enum('USER','ADMIN')   | NOT NULL, défaut: USER          |

---

### 🗂️ Table `list`
Listes de personnes créées par les utilisateurs.

| Champ     | Type           | Contraintes                             |
|-----------|----------------|------------------------------------------|
| id        | int            | PK, auto-incrémenté                     |
| name      | varchar(255)   | NOT NULL                                |
| user_id   | int            | FK vers `user.id`, NOT NULL             |
| is_shared | boolean        | NOT NULL, défaut: false                 |

🔒 Clé unique : `(name, user_id)`

---

### 🤝 Table `list_share`
Gestion du partage des listes entre utilisateurs.

| Champ               | Type | Contraintes                           |
|---------------------|------|----------------------------------------|
| id                  | int  | PK, auto-incrémenté                    |
| list_id             | int  | FK vers `list.id`, NOT NULL            |
| shared_with_user_id | int  | FK vers `user.id`, NOT NULL            |

🔒 Clé unique : `(list_id, shared_with_user_id)`

---

### 👥 Table `person`
Personnes appartenant à une liste.

| Champ         | Type                            | Contraintes              |
|---------------|----------------------------------|---------------------------|
| id            | int                             | PK                        |
| name          | varchar(50)                     | NOT NULL                  |
| gender        | enum('FEMALE','MALE','OTHER')   | NOT NULL                  |
| age           | int                             | NOT NULL                  |
| french_level  | int                             | NOT NULL (1 à 4)          |
| tech_level    | int                             | NOT NULL (1 à 4)          |
| old_dwwm      | boolean                         | NOT NULL                  |
| profile       | enum('A_LAISE','RESERVE','TIMIDE') | NOT NULL               |
| list_id       | int                             | FK vers `list.id`         |

---

### 🎲 Table `draw`
Tirage généré à partir d'une liste.

| Champ      | Type         | Contraintes                   |
|------------|--------------|-------------------------------|
| id         | int          | PK, auto-incrémenté           |
| created_at | datetime(6)  | facultatif                    |
| list_id    | int          | FK vers `list.id`             |
| title      | varchar(255) | Titre personnalisé            |

---

### 👪 Table `group`
Groupes générés dans un tirage.

| Champ    | Type         | Contraintes                 |
|----------|--------------|------------------------------|
| id       | int          | PK, auto-incrémenté         |
| name     | varchar(255) | Nom du groupe               |
| draw_id  | int          | FK vers `draw.id`           |

---

### 🔗 Table `group_person`
Association entre personnes et groupes.

| Champ     | Type | Contraintes                       |
|-----------|------|------------------------------------|
| group_id  | int  | FK vers `group.id`, NOT NULL       |
| person_id | int  | FK vers `person.id`, NOT NULL      |

---

## 🔐 Contraintes d’intégrité

- Toutes les clés étrangères sont en `ON DELETE CASCADE`
- Toutes les données sont normalisées (aucun JSON embarqué)
- Les partages sont modélisés proprement par une table de jointure

---

## 📈 Bonnes pratiques appliquées

- Identifiants `int` auto-incrémentés
- Pas de redondance, structure en 3e forme normale
- Possibilité d’évolution (ajout de filtres, scoring...)
- Facilité d’interrogation : tout peut se faire en SQL classique

---