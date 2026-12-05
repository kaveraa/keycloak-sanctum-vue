# Changelog

**FR** Toutes les évolutions notables du paquet sont listées ici. Le format suit [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/) et le projet respecte le [versionnage sémantique](https://semver.org/lang/fr/).

**EN** All important changes of the package are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [semantic versioning](https://semver.org/).

## [Unreleased]

## [2.0.0] - 2026-12-05

### Changement cassant / Breaking change

- **FR** Le jeton est gardé par défaut dans `sessionStorage` (`storage: 'session'`) : il est effacé à la fermeture de l'onglet. Pour garder l'ancien comportement (session partagée entre onglets et gardée après la fermeture du navigateur), passez `storage: 'local'`.
  **EN** The token is kept in `sessionStorage` by default (`storage: 'session'`): it is deleted when the tab is closed. To keep the previous behavior (session shared by the tabs and kept after the browser is closed), pass `storage: 'local'`.
- **FR** `createAuthGuard` s'importe depuis `@kaveraa/keycloak-sanctum-vue/router`. L'entrée principale ne dépend plus de `vue-router`, qui reste une dépendance optionnelle.
  **EN** `createAuthGuard` is imported from `@kaveraa/keycloak-sanctum-vue/router`. The main entry no longer depends on `vue-router`, which stays an optional dependency.

- **FR** Protection contre le CSRF de connexion : `login()` envoie un `state` aléatoire à `/sso/login`, et `handleCallback()` refuse un code qui ne revient pas avec ce `state` (nouvelle erreur `invalid_state`). Demande `kaveraa/laravel-keycloak-sanctum` 1.2 ou plus récent. La connexion doit être lancée avec `auth.login()`, plus avec un lien vers `loginUrl()`.
  **EN** Login CSRF protection: `login()` sends a random `state` to `/sso/login`, and `handleCallback()` refuses a code that does not come back with this `state` (new `invalid_state` error). Requires `kaveraa/laravel-keycloak-sanctum` 1.2 or later. The login must be started with `auth.login()`, not with a link to `loginUrl()`.

### Sécurité / Security

- **FR** La déconnexion pour inactivité supprime aussi le jeton côté API (`POST /sso/logout`), plus seulement la session locale.
  **EN** The inactivity logout now also deletes the token in the API (`POST /sso/logout`), not only the local session.
- **FR** Le délai d'inactivité continue de courir quand l'onglet ou le navigateur est fermé : au retour, une session restée inactive trop longtemps est fermée.
  **EN** The inactivity delay keeps running while the tab or browser is closed: when the user comes back, a session idle for too long is closed.
- **FR** Une session enregistrée dont `expires_at` est passé n'est plus reprise au chargement.
  **EN** A stored session whose `expires_at` has passed is no longer restored on load.
- **FR** La page de retour refuse les caractères de contrôle (`/\t/site.com` devenait `//site.com` dans le navigateur).
  **EN** The return page rejects control characters (`/\t/site.com` became `//site.com` in the browser).
- **FR** `handleCallback()` ne renvoie que les codes d'erreur connus, jamais le texte libre lu dans l'adresse.
  **EN** `handleCallback()` only returns known error codes, never free text read from the URL.
- **FR** `logout()` ne redirige que vers une adresse `http(s)`.
  **EN** `logout()` only redirects to an `http(s)` address.
- **FR** `attachAxios` décide d'envoyer le jeton d'après l'adresse réelle de la requête : un `baseURL` relatif vise le front, pas l'API.
  **EN** `attachAxios` decides whether to send the token from the real request address: a relative `baseURL` targets the front-end, not the API.

### Corrections / Fixed

- **FR** `fetchUser()` retourne `null` quand l'API ne répond pas ou ne renvoie pas du JSON, au lieu de lever une erreur.
  **EN** `fetchUser()` returns `null` when the API does not answer or does not return JSON, instead of throwing.
- **FR** Une erreur de `/sso/settings` n'est plus gardée en mémoire : l'appel suivant réessaie.
  **EN** An error from `/sso/settings` is no longer cached: the next call tries again.
- **FR** `login()` sans page de retour oublie celle d'une connexion abandonnée.
  **EN** `login()` without a return page forgets the one from an abandoned login.
- **FR** Un `localStorage.clear()` dans un autre onglet déconnecte aussi cet onglet.
  **EN** A `localStorage.clear()` in another tab also logs out this tab.
- **FR** `exports` expose `./package.json`, et les sourcemaps ne sont plus publiées (elles pointaient vers des sources absentes du paquet).
  **EN** `exports` exposes `./package.json`, and sourcemaps are no longer published (they pointed to sources missing from the package).

### Maintenance

- **FR** Les outils de développement sont mis à jour (vite, vitest, happy-dom, tsdown). `glob` et `minimatch`, utilisés par `@vue/test-utils`, sont forcés vers une version corrigée pour fermer les alertes de sécurité. Ces paquets servent seulement aux tests : le code publié ne change pas.
  **EN** The development tools are updated (vite, vitest, happy-dom, tsdown). `glob` and `minimatch`, used by `@vue/test-utils`, are forced to a fixed version to close the security alerts. These packages are only used for the tests: the published code does not change.

## [1.1.0] - 2026-10-08

### Maintenance

- **FR** Le champ `engines` du paquet demande maintenant Node.js 22 ou plus, les versions plus anciennes ne sont plus maintenues. Le code publié ne change pas.
  **EN** The package `engines` field now asks for Node.js 22 or more, as older versions are no longer maintained. The published code does not change.
- **FR** Le paquet est construit avec TypeScript 7. Les fichiers de types publiés sont identiques.
  **EN** The package is built with TypeScript 7. The published type files are identical.
- **FR** Le paquet est construit avec tsdown à la place de tsup, qui ne prend pas en charge TypeScript 6. Mêmes fichiers dans `dist/`, aucun changement dans le code. Pour développer, il faut maintenant Node.js 22 ou plus.
  **EN** The package is built with tsdown instead of tsup, which does not support TypeScript 6. Same files in `dist/`, no code change. Development now needs Node.js 22 or more.

## [1.0.3] - 2026-09-30

### Documentation

- **FR** L'URL de la bannière du README pointe sur un commit précis, plus sur la branche `main`, pour que les sites qui affichent le README montrent toujours la bannière en cours. Le guide de contribution explique la marche à suivre quand la bannière change.
  **EN** The README banner URL now points to a fixed commit instead of the `main` branch, so sites that show the README always display the current banner. The contributing guide explains what to do when the banner changes.

## [1.0.2] - 2026-09-29

### Documentation

- **FR** Badges du README mis à jour (téléchargements npm à la place de Bundlephobia) et actions de la CI mises à jour.
  **EN** README badges updated (npm downloads instead of Bundlephobia) and CI actions bumped.

## [1.0.1] - 2026-09-29

### Documentation

- **FR** Le README affiché par défaut est maintenant en anglais (`README.md`), le français est dans `README.fr.md`.
  **EN** The default README is now in English (`README.md`), the French version is in `README.fr.md`.

## [1.0.0] - 2026-09-25

### Ajouté / Added

- **FR** Plugin Vue `createKeycloakSanctum()` et composable `useAuth()` : utilisateur, rôles et jeton réactifs, connexion, page de retour (`handleCallback()`), déconnexion API + Keycloak.
  **EN** Vue plugin `createKeycloakSanctum()` and `useAuth()` composable: reactive user, roles and token, login, return page (`handleCallback()`), API + Keycloak logout.
- **FR** `auth.fetch()` : appels à l'API avec le jeton, jamais envoyé à un autre domaine, session effacée sur une réponse 401.
  **EN** `auth.fetch()`: API calls with the token, never sent to another domain, session cleared on a 401 answer.
- **FR** `attachAxios()` pour une instance axios, et garde de navigation `createAuthGuard()` pour vue-router 4 et 5 (`meta.requiresAuth`, `meta.roles`).
  **EN** `attachAxios()` for an axios instance, and `createAuthGuard()` navigation guard for vue-router 4 and 5 (`meta.requiresAuth`, `meta.roles`).
- **FR** Suivi de la session entre onglets, et déconnexion après inactivité avec avertissement.
  **EN** Session sync between tabs, and logout after inactivity with a warning.

[1.0.1]: https://github.com/kaveraa/keycloak-sanctum-vue/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/kaveraa/keycloak-sanctum-vue/releases/tag/v1.0.0
