---
name: html-plan
description: read this when creating an HTML plan or report and asked to upload it
---

Use `postplan` as follows:

```bash
bunx postplan upload [html-file-name.html]
```

It will return a url. Give it to the user.

## Basic guidelines

- Dark mode.
- Written in ASD-STE100 Simplified Technical English.
- `postplan` is only for uploading HTML files. Other file formats are prohibited.
- Create the HTML file in the current working directory (i.e. the project directory), under `.plans` (create it if it doesn't exist). Delete the file after uploading.

## Layout

The page is read like a book page, not scanned like a dashboard.
Never place two pieces of content side by side unless it's easy to consume (no left/right split panels, no sidebars, no floating boxes pinned to a corner).
Everything is one column, stacked in the order a reader needs it.
Nothing repeats. No footer that restates the mode, style, or rule source. Say each fact exactly once, where it's first relevant, and stop.

## No dashes as punctuation

Never use an em dash in the page. Not in headings, not in prose, not in table cells.
Rewrite the sentence instead. Use a period, a comma, a colon, or parentheses.
A hyphen inside a real compound word like "read-only" or "top-down" is fine.

## Tables

If you add tables make sure keep tables narrow. If two columns would only ever be read together as one thought (a location plus what's wrong with it, an item plus its status),
merge them into one column instead of splitting them. A reader should get the whole point of a row without moving their eyes back and forth between columns.

Bad (split into two columns that always get read together):
| Location | Issue |
| item A | problem with item A |

Good (merged into one line per row):
| Finding |
| item A: problem with item A, stated as one sentence |

Only split a table into more columns when each column is genuinely scanned on its own (a short tag like `Risk` or `Status` that a reader compares across many rows at a glance). Free-text explanation columns should stay merged.

## Trimming metadata

Only keep metadata that changes the reader's decision. Date and scope (what was audited) are enough.
