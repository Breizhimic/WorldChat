# WorldChat : guide

Configuration de Supabase et de GitHub Pages, essai à deux, vérifications et
limites détaillées. Présentation du projet : [README](../README.md).

## Configurer Supabase

### 1. Créer le projet gratuit

Sur [Supabase](https://supabase.com/dashboard), créer une organisation et un
projet sur l'offre **Free**. Garder le mot de passe de la base pour soi : il
n'est jamais utilisé dans le frontend ni dans les variables GitHub de ce projet.
Attendre que le projet soit disponible.

### 2. Activer les sessions anonymes

Dans **Authentication > Sign In / Providers**, activer **Anonymous Sign-Ins**
(le libellé exact du menu peut varier). Aucune connexion par SMS ni service
d'envoi d'e-mails n'est nécessaire.

Une session anonyme utilise le rôle SQL `authenticated`, et non `anon`.
Effacer les données du navigateur, changer d'appareil ou perdre la session fait
perdre l'identité associée aux salons : il faudra une nouvelle invitation pour
les rejoindre. Le créateur perd aussi son rôle de créateur si sa session est
perdue. Il n'y a pas encore de récupération de compte.

### 3. Installer les tables et les droits

Ouvrir **SQL Editor**, créer une requête et y exécuter **une seule fois**, dans
un projet neuf, le contenu de :

[`supabase/migrations/20261025223537_worldchat_messaging.sql`](../supabase/migrations/20261025223537_worldchat_messaging.sql)

Ce fichier crée les tables, leurs contraintes, les fonctions d'écriture, les
politiques RLS, et active la publication Realtime des messages. Il s'exécute
dans une transaction et doit se terminer sans erreur. Ne pas supprimer les
politiques RLS pour dépanner une erreur d'accès.

Les invitations ne sont pas lisibles directement par les clients. Leur code
aléatoire est transmis dans le fragment `#invite=...` du lien, pas dans un
chemin de page ni dans une requête envoyée à GitHub Pages. Toute personne qui
possède un lien encore valide peut rejoindre le salon : le partager avec
précaution.

### 4. Récupérer uniquement la configuration publique

Dans les paramètres du projet, **Connect / API Keys**, récupérer :

- l'URL du projet, de la forme `https://xxxxxxxx.supabase.co` ;
- la clé **publishable**, qui commence par `sb_publishable_`.

**Jamais de clé `sb_secret_`, `service_role` ni de mot de passe de base de
données dans cette application.** La clé publishable est volontairement visible
dans le navigateur : ce sont l'authentification et les politiques SQL qui
protègent les messages.

### 5. Brancher l'application locale

Copier `.env.example` dans `.env.local`, puis renseigner :

```dotenv
VITE_SUPABASE_URL=https://xxxxxxxx.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=sb_publishable_...
```

Redémarrer le serveur Vite après toute modification de ce fichier. Les fichiers
`.env.local` sont ignorés par Git. L'application valide la configuration et
affiche une erreur explicite si elle est absente ou incorrecte.

### 6. Brancher GitHub Pages

Le dépôt est public et Pages est activé avec **GitHub Actions**. Dans le dépôt
GitHub : **Settings > Secrets and variables > Actions > Variables > New
repository variable**, ajouter les deux variables publiques :

| Nom | Valeur |
| --- | --- |
| `VITE_SUPABASE_URL` | L'URL du projet Supabase |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | La clé publishable |

Ces variables sont injectées **au moment du build** : une modification
nécessite un nouveau déploiement. Le workflow `.github/workflows/pages.yml`
publie le code de `main` après les contrôles ; il peut aussi être lancé à la
main sur `main`.

Adresse du site : [breizhimic.github.io/WorldChat](https://breizhimic.github.io/WorldChat/).
Le chemin `/WorldChat/` est configuré dans Vite et dans le manifeste PWA.
GitHub Pages n'héberge ni base de données ni serveur de messagerie.

### 7. Essayer à deux

1. Ouvrir le site sur deux téléphones, ou dans deux navigateurs ou profils
   distincts. Deux onglets d'un même profil partagent la même session.
2. Choisir un pseudo sur chaque appareil.
3. Sur le premier, créer un salon puis utiliser le bouton d'invitation dans son
   en-tête. Générer un lien et le partager au second.
4. Sur le second, ouvrir le lien et confirmer **Rejoindre le salon**.
5. Dans les préférences, choisir les langues d'écriture et de lecture, puis
   activer **Traduire automatiquement les messages reçus** chez le destinataire.
6. Envoyer un message. L'expéditeur voit son original ; le destinataire voit
   d'abord l'original, puis sa traduction si les langues diffèrent.

Exemple : Alice écrit en français, Bob lit en anglais. Le serveur conserve
`Bonjour !` et `fr`. Alice voit `Bonjour !`. Le navigateur de Bob traduit ce
texte en anglais ; cette traduction n'est jamais enregistrée sur le serveur.

## Développer et vérifier

Prérequis : Node.js 22.12 ou plus récent (24 recommandé) et npm.

```powershell
npm ci
npm run icons
npm run dev
```

Ouvrir http://localhost:5173/WorldChat/. Le serveur de développement est
accessible sur le réseau local, mais l'installation de la PWA sur téléphone
demande HTTPS : utiliser Pages pour ce test. Sur iPhone : Safari > Partager >
Sur l'écran d'accueil. Sur Android : menu du navigateur > Installer, ou Ajouter
à l'écran d'accueil.

```powershell
npm run typecheck
npm test
npm run build:test
npm run build
npx playwright install chromium webkit
npm run test:e2e
```

Les tests SQL utilisent un PostgreSQL embarqué (PGlite) avec un schéma
d'authentification minimal. Ils contrôlent l'isolation des salons, les droits,
les invitations, la validation et l'idempotence des envois. Ils ne testent pas
le service Realtime hébergé. Les tests de composants vérifient que seuls les
messages reçus sont traduits et que l'envoi conserve l'original, même pendant
une traduction.

Les tests navigateur utilisent le mode `test`, avec les valeurs vides de
`.env.test`. Ils vérifient l'état non connecté sans créer de faux utilisateurs
ni contacter le vrai projet Supabase, même si `.env.local` existe. Le site de
production garde le build standard `npm run build`.

Le workflow CI construit et teste le mode `test`, puis reconstruit le site en
mode production avec les variables publiques pour la publication.

Pour vérifier aussi le vrai moteur de traduction, dans les deux sens et après
une réouverture hors connexion (téléchargement volumineux) :

```powershell
$env:REAL_TRANSLATION = '1'
npm run test:e2e -- --grep "real local translation"
Remove-Item Env:REAL_TRANSLATION
```

## Limites du prototype

- Pas de chiffrement de bout en bout : les originaux sont stockés dans Supabase
  et accessibles aux opérateurs du backend. La traduction locale n'y change rien.
- Pas encore de notifications push, pièces jointes, appels, réactions,
  modération, exclusion de membres ni récupération de compte. Pas de statut
  « lu » ou « livré » : **Envoyé** signifie seulement que le serveur a confirmé
  le stockage.
- Pas de file d'envoi hors connexion ni d'historique local persistant. Après un
  échec, le texte reste dans le champ et le nouvel essai réutilise son
  identifiant pour éviter les doublons. Les brouillons ne sont pas conservés.
- Les langues sont déclarées par l'expéditeur, sans détection automatique.
- 300 caractères au plus par message ; historique chargé par pages de 50 messages.
- Traductions l'une après l'autre pour limiter la mémoire. Désactiver la
  traduction ou quitter la conversation annule la file. Le navigateur peut
  supprimer ses caches : le fonctionnement hors connexion n'est pas garanti.
- La vitesse et la qualité doivent encore être mesurées sur de vrais
  téléphones : WebKit automatisé n'est pas un vrai iPhone.
- Avant une diffusion ouverte : ajouter des protections contre les abus, une
  modération et des comptes durables. Les quotas gratuits ne protègent pas
  contre les abus.

## Modèles et bibliothèques

- [Supabase JS](https://supabase.com/docs/reference/javascript/introduction)
  et les [sessions anonymes](https://supabase.com/docs/guides/auth/auth-anonymous).
- [Transformers.js](https://huggingface.co/docs/transformers.js) (Apache-2.0).
- [OPUS-MT fr-en](https://huggingface.co/Helsinki-NLP/opus-mt-fr-en) et
  [OPUS-MT en-fr](https://huggingface.co/Helsinki-NLP/opus-mt-en-fr) (Apache-2.0),
  distribués en ONNX par [Xenova/opus-mt-fr-en](https://huggingface.co/Xenova/opus-mt-fr-en)
  et [Xenova/opus-mt-en-fr](https://huggingface.co/Xenova/opus-mt-en-fr).
  Les modèles viennent de Hugging Face, le moteur de jsDelivr.

`demo.erl` et `rebar.lock` sont les vestiges d'un premier essai en 2024 ; ils
ne servent pas à l'application.
