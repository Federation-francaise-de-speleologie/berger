# campberger.ffspeleo.fr — brief d'implémentation

Landing unique du rassemblement international FFS au gouffre Berger, édition 2027.
Remplace les sites annuels berger2024/2025/2026.ffspeleo.fr par un domaine pérenne.

Maquette de référence : `maquette/index.html` (piste « Plein air Vercors », validée).
Elle est fidèle visuellement mais écrite en styles inline : c'est un modèle, pas le code final.

## À faire

1. **Site statique** : HTML + CSS, zéro framework requis. Pas de build obligatoire (hébergement FFS simple).
   Si un générateur aide pour le bilingue, rester léger (Eleventy, Astro statique).
2. **Extraire les styles** dans `css/site.css` avec des variables :
   - `--green: #245c43` (couleur principale, doit rester modifiable en un point)
   - `--sun: #f4b860` · `--ink: #1d2a22` · `--ground: #f6f2ea` · `--card: #fffdf8` · `--sand: #ece5d6` · `--muted: #4a5850`
   - Polices : Bricolage Grotesque (titres, 600/800) + Inter (texte, 400/500/600). Idéalement auto-hébergées (RGPD) au lieu de Google Fonts.
   - Rayons : 32 px (grands blocs), 24 px (cartes), 18 px (liens), 999 px (boutons).
3. **Bilingue FR / EN** : `/` en français, `/en/` en anglais, bouton FR / EN dans l'en-tête, `hreflang`. Le public est international.
4. **Responsive** : la maquette utilise flex-wrap / grid auto-fit ; vérifier à 375 px (titre du hero à réduire, ~48 px, via `clamp()`).
5. **Accessibilité** : contrastes AA, focus visibles, `alt` sur l'affiche (fourni), un seul `h1`, liens explicites.
6. **Images** : `assets/affiche-berger-2027.jpg` (500×888) — demander la version HD. Générer WebP + `srcset`.
   Une galerie de photos (descente, camp) pourra être ajoutée plus tard si la FFS en fournit.
7. **SEO / partage** : balises Open Graph avec l'affiche, `favicon`, `sitemap.xml`.
8. Pas de cookies ni de traqueur sans accord explicite de la FFS.

## Structure de la page (ordre)

Le cœur de la page, c'est **la descente**. Les participants ne restent pas trois semaines :
ils viennent quelques jours autour de leur descente. Le camp de base est présenté comme
leur base pour ces quelques jours, pas comme un séjour.

1. En-tête : logo texte « camp berger », nav (Participer · Le camp · Infos · Rapports · FR/EN)
2. Hero vert : « 17 juillet → 8 août 2027 · Méaudre, Vercors », h1 « Descendre le Berger, cet été. », boutons Participer / Le camp de base, affiche inclinée
3. Chiffres clés : gouffre −1 122 m, pour qui, engagement « gouffre propre », langues
4. Participer en 4 étapes (règles → équipe → inscription → descente) + bouton formulaire
5. Le camp de base : « Ta base, le temps de ta descente », tarif par jour, 6 cartes équipements dont « Briefing obligatoire »
6. Infos pratiques (liens)
7. Bloc histoire 1956, avec la vidéo « Le gouffre Berger : son histoire et son héritage » (lecteur YouTube chargé au clic)
8. Rapports des éditions précédentes
9. Pied de page : partenaires (liens), adresse FFS, crédit photo de l'affiche

## Contenu à confirmer par la FFS (repris de l'édition 2026)

- Lieu du camp : Ferme des Prés Lauzés, près de Méaudre, à côté de la Spéléo-Tour José Mulot
- Tarif : 5 € / personne / jour, sur place
- Équipements : tentes ou camping-cars, eau courante, toilettes sèches, douches chaudes, électricité, espace vaisselle, buvette, espaces abrités, repas du soir par les bénévoles
- Règles : présence obligatoire la veille de la descente (briefing) ; remonter les sacs de déchets extraits du gouffre
- **Date d'ouverture des inscriptions** : `[DATE D'OUVERTURE]` dans la maquette
- **URL du formulaire d'inscription** : inconnue (bouton « Accéder au formulaire »)

## Liens (versions 2026 — à remplacer par les pages 2027 quand elles existent)

- Règles FR : https://berger.ffspeleo.fr/regles/regles_fr/2026
- Règles EN : https://berger.ffspeleo.fr/regles/regles_en/2026
- Camp de base : https://berger.ffspeleo.fr/camp/2026
- Le gouffre : https://berger.ffspeleo.fr/infos/2026
- FAQ : https://berger.ffspeleo.fr/faq/2026
- Autres cavités (PDF) : https://berger.ffspeleo.fr/img/Berger_et_autres_cavites_alentour.pdf
- Groupe Facebook : https://www.facebook.com/groups/816551028409538/
- Record 1956 : https://gouffre-berger.com/record-monde-1956-1122-metres/
- Rapports : https://berger.ffspeleo.fr/img/B12.pdf … B25.pdf (un par année, 2012 → 2025).
  La maquette affiche 2025 → 2021 et une tuile « 2012 → 2020 » : prévoir une liste dépliable ou une page archives.

## Partenaires

Petzl (https://www.petzl.com/FR/fr) · Ferme des Prés Lauzés (https://fermedespreslauzes.net/) ·
Aventure Verticale (http://www.aventureverticale.com) · Spéléomag (http://www.speleomag.com/) ·
Autrans-Méaudre (https://www.autrans-meaudre.fr/fr/) · Croque Montagne (https://www.croque-montagne.fr/)
Logos à récupérer sur l'ancien site, affichés en niveaux de gris.

## Contact

Fédération française de spéléologie · 28 rue Delandine, 69002 Lyon · +33 4 72 56 09 63 · https://ffspeleo.fr
Crédit affiche : cliché David Guittonneau.
