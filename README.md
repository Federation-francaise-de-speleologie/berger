# berger.ffspeleo.fr

Site du rassemblement international FFS au gouffre Berger. Il remplace l'ancien site
berger.ffspeleo.fr et ses déclinaisons annuelles (berger2024/2025/2026.ffspeleo.fr).

Le site est construit avec [Hugo](https://gohugo.io/), un générateur de site statique : on écrit
les textes en Markdown, Hugo produit des pages HTML dans `public/`, et c'est ce dossier qu'on
envoie par FTP. Le serveur ne reçoit que du HTML, du CSS, des images et des PDF.

Ce fichier a trois parties :

1. [Lancer le site et le déployer](#1-lancer-le-site-et-le-déployer) : le strict nécessaire.
2. [Faire vivre le site](#2-faire-vivre-le-site) : fermer les inscriptions, changer d'édition.
3. [Référence](#3-référence) : pages, arborescence, blocs de contenu.

---

## 1. Lancer le site et le déployer

### Installer Hugo (une seule fois)

Il faut **Hugo 0.146 ou plus récent** (`hugo version` pour vérifier) ; la version « standard » suffit.

- macOS : `brew install hugo`
- Windows : `winget install Hugo.Hugo`
- Linux : binaire sur https://github.com/gohugoio/hugo/releases (les paquets des distributions
  sont souvent trop anciens)

### Développer

```bash
hugo server --renderToMemory
```

Ouvrir http://localhost:1313 : la page se recharge à chaque enregistrement. `--renderToMemory`
évite d'écrire dans `public/`.

### Construire

```bash
hugo --cleanDestinationDir
```

Le site complet est écrit dans `public/`, vidé au préalable des fichiers qui n'existent plus.
Hugo s'arrête avec un message si un élément de l'accueil est mal relié (voir plus bas) : c'est
voulu, rien n'est publié à moitié.

### Déployer

Envoyer par FTP **le contenu du dossier `public/`** à la racine du site, construit avec la
commande ci-dessus (jamais une copie laissée par `hugo server`).

- Le fichier `.htaccess` est caché (son nom commence par un point) : afficher les fichiers
  cachés dans le client FTP et vérifier qu'il est bien envoyé. Sans lui, les anciennes adresses
  ne sont plus redirigées (301 vers les nouvelles pages : `/regles/regles_fr/2026` → `/regles/`,
  `/camp/2026` → `/camp/`, `/infos/2026` → `/gouffre/`, `/faq/2026` → `/faq/`,
  `/img/B25.pdf` → `/docs/rapports/B25.pdf`, etc.).
- Le dossier `docs/` pèse environ 100 Mo (rapports PDF) : il ne change presque jamais, inutile
  de le renvoyer à chaque mise à jour.

---

## 2. Faire vivre le site

### Fermer (ou rouvrir) les inscriptions

Quand le rassemblement est complet : dans `data/edition.yaml`, tout en haut, remplacer

```yaml
inscriptions_ouvertes: true
```

par

```yaml
inscriptions_ouvertes: false
```

(rien d'autre à changer), puis reconstruire et envoyer le site. Sur toutes les
pages, en français comme en anglais, le bouton « Demander le formulaire d'inscription » est
remplacé par « Les inscriptions sont closes : le rassemblement est complet », et le titre de l'étape
« Je m'inscris » n'est plus un lien. Pour rouvrir, remettre `true`. Toute autre valeur (par exemple
`"oui"`) arrête la construction avec un message d'erreur : on ne publie jamais un état à moitié.

Les messages sont dans `i18n/<langue>.yaml` (`registrations_closed`) et, pour l'étape de l'accueil,
dans `content/<langue>/_index.md` (`texte_ferme`). Les phrases de `regles.md` qui parlent du
formulaire envoyé par e-mail ne sont pas modifiées automatiquement : à relire si besoin.

### Changer d'édition

**Tout se passe dans un seul fichier : `data/edition.yaml`.** Il est commenté pour être modifié sans
connaître le code. Les textes du site (accueil, règles, camp…) reprennent ses valeurs tout seuls,
en français comme en anglais, dates et prix mis en forme dans la langue de la page.

| Clé | Ce qu'on y met | Où ça se retrouve |
|-----|----------------|-------------------|
| `inscriptions_ouvertes` | `true` ou `false` | bouton et lien d'inscription (voir plus haut) |
| `nom` | « Berger 2028 » | titres d'onglet, bandeau des pages, objet du mail d'inscription, signature, textes |
| `debut`, `fin` | dates `2028-07-15` | badge de l'accueil, données structurées pour Google, textes |
| `affiche` | chemin dans `static/` (avec ses variantes `.webp` et `-300.webp`) | accueil, aperçu de partage |
| `lieu` | nom, commune, région, code postal, pays | badge, alternative de l'affiche, textes |
| `prix_nuit`, `prix_forfait` | nombres, en euros | carte tarif de l'accueil, pages Camp et Règles |

Dans les textes, ces valeurs s'écrivent entre accolades : `{nom}`, `{dates}`, `{periode}`, `{debut}`,
`{fin}`, `{lieu}`, `{commune}`, `{region}`, `{ferme}`, `{prix_nuit}`, `{prix_forfait}` (exemples et rendus à la
fin de `data/edition.yaml`). Pour mentionner la date ou le prix dans une nouvelle phrase, on écrit
l'emplacement au lieu de la valeur : elle suivra la prochaine édition. Un emplacement mal
orthographié (`{nmo}`) arrête la construction avec un message qui le nomme.

Ce qui reste à relire à la main chaque année, parce que ce sont des phrases et non des valeurs :

- `content/<langue>/_index.md` : texte d'accroche (« Pendant trois semaines… »), nombre de nuits
  comprises (« Deux nuits »).
- `i18n/<langue>.yaml` : `poster_alt`, la description de l'affiche, si l'affiche change.
- Les pages Règles, Camp, Gouffre et FAQ : consignes, horaires, accès. Elles reprennent les textes
  de l'édition précédente.

### L'inscription

L'inscription se fait par demande du formulaire par e-mail (`mailto:`). Destinataire et nom de la
signature : `hugo.toml`, section `[params.inscription]`. L'objet du mail vient de l'édition.

### Les rapports

Pour ajouter le rapport d'une édition (ex. 2027) : déposer `static/docs/rapports/B27.pdf` et sa
couverture `static/assets/rapports/B27.webp` (360 px de large), puis ajouter une ligne **en tête**
de `data/rapports.yaml` (avec l'identifiant Calaméo s'il existe, sinon `null`).

### Les étapes et équipements de l'accueil

Chaque étape (« Je lis les règles »…) et chaque équipement du camp a un `id` dans
`content/<langue>/_index.md`. Ce `id` relie le texte traduit à ses éléments qui ne se traduisent
pas, dans `data/accueil.yaml` : l'icône, le lien (pour une étape) et `mis_en_avant: true` (pour la
carte à fond sombre, le briefing).

Pour ajouter une étape ou un équipement :

1. lui donner un `id` dans `_index.md`, **dans chaque langue** ;
2. ajouter la même clé dans `data/accueil.yaml` (icônes disponibles : `layouts/_partials/icone.html`).

Un `id` absent du fichier de données arrête la construction avec un message qui le nomme. L'ordre
d'affichage est celui du contenu.

### Ce qui ne demande rien

- Les dimensions des images et le poids des PDF sont lus dans les fichiers : rien à mettre à
  jour à la main quand on les remplace.
- Le nom du fichier CSS publié contient une empreinte de son contenu : les visiteurs reçoivent
  toujours la dernière version, jamais celle du cache.

---

## 3. Référence

### Pages

Chaque page existe en 2 langues : français à la racine, anglais dans `/en/`. Les traductions ont
le même nom de fichier dans `content/en/` : c'est ce qui relie une page à sa traduction.

| Chemin       | Fichier de contenu       | Contenu                                                       |
|--------------|--------------------------|---------------------------------------------------------------|
| `/`          | `content/fr/_index.md`   | accueil                                                       |
| `/regles/`   | `content/fr/regles.md`   | règles de sécurité et esprit du rassemblement                 |
| `/camp/`     | `content/fr/camp.md`     | camp de base : infos pratiques, plans d'accès, photos         |
| `/gouffre/`  | `content/fr/gouffre.md`  | accès au gouffre (route, sentier, coordonnées) et topographie |
| `/faq/`      | `content/fr/faq.md`      | questions fréquentes                                          |
| `/rapports/` | `content/fr/rapports.md` | tous les rapports (PDF + lecture en ligne sur Calaméo)        |

Les textes français s'adressent au lecteur en le tutoyant. Le menu est le même sur toutes les
pages : une entrée par page intérieure, le logo ramenant à l'accueil. La liste est dans
`layouts/baseof.html`, les libellés courts dans `i18n/<langue>.yaml` (`nav_<page>`).

### Arborescence

```
hugo.toml           réglages communs : e-mail d'inscription, adresses externes, langues…
data/               edition.yaml (tout ce qui change chaque année), accueil.yaml (icônes et liens des étapes
                    et équipements), rapports.yaml, partenaires.yaml (logos du pied de page)
content/<langue>/   textes des pages, en Markdown
i18n/<langue>.yaml  libellés communs (menu, pied de page, boutons…)
layouts/            gabarits HTML : baseof.html (squelette), home.html (accueil), page.html
                    (pages intérieures), _shortcodes/ (blocs du Markdown), _partials/ (morceaux
                    partagés : édition, lien, rapport, texte/attr pour l'échappement…)
assets/css/site.css toute la mise en forme, variables en tête de fichier
static/             copié tel quel : images (assets/), PDF (docs/), polices, favicon,
                    robots.txt, .htaccess
public/             site construit, à envoyer par FTP (produit par Hugo, ne pas modifier)
maquette/           maquette de référence (non déployée)
GLOSSARY.md         vocabulaire du domaine (édition, étape, équipement, rapport, lien)
```

### Blocs de contenu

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

- Une carte `{{< lien page="faq" >}}{{< /lien >}}` sans texte reprend le titre de la page.
- Un lien externe (`externe` ou `url`) est annoncé « site externe » aux lecteurs d'écran, avec
  une flèche ↗.
- Une galerie passe sur 3 colonnes quand son nombre de photos (hors panoramas) est un multiple
  de 3, sinon sur 2. Une photo plus de 3 fois plus large que haute est un panorama pleine largeur.

### Couleur principale

`--green` dans `assets/css/site.css`. Les teintes dérivées (survol, texte et bordures sur fond
vert) suivent automatiquement. La même valeur est aussi écrite dans `static/favicon.svg` et dans
`<meta name="theme-color">` (`layouts/baseof.html`) : à mettre à jour en même temps.
