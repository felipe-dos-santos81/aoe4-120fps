# AoE4 / 120 FPS

Source for the GitHub Pages field report:

**Como o DeepSeek V4.1 Flash 1412 me ajudou a rodar Age of Empires IV a 120 FPS no Mac**  
*How DeepSeek V4.1 Flash 1412 Helped Me Run Age of Empires IV at 120 FPS on a Mac*

- Live page (Brazilian Portuguese, default): <https://felipe-dos-santos81.github.io/aoe4-120fps/>
- Live page (English): <https://felipe-dos-santos81.github.io/aoe4-120fps/en/>
- Old Portuguese URL: <https://felipe-dos-santos81.github.io/aoe4-120fps/pt-br/> redirects to the default page
- Article source: [`article.pt-BR.md`](article.pt-BR.md) (Brazilian Portuguese), [`article.md`](article.md) (English)

## What is here

| Path | Purpose |
|---|---|
| `index.html` | The Brazilian Portuguese article page (default) |
| `en/index.html` | The English article page |
| `pt-br/index.html` | Redirect from the old Portuguese URL to `/` |
| `styles.css` | Visual system and responsive layout |
| `main.js` | Reading progress, contents highlight, copy button, clip playlist, and screenshot lightbox |
| `article.pt-BR.md` | The article in Brazilian Portuguese Markdown |
| `article.md` | The article in English Markdown |
| `assets/captures/` | Gameplay clips with the live FPS HUD, Graphics settings screenshots, posters, and capture notes |
| `assets/og-card-pt-br.png` | Brazilian Portuguese social preview card |
| `assets/og-card.png` | English social preview card |
| `favicon.svg` | Site icon |

The site is static HTML, CSS, and JavaScript. There is no build step. To preview it locally:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000/> for Portuguese or <http://localhost:8000/en/> for English.

## Scope

The article covers tests on one locally owned copy of *Age of Empires IV: Anniversary Edition* (version 17.1.12465.0) on a single M3 Max Mac. No game files or patched binaries are included in this repository.
