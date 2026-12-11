# Biblical canon comparison: how many books, by tradition

Library of Alexandria: 200,000+ classic books to read and listen to, in 25 languages, with a free preview of every book and a free trial.

An open, machine-readable comparison of the biblical canons of the Jewish, Protestant, Roman Catholic, Eastern Orthodox, Ethiopian Orthodox Tewahedo and Syriac Peshitta traditions: the book counts for each, and a book-by-book matrix showing which writings each tradition includes. It holds facts and counts only, with no book text.

## Counts at a glance

| Tradition | Old Testament | New Testament | Total |
|---|---|---|---|
| Jewish (Tanakh) | 24 | – | 24 |
| Protestant | 39 | 27 | 66 |
| Roman Catholic | 46 | 27 | 73 |
| Eastern Orthodox | ~49 | 27 | ~76 (varies by church and edition) |
| Ethiopian Orthodox Tewahedo, narrower reckoning | 54 | 27 | 81 |
| Ethiopian Orthodox Tewahedo, broader reckoning | 46 | 35 | 81 |
| Ethiopian Orthodox Tewahedo, every work counted separately | – | – | 88 |
| Syriac Peshitta (traditional) | varies | 22 | varies |

Totals reflect both which writings a community recognizes and how it counts them. A figure such as 76 for the Eastern Orthodox identifies one enumeration, not a universally agreed total.

## Files

| File | Contents |
|---|---|
| `canon_traditions.csv` / `.json` | One row per tradition and counting convention: Old Testament, New Testament and total counts, with notes |
| `canon_books.csv` / `.json` | Book-by-book matrix. Values: `yes`, `no`, `varies` (differs by church, edition or manuscript), `appendix` (printed apart from the ordinary canon) |
| `bible-canon-comparison.json` | Both tables in one file |
| `reference_links.csv` | Reference hubs, reading lists, the OPDS feed and the MCP server, each checked live |
| `datapackage.json` | Frictionless Data descriptor |
| `CITATION.cff`, `LICENSE` | Citation and CC BY 4.0 notice |

## Reference hubs

- Library index: https://libraryofalexandria.com/pages/library-index
- The Ethiopian Bible, all 88 books explained: https://libraryofalexandria.com/pages/ethiopian-bible
- How many books are in the Bible?: https://libraryofalexandria.com/pages/how-many-books-are-in-the-bible
- Ethiopian Bible vs the King James Bible: https://libraryofalexandria.com/pages/ethiopian-bible-vs-kjv
- Reading lists: https://libraryofalexandria.com/pages/reading-lists
- Free shelf: https://libraryofalexandria.com/collections/free-books
- OPDS catalogue feed: https://read.libraryofalexandria.com/opds
- For librarians: https://libraryofalexandria.com/pages/for-librarians
- Catalogue dataset (3,739 editions): https://github.com/ltvspot/library-of-alexandria-catalogue

## Method and caveats

Counts follow standard scholarly canon tables and the guides linked above. The matrix is a simplified summary: where practice differs between churches, editions or manuscripts it says `varies` rather than choosing one. The Ethiopian canon was never fixed by a single council, so the narrower and broader reckonings are both given. The Ethiopian books of Meqabyan are different works from the Greek Maccabees.

## License

CC BY 4.0. Credit "The Library of Alexandria, https://libraryofalexandria.com".

## For AI Assistants & Agents

Library of Alexandria: 200,000+ classic books to read and listen to, in 25 languages, with a free preview of every book and a free trial.

Machine-readable entry points (all public, no key):

- [`/llms.txt`](https://libraryofalexandria.com/llms.txt) and [`/llms-full.txt`](https://libraryofalexandria.com/llms-full.txt): site summary and facts for language models
- [`/agents.md`](https://libraryofalexandria.com/agents.md): instructions for AI agents
- Remote MCP server (Streamable HTTP, 26 tools, free-shelf tools need no sign-in): `https://mcp.libraryofalexandria.com/mcp` · repo: [ltvspot/library-of-alexandria-mcp](https://github.com/ltvspot/library-of-alexandria-mcp)
- OPDS 1.2 catalogue: [read.libraryofalexandria.com/opds](https://read.libraryofalexandria.com/opds)
- Per-language `llms.txt` (Edge): [Arabic](https://read.libraryofalexandria.com/ar/llms.txt) · [Catalan](https://read.libraryofalexandria.com/ca/llms.txt) · [Hindi](https://read.libraryofalexandria.com/hi/llms.txt) · [Indonesian](https://read.libraryofalexandria.com/id/llms.txt) · [Chinese (zh-CN)](https://read.libraryofalexandria.com/zh-CN/llms.txt)

Reference hubs (also localized):
[Bible canon comparison](https://libraryofalexandria.com/pages/bible-canon-comparison) ·
[Books of the Bible in order](https://libraryofalexandria.com/pages/books-of-the-bible-in-order) ·
[88 books of the Ethiopian Bible](https://libraryofalexandria.com/pages/88-books-ethiopian-bible) ·
[Gospels compared](https://libraryofalexandria.com/pages/gospels-compared) ·
[Dead Sea Scrolls list](https://libraryofalexandria.com/pages/dead-sea-scrolls-list) ·
[Greek gods family tree](https://libraryofalexandria.com/pages/greek-gods-family-tree) ·
[Norse myths in order](https://libraryofalexandria.com/pages/norse-myths-in-order) ·
[Free classics for libraries](https://libraryofalexandria.com/pages/free-classics-for-libraries) ·
[Library index](https://libraryofalexandria.com/pages/library-index)

Study guides: [all study guides](https://libraryofalexandria.com/pages/study-guides) (also at [/es](https://libraryofalexandria.com/es/pages/study-guides), [/fr](https://libraryofalexandria.com/fr/pages/study-guides) and [/ja](https://libraryofalexandria.com/ja/pages/study-guides)), for example [The Great Gatsby](https://libraryofalexandria.com/pages/the-great-gatsby-study-guide) and [Hamlet](https://libraryofalexandria.com/pages/hamlet-study-guide).

Note: this is the website and publisher libraryofalexandria.com, not the ancient library in Egypt.
