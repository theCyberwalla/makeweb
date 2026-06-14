# Recommended Direction for Make Web

## Index Navigation Problem

The current generated `index.html` behaves like a long report. Documents are grouped by directory in one large table, and the left directory tree only scrolls the table to the matching section. This is acceptable for small collections, but it breaks down when the site contains many directories and documents.

The better model is a scoped document browser:

- Show root directories as cards on the default index view.
- Let users select a directory and see only documents in that directory and its subdirectories.
- Keep an expandable directory tree for orientation and fast navigation.
- Use breadcrumbs so users can move back up the hierarchy.
- Show child directories as cards and documents as compact rows.
- Make search context-aware: search within the current directory by default, with an option to search everything.

This gives users two clear paths:

- Browse from broad areas into narrower areas.
- Search directly when they know what they want.

## Recommended Index Layout

The default page should focus on top-level folders:

```text
Site Index
Search all documents...

Root Directories
[Projects       184 docs, 12 folders]
[People          42 docs,  4 folders]
[Reference       91 docs,  7 folders]
```

When a user opens a directory, the main pane should become scoped:

```text
Home / Projects / ClientA

ClientA
31 documents, 5 folders

Folders
[Discovery       8 docs]
[Architecture   6 docs]
[Meetings       12 docs]

Documents
Title                         Path                              Date
-----------------------------------------------------------------------
API Migration Notes           Projects/ClientA/API.md           2026-...
Roadmap                       Projects/ClientA/Roadmap.md       2026-...
```

Folders should be cards because they are navigational objects. Documents should stay as dense rows because users need to scan many titles quickly.

## Implementation Shape

The current script already collects most of the required data in `Build-MwSiteIndex`:

```powershell
title
source_rel_path
html_rel_path
directory
sort_date
```

Instead of generating one long table, `makeweb.ps1` should generate a small JSON data model into the index page:

```html
<script type="application/json" id="mw-index-data">
{
  "documents": [],
  "directories": []
}
</script>
```

The page JavaScript can then render the active view:

- root directory cards
- child folder cards
- scoped document rows
- breadcrumbs
- filtered search results

Directory selection should no longer jump to an anchor. It should call a function such as:

```javascript
setScope("Projects/ClientA")
```

The scoped document set would be:

```javascript
doc.directory === scope || doc.directory.startsWith(scope + "/")
```

## Markdown Link and Asset Problem

The larger architecture concern is that source Markdown files live in the original directory tree, while generated HTML files live under a separate `html/` tree.

Example source layout:

```text
Project/
  Document1.md
  Document2.md
  diagram.png
```

Current output layout:

```text
Project/
  Document1.md
  Document2.md
  diagram.png
html/
  Project/
    Document1.html
    Document2.html
```

In `Document1.md`, a natural Markdown link would be:

```markdown
[Document 2](Document2.md)
![Diagram](diagram.png)
```

But after conversion, `Document1.html` lives in `html/Project/`, so those links do not automatically point to the generated HTML page or the original image location.

This affects two separate cases:

- Markdown-to-Markdown document links should resolve to generated `.html` pages.
- Image and asset links should resolve to actual copied or referenced asset files.

## Option 1: Keep `html/` Output, Rewrite Links, Copy Assets

Keep generated pages under `html/`, but make the converter aware of relative links.

During Markdown conversion:

- Rewrite relative links ending in `.md` to their matching generated `.html` path.
- Rewrite extensionless document links when a matching `.md` source exists.
- Copy referenced image/assets into the matching location under `html/`.
- Rewrite image paths to point to the copied assets.

Example:

```markdown
[Document 2](Document2.md)
![Diagram](diagram.png)
```

Generated from `html/Project/Document1.html`:

```html
<a href="Document2.html">Document 2</a>
<img src="diagram.png" alt="Diagram">
```

Generated output:

```text
html/
  Project/
    Document1.html
    Document2.html
    diagram.png
```

Pros:

- Keeps generated site isolated under `html/`.
- Easy to publish or delete as a build artifact.
- Source tree remains clean.
- Natural relative Markdown links can work.

Cons:

- Requires a proper link resolver in the converter.
- Requires asset copying logic.
- Links to files outside the scanned tree need explicit rules.

This is the best near-term option.

## Option 2: Generate HTML Beside Markdown

Generate each `.html` file beside its source `.md` file.

Example:

```text
Project/
  Document1.md
  Document1.html
  Document2.md
  Document2.html
  diagram.png
```

Pros:

- Image paths work naturally.
- Relative folder structure is simple.
- Easy to understand while editing.

Cons:

