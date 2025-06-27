# 📄 Gestion des Listes & Partage – Romain

## 📁 Arborescence & Fichiers à créer

```
backend/
└── src/
    ├── main/
    │   ├── java/com/easygroup/
    │   │   ├── controller/
    │   │   │   ├── ListController.java
    │   │   │   └── ListShareController.java
    │   │   ├── service/
    │   │   │   ├── ListService.java
    │   │   │   └── ListShareService.java
    │   │   ├── repository/
    │   │   │   ├── ListRepository.java
    │   │   │   └── ListShareRepository.java
    │   │   ├── entity/
    │   │   │   ├── ListEntity.java
    │   │   │   └── ListShare.java
    │   │   ├── dto/
    │   │   │   ├── ListDto.java
    │   │   │   └── SharedListDto.java
    │   │   └── exception/
    │   │       └── ListNotFoundException.java
```

## ❓ Pourquoi `ListShareService` et `ListShareRepository` ?

La gestion des listes **partagées** implique une logique et une entité différente de la simple gestion CRUD des listes privées. Voici pourquoi :

- Le partage est une **relation N:N (utilisateur ↔ liste)** via une table intermédiaire (`list_share`).
- Cela implique :
  - Des contrôles d’accès supplémentaires (qui voit quoi ?)
  - Des règles métier spécifiques (filtrage, suppression, unicité...)
- **Respect du principe SRP (Single Responsibility Principle)** :
  - `ListService` gère uniquement les listes **créées** par un utilisateur
  - `ListShareService` gère uniquement les listes **reçues ou partagées**

---

## 📌 Fichiers & Responsabilités

### `ListController.java`

Expose les endpoints CRUD des listes personnelles.

| Méthode | Description |
|--------|-------------|
| `createList(ListDto dto)` | Crée une nouvelle liste pour l'utilisateur connecté |
| `getUserLists()` | Récupère toutes les listes personnelles |
| `updateList(Long id, ListDto dto)` | Met à jour une liste (nom, etc.) |
| `deleteList(Long id)` | Supprime une liste de l'utilisateur |

---

### `ListRepository.java`

- `List<ListEntity> findAllByOwner(User user)`
- `Optional<ListEntity> findByIdAndOwner(Long id, User user)`
- `boolean existsByNameAndOwner(String name, User user)`

### `ListShareRepository.java`

- `boolean existsByListAndSharedWith(ListEntity, User)`
- `List<ListShare> findBySharedWith(User user)`
- `List<ListShare> findByListOwner(User user)`

---

### `ListEntity.java`

Entité représentant une liste personnelle (id, nom, owner, etc.)

### `ListShare.java`

Jointure entre une `ListEntity` et un `User` destinataire du partage.

---

## 🧭 Diagramme de séquence – Partage d'une liste

```mermaid
sequenceDiagram
    participant Frontend
    participant ListShareController
    participant ListShareService
    participant ListRepository
    participant ListShareRepository
    participant UserRepository

    Frontend->>ListShareController: POST /lists/{id}/share/{userId}
    ListShareController->>ListShareService: shareList(id, userId)
    ListShareService->>ListRepository: findById(id)
    ListShareService->>UserRepository: findById(userId)
    ListShareService->>ListShareRepository: existsByListAndSharedWith()
    alt Non existant
        ListShareService->>ListShareRepository: save(ListShare)
    else Déjà partagé
        ListShareService-->>ListShareController: throw ConflictException
    end
    ListShareController-->>Frontend: 200 OK
```

---

## ✅ Bonnes pratiques appliquées

- Responsabilité unique par classe (SRP)
- Utilisation de DTO pour découpler les entités
- Filtrage back des accès selon l’utilisateur connecté
- Validation d’unicité et gestion d’erreurs propre
- Architecture RESTful claire et découpée
