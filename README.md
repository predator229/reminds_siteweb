<p align="center">
  <img src=".github/assets/banner.png" alt="Reminds : le site vitrine" width="100%">
</p>

<p align="center">
  <b>Français</b> · <a href="README.en.md">English</a>
</p>

<p align="center">
  <a href="https://reminds.cybersds.fr"><img src="https://img.shields.io/badge/en%20ligne-reminds.cybersds.fr-e84e1b?style=flat-square&labelColor=18181b" alt="En ligne sur reminds.cybersds.fr"></a>
  <img src="https://img.shields.io/badge/HTML-CSS-e84e1b?style=flat-square&labelColor=18181b&logo=html5&logoColor=white" alt="HTML CSS">
  <img src="https://img.shields.io/badge/framework-aucun-f4f4f5?style=flat-square&labelColor=18181b" alt="framework aucun">
  <img src="https://img.shields.io/badge/langues-FR%20%C2%B7%20EN-c2410c?style=flat-square&labelColor=18181b" alt="langues FR · EN">
</p>

<h3 align="center">Relisez vos conversations, en toute intimité.</h3>

---

## L'histoire

Un export Messenger, c'est des années de vie dans un dossier de fichiers JSON illisibles : des messages, des photos, des vocaux, des « joyeux anniversaire » et des « tu as eu ton train ? », impossibles à relire tels quels.

**Reminds** en fait un fil clair qu'on parcourt comme un livre, qu'on fouille par mot, par date ou par personne, et qu'on peut partager avec celle ou celui qui l'a vécu avec vous. Une conversation contient aussi les mots d'une autre personne : tout est pensé pour qu'elle ne sorte jamais du cercle des personnes invitées. Accès sur validation, contenu chiffré au repos, ni publicité ni traceur.

