# Python Under the Hood

**See how Python really works, by running it.**

A free, interactive course on how Python works under the hood, from variables, scopes and closures to
iterators, generators, dictionaries, descriptors and metaclasses. Every code example runs real Python in your
browser. Nothing to install, no sign-up.

**Start learning: https://python-under-the-hood.vercel.app**

![A lesson page: an editable code cell has been run, and its output shows the contents of a closure's cells](docs/assets/screenshot.png)

## What's inside

- **329 lessons** in 4 parts and 47 sections, from the fundamentals to advanced object-oriented Python
- **3,000+ runnable code cells.** Edit any example and run it. Cells on a page share variables, like a notebook.
- **470+ quiz questions** with explanations
- **170+ auto-graded exercises.** Write code, press Check, and tests tell you what passes.
- **Progress tracking.** Completed lessons, quiz scores and exercise drafts are saved in your browser.
- **Light and dark mode**, and it works on phones

| Part | Topics |
|---|---|
| 1. Functional | Variables and memory, numeric types, function parameters, first-class functions, scopes, closures and decorators, tuples as data records, modules and packages |
| 2. Iteration, Generators | Sequences, iterables and iterators, generators, iteration tools, context managers, generator-based coroutines |
| 3. Hash Maps | Dictionaries and hashing, sets, serialization and deserialization, specialized dictionaries |
| 4. OOP | Classes, polymorphism and special methods, single inheritance, descriptors, enumerations, exceptions, metaprogramming |

Python runs through [Pyodide](https://pyodide.org) (CPython 3.13 compiled to WebAssembly), in a background
worker so the page never freezes. The site itself is fully static.

## Credits

The structure follows Dr. Fred Baptiste's
[*Python 3: Deep Dive*](https://www.udemy.com/course/python-3-deep-dive-part-1/) course series on Udemy and adapts code
from its [companion repository](https://github.com/fbaptiste/python-deepdive). The lesson text, quizzes
and exercises are original. If you enjoy this material, his courses go deeper still.

## Feedback

Found a mistake, or something that wasn't covered? [Open an issue](../../issues).

## Running it locally

Requires Node.js 20+.

| Command | What it does |
|---|---|
| `npm install` | install dependencies |
| `npm run dev` | dev server at http://localhost:4321 |
| `npm run build` | static build into `dist/` |
| `npm run test:content` | run every lesson cell and exercise in Pyodide (`-- --show`, `-- --quiz`, `-- <filter>`) |
| `npm run curriculum` | regenerate `src/data/curriculum.json` from `../python-deepdive` |

For GitHub Pages under a repo path: `SITE_BASE=/repo-name/ npm run build`.

Built with [Astro](https://astro.build), [Pyodide](https://pyodide.org) and
[CodeMirror](https://codemirror.net), and hosted on Vercel.

### Adding content

- Lesson: `src/content/lessons/part-N/section-NN/<lecture-slug>.md` (slug from `curriculum.json`).
  Frontmatter: `title`, `summary`, `minutes`. Use ` ```python run ` for interactive cells
  (cells share one namespace per page; add `fresh` for an isolated cell). Plain ` ```python ` is static.
  Callouts: `<div class="callout note|tip|modern">`. Takeaways: `<div class="takeaways">`.
- Section overview: `src/content/sections/part-N/section-NN.md` (frontmatter `summary`).
- Practice: `src/content/practice/part-N/section-NN.yaml` with `quiz` (q, code?, options, answer, explain)
  and `exercises` (id, title, prompt, starter, tests with `test_*` functions, solution, hints).

Lectures without a markdown file show as "soon" in the section list.

### Project docs

- `CLAUDE.md`: architecture, commands, rules and known limits
- `docs/AUTHORING.md`: how to write or extend a section
- `docs/ROADMAP.md`: open work (search, browser tests)

## License

[GPL-3.0-or-later](LICENSE), matching the python-deepdive repository it adapts code from.
