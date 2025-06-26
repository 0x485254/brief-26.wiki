# 📘 Utilisation du fichier OpenAPI – EasyGroup

Ce guide explique comment utiliser le fichier `easygroup-openapi.yaml` pour :
- documenter l’API
- tester les routes
- générer du code frontend
- collaborer efficacement dans l’équipe

---

## 📂 Où trouver le fichier

Le fichier se trouve dans le dépôt à l’emplacement suivant :

```
/docs/api/easygroup-openapi-complet.yaml
```

---

## 1. 🧭 Visualisation et test avec Swagger UI

### ✅ Méthode la plus simple :
- Aller sur : [https://editor.swagger.io](https://editor.swagger.io)
- Cliquer sur `File > Import File`
- Charger le fichier `easygroup-openapi-complet.yaml`

Cela permet de :
- Voir toutes les routes disponibles
- Lire les exemples de requêtes/réponses
- Tester l’API avec un vrai backend (si le serveur est démarré)

---

## 2. ⚙️ Génération automatique de code (client Angular/React)

Utiliser l'outil officiel [OpenAPI Generator](https://openapi-generator.tech/).

### 🔧 Exemple avec client Angular :
```bash
openapi-generator-cli generate \
  -i easygroup-openapi-complet.yaml \
  -g typescript-angular \
  -o ./frontend/src/app/api-client
```

Cela permet de générer :
- des services Angular pour chaque route (`ListService`, `AuthService`, etc.)
- les types associés (`UserDTO`, `PersonRequest`, etc.)

---

## 3. 🧪 Import dans Postman

### Étapes :
- Ouvrir Postman
- Menu `File > Import`
- Choisir le fichier YAML
- Une collection EasyGroup sera automatiquement créée

Cela permet à l’équipe :
- de tester chaque route
- de simuler les appels API avec des données réalistes

---

## 4. 🔒 Sécurité et tokens

Certaines routes nécessitent une authentification JWT :
- Le champ `Authorization` doit être renseigné :  
  ```
  Authorization: Bearer <token>
  ```

Vous pouvez configurer ce header automatiquement dans Postman ou Swagger UI.

---

## 5. 🤝 Utilisation en équipe

### Pour le backend :
- Utiliser le fichier comme **source de vérité**
- Toute nouvelle route doit être ajoutée ici

### Pour le frontend :
- Générer un client automatiquement
- Se baser sur les exemples fournis pour les formats JSON

---

## 📦 Bonus : intégrer Swagger UI dans le backend

Si vous voulez embarquer la doc dans le backend :
- Ajouter une dépendance Swagger (ex: `springdoc-openapi-ui`)
- Exposer `/swagger-ui.html` pour consulter l’API à tout moment

---

## 📌 En résumé

| Action                        | Outil                   |
|------------------------------|-------------------------|
| Visualiser & tester          | Swagger Editor          |
| Générer du code frontend     | OpenAPI Generator       |
| Tester en équipe             | Postman                 |
| Maintenir la doc synchronisée| Versionner ce fichier   |

---

Ce fichier est mis à jour régulièrement avec toutes les routes du backend.  
Merci de **le tenir à jour** dès qu’une nouvelle route est ajoutée ou modifiée.