Ce dépôt est le **site vitrine** de [reminds.cybersds.fr](https://reminds.cybersds.fr) : ce que fait Reminds, comment l'export voyage et reste protégé, comment demander un accès, le guide pas à pas de l'export Facebook et les pages légales, en français et en anglais.

<table>
  <tr>
    <td width="72%"><img src=".github/assets/home.jpg" alt="L'accueil du site"></td>
    <td width="28%"><img src=".github/assets/mobile.jpg" alt="Le site sur téléphone"></td>
  </tr>
</table>

## Ce qu'on y trouve

- **Accueil** : héros, frise des souvenirs, trois étapes, fonctionnalités, sécurité, accès, FAQ.
- **Guide de l'export Facebook**, écran par écran, sur ordinateur et sur iPhone, avec captures anonymisées.
- **Pages légales** (mentions, confidentialité, conditions), une page 404, `security.txt`.
- **Thème clair et sombre** (système par défaut), menu mobile, zéro cookie, zéro traceur.
- **Aucun framework** : HTML et CSS générés depuis `design/` à partir des jetons communs à toute la famille Reminds, puis servis tels quels.

## La famille Reminds

| Dépôt | Rôle |
|---|---|
| reminds | L'app iPhone et Android (Flutter) |
| reminds-api | L'API : import, chiffrement, recherche, partage |
| reminds-web | L'app web installable |
| **reminds_siteweb** | Le site vitrine [reminds.cybersds.fr](https://reminds.cybersds.fr) |

## Guide technique

### Construire

```sh
node design/build.mjs     # theme.css (depuis design/tokens.json) + les 11 pages + couleurs de site.webmanifest
node design/lint.mjs      # aucune couleur, taille de police, rayon, ombre ni durée en dur ; aucun tiret cadratin
```

Ne jamais modifier à la main `theme.css` ni les pages HTML : modifier `design/` puis relancer le build.
`REMINDS_IMPORT_LIVE=1 node design/build.mjs` annonce l'import comme ouvert (par défaut : « Bientôt disponible »,
l'import est encore fermé en prod ; le drapeau est `IMPORT_LIVE` dans `design/src/kit.mjs`).

| Fichier | Rôle |
| --- | --- |
| `index.html`, `en/index.html` | Accueil : en-tête, héros, frise, trois étapes, fonctionnalités, sécurité, accès, guide, FAQ, pied de page légal |
| `guide-export-facebook.html`, `en/facebook-export-guide.html` | Guide pas à pas de l'export Facebook, captures dans `images/guide/{fr,en}/` (WebP, anonymisées) |
| `mentions-legales.html`, `confidentialite.html`, `conditions.html` (+ `en/legal-notice.html`, `en/privacy.html`, `en/terms.html`) | Les trois pages légales, un seul gabarit |
| `404.html` | Page d'erreur (chemins absolus, servie depuis n'importe quelle profondeur) |
| `theme.css` | **Généré** : variables du thème (jetons), échelle du site vitrine `--l-*` (section `landing` de `tokens.json`), polices Manrope, recadrages des captures |
| `styles.css` | Toute la mise en forme, uniquement des `var(--…)` de `theme.css` |
| `site.js` | Thème clair/sombre (système par défaut, choix gardé dans le navigateur, `?theme=dark`) et menu du téléphone |
| `fonts/` | Manrope (latin, 400 à 800, woff2) |
| `images/` | Icônes (favicon, apple-touch, manifest ; `icon-192.png` sert aussi de logo), images Open Graph 1200x630, `app/` captures de l'app (maquettes, données fictives), `guide/` |
| `robots.txt`, `sitemap.xml`, `site.webmanifest`, `favicon.ico` | Référencement et icônes |
| `.well-known/security.txt` (copie à la racine) | Contact sécurité (RFC 9116), expire le 04/11/2027 : à renouveler |
| `design/` | Générateur (non déployé) : `tokens.json` + `tokens.mjs` (source unique du thème, copiés de `reminds-web-redesign`, commit dans `design/SOURCE`), `src/kit.mjs` (en-tête, pied de page, `<head>`), `src/home.mjs` (accueil FR/EN), `src/docs.mjs` (guide, légal, 404), `content/` (pages v4 d'origine : texte du guide et des pages légales, balises SEO), `build.mjs`, `lint.mjs`, `render.mjs` (comparaison aux maquettes) |

Le texte du guide et des pages légales vient de `design/content/` (instantané des pages v4) : pour le modifier,
modifier ces fichiers dans les deux langues, puis relancer le build. Les balises de référencement de chaque page
(canonical, hreflang, Open Graph, robots, icônes) sont aussi reprises de `design/content/`.

#### Mettre à jour les jetons

`design/tokens.json` est une copie de `reminds-web-redesign/mockups/redesign/tokens.json` (la même source que l'app
web, iOS et les e-mails). Pour suivre un changement : recopier `tokens.json` (et `tokens.mjs` s'il a changé), noter le
commit dans `design/SOURCE`, lancer `node design/build.mjs` puis `node design/lint.mjs`, vérifier, committer.

#### Comparer aux maquettes

```sh
python3 -m http.server 8771 &   # depuis la racine
node design/build.mjs
node design/render.mjs           # rendus de la maquette au commit de design/SOURCE, rendus du site,
                                 # côte à côte et écarts dans design/compare/ (PNG non versionnés, report.txt versionné)
```

Le site existe en français (référence) et en anglais : toute modification de texte se fait dans les deux langues.
Aucun lien mailto comme bouton d'action : « Demander un accès » mène à `/app/?request=1` ; contact@cybersds.fr reste
en pied de page, dans la FAQ et dans les pages légales.

Les écrans montrés sont des maquettes de l'app avec un contenu fictif. Aucune vraie conversation,
aucun vrai nom ne doit apparaître sur ce site.

### Tester en local

```sh
python3 -m http.server 8765
# puis http://localhost:8765/
```

`app/` sur le serveur est l'app web Reminds (Flutter, dépôt `reminds`, `flutter build web`) : toujours l'exclure, sinon `--delete` l'efface.

### Déployer

Fichiers statiques copiés tels quels sur le serveur (pas de build ni de redémarrage), sans le dossier `app/` qui héberge l'app web. Le serveur sert le site derrière HTTPS avec une CSP stricte : le site n'utilise ni script en ligne ni attribut `style`.

### Contact

contact@cybersds.fr

---

<p align="center">
  <a href="https://cybersds.fr"><img src=".github/assets/cybershield.png" alt="CyberShield Dev Solutions" width="44"></a><br>
  <sub>Conçu et développé par <a href="https://cybersds.fr"><b>CYBERSHIELD DEV SOLUTIONS</b></a> · Parakou, Bénin</sub>
</p>
