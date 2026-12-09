# Sophie Bluel, architecte d'intérieur

Site portfolio d'une architecte d'intérieur, avec une galerie dynamique et un espace d'administration pour gérer ses projets. Réalisé en JavaScript sans framework, dans le cadre de la formation OpenClassrooms.

**[Voir le site en ligne](https://wesley971.github.io/Sophie-Bluel/)**

![Accueil du site : présentation et galerie de projets avec filtres](docs/screenshots/accueil.jpg)

## Ce que j'ai fait

- **Galerie dynamique** : projets et catégories récupérés depuis l'API avec `fetch`, puis affichés en manipulant le DOM.
- **Filtres par catégorie** : boutons générés à partir des catégories de l'API.
- **Connexion** : formulaire de login, gestion des erreurs et stockage du token JWT.
- **Mode édition** : une fois connectée, l'architecte peut ajouter un projet (envoi d'image avec `FormData`) ou en supprimer un depuis une modale, sans recharger la page.

![Mode édition après connexion](docs/screenshots/mode-edition.jpg)

## Stack

JavaScript, HTML5, CSS3. API fournie : Node.js, Express, SQLite.

## Lancer le projet

La version en ligne affiche la galerie à partir d'une copie des données. La connexion et le mode édition ont besoin de l'API, à lancer en local :

```bash
cd Backend
npm install
npm start   # API sur http://localhost:5678
```

Puis ouvrir `FrontEnd/index.html` dans le navigateur. Compte de test : `sophie.bluel@test.tld` / `S0phie`.
