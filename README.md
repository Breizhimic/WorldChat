# WorldChat

Messagerie multilingue sur invitation, installable sur téléphone depuis un site
web. Chacun écrit dans sa langue ; le message part tel quel, et **c'est l'appareil
du destinataire qui le traduit** dans sa langue de lecture. La traduction n'est
jamais envoyée au serveur.

> **Démo en ligne en pause.** Le site [breizhimic.github.io/WorldChat](https://breizhimic.github.io/WorldChat/)
> s'ouvre, mais ne peut pas se connecter : l'offre gratuite de Supabase suspend
> le projet après une période sans activité. Je relance la démo sur demande.

![WorldChat : Alice lit en français les messages que Ben a écrits en anglais](docs/apercu.png)

*Interface réelle, servie en local avec un échange d'exemple et des traductions simulées.*

## Fonctionnalités

- Salons privés sur invitation : lien valable 7 jours, que seul le créateur peut
  générer ; un nouveau lien invalide le précédent.
- Pseudo et session anonyme : ni e-mail, ni téléphone, ni mot de passe.
- Réception en temps réel, historique paginé, rattrapage après reconnexion.
- Traduction français ↔ anglais des messages reçus, dans le navigateur, une fois
  activée dans les préférences. L'original reste accessible.
- L'envoi n'attend jamais la traduction. « Envoyé » signifie que le serveur a
  confirmé le stockage.
- Application installable (PWA) sur iPhone et Android.

## Sécurité

Le navigateur ne reçoit que la clé publique de Supabase : ce sont
l'authentification et les règles de la base qui protègent les messages.

- Sécurité au niveau des lignes (RLS) sur toutes les tables : on ne lit que les
  salons dont on est membre.
- Aucune écriture directe dans les tables. Créer un salon, inviter, rejoindre et
  envoyer passent par des fonctions SQL qui vérifient l'appelant
  (`security definer`, `search_path` vide).
- Les jetons d'invitation ne sont lisibles par aucun client. Ils voyagent dans le
  fragment `#invite=` du lien, qui n'est jamais transmis au serveur web.
- Envoi idempotent : l'identifiant du message vient du client, un nouvel essai ne
  crée pas de doublon, et un identifiant réutilisé pour un autre texte est refusé.
- Le build et l'application refusent toute clé qui n'est pas une clé publique
  `sb_publishable_`.
- Limite assumée : pas de chiffrement de bout en bout. Les originaux sont
  stockés dans Supabase et lisibles par l'opérateur du backend.

## Architecture

| Partie | Solution |
| --- | --- |
| Interface | React, TypeScript, Vite, PWA |
| Hébergement | GitHub Pages, déployé par GitHub Actions après les tests |
| Sessions, données, temps réel | Supabase (offre gratuite) : PostgreSQL, RLS, Realtime |
| Traduction | Transformers.js, modèles OPUS-MT quantifiés, WebAssembly dans un Web Worker |

Pas d'API de traduction ni de serveur d'inférence. La première traduction
télécharge plus de 100 Mo par sens : mieux vaut être en Wi-Fi.

## Tests

- Tests SQL sur un PostgreSQL embarqué (PGlite) : isolation des salons, droits,
  invitations, validation et idempotence des envois.
- Tests de composants (Vitest) : seuls les messages reçus sont traduits, et
  l'original est conservé pendant la traduction.
- Tests navigateur (Playwright, Chromium et WebKit), sans contacter le vrai
  projet Supabase.

```powershell
npm ci
npm test
npm run build:test
npx playwright install chromium webkit
npm run test:e2e
```

## Lancer en local

Node.js 22.12 ou plus récent.

```powershell
npm ci
npm run icons
npm run dev
```

Puis http://localhost:5173/WorldChat/. Sans configuration Supabase, l'interface
s'ouvre mais aucun message n'est envoyé ni simulé.

## Limites

- Français et anglais seulement ; la langue est déclarée par l'expéditeur.
- Pas encore de notifications, pièces jointes, modération ni récupération de
  compte : perdre la session du navigateur fait perdre l'accès aux salons.
- Messages de 300 caractères au plus.
- Prototype : à ne pas utiliser pour des conversations sensibles.

## Documentation

[docs/GUIDE.md](docs/GUIDE.md) : configurer Supabase et GitHub Pages, essayer à
deux, vérifier la vraie traduction, limites détaillées.
