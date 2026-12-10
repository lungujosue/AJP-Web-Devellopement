# AJP asbl – Action Jeunesse et Paix

Site vitrine bilingue français/anglais.

## Fichiers

- `AJP asbl – Site web.html` : page du site.
- `ajp-images/` : photos, logos et images locales utilisés par la page.
- `.vscode/launch.json` : configuration pour ouvrir la page avec Chrome depuis VS Code.

Conserver le dossier `ajp-images` à côté du fichier HTML pour que toutes les images s’affichent.

## Publication WordPress recommandée

Le site est actuellement une page HTML autonome. Pour l’intégrer proprement à WordPress :

1. Créer un thème WordPress dédié et y placer le CSS, le JavaScript et `ajp-images/`.
2. Charger les styles et scripts avec `wp_enqueue_style()` et `wp_enqueue_script()` dans `functions.php` ; ne pas coller le JavaScript dans le contenu d’une page.
3. Transformer les sections du site en modèles WordPress et gérer la navigation avec le menu WordPress.
4. Créer les pages Accueil, À propos, Activités, Galerie, Actualités et Contact dans l’administration.
5. Pour chaque actualité, créer un article WordPress avec son titre, son texte vérifié, sa catégorie, sa date et son image mise en avant, puis publier ou programmer l’article.

Les éléments de `NW` dans le HTML sont des contenus initiaux à vérifier avant de les publier comme articles. Cette conversion en thème n’est pas encore incluse dans le projet.# AJP asbl – Action Jeunesse et Paix

Site bilingue de l’AJP asbl. HTML principal et images locales dans `ajp-images/`.
