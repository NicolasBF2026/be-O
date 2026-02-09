# Site vitrine (Hugo + GitHub Pages) — prêt à déployer

Ce dépôt contient un site vitrine **5–6 pages** (ton pédagogique) basé sur **Hugo** et le thème **PaperMod**,
déployé automatiquement sur **GitHub Pages** via **GitHub Actions**.

## Déploiement (zéro installation)
1. Sur GitHub : **New repository** (Public) → nommez-le comme vous voulez (ex: `site-vitrine`).
2. Dans le dépôt vide : **Add file → Upload files** → uploadez **tout le contenu** de ce dossier.
3. Cliquez **Commit changes**.
4. Allez dans **Settings → Pages** :
   - **Build and deployment** : choisissez **GitHub Actions**
5. Attendez 1–3 minutes (onglet **Actions**) → le site est en ligne.

## Mettre vos textes
- Modifiez les fichiers dans `/content/*.md` directement depuis GitHub (icône crayon).
- Chaque page correspond à un élément du menu.

## Adapter la charte Befruits (couleurs & police)
- Fichier : `assets/css/extended/befruits.css`
- Remplacez les variables `--bf-*` par les valeurs exactes.

## Domaine personnalisé
Settings → Pages → **Custom domain** → saisissez votre domaine.
Puis configurez les DNS chez votre registrar (GitHub vous indiquera les enregistrements).

## Support
Si vous me donnez:
- les **codes couleurs** (hex) et
- le **nom exact de la police**
je vous renvoie une version déjà “Befruits-ready”.
