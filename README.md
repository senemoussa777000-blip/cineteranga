# CinéTeranga — Le cinéma, chez vous.

Application Android qui présente des films : tendances, films au cinéma en ce moment, recherche, fiches détaillées et favoris.

## Sources du catalogue

- TMDB (source principale) quand le fichier `config.js` est présent à la racine, avec le jeton d'accès TMDB v4.
- Catalogue gratuit (curiousapis) en repli automatique quand `config.js` est absent ou quand TMDB ne répond pas.

## config.js (à créer sur GitHub)

Créez un fichier `config.js` à la racine du dépôt avec ce contenu :

```js
window.TMDB_CONFIG = {
  accessToken: "COLLEZ_ICI_VOTRE_JETON_TMDB_V4"
};
```

Le jeton se trouve sur https://www.themoviedb.org/settings/api (« Jeton d'accès en lecture à l'API (v4 auth) »). Ne partagez jamais ce jeton en clair dans un message. Le dépôt est public : pensez à le passer en privé avant d'y mettre le jeton.

## Structure

- `index.html` : l'application web (même contenu que `www/index.html`, gardez les deux identiques).
- `www/` : fichiers web empaquetés par Capacitor.
- `android/` : projet Android généré par Capacitor 6. Les PNG d'icônes et le splash ont été remplacés par des vecteurs et des couleurs, car les binaires ne peuvent pas être poussés par l'API. Le fichier `gradle-wrapper.jar` est téléchargé par le workflow.
- `.github/workflows/build-apk.yml` : compilation GitHub Actions (à créer sur GitHub).

## Compilation (GitHub Actions)

1. Créez `.github/workflows/build-apk.yml` sur GitHub avec le contenu fourni par Moise.
2. Onglet Actions : le build se lance à chaque push sur `main` (seul le dernier run compte).
3. Téléchargez l'artefact `cineteranga-apk`, dézippez-le, installez `app-debug.apk` sur le téléphone.
