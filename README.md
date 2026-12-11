# Redraft

**Your own writing desk.** Paraphrase in a dozen styles (including Middle English from the 1300s and Victorian), fix grammar, summarise, make citations, check your writing against your sources, and draft longer pieces in Flow, all in one page.

**[⬇ Download Redraft](https://github.com/Sisyphus22/redraft/releases/latest/download/Redraft.html)**

Redraft is a single HTML file, [`index.html`](index.html), built to run as a [Claude](https://claude.ai) artifact. Claude does the writing; the page does the rest.

## Tools

| Tool | What it does |
|---|---|
| **Paraphrase** | Rewords text in a chosen style: Standard, Academic, Formal, Simple, Shorter, Longer, **Middle Ages (1300s)**, **Shakespearean**, **Year 3000**, Victorian, Aristocratic, Gentlemanly, Witty, Sarcastic. New words are highlighted. An **X post** switch keeps the result under 280 characters. |
| **Grammar** | Fixes spelling, grammar and punctuation, and explains each fix. |
| **Summarise** | Key points, a paragraph, one sentence or study notes. |
| **Cite** | Chicago 18th (notes and bibliography or author-date), APA 7th, Harvard and MLA 9th. Never invents missing details; lists them instead. |
| **Plagiarism check** | Highlights phrases copied word for word from sources you paste in, and flags close paraphrasing and missing citations. It does not search the internet. |
| **Natural voice** | Rewrites stiff text so it reads like a person wrote it, optionally in the style of a sample of your own writing. |
| **AI-style check** | Points out patterns common in AI-written text. Its score is an opinion, never proof. |
| **Translate** | Into other languages. |
| **Image maker** | Vector illustrations, icons, diagrams and posters, saved as PNG. |
| **Flow** | A writing space with saved projects, Smart start (outline or first draft from a topic), an assistant panel, backups and Save as .txt. |

Spelling follows Australian, British or American English.

## Use it yourself

The writing tools call Claude through the artifact runtime (`claude.use("sample")`), so they only work when the page runs as a Claude artifact:

1. [Download Redraft.html](https://github.com/Sisyphus22/redraft/releases/latest/download/Redraft.html).
2. In [Claude](https://claude.ai), attach the file and ask Claude to publish it as an artifact for you, keeping its capabilities: `sample`, `db`, `user` and `downloads`.
3. Open your new artifact and start writing.

Each button press uses your own Claude usage. Opened as a plain file in a browser, the page loads, but the AI tools say they need claude.ai.

## A word on study

Please use Redraft to improve your own writing, not to pass off AI writing as yours in assessments. Check your institution's academic integrity rules, and always check citations against your unit's referencing guide.

## Licence

[MIT](LICENSE). Have fun with it.
