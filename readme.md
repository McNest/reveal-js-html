# Reveal.js

<!-- repository-qr:start -->
<a href="https://github.com/McNest/reveal-js-html" target="_blank" rel="noopener noreferrer"><img src="docs/images/readme/repository-qr.png" alt="QR code for https://github.com/McNest/reveal-js-html" width="256" height="256" /></a>
<br />
<a href="https://tinyurl.com/k93twfyf" target="_blank" rel="noopener noreferrer">https://tinyurl.com/k93twfyf</a>
<!-- repository-qr:end -->

Slide decks by [Mark Crowe](https://sdevtutors.github.io/mark-crowe/), made with [reveal.js](https://revealjs.com/) and [ARJ](https://github.com/SDevTutors/apocalypse-reveal-js) (Apocalypse Reveal-js).

- Online: <https://mcnest.github.io/reveal-js-html/>, a page with a link to each deck

---

| Page                                                                                            | What it is                                                                                                                                                                                                           |
|-------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [index.html](index.html)                                                                        | The list of decks: start here                                                                                                                                                                                        |
| [memes/index.html](docs/memes/index.html)                                                       | Meme Bank: film and TV quotes for memes. Short link: <https://tinyurl.com/4u26rwnh>                                                                                                                                  |
| [memes.md](docs/memes/memes.md)                                                                 | The meme bank as text: every slide in `index.html` comes from this file                                                                                                                                              |
| [fyp/index.html](docs/fyp/index.html)                                                           | Final Year Projects: the habits nobody teaches you (was `index.html`)                                                                                                                                                |
| [asg2/index.html](docs/asg2/index.html)                                                         | Training Needs Analysis: purpose, benefits, methods and process                                                                                                                                                      |
| [midnight-teal-reveal-js-template/index.html](docs/midnight-teal-reveal-js-template/index.html) | A blank deck to copy (HTML), and [midnight-teal-reveal-js-template/markdown.html](docs/midnight-teal-reveal-js-template/markdown.html) (Markdown, from [slides.md](docs/midnight-teal-reveal-js-template/slides.md)) |

How a deck is laid out (title slide, captions, references, the end slides): [slide-rules.md](slide-rules.md).

Current ASG2 presentation context and next steps: [presentation handoff](docs/asg2/PRESENTATION-HANDOFF.md).

Each deck has an exit button at its top right that goes back to the page before it, or closes the tab if it opened in a tab of its own.

The decks load [ARJ](https://github.com/SDevTutors/apocalypse-reveal-js) from its GitHub Pages site, so a change to ARJ shows in the decks once it is pushed.

## Short links and QR codes

The meme bank has a TinyURL, <https://tinyurl.com/4u26rwnh>, on its title slide, in its QR code (`docs/memes/src/img/qr/memes-deck-tinyurl.svg`) and on [index.html](index.html). TinyURL only forwards to the address it was given: **whenever the deck's address changes** (a renamed repository or folder, a move to another account or organisation), sign in at [tinyurl.com](https://tinyurl.com/) and point the short link at the new address. The QR code holds the short link, so it keeps working once the short link is updated.

| Short link                     | Goes to                                                     |
|--------------------------------|-------------------------------------------------------------|
| <https://tinyurl.com/4u26rwnh> | <https://mcnest.github.io/reveal-js-html/docs/memes/>       |
| <https://tinyurl.com/yzud8y3k> | <https://mcnest.github.io/reveal-js-html/docs/fyp/>         |
| <https://tinyurl.com/42m5nncm> | Old: the meme bank's first address (`memes.html`), now gone |

## Tools

Run them from this folder (the repository's); each one's own notes say more.

| Command                     | What it does                                                                                                                                                                                                                                                                                                          |
|-----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `python tools/serve.py`     | Serves the decks at <http://localhost:8008/>, for trying a change                                                                                                                                                                                                                                                     |
| `python tools/version.py`   | Each deck's version (and "site", everything else): each deck counts its own changes. `--write memes` is one more change to that deck: its new version and date on its title slide                                                                                                                                     |
| `python tools/build_pdf.py` | Rebuilds each deck's PDF (`docs/*/src/pdf/`) from its print version, with the ARJ clone beside this one if there is one. Needs Node 22+ and Edge or Chrome                                                                                                                                                            |
| `python tools/commit.py`    | One commit for each deck that changed, and one for everything else: each gets one more version, and its commit is named by the deck and that version, nothing else ("memes 1.8.9"). `--pdf` rebuilds a changed deck's PDF first. Never pushes: amend or undo first if you like (`git reset --soft HEAD~1`), then push |
