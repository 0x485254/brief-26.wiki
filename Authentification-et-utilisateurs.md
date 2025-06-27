# 🔐 Authentification & Utilisateurs - Mathis + Collaboration du groupe entier

## 📁 Fichiers à créer

```
backend/
└── src/
    ├── main/
    │   ├── java/com/easygroup/
    │   │   ├── controller/
    │   │   │   └── AuthController.java
    │   │   ├── service/
    │   │   │   └── AuthService.java
    │   │   ├── security/
    │   │   │   ├── SecurityConfig.java
    │   │   │   ├── JwtAuthFilter.java
    │   │   │   └── Argon2idPasswordEncoder.java
    │   │   ├── dto/
    │   │   │   ├── RegisterRequest.java
    │   │   │   ├── LoginRequest.java
    │   │   │   └── AuthResponse.java
    │   │   ├── repository/
    │   │   │   └── UserRepository.java
    │   │   ├── entity/
    │   │   │   └── User.java
    │   │   └── exception/
    │   │       └── AuthenticationException.java
    │   └── utils/
    │       └── JwtUtils.java
```

## 📌 Description des fichiers & méthodes

### `AuthController.java`

Expose les endpoints d’authentification REST.

**Endpoints :**

* `POST /auth/register` → `register()` : enregistre un utilisateur
* `POST /auth/login` → `login()` : vérifie les identifiants et renvoie un JWT en cookie HttpOnly
* `GET /auth/me` → `getCurrentUser()` : retourne les infos de l’utilisateur connecté
* `POST /auth/logout` → `logout()` : invalide la session (supprime le cookie)

### `AuthService.java`

Logique métier de création/connexion utilisateur.

**Méthodes :**

* `register(RegisterRequest dto)` : vérifie si l’email est déjà pris, encode le mot de passe Argon2id, crée un utilisateur
* `login(LoginRequest dto)` : vérifie les identifiants, génère un JWT et le retourne (à mettre en cookie dans le controller)
* `getCurrentUser()` : extrait l’ID utilisateur depuis le contexte de sécurité (renseigné par `JwtAuthFilter`)

### `JwtAuthFilter.java`

Filtre Spring Security qui intercepte chaque requête, extrait le JWT du cookie HttpOnly, et valide l'utilisateur.

**Responsabilités :**

* Lire le cookie `jwt` depuis la requête HTTP
* Extraire et valider le token JWT avec `JwtUtils`
* Charger l'utilisateur depuis la base avec son ID
* Injecter l’authentification dans le `SecurityContextHolder`

### `JwtUtils.java`

Utilitaire central de gestion JWT.

**Méthodes :**

* `generateToken(User user)` : retourne un JWT signé avec expiration
* `validateToken(String token)` : vérifie signature et validité
* `extractUserId(String token)` : récupère le `userId` depuis le token

### `SecurityConfig.java`

Configure Spring Security.

**Configuration typique :**

* Autorise `/auth/**`, protège le reste
* Déclare le `PasswordEncoder` Argon2id
* Intègre le `JwtAuthFilter` dans la chaîne de filtres Spring

### `Argon2idPasswordEncoder.java`

Classe personnalisée pour encoder les mots de passe avec Argon2id via BouncyCastle.

### `UserRepository.java`

Accès aux utilisateurs en base.

* `findByEmail(String email)`
* `existsByEmail(String email)`
* `findById(Long id)`

### `User.java`

Entité `User` : `id`, `email`, `password`, `firstName`, `lastName`, `role`, `createdAt`, `cguDate`, `isActivated`

### `dto/*`

* `RegisterRequest` : email, prénom, nom, mot de passe
* `LoginRequest` : email + mot de passe
* `AuthResponse` : données à retourner côté client (email, nom, token si nécessaire)

---

## 🔁 Cycle de vie utilisateur (JWT + Cookie HttpOnly)

1. **Inscription**

   * Requête `POST /auth/register`
   * Création de l'utilisateur en base

2. **Connexion**

   * Requête `POST /auth/login`
   * Vérification des identifiants, génération du JWT
   * Ajout du JWT dans un **cookie HttpOnly** sécurisé (via `ResponseCookie.from(...).httpOnly(true)`)

3. **Filtrage des requêtes**

   * Chaque requête passe par `JwtAuthFilter`
   * Le token est extrait du cookie `jwt`, validé, et l’utilisateur est injecté dans Spring Security

4. **Récupération des infos utilisateur**

   * Requête `GET /auth/me`
   * Utilise le `SecurityContextHolder` pour accéder au `UserDetails`

5. **Déconnexion**

   * `POST /auth/logout`
   * Supprime le cookie JWT (via un `Set-Cookie` expiré)

---

## 🗺️ Diagramme de séquence – Login + JWT HttpOnly

```mermaid
sequenceDiagram
    participant Frontend
    participant AuthController
    participant AuthService
    participant JwtUtils
    participant Client

    Frontend->>AuthController: POST /auth/login (email, password)
    AuthController->>AuthService: login(email, password)
    AuthService->>UserRepository: findByEmail(email)
    AuthService->>Argon2idPasswordEncoder: matches(raw, encoded)
    AuthService->>JwtUtils: generateToken(user)
    JwtUtils-->>AuthService: JWT
    AuthService-->>AuthController: JWT
    AuthController-->>Client: Set-Cookie header avec JWT HttpOnly
```

---

## 🗺️ Diagramme de séquence – Requête avec JWT HttpOnly

```mermaid
sequenceDiagram
    participant Frontend
    participant Server
    participant JwtAuthFilter
    participant JwtUtils
    participant UserRepository

    Frontend->>Server: GET /listes (avec cookie JWT)
    Server->>JwtAuthFilter: intercepte requête
    JwtAuthFilter->>JwtUtils: extractUserId(token)
    JwtUtils-->>JwtAuthFilter: userId
    JwtAuthFilter->>UserRepository: findById(userId)
    UserRepository-->>JwtAuthFilter: User
    JwtAuthFilter-->>Server: Authentification injectée
    Server-->>Frontend: 200 OK (données protégées)
```

---

## 🚀 Évolutions futures

* 📧 Email de confirmation avec token de validation
* 🔁 Refresh token + durée de validité étendue
* 🛡️ 2FA via Google Authenticator / TOTP
* 🔐 Réinitialisation de mot de passe
* 🧾 Historique de connexion + sécurité renforcée
