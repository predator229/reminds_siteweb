<p align="center">
  <img src=".github/assets/banner.png" alt="Reminds: the showcase site" width="100%">
</p>

<p align="center">
  <a href="README.md">Français</a> · <b>English</b>
</p>

<p align="center">
  <a href="https://reminds.cybersds.fr"><img src="https://img.shields.io/badge/live-reminds.cybersds.fr-e84e1b?style=flat-square&labelColor=18181b" alt="Live on reminds.cybersds.fr"></a>
  <img src="https://img.shields.io/badge/HTML-CSS-e84e1b?style=flat-square&labelColor=18181b&logo=html5&logoColor=white" alt="HTML CSS">
  <img src="https://img.shields.io/badge/framework-none-f4f4f5?style=flat-square&labelColor=18181b" alt="framework none">
  <img src="https://img.shields.io/badge/languages-FR%20%C2%B7%20EN-c2410c?style=flat-square&labelColor=18181b" alt="languages FR · EN">
</p>

<h3 align="center">Reread your conversations, in complete privacy.</h3>

---

## The story

A Messenger export is years of life in a folder of unreadable JSON files: messages, photos, voice notes, "happy birthday" and "did you catch your train?", impossible to reread as they are.

**Reminds** turns it into a clear thread you browse like a book, search by word, date or person, and can share with the one who lived it with you. A conversation also holds someone else's words: everything is designed so it never leaves the circle of invited people. Access on approval, content encrypted at rest, no ads, no trackers.

This repository is the **showcase site** at [reminds.cybersds.fr](https://reminds.cybersds.fr): what Reminds does, how the export travels and stays protected, how to request access, the step-by-step Facebook export guide and the legal pages, in French and English.

<table>
  <tr>
    <td width="72%"><img src=".github/assets/home.jpg" alt="The site home page"></td>
    <td width="28%"><img src=".github/assets/mobile.jpg" alt="The site on a phone"></td>
  </tr>
</table>

<sub>Screenshots of the French version; the English site lives under [/en/](https://reminds.cybersds.fr/en/).</sub>

## What's inside

- **Home**: hero, memory timeline, three steps, features, security, access, FAQ.
- **Facebook export guide**, screen by screen, on desktop and iPhone, with anonymized screenshots.
- **Legal pages** (legal notice, privacy, terms), a 404 page, `security.txt`.
- **Light and dark theme** (system default), mobile menu, no cookies, no trackers.
- **No framework**: HTML and CSS generated from `design/` using the tokens shared across the Reminds family, then served as is.

## Build and preview

```sh
node design/build.mjs     # theme.css + pages from design/tokens.json
node design/lint.mjs      # no hard-coded colors, sizes, radii, shadows or durations
python3 -m http.server 8765
```

Never edit `theme.css` or the HTML pages by hand: change `design/` and rebuild. Details in the [French README](README.md#guide-technique).

## Deploy

Static files copied as is to the server (no build, no restart), excluding the `app/` folder that hosts the web app. Served over HTTPS with a strict CSP.

## The Reminds family

| Repository | Role |
|---|---|
| reminds | The iPhone and Android app (Flutter) |
| reminds-api | The API: import, encryption, search, sharing |
| reminds-web | The installable web app |
| **reminds_siteweb** | The showcase site [reminds.cybersds.fr](https://reminds.cybersds.fr) |

---

<p align="center">
  <a href="https://cybersds.fr"><img src=".github/assets/cybershield.png" alt="CyberShield Dev Solutions" width="44"></a><br>
  <sub>Designed and built by <a href="https://cybersds.fr"><b>CYBERSHIELD DEV SOLUTIONS</b></a> · Parakou, Benin</sub>
</p>
