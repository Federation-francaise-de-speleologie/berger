# berger.ffspeleo.fr

Site du rassemblement international FFS au gouffre Berger. Il remplace l'ancien site
berger.ffspeleo.fr et ses déclinaisons annuelles (berger2024/2025/2026.ffspeleo.fr).

Le site est construit avec [Hugo](https://gohugo.io/), un générateur de site statique :
on écrit les textes en Markdown, Hugo produit des pages HTML dans `public/`, et c'est ce
dossier qu'on envoie par FTP. Le serveur ne reçoit que du HTML, du CSS, des images et des PDF.

## Pages

Chaque page existe en 4 langues : français à la racine, puis `/en/`, `/es/`, `/de/`.

| Chemin       | Fichier de contenu         | Contenu                                                       |
|--------------|----------------------------|---------------------------------------------------------------|
| `/`          | `content/fr/_index.md`     | accueil                                                       |
| `/regles/`   | `content/fr/regles.md`     | règles de sécurité et esprit du rassemblement                 |
| `/camp/`     | `content/fr/camp.md`       | camp de base : infos pratiques, plans d'accès, photos         |
| `/gouffre/`  | `content/fr/gouffre.md`    | accès au gouffre (route, sentier, coordonnées) et topographie |
| `/faq/`      | `content/fr/faq.md`        | questions fréquentes                                          |
| `/rapports/` | `content/fr/rapports.md`   | rapports 2012 → 2025 (PDF + lecture en ligne sur Calaméo)     |

Les traductions sont dans `content/en/`, `content/es/` et `content/de/`, avec les mêmes noms
de fichiers : c'est ce qui relie une page à ses traductions.

## Arborescence

```
hugo.toml           configuration : édition, dates, affiche, e-mail d'inscription, langues…
content/<langue>/   textes des pages, en Markdown
i18n/<langue>.yaml  libellés communs (menu, pied de page, boutons…)
data/               rapports (rapports.yaml), partenaires du pied de page (partenaires.yaml),
                    icônes de l'accueil (accueil.yaml)
layouts/            gabarits HTML : baseof.html (squelette commun), home.html (accueil),
                    page.html (pages intérieures), _shortcodes/ (blocs utilisables dans le
                    Markdown), _partials/ (morceaux partagés)
assets/css/site.css toute la mise en forme, variables en tête de fichier
static/             copié tel quel : images (assets/), PDF (docs/), polices, favicon,
                    robots.txt, .htaccess
public/             site construit, à envoyer par FTP (produit par Hugo, ne pas modifier)
maquette/           maquette de référence (non déployée)
```

## Installer Hugo

Une seule fois. Il faut **Hugo 0.146 ou plus récent** (`hugo version` pour vérifier) ;
la version « standard » suffit :

- macOS : `brew install hugo`
- Windows : `winget install Hugo.Hugo`
- Linux : binaire sur https://github.com/gohugoio/hugo/releases (les paquets des
  distributions sont souvent trop anciens)

## Modifier le contenu

1. Modifier le fichier Markdown de la page, dans chaque langue concernée.
2. Prévisualiser avec `hugo server --renderToMemory` (sans toucher à `public/`), puis ouvrir http://localhost:1313 (la page se
   recharge à chaque enregistrement).
3. Construire avec `hugo --cleanDestinationDir` : le site complet est écrit dans `public/`,
   vidé au préalable des fichiers qui n'existent plus.
4. Envoyer par FTP le contenu de `public/`.

Dans les pages intérieures, le texte est du Markdown ordinaire (`## Intertitre`, paragraphes,
`[lien](https://…)`). Les blocs particuliers s'écrivent avec des shortcodes :

