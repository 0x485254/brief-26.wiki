# 📡 Contrat d'API – EasyGroup (Backend → Frontend)

Ce document décrit **l’ensemble des endpoints RESTful** exposés par l’API backend d’EasyGroup, y compris les routes spécifiques à l’administration.

---

## 🔐 Authentification

### `POST /api/auth/login`
Authentifie un utilisateur et retourne un token JWT.

---

## 👤 Utilisateur

### `GET /api/users/me`
Retourne les informations de l'utilisateur connecté.

---

## 📄 Listes

### `GET /api/users/{userId}/lists`
Liste les listes d’un utilisateur (privées et partagées).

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
Crée un tirage aléatoire.

### `GET /api/users/{userId}/lists/{listId}/draws`
Liste les tirages effectués pour une liste.

---

## 👪 Groupes

### `GET /api/draws/{drawId}/groups`
Récupère les groupes associés à un tirage.

---

## 🛠️ Administration (`/api/admin`)

> Ces routes nécessitent un rôle `ADMIN`.

### `GET /api/admin/users`
Liste tous les utilisateurs.

### `DELETE /api/admin/users/{userId}`
Supprime un utilisateur par son identifiant.

### `GET /api/admin/stats`
Retourne les statistiques globales :

```json
{
  "totalUsers": 150,
  "avgListsPerUser": 3.2,
  "avgPersonsPerList": 12.8,
  "avgGroupsPerList": 2.5,
  "sharedListsCount": 28,
  "avgUsersPerSharedList": 1.6
}
```

### `GET /api/admin/settings`
Retourne les réglages globaux de l’application.

### `PUT /api/admin/settings`
Modifie les réglages globaux :

```json
{
  "siteTitle": "EasyGroup",
  "primaryColor": "#CC0033",
  "logoUrl": "/assets/logo.png"
}
```

---

## ⚙️ Détails techniques

- Toutes les routes (sauf `/auth/login`) nécessitent un JWT valide dans l’en-tête `Authorization`.
- Format des données : JSON uniquement.
- Respect du RESTful : noms de ressources, hiérarchie utilisateur > liste > personne / tirage.