- Pollutes the source tree with generated files.
- Makes cleanup harder.
- Increases risk of accidentally committing generated pages.
- The index and styles still need placement rules.

This option is simple, but it makes the workspace messier and weakens the clean source/build separation.

## Option 3: Mirror the Whole Source Tree into `html/`

Keep generated pages under `html/`, but mirror both converted documents and static assets into the same relative layout.

Example:

```text
html/
  Project/
    Document1.html
    Document2.html
    diagram.png
    attachment.pdf
```

This is similar to Option 1, but instead of copying only referenced assets, the build copies all non-Markdown files into the output tree.

Pros:

- Simple mental model: `html/` is a publishable mirror of the source tree.
- Images, PDFs, and attachments can be linked naturally.
- Avoids missing assets that are referenced indirectly.

Cons:

- Can copy unwanted files unless ignore rules are added.
- Output may become large.
- Needs exclusions for private, temporary, or source-only files.

This is a strong option if the site is intended to be a complete browsable export of a notes folder.

## Option 4: Use Root-Relative Site Links

Introduce a site-root convention, such as:

```markdown
[Document 2](/Project/Document2.md)
![Diagram](/Project/diagram.png)
```

Then rewrite site-root links during conversion:

```html
<a href="/Project/Document2.html">Document 2</a>
<img src="/Project/diagram.png" alt="Diagram">
```

Pros:

- Links are unambiguous.
- Works well for larger sites.
- Easier to validate.

Cons:

- Requires authors to use a custom convention.
- Less natural when editing Markdown locally.
- Local Markdown preview may not resolve links the same way.

This is useful as an advanced supported convention, but it should not be the only option.

## Option 5: Add a Manifest and Link Validation Pass

Regardless of output layout, maintain a build manifest:

```text
source path -> output path
asset path  -> output path
```

Then run every Markdown link through a resolver:

1. Is it external? Leave it alone.
2. Is it an anchor link? Leave it or validate it.
3. Is it a relative `.md` link? Convert it to the matching `.html`.
4. Is it a relative image or asset? Copy or map it to output.
5. Is it missing? Emit a build warning.

Pros:

- Makes behavior predictable.
- Enables broken-link reporting.
- Supports future features such as backlinks or document graph views.

Cons:

- More implementation work.
- Requires careful path normalization across Windows, macOS, and Linux.

This should be part of the long-term architecture.

## Recommendation

Use a hybrid of Option 1, Option 3, and Option 5.

Decision update: implement Option 1 first. Keep generated pages under `html/`, rewrite local Markdown/document links during conversion, and copy referenced local assets into the matching location under `html/`.

Recommended architecture:

1. Keep generated site output under `html/`.
2. Mirror the source directory structure inside `html/`.
3. Convert `.md` files to `.html` in the mirrored location.
4. Copy static assets into the mirrored location.
5. Rewrite relative Markdown links to point to generated `.html` files.
6. Rewrite or preserve relative asset links so they point to copied assets.
7. Add build warnings for missing local links and missing assets.
8. Generate a manifest that powers both link resolution and the index browser.

Example:

Source:

```text
Project/
  Document1.md
  Document2.md
  diagram.png
```

Markdown:

```markdown
[Document 2](Document2.md)
![Diagram](diagram.png)
```

Output:

```text
html/
  Project/
    Document1.html
    Document2.html
    diagram.png
```

Generated HTML inside `Document1.html`:

```html
<a href="Document2.html">Document 2</a>
<img src="diagram.png" alt="Diagram">
```

This preserves the clean source/build split while allowing authors to write normal, local Markdown links.

## Suggested Implementation Phases

### Phase 1: Link Resolver

- Add source-path context to Markdown conversion.
- Rewrite local `.md` links to `.html`.
- Leave external links unchanged.
- Warn when a linked local Markdown file does not exist.

### Phase 2: Asset Handling

- Copy referenced image files into `html/` next to the converted page.
- Support common image extensions first: `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.svg`.
- Warn for missing image files.

### Phase 3: Full Static Asset Mirror

- Copy all non-Markdown files into the mirrored `html/` tree.
- Add ignore rules for generated output, temp files, hidden folders, and configurable exclusions.

### Phase 4: Browser-Style Index

- Emit a JSON manifest into `index.html`.
- Render root cards, breadcrumbs, child folder cards, and scoped document rows.
- Make directory selection filter the main pane instead of scrolling a long table.

## Final Position

The best long-term version of Make Web is not just a Markdown-to-HTML converter. It should behave like a small static documentation site generator:

- source Markdown stays clean
- generated site stays isolated
- links work the way authors naturally write them
- assets are copied predictably
- the index behaves like a document browser instead of a long table
