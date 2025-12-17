# Guide de Déploiement - Keur Yaye Mareme

Félicitations ! Votre site est prêt à être mis en ligne. Voici les méthodes les plus simples pour déployer votre site gratuitement.

## Option 1 : Netlify Drop (Recommandé - Le plus simple)
Idéal si vous n'utilisez pas Git. C'est du "glisser-déposer".

1. **Préparez votre dossier** : Assurez-vous que tous vos fichiers (HTML, CSS, images) sont bien dans votre dossier `keuryayemareme`.
2. **Allez sur Netlify** : Ouvrez [netlify.com/drop](https://app.netlify.com/drop) dans votre navigateur.
3. **Glissez-déposez** : Prenez votre dossier `keuryayemareme` depuis votre bureau et glissez-le dans la zone indiquée sur la page (souvent un cercle en pointillés).
4. **C'est en ligne !** : Netlify va télécharger vos fichiers et vous donnera un lien (ex: `votre-site-aleatoire.netlify.app`).
5. **Personnalisez (Optionnel)** :
   - Créez un compte gratuit pour revendiquer le site.
   - Changez le nom du site (ex: `keuryayemareme.netlify.app`) dans "Site settings".

## Option 2 : Vercel (Très performant)
Similaire à Netlify.

1. Créez un compte sur [vercel.com](https://vercel.com).
2. Installez "Vercel CLI" si vous êtes à l'aise avec le terminal (`npm i -g vercel`), OU importez simplement votre projet depuis un dépôt Git (voir Option 3).
3. Pour une méthode sans commande : Le plus simple reste d'utiliser Git avec Vercel.

## Option 3 : GitHub Pages (Pour le long terme)
Nécessite d'utiliser Git.

1. Créez un compte sur [github.com](https://github.com).
2. Créez un "Nouveau dépôt" (New Repository) et nommez-le `keuryayemareme`.
3. Sur votre ordinateur, ouvrez le terminal dans votre dossier et lancez :
   ```bash
   git init
   git add .
   git commit -m "Première version"
   git branch -M main
   git remote add origin https://github.com/VOTRE_NOM_UTILISATEUR/keuryayemareme.git
   git push -u origin main
   ```
4. Allez dans les **Settings** de votre dépôt GitHub -> **Pages**.
5. Sous "Source", choisissez `main` branch et cliquez sur Save.
6. Votre site sera disponible sur `https://votre-nom.github.io/keuryayemareme`.

## Vérifications avant déploiement
Avant de mettre en ligne, vérifiez :
- Que tous les liens fonctionnent.
- Que les images s'affichent bien (attention à la casse : `Logo.jpeg` n'est pas `logo.jpeg` sur certains serveurs, soyez précis !).