```
{{< encadre titre="important" >}}Texte mis en valeur{{< /encadre >}}   titre : important, warning ou absent
{{< conclusion >}}Phrase finale centrée{{< /conclusion >}}

{{< chiffres >}}
{{< chiffre libelle="Distance" valeur="3,6&nbsp;km" note="À pied depuis le parking" >}}
{{< /chiffres >}}

{{< liens >}}
{{< lien page="faq" >}}Vers une page du site{{< /lien >}}
{{< lien fichier="docs/plan.pdf" >}}Fichier : type et poids affichés automatiquement{{< /lien >}}
{{< lien externe="facebook" >}}Adresse définie dans hugo.toml ([params.liens]){{< /lien >}}
{{< lien url="https://…" service="Google Maps" >}}Lien externe{{< /lien >}}
{{< /liens >}}

{{< image src="camp-BC2" alt="Description pour les lecteurs d'écran" legende="Légende" >}}
{{< galerie >}}
{{< photo src="camp-02" alt="Description" >}}
{{< /galerie >}}                                      images : static/assets/photos/<src>.webp

{{< question "La question ?" >}}La réponse.{{< /question >}}   à l'intérieur de {{< faq >}}…{{< /faq >}}
{{< signature >}}  {{< bouton-inscription >}}  {{< rapports >}}
```

Les textes de l'accueil sont dans l'en-tête de `content/<langue>/_index.md`, rangés par section
(dates, chiffres, étapes, camp, infos, histoire, rapports). Les icônes des étapes et des
équipements, qui ne se traduisent pas, sont dans `data/accueil.yaml`, dans le même ordre.

Passer à une nouvelle édition : dans `hugo.toml`, changer `edition`, `dateDebut`, `dateFin` et
`affiche` (le nom de l'édition se répercute dans les titres d'onglet, le bandeau des pages,
l'objet du mail et la signature) ; puis mettre à jour les textes rédigés de chaque langue
(titre, description et dates en toutes lettres de `_index.md`, alternative de l'affiche dans
`i18n/`).

Les dimensions des images et le poids des PDF sont lus directement dans les fichiers :
il n'y a rien à mettre à jour à la main quand on les remplace.

Ajouter un rapport (ex. 2026) : déposer `static/docs/rapports/B26.pdf` et sa couverture
`static/assets/rapports/B26.webp` (360 px de large), puis ajouter une ligne en tête de
`data/rapports.yaml` (avec l'identifiant Calaméo s'il existe).

Changer la couleur principale : `--green` dans `assets/css/site.css`. Les teintes dérivées
(survol, texte et bordures sur fond vert) suivent automatiquement. La même valeur est aussi
écrite dans `static/favicon.svg` et dans `<meta name="theme-color">` (`layouts/baseof.html`) :
à mettre à jour en même temps.

Le nom du fichier CSS publié contient une empreinte de son contenu
(`css/site.<empreinte>.css`) : après une modification, les visiteurs reçoivent toujours la
nouvelle version, jamais celle gardée en cache.

## Déploiement

Envoyer par FTP **le contenu du dossier `public/`** à la racine du site, construit avec
`hugo --cleanDestinationDir` (jamais une copie laissée par `hugo server`). Le fichier
`.htaccess` est caché (son nom commence par un point) : afficher les fichiers cachés dans le
client FTP et vérifier qu'il est bien envoyé, sans lui les anciennes adresses ne sont plus
redirigées. Le dossier
`docs/` pèse environ 100 Mo (rapports PDF) : il ne change presque jamais, inutile de le
renvoyer à chaque mise à jour.

Le `.htaccess` redirige (301) les anciennes adresses vers les nouvelles pages :
`/regles/regles_fr` et `/regles/regles_fr/2026` → `/regles/`, `/camp/2026` → `/camp/`,
`/infos` et `/infos/2026` → `/gouffre/`, `/faq/2026` → `/faq/`,
`/img/B25.pdf` → `/docs/rapports/B25.pdf`, etc.

## Reste à fournir par la FFS

- l'inscription se fait par demande du formulaire par e-mail (`mailto:` vers Rémy Limagne) ;
  l'adresse et le nom se changent dans `hugo.toml` (`[params.inscription]`)
- affiche en haute définition (l'actuelle fait 500 × 888 px)
- lien Calaméo direct pour le rapport 2025 (pour l'instant : page du compte)
- relecture des traductions EN, ES, DE par un locuteur natif
- les textes des pages Règles, Camp et FAQ reprennent ceux de 2026 : à relire pour 2027
