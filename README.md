# Wewiins — Maquettes interactives

Prototypes cliquables de l'application Wewiins (site statique, sans build).

## Contenu

- `index.html` — page d'accueil qui relie les deux démos
- `app.html` — application grand public (création de sortie + page d'organisation)
- `pro-horaire.html` — espace pro : pop-up de configuration des horaires (calendrier + récap)

Chaque page est **autonome** : HTML, CSS, JavaScript et icônes SVG sont intégrés dans le fichier. **Aucun asset externe, aucune dépendance, aucun build.**

## Tester en local

Ouvre simplement `index.html` dans un navigateur (double-clic).

## Mettre en ligne sur GitHub + Vercel

### 1. GitHub
1. Crée un dépôt sur https://github.com (ex. `wewiins-maquettes`).
2. Dépose ces fichiers à la racine du dépôt (glisser-déposer via « Add file » → « Upload files », ou en ligne de commande) :
   ```
   git init
   git add .
   git commit -m "Maquettes Wewiins"
   git branch -M main
   git remote add origin https://github.com/<ton-compte>/wewiins-maquettes.git
   git push -u origin main
   ```

### 2. Vercel
1. Va sur https://vercel.com et connecte ton compte GitHub.
2. « Add New… » → « Project » → importe le dépôt `wewiins-maquettes`.
3. Framework Preset : **Other** (site statique). Laisse les champs Build/Output **vides**.
4. Clique **Deploy**.

Vercel te donne une URL publique (ex. `wewiins-maquettes.vercel.app`) qui affiche la page d'accueil, avec les deux démos accessibles.

> Astuce : chaque envoi (`git push`) sur `main` redéploie automatiquement le site.
