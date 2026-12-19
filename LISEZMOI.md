# Page de vente : Marketing digital de A à Z

## Ouvrir la page
Double-cliquez sur `index.html` : elle s'ouvre dans votre navigateur.

## Avant la mise en ligne
1. **Bouton Chariow** : dans `index.html`, cherchez `BOUTON D'ACHAT CHARIOW`. Remplacez le bloc
   `<div class="chariow-placeholder">…</div>` par le code Snap copié depuis Chariow.
2. **Pixels** : dans `<head>`, collez le code Meta, TikTok et Google sous les commentaires `[PIXEL …]`.
   La page envoie déjà l'événement « InitiateCheckout / begin_checkout » au clic sur les boutons d'achat.
3. **Avis clients** : la section est prête mais masquée. Dans `index.html`, cherchez `AVIS CLIENTS`, remplacez les textes entre [crochets] par de vrais avis, puis supprimez le mot `hidden` de la balise `<section id="avis" hidden>`.

## Déployer sur Vercel (gratuit)
1. Créez un compte sur vercel.com.
2. Tableau de bord > Add New > Project, puis glissez-déposez ce dossier (ou passez par un dépôt GitHub).
3. Framework : « Other », sans commande de build. Cliquez sur Deploy.
4. Pour votre domaine : Project > Settings > Domains > ajoutez votre nom de domaine et suivez les indications DNS.
