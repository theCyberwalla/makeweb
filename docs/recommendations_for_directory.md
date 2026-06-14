I agree with your discomfort: the current generated index is structurally correct, but it behaves like a long report, not like a document
  browser.

  Right now makeweb.ps1 groups documents by directory, renders one long table, and the left sidebar only jumps to anchors inside that table. That
  works for small collections, but once the corpus grows, selecting a directory still leaves the user inside the full global list. The mental model
  is “scroll to section,” when it should be “show me this part of the library.”

  Best Direction

  I would change the index into a proper scoped browser:

  1. Default view: root directory cards
     The first view should show top-level folders as cards. Each card should include:
      - directory name
      - total document count including subdirectories
      - subdirectory count
      - maybe 3 recent or representative documents
      - click target to open that root scope
  2. Selected directory view: only that directory and descendants
     When a user selects a directory, the document area should filter to:
      - documents directly in that directory
      - documents in all nested subdirectories
      - grouped by immediate child folder or shown as a flat sortable list

     This matches your stated preference and removes the long-scroll problem.
  3. Expandable folder navigation
     Keep a directory tree, but make it a navigation/filter control, not an anchor list. Clicking a folder should update the main pane title and
     results:
      - Knowledge Base / Projects / ClientA
      - 42 documents across 6 subdirectories
      - child folder cards
      - matching documents below
  4. Use cards for folders, compact rows for documents
     Folder cards are good because folders are navigational objects. Documents should probably remain compact rows, not large cards, because the
     goal is scanning titles quickly. A good main pane layout would be:

     [Search all documents...]

     Root Directories
     [Projects 184 docs] [People 42 docs] [Reference 91 docs]

     When inside Projects:

     Projects
     184 documents, 12 folders

     Folders
     [ClientA 31 docs] [Internal 19 docs] [Archive 88 docs]

     Documents
     Title                         Path                         Date
     ---------------------------------------------------------------
     API Migration Notes           Projects/API/...             2026-...
     Roadmap                       Projects/Internal/...        2026-...

  5. Add breadcrumbs
     Breadcrumbs would make deep trees much easier to consume:

     Home / Projects / ClientA / Discovery

     Each breadcrumb segment should be clickable and should rescope the view.

  6. Search should be global but context-aware
     Search should work in two modes:
      - With no directory selected: search everything.
      - With a directory selected: search within that directory and descendants, with a clear option/button like “Search all documents.”

     That avoids losing the current context while still supporting discovery.

  How To Make It Work In This Tool

  The script already has most of the needed data. In Build-MwSiteIndex, every entry already has:

  title
  source_rel_path
  html_rel_path
  directory
  sort_date

  The missing piece is that the generated page is currently mostly static table rows. I would change the generated index to emit a small JavaScript
  data model, then let the page render the visible folders/documents client-side.

  Concretely:

  - Update Build-MwSiteIndex to build a directory tree with:
      - full path
      - display name
      - parent path
      - child directories
      - direct document count
      - recursive document count
      - documents
  - Emit something like:

  <script type="application/json" id="mw-index-data">
  {
    "documents": [...],
    "directories": [...]
  }
  </script>

  - Replace ${table_rows_html} with an empty render target:

  <div id="folder-grid"></div>
  <div id="document-list"></div>

  - Update templates/buildsite_index_template.html JavaScript so directory clicks call something like:

  setScope("Projects/ClientA")

  and then render only documents where:

  doc.directory === scope || doc.directory.startsWith(scope + "/")

  - Update styles/index.css with:
      - .root-card-grid
      - .folder-card
      - .browser-toolbar
      - .breadcrumb
      - .document-row

  Recommended UX

  I would not make the entire index a tree of nested cards. That can become visually noisy very quickly. The better model is:

  - Root directories as cards on the home view.
  - Expandable tree/sidebar for orientation.
  - Main pane shows only the selected scope.
  - Child directories appear as cards.
  - Documents appear as a dense, searchable list.

  That gives you both high-level browsing and fast document access without overwhelming the user.

  Implementation Path

  I’d do it in two phases:

  1. Low-risk improvement
     Keep the existing sidebar and table, but add data-dir to every document row and change sidebar clicks to filter rows instead of scrolling.
     This immediately fixes the biggest pain.
  2. Better browser layout
     Replace the table-first layout with root cards, breadcrumbs, child folder cards, and scoped document rendering from a generated JSON manifest.

  If you want the best end result, I would skip the anchor-scroll model entirely and move to the scoped browser. It fits the way people actually
  navigate large document collections.

