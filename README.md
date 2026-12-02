# La Skillerie, site de la formation

Page de vente de la formation Meta Ads de La Skillerie (créée par l'agence Y&N Growth). C'est un site statique en HTML, CSS et JavaScript, sans dépendance ni étape de build, publié par Netlify.

## Structure

```
public/               dossier publié par Netlify
  index.html          la page de vente (styles et script inclus dans le fichier)
  inscription.html    coordonnées avant paiement (tous les boutons « Démarrer » y mènent)
  merci.html          page de remerciement après paiement (avec l'encart « site par Y&N Growth »)
  cgv.html            conditions générales de vente (Maroc / Union européenne)
  confidentialite.html  politique de confidentialité (loi 09-08 / RGPD)
  mentions-legales.html mentions légales (éditeur, hébergeur)
  yassine-bougafa.html  page auteur du formateur (EEAT)
  formation-meta-ads-ecommerce.html  page « Formation Meta Ads e-commerce » (public e-commerçants)
  formation-meta-ads-entrepreneurs.html  page « Formation Meta Ads pour entrepreneurs » (public entrepreneurs et dirigeants)
  formation-media-buyer-maroc.html  page « Formation media buying au Maroc » (public freelances et futurs media buyers)
  blog.html           liste des articles du blog
  blog/carte-refusee-meta-ads-maroc.html  article : carte refusée sur Meta Ads au Maroc
  blog/glossaire-meta-ads-debutant.html  article : glossaire Meta Ads (36 termes, une ancre par terme)
  blog/metier-sans-diplome-qui-rapporte.html  article : métiers sans diplôme qui rapportent (salaires 2026)
  blog/comment-choisir-formation-meta-ads.html  article : comment choisir une formation Meta Ads (7 critères)
  blog/formation-en-ligne-ou-presentiel.html  article : formation en ligne ou en présentiel (comparatif des 3 formats)
  blog/tofu-mofu-bofu-meta-separer-campagnes.html  article : TOFU, MOFU, BOFU sur Meta, séparer ou consolider ses campagnes
  blog/roas-par-adset-vs-campagne-cbo.html  article : ROAS par adset vs ROAS global dans une CBO
  blog/ai-je-besoin-agence-meta-ads.html  article : agence, freelance ou se former pour ses pubs Facebook
  blog/combien-coute-formation-meta-ads-maroc.html  article : prix d'une formation Meta Ads au Maroc selon le format
  blog/meta-blueprint-suffisant-facebook-ads.html  article : Meta Blueprint suffit-il pour maîtriser Facebook Ads
  blog/modele-article.html  modèle d'article de blog (non indexé)
  assets/img/blog/    images des articles (captures en WebP, image de partage 1200 × 675 en JPG)
  robots.txt, sitemap.xml
  assets/fonts/       polices hébergées sur le site (Inter, Archivo, Newsreader, licence OFL)
  assets/img/partage-la-skillerie.jpg  image de partage 1200 × 675
docs/registre-des-preuves.md  chiffres et affirmations du site, avec leurs preuves (non publié)
  assets/css/pages.css  styles communs à inscription.html et merci.html
  404.html            page affichée pour une adresse inexistante
  robots.txt
  favicon.svg, favicon-32.png, apple-touch-icon.png   (monogramme « LS »)
  assets/img/         photo et logos (WebP)
  assets/img/logo/    logo et monogramme « LS » en SVG (bleu nuit #1A2340 sur fond clair, blanc sur fond foncé)
netlify.toml          dossier publié, en-têtes de sécurité et de cache
```

## Mettre en ligne sur Netlify

1. Netlify → **Add new site** → **Import an existing project** → GitHub → `laskillerie`.
2. Laisser **Build command** vide : le dossier `public` est déjà indiqué dans `netlify.toml`.
3. **Deploy**. Ensuite, chaque push sur `main` redéploie le site automatiquement.
4. **Domain management** pour brancher le domaine définitif.

## Parcours d'achat

1. Les boutons « Démarrer » et « Démarrer la formation » ouvrent `inscription.html`.
2. Le formulaire relève prénom, nom, email, téléphone WhatsApp, le choix des rappels et le code promo, puis les envoie à **Netlify Forms** (onglet « Forms » du site Netlify ; activer « Form detection » si ce n'est pas fait). Vérifier dans l'offre Netlify si les envois de formulaire consomment des crédits.
3. Le client part ensuite vers le paiement. Si l'envoi du formulaire échoue, il passe quand même au paiement : un achat n'est jamais bloqué.
4. Après le paiement, le prestataire doit renvoyer vers `/merci.html`.

À régler en haut du script de `inscription.html` :

- `PAYMENT_URL` : le lien de paiement. Tant qu'il est vide, le bouton mène à `merci.html?apercu=1` (bandeau rose « Aperçu »).
- Paiement prévu par carte bancaire via le **CMI** (Centre Monétique Interbancaire). Le formulaire de paiement CMI doit être signé avec une clé secrète (« store key ») : ce calcul ne peut pas se faire dans la page, il faut une fonction côté serveur (par exemple une Netlify Function) ou le lien de paiement fourni par la banque.
- `CODES` : codes promo affichés (`META10` = -10 %). La réduction doit aussi être créée chez le prestataire de paiement, sinon le client paiera le plein tarif.
- Un code peut être prérempli par l'adresse : `inscription.html?code=META10`.

## Prévisualiser sans déployer sur Netlify

Netlify ne redéploie le site que pour un push sur `main`. Pour voir une modification sans consommer de crédits :

1. Pousser sur une autre branche (par exemple la branche de travail de Claude).
2. Ouvrir la page via raw.githack.com, qui sert les fichiers du dépôt GitHub (public) comme un vrai site :

   `https://raw.githack.com/bougafayassine-hub/laskillerie/NOM-DE-LA-BRANCHE/public/index.html`

   ou, pour figer une version précise, remplacer le nom de branche par l'identifiant du commit.
3. Une fois satisfait, fusionner dans `main` : un seul déploiement Netlify.

githack garde la page en cache quelques minutes : si une modification n'apparaît pas, attendre un peu ou utiliser le lien avec l'identifiant du commit. Ne pas ouvrir de pull request tant qu'on teste si les « Deploy Previews » sont activées dans Netlify : chaque pull request déclenche alors un déploiement.

## Pages légales

`cgv.html` et `confidentialite.html` sont accessibles depuis le pied de page de toutes les pages et depuis la case « J'accepte les CGV » de l'inscription. Chaque fois qu'une règle diffère, un encadré « Maroc » et un encadré « Union européenne » présentent les deux régimes.

Avant la mise en ligne :

- compléter les cases roses (prestataires vidéo / emailing, numéro de déclaration CNDP, représentant UE éventuel, médiateur éventuel). Vendeur déjà renseigné : Yassine Bougafa (Y&N Growth), auto-entrepreneur, ICE, IF et taxe professionnelle, TVA non applicable, email contact@laskillerie.com, adresse 11, rue Hôpital Espagnol, 90000 Tanger ;
- faire relire les deux documents par un juriste ;
- déclarer les traitements auprès de la CNDP ;
- l'email de confirmation de commande doit rappeler la demande d'accès immédiat et la perte du droit de rétractation (case cochée à l'inscription, article 9 des CGV) ;
- retirer le bandeau rose « Document à finaliser » en haut des deux pages.

## SEO et GEO (standard « SEO and GEO Website Build Standard 2027 »)

Déjà en place : balises canonical, title, description, Open Graph et image de partage sur chaque page indexable ; `max-image-preview:large` ; données structurées JSON-LD (Organization, WebSite, WebPage, Course et Person sur l'accueil, ProfilePage sur la page auteur, BreadcrumbList sur les pages secondaires) ; `robots.txt` avec une politique par type de robot d'IA ; `sitemap.xml` ; balise `<main>`, lien « Aller au contenu » et bouton pause des avis (accessibilité) ; polices hébergées sur le site ; page auteur et mentions légales.

### Conventions d'adresses

Pages en `.html` à la racine (`/cgv.html`, `/yassine-bougafa.html`), articles dans `/blog/nom-de-l-article.html`, en minuscules et avec des tirets. Ne plus changer une adresse publiée ; sinon, prévoir une redirection 301 dans `netlify.toml`.

### Réglages Netlify au lancement

1. **Domaine principal** : `laskillerie.com` (sans www). Le www et l'adresse `…netlify.app` redirigent alors automatiquement vers lui. Toutes les balises canonical pointent vers `https://laskillerie.com/`.
2. **Pretty URLs** désactivé (Site configuration > Build & deploy > Post processing), pour que les adresses en `.html` restent celles des balises canonical.
3. HTTPS actif (certificat automatique).
4. Retirer le bloc `noindex` de `netlify.toml` s'il a été activé avant le lancement.

### Contrôles avant et après lancement

- [ ] Aucune case rose visible sur les pages indexables (accueil, page auteur, CGV, confidentialité, mentions légales).
- [ ] Chaque chiffre du site est validé dans `docs/registre-des-preuves.md` (la note Trustpilot en particulier).
- [ ] Google Search Console et Bing Webmaster Tools : propriété vérifiée, `sitemap.xml` envoyé.
- [ ] Test des résultats enrichis de Google et validateur schema.org sur l'accueil et la page auteur.
- [ ] Partage du lien testé sur LinkedIn (Post Inspector), Facebook (outil de débogage) et WhatsApp.
- [ ] Core Web Vitals mesurés (PageSpeed Insights) sur mobile : LCP ≤ 2,5 s, INP ≤ 200 ms, CLS ≤ 0,1.
- [ ] Événements de conversion vérifiés : envoi du formulaire d'inscription, paiement, clic WhatsApp, prise de rendez-vous.
- [ ] À 7, 30 et 90 jours : erreurs d'exploration, pages indexées, requêtes et conversions dans Search Console.

### Publier un article de blog

1. Dupliquer `blog/modele-article.html` en `blog/nom-de-l-article.html`.
2. Partir d'une vraie question de client ; répondre dès la première phrase de chaque partie ; ajouter un cas client chiffré (avec accord) et les sources.
3. Remplir title, description, dates (publication et mise à jour), canonical, og:url et le JSON-LD ; passer `robots` à `index, follow, max-image-preview:large`.
4. Ajouter l'adresse dans `sitemap.xml`, et un lien depuis la page Blog, la page de Yassine et au moins un autre article.
5. Ajouter l'article en tête de la liste de `blog.html` et dans la section « Ses articles » de `yassine-bougafa.html`. Images de l'article : WebP dans `assets/img/blog/`.

### Liens à ajouter quand un article sera publié

- `blog/devenir-media-buyer-france.html` : dans `blog/metier-sans-diplome-qui-rapporte.html`, faire de « media buyer » (section 1, repère `À relier` dans le code) un lien vers cet article ; idem dans `blog/comment-choisir-formation-meta-ads.html` (introduction).
- Article du cluster sur la recherche de clients (slug à définir) : dans `blog/comment-choisir-formation-meta-ads.html`, faire de « trouver des clients » (critère 6, repère `À relier`) un lien vers cet article.

### Revue trimestrielle

Noms des robots d'IA dans `robots.txt`, chiffres du registre des preuves, dates « mis à jour » des articles, et présence de La Skillerie dans les réponses de ChatGPT, Perplexity, Gemini et des aperçus IA de Google (liste fixe de questions, voir le rapport SEO).

## À compléter avant le lancement

- **Les cases roses** : témoignages, note Trustpilot, durées et nombre de vidéos, `[mois année]`, `[WhatsApp]`, etc.
- **Les liens provisoires** (`href="#…"`) : `#whatsapp` (aussi sur `merci.html`), `#trustpilot` (badge et « Tous les avis » du hero), `#video`, `#espace-eleve` (aussi sur `merci.html`), `#attestation`, `#journal`.
- **Le domaine** : dans `index.html`, décommenter les balises `canonical` et `og:url` et y mettre l'adresse définitive.
- **Indexation** : tant que des cases roses sont visibles, on peut activer le bloc `noindex` prévu en bas de `netlify.toml`.

## Modifier la page

- **Textes** : directement dans `public/index.html`. Les styles sont écrits sur chaque élément, comme dans la maquette.
- **Palette** : attribut `data-palette="sable"` sur la `div` `#top`. Les valeurs `lilas` et `nuit` donnent les deux autres palettes.
- **Extraits de l'aperçu** (bouton « Prévisualiser ») : tableau `P` dans le script en bas de `index.html`.
- **Images** : dans `public/assets/img/`. Pour remplacer une image, garder les mêmes proportions et donner un nouveau nom au fichier (les images restent 7 jours en cache chez les visiteurs).

## Différences avec la maquette Claude Design

Le texte et le rendu sur ordinateur sont identiques. Ajouts pour la mise en ligne :

- balise viewport, titre, description, Open Graph et favicon ;
- sur téléphone : marges latérales de 16 px sous 480 px de large et paddings des cartes resserrés (sur ordinateur, rien ne change) ;
- grilles et cartes témoignages qui ne débordent plus sur les petits écrans ;
- carte flottante du hero recalée entre 1 101 et 1 240 px pour ne pas être coupée ;
- « Parlons-en » ne se coupe plus au trait d'union ;
- aperçu des extraits : fermeture aussi avec la touche Échap.

Vérifié de 320 à 1 920 px de large : aucun défilement horizontal.

Polices : Archivo, Inter et Newsreader, chargées depuis Google Fonts comme dans la maquette.
