# 📡 Contrat d'API – EasyGroup (Backend → Frontend)

Ce document décrit **l’ensemble des endpoints RESTful** exposés par l’API backend d’EasyGroup, y compris les routes utilisateur et admin.

---

## 🔐 Authentification

### `POST /api/auth/login`
Authentifie un utilisateur et retourne un token JWT.

**Body** :
```json
{ "email": "user@example.com", "password": "string" }
```

---

### `POST /api/auth/register`
Crée un nouveau compte utilisateur.

**Body** :
```json
{
  "firstName": "Alice",
  "lastName": "Dupont",
  "email": "alice@example.com",
  "password": "monSuperMotDePasse"
}
```

**Réponse (201)** :
```json
{
  "id": 101,
  "email": "alice@example.com",
  "isActivated": false
}
```

---

## 👤 Utilisateur

### `GET /api/users/me`
Retourne les informations de l'utilisateur connecté (token requis).

---

## 📄 Listes

### `GET /api/users/{userId}/lists`
Liste toutes les listes visibles par l’utilisateur.

### `POST /api/users/{userId}/lists`
Crée une nouvelle liste.

### `GET /api/users/{userId}/lists/{listId}`
Retourne les détails d’une liste.

### `PUT /api/users/{userId}/lists/{listId}`
Met à jour le nom de la liste.

### `DELETE /api/users/{userId}/lists/{listId}`
Supprime la liste.

---

## 🤝 Partage de liste

### `POST /api/lists/{listId}/share`
Partage une liste avec un autre utilisateur.

### `DELETE /api/lists/{listId}/share/{sharedUserId}`
Supprime un partage de liste.

---

## 👥 Personnes

### `POST /api/users/{userId}/lists/{listId}/persons`
Ajoute une personne à la liste.

### `GET /api/users/{userId}/lists/{listId}/persons`
Récupère les personnes d’une liste.

### `PUT /api/users/{userId}/lists/{listId}/persons/{personId}`
Modifie une personne.

### `DELETE /api/users/{userId}/lists/{listId}/persons/{personId}`
Supprime une personne.

---

## 🎲 Tirages

### `POST /api/users/{userId}/lists/{listId}/draws`
Crée un nouveau tirage.

### `GET /api/users/{userId}/lists/{listId}/draws`
Liste les tirages d'une liste.

---

## 👪 Groupes

### `GET /api/draws/{drawId}/groups`
Récupère les groupes générés pour un tirage.

---

## 🛠️ Administration (`/api/admin`)

> Ces routes nécessitent un rôle `ADMIN`.

### `GET /api/admin/users`
Liste tous les utilisateurs.

### `DELETE /api/admin/users/{userId}`
Supprime un utilisateur.

### `GET /api/admin/stats`
Statistiques globales du système.

### `GET /api/admin/settings`
Récupère les réglages du site.

### `PUT /api/admin/settings`
Modifie les réglages globaux.

---

## ⚙️ Techniques

- Toutes les routes (sauf `/auth/login` et `/auth/register`) nécessitent un token JWT.
- Données échangées en JSON.
- Identifiants numériques (`userId`, `listId`, etc.).
- Architecture RESTful propre et hiérarchique.