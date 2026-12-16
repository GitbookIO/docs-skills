---
name: ai-readiness
description: "Check or fix documentation pages for AI readability, so AI assistants, Ask AI, RAG pipelines, and other LLM retrieval systems can retrieve, chunk, and quote them accurately. Use when a writer asks whether docs are AI-ready or LLM-ready, how pages will chunk for retrieval, or to audit or fix pages for AI assistants. Runs page checks on source Markdown, or on the Markdown a published site serves (description, opening, body content, values in images, alt text, link text, empty sections, tables, broken links, navigation listing), keeps a separate list of notes to read before calling them problems, and reports a pass or fail per page with the offending line. Works on docs from any platform."
---

# AI readability check

AI assistants answer questions from documentation by retrieving chunks of a page, not the whole page. A page is AI-readable when every chunk can stand on its own, the page says what it is about in the first lines, and the facts an agent needs are stated as plain, quotable text.

## What to check

Run the checks on the source Markdown when you have it. With only the URL of a published site, look for the source first: an "Edit this page" or "View source" link on a page often leads to a public repository. Source gives the most accurate results.

If there is no source, check what the site serves to agents:

- Look for `llms.txt` at the root of the site. It lists the pages, usually with a description for each.
- Try a page address with `.md` added. Many docs platforms serve clean Markdown this way.
- If the site serves no Markdown, read the HTML and say so in the report.

A redirect to a sign-in page, or a page that says "not found", means the file is not there, whatever the status code. Report it: an agent that asks for a missing page should get a 404, not a login page.

Say in the report which one you checked. Served Markdown and HTML show what an agent receives, but they cannot show the navigation file or hidden pages.

On a large site, check a sample: the most-visited pages plus a random set. Say how many pages you checked out of how many.

## Checks

Run each check against every page you are given. Report a pass or a fail with the line that fails. A fail on one of these can cost an agent an answer.

| Check | What passes | Why it matters |
|-------|-------------|----------------|
| Description | Frontmatter has a description that states what the page covers. An empty description, a placeholder such as "Mock page for...", or the title again with a few words added fails. Aim for 50 to 160 characters. | Search results and some retrieval systems use the description to summarize the page, and agents often choose which page to fetch from it. |
| Opening | The first block after the title is a paragraph that answers "what is this and who is it for" in two sentences or fewer. A page that opens with an image, a callout, or a heading fails. | The opening chunk is the one most often retrieved. |
| Body content | The page has body content. A page with only a title, or under about 30 words, fails unless it holds a code sample, a table, or generated content such as an API reference. | An agent that fetches a stub page gets nothing. |
| Values as text | Technical values (field names, paths, limits, defaults) appear in prose or tables as literal text, not only in images. | Images are invisible to most retrieval. |
| Alt text | Every image has alt text that says what the image shows. Decorative images are the only exception. | Alt text is the only part of an image most agents can read. |
| Link text | Link text names the destination. "See below", "here", or "learn more" fails. So does a pointer with no link at all, such as "see our page about DNS". | Agents cannot follow "below", and link text is how an agent decides what to fetch next. |
| Empty sections | No heading is immediately followed by another heading of the same or a higher level. A heading followed by a code block is not empty. | Empty sections produce empty chunks. |
| Complete tables | Data tables have a header row and no empty cells; a cell that would be empty says "None". Skip tables used for layout. | Agents read tables row by row and can drop rows with gaps. |
| Broken links | Relative links and image paths resolve to a file. | Agents follow links literally. |
| Listed in navigation | Every page is listed in the navigation file, and is not marked hidden, unlisted, or draft unless that is deliberate. | Unlisted pages may not be published or indexed. |

Notes on specific checks:

- **Opening and the description.** Some platforms print the description under the title in the Markdown they serve to agents. To find out, fetch one page with `.md` added and look at the first lines after the title. On those platforms, a page with a description passes "Opening" even when its body starts with an image or a callout.
- **Description in the index.** If the site has an `llms.txt`, read each page's entry there too. That line is what an agent sees before it fetches the page. An entry with no description, or with a fragment such as "Integration Guide", fails "Description".
- **Listed in navigation.** This applies when the navigation is defined in a file you can read, such as `SUMMARY.md`, `sidebars.js`, `docs.json`, or `mkdocs.yml`. The frontmatter field that hides a page differs by platform: `hidden`, `unlisted`, and `draft` are common. If the navigation is generated from the folder structure, or you cannot read it, mark the check N/A.
- **Description.** Most Markdown platforms read a `description` field from frontmatter. If the platform has no such field, mark the check N/A and say so. Do not add a field the platform ignores.
- **Description in HTML.** Many sites fill an empty description with the first words of the page. When you only have HTML, a description that repeats the opening text, or starts with a heading, counts as missing.
- **Broken links.** Resolve a link the way the platform does. Some platforms link to files (`setup.md`), others to URL paths (`setup/`). On a sample, a link to a page you did not fetch is unknown, not broken: test it against the sitemap or the live site, or report the check as not run.
- **Markdown only.** These checks read Markdown and MDX source. For docs written in another format, such as reStructuredText or AsciiDoc, apply the same ideas by reading; the syntax examples here will not match.
- **Example content passes.** A page that documents tables or headings may show an empty cell or a bare heading on purpose.
- **Images with a caption.** An image with empty alt text and a real caption still fails "Alt text", but fix images with neither first.

## Notes

These patterns are worth reading, but each one produces many false positives. List them apart from the checks. Report one as a problem only after you have read it in context.

| Note | When it is a real problem |
|------|---------------------------|
| Generic headings | A heading such as "Overview" or "Details" says nothing once cut from the page. Standard section names such as "FAQ", "Troubleshooting", and "Prerequisites" are fine. |
| Pronoun openers | A section whose first sentence opens with "It", "This", or "They", and whose noun is in an earlier section. "This page" and "This setting" are fine, because the noun is in the sentence. |
| Section length | Each section is between roughly 40 and 300 words. Very short sections lose context, and very long ones are more likely to be split mid-thought. Treat the range as a rough target. |
| Short or long description | Under 50 characters is fine when the description names what the page covers. Over 160 may be cut short in an index. |
| Generic title | A title such as "Overview" or "Configuration" alone gives keyword search nothing to match. |

## What to leave out

- Translated copies. Audit the source language.
- Changelogs and release notes. They are historical, and rewriting them changes the record.
- Pages generated from a specification, such as an API reference. Fix the specification, not the page.

## How to report

Produce one table per page with the check name, pass or fail, and the offending line for each fail. List notes after the table, and only the ones that are real problems after reading.

For more than about ten pages, lead with one table of how many pages fail each check, then the pages that most need work. Say which counts you sampled and which you read in full.

List the fixes in order of impact: Description, Body content, and Broken links first; then Opening, Alt text, Values as text, and Link text; then the rest. If asked to fix, apply only the failing items and leave passing text alone.

Do not rewrite voice. Do not add marketing language. Do not invent facts to fill a description or alt text; derive them from the page body, and view the image before you describe it.
