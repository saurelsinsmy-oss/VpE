# VirxuzamProExcel VpE — PWA

Application PWA statique issue du fichier HTML d’origine. Le contenu pédagogique et les exercices sont conservés.

## Déploiement sur Vercel
1. Décompressez cette archive.
2. Placez le contenu du dossier `VirxuzamProExcel_VpE_PWA` à la racine d’un dépôt Git.
3. Importez le dépôt dans Vercel.
4. Framework Preset : **Other** ; Build Command : vide ; Output Directory : `.`.
5. Déployez. L’application doit être servie en HTTPS (Vercel le fournit).

## Installation
- Android / Chrome : bouton **Installer VpE** ou menu du navigateur → Installer l’application.
- iPhone / iPad : ouvrir le site dans Safari → Partager → Sur l’écran d’accueil → Ajouter.
- Ordinateur : icône d’installation dans la barre d’adresse du navigateur compatible.

## Hors connexion
Le service worker met en cache l’application et ses icônes après la première visite en ligne. Rechargez une première fois l’application avec une connexion avant de l’utiliser hors ligne.

## Personnalisation
Les icônes sont dans `icons/`. Le manifeste PWA est `manifest.webmanifest`.
