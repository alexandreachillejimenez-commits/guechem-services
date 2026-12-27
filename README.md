# Guechem Services, maquette du site

Maquette de la page d'accueil du site de Guechem Services, plombier-chauffagiste au 38 rue de Berri, 75008 Paris. Préparée par Vigie le 27 décembre 2026.

## Voir le site

Quand GitHub Pages est activé sur ce dépôt (Settings > Pages, branche `main`, dossier `/ (root)`), la maquette s'ouvre directement à cette adresse :

https://alexandreachillejimenez-commits.github.io/guechem-services/

La page porte un bandeau « maquette de présentation » et demande aux moteurs de recherche de ne pas la référencer.

Pour la voir sans connexion : cliquer sur « Code », puis « Download ZIP », décompresser le dossier et ouvrir `index.html` dans un navigateur. Tout est dans le dossier (images, polices).

## Ce que contient le dépôt

| Fichier | Rôle |
| --- | --- |
| `index.html` | La page complète : textes, mise en forme, interactions |
| `images/` | Six photos d'illustration (Unsplash, licence libre), à remplacer par les photos du client |
| `fonts/` | Polices Montserrat et Figtree (licence SIL Open Font License) |
| `favicon.svg` | Le pictogramme du logo, pour l'onglet du navigateur |

## Ce qui fonctionne

- Les boutons « Quel est votre problème ? » préparent la demande de devis avec le bon motif.
- Le formulaire affiche une confirmation. C'est une démonstration : rien n'est envoyé.
- Les questions fréquentes s'ouvrent et se referment.
- Sur mobile : le menu, la barre « Appeler / Devis » fixée en bas de l'écran, les boutons d'appel.

## Ce qui est réel

Relevé le 27 décembre 2026 sur des sources publiques, à faire valider par le client.

- Coordonnées : 06 58 68 50 18, guechemservices@hotmail.com, 38 rue de Berri, 75008 Paris.
- Avis : 4,6/5 sur 24 avis Google, 5/5 sur 4 avis PagesJaunes.
- Qualification : RGE QualiPAC (Qualit'EnR), valable du 05/12/2025 au 05/12/2027.
- Société : SASU au capital de 1 000 €, SIRET 922 256 284 00014, TVA FR34922256284, RCS Paris.

## Ce qui reste à compléter

Les encadrés jaunes de la page signalent ce qui manque. Pour les masquer, ajouter `?reperes=0` à la fin de l'adresse de la page.

- Tarifs TTC : déplacement, taux horaire, forfaits, majorations.
- Devis gratuit ou payant.
- Zone d'intervention exacte et horaires réels.
- Assurance décennale et responsabilité civile, médiateur de la consommation, hébergeur.
- Moyens de paiement.
- Photos de chantier et logo d'origine (celui de la maquette est redessiné).
- Pages mentions légales, conditions générales et politique de confidentialité.

## Avant la mise en ligne officielle

- Retirer dans `index.html` le bandeau « maquette de présentation » (premier paragraphe de la page).
- Retirer la ligne `<meta name="robots" content="noindex, nofollow">`, qui empêche Google de référencer la page.
- Brancher le formulaire sur un envoi réel.
- Faire valider toutes les informations par le client.
