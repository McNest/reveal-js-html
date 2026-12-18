# midnight-teal-reveal-js-template

A blank deck in the **Midnight Teal** theme, dark blue (`#101d31`) with teal (`#67d8d0`) accents (reveal.js 5.1.0 and ARJ 1.8.15), to copy for a new talk. Two versions of the same seven slides:

| File                           | What it is                                                                 |
|--------------------------------|----------------------------------------------------------------------------|
| [index.html](index.html)       | The HTML version: every slide is a `<section>` in this file               |
| [markdown.html](markdown.html) | The Markdown version: a shell that loads [slides.md](slides.md)           |
| [slides.md](slides.md)         | The Markdown version's slides. Needs a web server, as it is fetched       |

## The slides

1. **Title**: title, line, author, date, quote, footer with version and address
2. **About the author**: qualifications, languages and tools (not numbered)
3. **A content slide**, with a reference marker and a film quote, and under it **a picture-only slide** (a blank heading keeps its number)
4. **Sources**: where the slides, code and evidence are
5. **Questions?** with contact details, then **References** and **Media used** under it
6. **Exit**: the "That's all, folks!" end card

## To use it

1. Copy the folder, or make a new repository from it (on GitHub: Use this template, once this folder is a repository of its own).
2. Search for `[` in the files and replace each `[Placeholder]`.
3. Change the canonical address, the footer address, the date and the version.
4. Add slides by copying a `<section>` (HTML) or a block between `---` lines (Markdown).
5. Try it: `python tools/serve.py` from the repository's folder, then open <http://localhost:8008/docs/midnight-teal-reveal-js-template/>.

Citations: a link marker (`<a class="ref" href="#/References"><sup>n</sup></a>`) after the text it supports, with the matching `data-n` entry on References; a picture marker (`ref media`) in a caption, with its `data-m` entry on Media used. The rules for every deck: [slide-rules.md](../../slide-rules.md).

`src/css/midnight-teal.css` is copied from the Final Year Projects deck, so it also holds styles this template does not use (memes, video, icon lists). Delete what you don't need.
