# Changelog

## 0.2.3

- When a request runs out of credits or hits the parallel limit, the error's description names the plan that lifts the limit and links to the page to upgrade.

## 0.2.2

- **Scroll to Bottom** under Options scrolls the page before it is read, for as long as scrolling loads more: the whole of a listing or a feed that loads as a visitor scrolls.

## 0.2.1

- **Scrape** takes **PDF** and **Extracted Data** among its operations, with the PDF Options, Fields and Instructions of Get PDF and Extract Data. The PDF goes to binary data, next to the screenshot when both are asked for.

## 0.2.0

- **Get PDF**: the whole rendered page as a PDF file, with options for the paper, orientation, margins, scale, backgrounds and stylesheet.
- **Extract Data**: data read off a page with AI, into the fields you define.
- **Detect Technologies**: what a site is built with, with versions. It is also an operation of **Scrape**.
- **Block Popups** under Options removes newsletter prompts, app-install banners and promotional popups before the page is read.
- Every output carries `finalUrl`: where the page ended up, after its redirects.
- **Get Metadata** returns the fixed shape of `/meta` — `authors`, `published_at`, `image`, `feeds` and the rest, every key always present — and costs 1 credit.

## 0.1.1

- Published from GitHub Actions with an npm provenance statement, so anyone can check the package was built from this repository.

## 0.1.0

- URLpipe node with the Page operations Get Markdown, Get Rendered HTML, Get Summary, Take Screenshot, Get Metadata, Get Keywords, Get Console Errors, Run Lighthouse Audit, Scrape and Get Result.
- URLpipe API credential, tested without spending credits.
- Waits for results that take longer than a minute, up to a configurable timeout; or returns the token at once and delivers the result to a webhook.
- Usable as a tool by the AI Agent node.
