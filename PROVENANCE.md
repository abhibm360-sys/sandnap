# Sandnap — rights and provenance (for licence buyers)

Prepared 27 Dec 2026 for non-exclusive licence pitches. Everything a portal's content review usually asks for.

## Ownership
- Title: **Sandnap — Wake the Giants**, version 1.0.0. Rights holder: Lanternquake (one person, sole author and publisher, India).
- No publisher, no co-author, no third-party rights holder. No existing exclusive agreement; the CrazyGames and Playgama
  packages are non-exclusive listings.
- The licence on offer is non-exclusive: a copy for the buyer's portal; all other rights stay with the author.

## What is in the build (dist/web, 264 KB)
| Part | Origin | Licence |
|---|---|---|
| Game code (`game.js`, built from `src/`) | Written for this game, 2026 | Author's own; licensed to the buyer under the deal |
| Drawings: the six giants, items, scenes, tool | **Procedural** — drawn in code at run time (`src/art/*.js`). No image files, no stock art, no generated pictures | Author's own |
| Sounds and music | **Synthesised** in code at run time (`src/view/audio.js`). No samples, no recordings | Author's own |
| Texts, 12 languages | Written for this game | Author's own |
| Fonts: Baloo 2, Modak | Google Fonts, packaged via `@fontsource` | SIL Open Font License 1.1 (free for commercial use; licence files shipped in `fonts/`) |
| Build tool: esbuild | Development only, not shipped | MIT |

- No external requests at run time: no analytics, no ads, no fonts or scripts loaded from the web, no outside links. Save data stays in the browser's local storage.
- No trademarks, brands, characters or music of others. The giants are original designs.

## How it was made
Code, drawings, sounds and texts were made with AI assistance (Claude) and checked with automated tests (34 unit tests,
11 browser checks, bot playthroughs) and screenshots. This line is given on request only, as the portals ask.

## Source code
Available to a buyer on request under the licence agreed. Repository is private until then.
