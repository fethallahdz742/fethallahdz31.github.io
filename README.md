# Boutique d'apps & services (template GitHub Pages)

Contenu: site statique simple qui liste des produits depuis products.json et redirige vers Gumroad/Payhip pour le paiement.

Déploiement rapide:
1. Créez un dépôt public nommé `USERNAME.github.io` (remplacez USERNAME).
2. Copier les fichiers fournis dans la racine du dépôt.
3. Commit & push:
   git init
   git add .
   git commit -m "Site initial"
   git branch -M main
   git remote add origin https://github.com/OWNER/REPO.git
   git push -u origin main
4. GitHub Pages publiera automatiquement sur https://OWNER.github.io/REPO ou https://OWNER.github.io si le repo s'appelle OWNER.github.io.
5. (Optionnel) Ajoutez un fichier `CNAME` avec votre domaine personnalisé et configurez les DNS: A records GitHub + CNAME pour www.

Remplacez les URLs dans products.json par vos liens Gumroad/Payhip et changez l'action du formulaire (Formspree ou autre).
