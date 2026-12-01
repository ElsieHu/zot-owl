# zot-owl

[![Listed in the Zotero Chinese Community](https://zotero-chinese.com/badges/listed.svg)](https://zotero-chinese.com/plugins/)

[简体中文](README.md)

**Less friction when reading papers**

Reading a paper takes longer in a second language. Translation helps, but matching every line back to the original slows you down again. Working from page one takes hours, and jumping around loses the thread. A sentence you can't follow means switching to another app to ask about it. Finishing the paper still leaves you with notes that say little.

zot-owl handles these steps inside Zotero.

**Current version 1.2.3** · Installer `zot-owl_v123.xpi` · For Zotero 10.x

This release adds monolingual reading and formula rendering, a bibliographic header with adjustable side navigation, and fixes to highlight syncing and PDF jumps.

## What it solves

### 1. Translation and side-by-side reading take too long

zot-owl builds a bilingual page from MinerU parsing and the Translate for Zotero / Zotero PDF Translate plugin. MinerU is free, small on disk, keeps formulas and tables intact, and cuts the tokens used in later AI questions. The translation plugin can run on a free service.

The bilingual page opens with a bibliographic block listing the authors, affiliations, venue, volume, pages, and DOI, followed by an English-Chinese abstract and keywords.

![Bibliographic header and abstract on the bilingual page](screenshots/07-meta-cards.jpg)

*Publication details sit in their own block, with the abstract and keywords aligned in both languages.*

English and Chinese are aligned paragraph by paragraph. Hover over a sentence and its counterpart lights up in the other column. LaTeX formulas are typeset as math, inline and in display blocks. Code blocks keep their original form with a language label.

![Formula rendering](screenshots/08-formula.jpg)

*Inline and display formulas render on the bilingual page, while code blocks stay as written.*

Translations are cached by paragraph and reused on the next open.

Highlights and annotations stay in sync across the English text, the translation, and the original PDF. They are stored in the PDF.

![Highlighting text on the bilingual page](screenshots/03-highlight.jpg)

*Select text on the bilingual page to add a highlight. Positions match across the original and the translation.*

Chinese papers use **Monolingual reading**, which shows the original text alone while keeping the same header, outline, and formula rendering.

![Monolingual reading](screenshots/09-monolingual.jpg)

*Monolingual reading of a Chinese paper, with the bibliographic header and outline intact.*

### 2. Hard to follow

A mind map lays out the claim, sections, and key points. Each node jumps to its place in the PDF, so you can see the structure and find what matters.

![Overview: bilingual text on the left, zot-owl panel on the right](screenshots/01-overview.jpg)

*The English original and Chinese translation are aligned paragraph by paragraph. The zot-owl panel shows the mind map and the current tab.*

Select a sentence you don't follow and click **Ask AI**. The answer draws on the paper itself.

![Ask AI from a PDF selection](screenshots/02-coread.jpg)

*The question carries the quoted sentence and its page number. The answer stays in the same thread.*

### 3. Notes that don't stick

Write your notes in Markdown, then click **Check** to have the model review them against the full text.

![Notes and checks](screenshots/04-note-check.jpg)

*Your notes and the suggestions appear separately. Suggestions carry page numbers.*

One click writes the finished note into a Zotero child item.

![Note written into Zotero](screenshots/05-zotero-note.jpg)

*The resulting Zotero child note.*

## A reading path

`Pick a source → build the mind map → read bilingually and highlight → ask about a passage → write notes and check them`

**Map** shows the structure. **Co-read** answers questions against the source. **Notes** handles writing and export.

## Install

1. Download `zot-owl_v123.xpi`.
2. In Zotero, open **Settings → Add-ons → gear icon → Install Add-on From File…** and select the `.xpi`.
3. **Restart Zotero** to register the sidebar pane, settings page, and local endpoints.
4. Select an item and expand the **zot-owl** pane in the right sidebar.

## First-time setup

Open **Settings** in the panel to reach the **zot-owl** page in Zotero preferences.

![zot-owl settings page](screenshots/06-settings.png)

### Model (OpenAI-compatible, optional)

Powers the mind map, AI questions, and note checks. Leave it empty if you use none of these.

- `baseURL`: `https://api.deepseek.com` for DeepSeek, `http://127.0.0.1:11434/v1` for local Ollama. Follow the provider's docs for other services.
- `Model name`: for example `deepseek-v4-flash` or `qwen2.5:7b`.
- `API Key`: from your provider's console. Local models can leave this blank.
- Click **Save model config**, then **Test model**.

### MinerU (optional)

MinerU parsing keeps formulas, tables, and figure layout. It suits scans and densely formatted PDFs. Without it, layout can suffer and AI questions may use more tokens.

- Mode: cloud API (`mineru.net`) or a self-hosted `mineru-api`.
- Cloud mode takes an API Token. Model version: `vlm` (default, for formulas and figures) or `pipeline`.
- Click **Save MinerU config**, then **Test MinerU**.

### Translation plugin (optional)

The bilingual page uses **Translate for Zotero / Zotero PDF Translate** when installed. Translation can also run on the model configured above.

## Usage

### Pick a source and build the map

- Click **MinerU Parse** to start. You can cancel while it runs. Once a result exists, the button reads **Reparse**.
- Click **Switch ▾** to choose a source: the original PDF, a MinerU parse, or an existing cache. Then click **Apply selected source**.
- Click **Generate mind map** to get the claim, sections, and key points.
- Click **Pn** to jump to that PDF page and highlight the source sentence. Page numbers follow the PDF's physical order.
- Click **Regenerate** to try again, or **Go to co-read** to move on.

### Bilingual reading and highlights

On the **Map** tab, **Bilingual reading** creates a bilingual page and **Monolingual reading** creates an original-only page. Both open as HTML attachments in Zotero.

- The left column holds **TOC / Outline / Highlights**. Drag its edge to resize and use **◧ Sidebar** to hide or show it. Use the page dropdown to jump and `A-` / `A+` to change font size.
- Translations are cached by paragraph and reused on the next open.
- Select text in the English column to highlight and annotate it. The highlight is written back into the original PDF.
- After changing translation services, click **↻ Refresh translation** on the bilingual page to clear the cache and retranslate.

### Co-read questions

- Select a sentence in the paper, click **Ask AI** in the popup, type your question, and press Enter.
- The question and answer appear on the **Co-read** tab with the quoted sentence and page number. Click `[P n]` or a cited item to jump to that page and highlight it.
- Ask follow-ups on the **Co-read** tab. Past exchanges can be revisited or deleted.
- Click **Take notes** when you're done.

### Write and export notes

On the **Notes** tab, write Markdown in **My notes** (headings, lists, quotes, bold). Switch to **Preview** to see the result.

- **Save draft** keeps the current text.
- **Check** asks the model to review your note against the full text. Suggestions come with page numbers and source quotes, shown separately from your note.
- **Bear note / Append** sends the note to Bear, either as a new note or added to an existing one. macOS only.
- **Copy MD** copies a Markdown block with the item title and a Zotero link.
- **Write to Zotero note** creates a child note under the current item after a second click confirms.

## Requirements

- Zotero 10.x
- An OpenAI-compatible model endpoint, for the mind map and questions and optionally for checks and translation
- A MinerU cloud account or local `mineru-api`, for parsing (optional)
- Translate for Zotero, for translation (optional)
- Bear export on macOS; other systems use Copy MD or Write to Zotero note
