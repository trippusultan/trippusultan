# Abdul Taufeeq

I build self-hosted and offline software: a chat server you can run yourself, a bookmark library that searches the pages you've saved, and desktop tools for files you already have.

[Portfolio](https://trippusultan.github.io/) · [Repositories](https://github.com/trippusultan?tab=repositories) · [Upstream pull requests](https://github.com/search?q=is%3Apr+is%3Apublic+author%3Atrippusultan+-user%3Atrippusultan&type=pullrequests)

## Selected projects

| Project | What it does |
| :--- | :--- |
| **[Kith](https://github.com/trippusultan/kith)** | Group chat with channels, threads, and voice. One Node.js process, one SQLite file, zero npm dependencies. |
| **[Rytemarks](https://github.com/trippusultan/rytemarks)** | Save a page with a bookmarklet, then search its text alongside your tags and notes. |
| **[Aura](https://github.com/trippusultan/aura)** | Crop, resize, and adjust images offline. Built with Tauri, TypeScript, and Canvas 2D. |
| **[denPDF](https://github.com/trippusultan/denpdf)** | Split, merge, redact, or OCR PDFs locally. Every edit produces a new file and leaves the original intact. |

### Inside Rytemarks

[![Rytemarks in dark mode, with a tag sidebar and a grid of saved pages](https://raw.githubusercontent.com/trippusultan/rytemarks/c5c4366c9cf6239920f8eb8c6e30ad0cf980cb14/docs/screenshots/home-dark.png)](https://github.com/trippusultan/rytemarks)

Saved pages live in one SQLite file. FTS5 indexes the extracted page text, so you can find an article again by a sentence you remember. Browser bookmark exports can be imported, with folders carried over as tags.

<details>
<summary>See Aura’s editing workspace</summary>

![Aura with the image canvas in the center, transform controls on the right, and edit history below](https://raw.githubusercontent.com/trippusultan/aura/528e6469e908291a7126ffa4f033fdeed433cee3/docs/screenshot.png)

Aura keeps an edit history you can replay from the original image. The preview uses screen resolution for responsiveness, and the applied edit uses full resolution. [Windows release](https://github.com/trippusultan/aura/releases/latest)

</details>

## Open source

- **Boa** · Fixed `Map.groupBy` so its result works with ordinary Map methods. Added a regression test for the missing internal slot. [Merged PR #5732](https://github.com/boa-dev/boa/pull/5732)
- **Klicky** · Added `validate-pack` to check sound packs from the Windows command line without launching the app. [Merged PR #311](https://github.com/Muneer320/klicky/pull/311)
- **Academic Commercialization Agent** · Localized search preview errors and tested the failure messages in English and Simplified Chinese. [Merged PR #933](https://github.com/shuxiachai/academic-commercialization-agent/pull/933)

## Smaller tools

- **[Aria](https://github.com/trippusultan/aria)** pulls suggested action items out of meetings and email, with the source quote attached for review.
- **[Lovoice](https://github.com/trippusultan/lovoice)** puts clients, PDF invoices, and outstanding payments in one self-hosted app.
