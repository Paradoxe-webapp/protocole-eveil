# Protocole Éveil

Ton système de progression personnelle façon RPG : quêtes quotidiennes, attributs, niveaux, Refuge anti-angoisse, Renaissance annuelle.

Version autonome : installable sur iPhone, utilisable hors connexion, avec un compte et une sauvegarde en ligne pour chaque personne.

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `index.html` | L'application complète |
| `config.js` | Les 2 clés Supabase (sauvegarde en ligne) |
| `manifest.webmanifest`, `icon-*.png` | Nom, icône et affichage plein écran sur l'écran d'accueil |
| `sw.js` | Ouverture hors connexion |
| `supabase/schema.sql` | La table des profils, à coller une fois dans Supabase |

## 1. Mettre l'app en ligne (GitHub Pages, gratuit)

1. Dépôt `protocole-eveil` (public) sur GitHub, avec ces fichiers à la racine.
2. Sur GitHub : **Settings › Pages › Source : Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
3. Une à deux minutes plus tard, l'app est en ligne à `https://paradoxe-webapp.github.io/protocole-eveil/`.

## 2. Activer les comptes (Supabase, gratuit)

1. Crée un compte sur supabase.com, puis **New project** (région Europe, mot de passe au choix).
2. **SQL Editor › New query** : colle le contenu de `supabase/schema.sql`, puis **Run**.
3. **Authentication › URL Configuration** : mets l'adresse de l'app dans **Site URL** (et dans **Redirect URLs**).
4. **Project Settings › API** : copie **Project URL** et la clé **anon public** dans `config.js`.

La clé « anon » peut être publique : chaque personne ne peut lire et modifier que sa propre progression, grâce aux règles de `schema.sql`.

Sans ces clés, l'app marche quand même, mais la progression reste uniquement sur l'appareil.

## 3. Installer sur iPhone

1. Ouvre l'adresse de l'app dans **Safari**.
2. Touche **Partager** (carré avec une flèche), puis **Sur l'écran d'accueil**, puis **Ajouter**.
3. Ouvre l'app depuis l'icône : elle s'affiche en plein écran, comme une vraie app.

## 4. Partager avec tes amis

Envoie-leur simplement l'adresse. Chacun crée son compte (e-mail et mot de passe), confirme son e-mail, et a sa propre progression, privée.

## Avertissement

Le Refuge aide à traverser un moment difficile mais ne remplace pas un avis médical. En France : 15 (SAMU), 112 (urgences), 3114 (prévention du suicide, gratuit, 24 h/24).
