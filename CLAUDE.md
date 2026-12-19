# CLAUDE.md

**Always respond to the user in Brazilian Portuguese (pt-BR)**, regardless of the language of the conversation, an issue/PR or any file.

Shared GrandArchives rules (layout, i18n core, how a page works, adding a language) live in the org-level `../CLAUDE.md` and the `add-language` skill.

## What this repo is

"A Terra-média de Tolkien": a static, multilingual guide to Tolkien's Middle-earth (old-style SVG map, Ages timeline, profile explorer, bookshelf), published on GitHub Pages at `https://grand-archives.github.io/middle-earth/`.

Specific files: `site/assets/img/` is for language-independent images (none yet); `site/i18n/<code>/data.js` holds profiles, eras, books, sources and map labels (the header of `pt-BR/data.js` documents its structure). Non-text presentation config (map geometry, pin coordinates, colour/type ids) lives in `app.js`.

Translation notes:
- English uses Tolkien's original English names and terms (The Shire, Dwarves, Orcs, Mirkwood, the Silmarils...), not renderings of the Portuguese ones. Where pt-BR shows a Brazilian-edition form next to the original, the English text just shows the original.
- Profile ids, `type` codes (`povo|lingua|figura|lugar`), `color` ids (`homens|elfos|anaos|hobbits|sombra|outros`), era ids and the ids inside `[[id|label]]` links are language-independent and stay as in pt-BR in every `data.js`; only labels and texts are translated.
- `credits.namesTitle` / `credits.namesText` describe the naming convention of each edition, so they are adapted per language, not translated word for word (pt-BR: names follow the current Brazilian HarperCollins translation; en: names follow Tolkien's original English editions and mention that Brazilian readers may know other forms).
- The Portuguese Wikipedia entry stays in `sources` in every language (its label says so); the URLs are identical across languages.

## Rules

- Mandatory in every language: the credits (sources, CC BY-SA attributions, "consulted pages") and the unofficial-fan-project / rights notice (`credits.*` and `footer.*` keys, `sources` in `data.js`).
- No visible text in the page skeleton literals either.
- Git: branch `master`. Never add AI-attribution trailers (no `Co-Authored-By`, no `Claude-Session`, no "Generated with" lines) to commits or PRs.
