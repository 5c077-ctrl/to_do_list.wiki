## Structure du Projet (Architecture)
C'est ici que tu montres ton expertise technique.

```markdown
# Architecture Technique 🏗️

Le projet repose sur une architecture **Monolithique légère** utilisant le format NoSQL (JSON) pour la persistance des données.

### Arborescence des fichiers
* `index.php` : Contrôleur principal et vue (Interface utilisateur).
* `style.css` : Design moderne utilisant les variables CSS et le Flexbox.
* `tasks.json` : Base de données locale au format JSON.
* `delete.php` : Script de traitement pour la suppression des tâches.

### Flux de données
1. L'utilisateur remplit le formulaire.
2. PHP récupère les données via la méthode `POST`.
3. Le script décode `tasks.json`, ajoute la nouvelle entrée, puis réencode le fichier.
4. L'interface est mise à jour dynamiquement.