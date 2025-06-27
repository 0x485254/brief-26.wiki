<html>
<body>
<!--StartFragment--><html><head></head><body><h1>✍️ Plan d'organisation du travail - Projet EasyGroup</h1>
<h2>👨‍👩‍👧‍👦 Équipe</h2>

Membre | Rôle principal
-- | --
Mathis | Authentification & gestion des comptes
Romain | Listes & partage
Azriel | Gestion des personnes
Mohamed | Tirages & groupes


<hr>
<h2>🔐 Mathis — Authentification &amp; utilisateurs</h2>

👉 [Authentification et utilisateurs](https://github.com/0x485254/brief-26/wiki/Authentification-et-utilisateurs)

<h3>📁 Fichiers à créer</h3>
<ul>
<li>
<p><code inline="">AuthController.java</code></p>
</li>
<li>
<p><code inline="">AuthService.java</code></p>
</li>
<li>
<p><code inline="">SecurityConfig.java</code></p>
</li>
<li>
<p><code inline="">Argon2idPasswordEncoder.java</code></p>
</li>
<li>
<p><code inline="">UserController.java</code></p>
</li>
<li>
<p><code inline="">UserService.java</code></p>
</li>
</ul>
<h3>📄 Responsabilités</h3>
<ul>
<li>
<p>Inscription / connexion (JWT + Argon2id)</p>
</li>
<li>
<p>Envoi mail de confirmation</p>
</li>
<li>
<p>Activation / suppression de compte</p>
</li>
<li>
<p>Rafraîchissement du token</p>
</li>
<li>
<p>Rôles (USER / ADMIN)</p>
</li>
</ul>
<h3>⚖️ Méthodes principales</h3>
<ul>
<li>
<p><code inline="">register(UserDto dto)</code></p>
</li>
<li>
<p><code inline="">login(LoginRequest request)</code></p>
</li>
<li>
<p><code inline="">validateToken(String token)</code></p>
</li>
<li>
<p><code inline="">getUserInfo(Long userId)</code></p>
</li>
<li>
<p><code inline="">deleteUser(Long userId)</code></p>
</li>
</ul>
<hr>
<h2>📂 Romain — Listes &amp; Partage</h2>
<h3>📁 Fichiers à créer</h3>
<ul>
<li>
<p><code inline="">ListController.java</code></p>
</li>
<li>
<p><code inline="">ListService.java</code></p>
</li>
<li>
<p><code inline="">ListShareController.java</code></p>
</li>
<li>
<p><code inline="">ListShareService.java</code></p>
</li>
<li>
<p><code inline="">ListRepository.java</code></p>
</li>
<li>
<p><code inline="">ListShareRepository.java</code></p>
</li>
</ul>
<h3>📄 Responsabilités</h3>
<ul>
<li>
<p>CRUD des listes</p>
</li>
<li>
<p>Partage de listes (vue, filtres, droits)</p>
</li>
<li>
<p>Récupération des listes partagées</p>
</li>
<li>
<p>Contrainte de nom unique par utilisateur</p>
</li>
</ul>
<h3>⚖️ Méthodes principales</h3>
<ul>
<li>
<p><code inline="">createList(ListDto dto)</code></p>
</li>
<li>
<p><code inline="">deleteList(Long listId)</code></p>
</li>
<li>
<p><code inline="">shareList(Long listId, Long userId)</code></p>
</li>
<li>
<p><code inline="">getListsByUser(Long userId)</code></p>
</li>
<li>
<p><code inline="">getSharedLists(Long userId)</code></p>
</li>
</ul>
<hr>
<h2>📁 Azriel — Gestion des personnes</h2>
<h3>📁 Fichiers à créer</h3>
<ul>
<li>
<p><code inline="">PersonController.java</code></p>
</li>
<li>
<p><code inline="">PersonService.java</code></p>
</li>
<li>
<p><code inline="">PersonRepository.java</code></p>
</li>
</ul>
<h3>📄 Responsabilités</h3>
<ul>
<li>
<p>Ajout / édition / suppression de personnes dans une liste</p>
</li>
<li>
<p>Validation des champs (genre, profil, niveaux, etc.)</p>
</li>
<li>
<p>Récupération des personnes par liste</p>
</li>
</ul>
<h3>⚖️ Méthodes principales</h3>
<ul>
<li>
<p><code inline="">addPerson(PersonDto dto, Long listId)</code></p>
</li>
<li>
<p><code inline="">updatePerson(Long id, PersonDto dto)</code></p>
</li>
<li>
<p><code inline="">deletePerson(Long id)</code></p>
</li>
<li>
<p><code inline="">getPersonsByList(Long listId)</code></p>
</li>
</ul>
<hr>
<h2>🌀 Mohamed — Tirages &amp; groupes</h2>
<h3>📁 Fichiers à créer</h3>
<ul>
<li>
<p><code inline="">DrawController.java</code></p>
</li>
<li>
<p><code inline="">DrawService.java</code></p>
</li>
<li>
<p><code inline="">GroupController.java</code></p>
</li>
<li>
<p><code inline="">GroupService.java</code></p>
</li>
<li>
<p><code inline="">DrawRepository.java</code></p>
</li>
<li>
<p><code inline="">GroupRepository.java</code></p>
</li>
</ul>
<h3>📄 Responsabilités</h3>
<ul>
<li>
<p>Algorithme de création de groupes (aléatoire + critères)</p>
</li>
<li>
<p>Historique des groupes par liste</p>
</li>
<li>
<p>Empêcher les doublons de tirages</p>
</li>
<li>
<p>Relancer / valider un tirage</p>
</li>
</ul>
<h3>⚖️ Méthodes principales</h3>
<ul>
<li>
<p><code inline="">generateGroups(Long listId, DrawSettings settings)</code></p>
</li>
<li>
<p><code inline="">validateDraw(Long drawId)</code></p>
</li>
<li>
<p><code inline="">getGroupsByDraw(Long drawId)</code></p>
</li>
<li>
<p><code inline="">getDrawsByList(Long listId)</code></p>
</li>
</ul>
<hr>
<h2>📋 Tâches transverses (à répartir selon disponibilités)</h2>
<h3>🔄 CI/CD &amp; Docker</h3>
<ul>
<li>
<p><code inline="">Dockerfile</code>, <code inline="">docker-compose.yml</code></p>
</li>
<li>
<p><code inline="">nginx.conf</code>, reverse proxy (optionnel)</p>
</li>
<li>
<p><code inline="">.gitlab-ci.yml</code> ou <code inline="">.github/workflows</code> pour déploiement automatique</p>
</li>
</ul>
<h3>🔍 Documentation</h3>
<ul>
<li>
<p>Wiki technique (routes, structure, installation)</p>
</li>
<li>
<p>Manuel utilisateur</p>
</li>
<li>
<p>Swagger / OpenAPI à maintenir à jour</p>
</li>
</ul>
<h3>📅 Planning</h3>
<ul>
<li>
<p>Sprint planning + tickets à suivre par membre</p>
</li>
</ul>
<hr>
</body></html><!--EndFragment-->
</body>
</html>