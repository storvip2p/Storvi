# Storvi

P2P CRM

## Publication sur GitHub Pages

URL de projet prévue : <https://storvip2p.github.io/Storvi/>.

### État actuel

Le dépôt ne contient actuellement que ce README. Il n’y a pas encore de `package.json`, de code applicatif, de `.github/workflows/pages.yml` ni de `scripts/prepare-pages.mjs`. Le déploiement ne peut donc pas être lancé ni validé avant l’ajout de l’application et de son processus de build. Aucun workflow n’a été créé en double.

Quand ces fichiers seront présents, le workflow Pages devra s’exécuter sur `main`, installer les dépendances avec `npm ci`, installer Chromium pour Playwright, lancer `npm run build` et `npm test`, préparer `dist` (dont `index.html`, `manifest.webmanifest`, `sw.js`, `css`, `js`, `vendor` et `icons`), puis publier `dist` avec les actions officielles `actions/upload-pages-artifact` et `actions/deploy-pages`.

L’application devra utiliser le préfixe `/Storvi/` pour ses URL de production — notamment les ressources, le manifeste, les icônes et le service worker — plutôt que supposer qu’elle est servie à la racine du domaine. Ces points devront être vérifiés après l’ajout du code applicatif.

### Activer Pages

Dans GitHub, ouvrir **Settings → Pages**, puis sous **Build and deployment**, sélectionner **GitHub Actions** comme **Source**. Une fois le workflow ajouté et exécuté avec succès depuis `main`, l’URL publiée sera <https://storvip2p.github.io/Storvi/> et sera également visible dans **Settings → Pages**.
