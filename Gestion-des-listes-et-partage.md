<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📄 Gestion des Listes &amp; Partage – Romain</h1>
<h2>📁 Arborescence &amp; Fichiers à créer</h2>
<pre><code>backend/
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
</code></pre>
<h2>❓ Pourquoi <code inline="">ListShareService</code> et <code inline="">ListShareRepository</code> ?</h2>
<p>La gestion des listes <strong>partagées</strong> implique une logique et une entité différente de la simple gestion CRUD des listes privées. Voici pourquoi :</p>
<ul>
<li>
<p>Le partage est une <strong>relation N:N (utilisateur &lt;-&gt; liste)</strong> via une table intermédiaire (<code inline="">list_share</code>).</p>
</li>
<li>
<p>Cela implique :</p>
<ul>
<li>
<p>Des contrôles d’accès supplémentaires (qui voit quoi ?)</p>
</li>
<li>
<p>Des règles métier spécifiques (filtrage, suppression, unicité...)</p>
</li>
</ul>
</li>
<li>
<p><strong>Respect du principe SRP (Single Responsibility Principle)</strong> :</p>
<ul>
<li>
<p><code inline="">ListService</code> gère uniquement les listes <strong>créées</strong> par un utilisateur</p>
</li>
<li>
<p><code inline="">ListShareService</code> gère uniquement les listes <strong>reçues ou partagées</strong></p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>📌 Fichiers &amp; Responsabilités</h2>
<h3><code inline="">ListController.java</code></h3>
<p>Expose les endpoints CRUD des listes personnelles.</p>

Méthode | Description
-- | --
createList(ListDto dto) | Crée une nouvelle liste pour l'utilisateur connecté
getUserLists() | Récupère toutes les listes personnelles
updateList(Long id, ListDto dto) | Met à jour une liste (nom, etc.)
deleteList(Long id) | Supprime une liste de l'utilisateur


<hr>
<h3><code inline="">ListRepository.java</code></h3>
<ul>
<li>
<p><code inline="">List&lt;ListEntity&gt; findAllByOwner(User user)</code></p>
</li>
<li>
<p><code inline="">Optional&lt;ListEntity&gt; findByIdAndOwner(Long id, User user)</code></p>
</li>
<li>
<p><code inline="">boolean existsByNameAndOwner(String name, User user)</code></p>
</li>
</ul>
<h3><code inline="">ListShareRepository.java</code></h3>
<ul>
<li>
<p><code inline="">boolean existsByListAndSharedWith(ListEntity, User)</code></p>
</li>
<li>
<p><code inline="">List&lt;ListShare&gt; findBySharedWith(User user)</code></p>
</li>
<li>
<p><code inline="">List&lt;ListShare&gt; findByListOwner(User user)</code></p>
</li>
</ul>
<hr>
<h3><code inline="">ListEntity.java</code></h3>
<p>Entité représentant une liste personnelle (id, nom, owner, etc.)</p>
<h3><code inline="">ListShare.java</code></h3>
<p>Jointure entre une <code inline="">ListEntity</code> et un <code inline="">User</code> destinataire du partage.</p>
<hr>
<h2>🧭 Diagramme de séquence – Partage d'une liste</h2>
<pre><code class="language-mermaid">sequenceDiagram
    participant Frontend
    participant ListShareController
    participant ListShareService
    participant ListRepository
    participant ListShareRepository
    participant UserRepository

    Frontend-&gt;&gt;ListShareController: POST /lists/{id}/share/{userId}
    ListShareController-&gt;&gt;ListShareService: shareList(id, userId)
    ListShareService-&gt;&gt;ListRepository: findById(id)
    ListShareService-&gt;&gt;UserRepository: findById(userId)
    ListShareService-&gt;&gt;ListShareRepository: existsByListAndSharedWith()
    alt Non existant
        ListShareService-&gt;&gt;ListShareRepository: save(ListShare)
    else Déjà partagé
        ListShareService--&gt;&gt;ListShareController: throw ConflictException
    end
    ListShareController--&gt;&gt;Frontend: 200 OK
</code></pre>
<hr>
<h2>✅ Bonnes pratiques appliquées</h2>
<ul>
<li>
<p>Responsabilité unique par classe (SRP)</p>
</li>
<li>
<p>Utilisation de DTO pour découpler les entités</p>
</li>
<li>
<p>Filtrage back des accès selon l’utilisateur connecté</p>
</li>
<li>
<p>Validation d’unicité et gestion d’erreurs propre</p>
</li>
<li>
<p>Architecture RESTful claire et découpée</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>


