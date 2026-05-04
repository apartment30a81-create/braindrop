# BrainDrop — SPEC.md

## 1. Concept & Vision

**BrainDrop** — single-file offline-first second brain. Feels like a native app: instant, silent, zero network. Drop it on a USB, open in any browser, have your entire knowledge graph. No accounts, no sync, no servers — just you and your thoughts, connected.

The vibe: dark Obsidian meets minimalist Apple Notes. Focused, calm, powerful.

---

## 2. Design Language

### Aesthetic Direction
"Terminal meets editorial" — monospace source, beautiful rendered output. Dark by default, editorial serif for reading, technical sans for UI.

### Color Palette

**Dark Theme (default)**
- `--bg-primary`: #1a1a2e
- `--bg-secondary`: #16213e
- `--bg-editor`: #0f0f1a
- `--text-primary`: #e8e8e8
- `--text-muted`: #7a7a9a
- `--accent`: #7c3aed (violet)
- `--accent-hover`: #8b5cf6
- `--border`: #2a2a4a
- `--link`: #60a5fa
- `--tag-bg`: #2d1b69
- `--tag-text`: #c4b5fd
- `--graph-node`: #7c3aed
- `--graph-edge`: #4a4a6a

**Light Theme**
- `--bg-primary`: #faf9f7
- `--bg-secondary`: #f0eeeb
- `--bg-editor`: #ffffff
- `--text-primary`: #1a1a2e
- `--text-muted`: #6b6b8a
- `--accent`: #6d28d9
- `--border`: #d4d0c8

### Typography
- **UI / Editor**: `'JetBrains Mono', 'Fira Code', monospace` — 14px base
- **Preview headings**: `'Merriweather', Georgia, serif`
- **Preview body**: `'Inter', system-ui, sans-serif`
- **Code blocks**: `'JetBrains Mono'`, background #0f0f1a (dark) / #f0f0f5 (light)

### Spatial System
- Sidebar: 240px fixed
- Editor/preview split: 50/50, draggable divider
- Padding: 16px / 24px rhythm
- Border-radius: 6px for cards, 4px for inputs

### Motion Philosophy
- Transitions: 150ms ease for UI, 200ms for panel toggles
- No gratuitous animation — everything should feel instant
- Graph: physics-based spring, 0.3s settle

---

## 3. Layout & Structure

```
┌──────────────────────────────────────────────────────┐
│  Header: [☰] BrainDrop    [🔍] [🌙/☀️] [⚙]           │
├────────────┬─────────────────────────────────────────┤
│ Sidebar    │  Split View                             │
│ ─────────  │  ┌──────────────┬──────────────────┐   │
│ [🔍 Search]│  │  Markdown    │  Live Preview    │   │
│ ─────────  │  │  Editor      │  (rendered HTML) │   │
│ Notes      │  │              │                  │   │
│  • note1   │  │              │                  │   │
│  • note2   │  │              │                  │   │
│ ─────────  │  │              │                  │   │
│ Tags       │  │              │                  │   │
│  #work     │  └──────────────┴──────────────────┘   │
│  #idea     │                                         │
│ ─────────  │                                         │
│ [Graph]    │                                         │
│ [Import]   │                                         │
│ [Export]   │                                         │
└────────────┴─────────────────────────────────────────┘
```

### Responsive
- < 768px: sidebar hidden by default, toggle via hamburger
- < 768px: editor-only mode, preview hidden

---

## 4. Features & Interactions

### 4.1 Notes CRUD
- **Create**: Click "+" button or `Ctrl+N` → new untitled note
- **Edit**: Click note in sidebar → loads in editor instantly
- **Delete**: Right-click note → confirm dialog
- **Auto-save**: On every keystroke (debounced 300ms) to localStorage
- **Note format**: `{ id: uuid, title: string, content: markdown, tags: string[], created: ts, modified: ts }`

### 4.2 Split-View Editor
- Left: raw Markdown textarea, monospace, line wrap
- Right: rendered HTML, live update on input (debounced 150ms)
- Divider: draggable, double-click resets to 50/50
- Scroll sync: editor and preview scroll together (approximate)

### 4.3 WikiLinks
- Syntax: `[[Note Title]]` renders as internal link
- On click: if note exists → navigate to it; if not → create new note with that title
- Unlinked references shown in note footer as "Linked from: [[other]]"
- Regex: `/\[\[([^\]]+)\]\]/g`

### 4.4 Tags
- Syntax: `#tag-name` (no spaces, alphanumeric + hyphens)
- Auto-extracted on save, shown in Tags section of sidebar
- Click tag → filters notes list to only tagged notes
- Tag pills styled distinctly in both editor and preview

### 4.5 Full-Text Search (FlexSearch)
- Index rebuilt on every note change (incremental)
- Search modal: `Ctrl+P` or click search icon
- Shows title + content snippet + highlighted match
- Ranked by relevance

### 4.6 Graph View
- Modal overlay with canvas force-directed graph
- Nodes = notes (sized by connection count)
- Edges = wiki links between notes
- Click node → navigate to note
- Zoom/pan with mouse wheel/drag

### 4.7 Import/Export
- **Import**: Drag `.md` files onto the app window → parsed, added as notes
- **Export**: Click export → generates ZIP of all notes as `.md` files
- ZIP filename: `braindrop-export-YYYY-MM-DD.zip`

### 4.8 Themes
- Dark (default) / Light toggle in header
- Persisted to localStorage
- System preference detection on first load

### 4.9 Settings Panel
- Font size slider (12–20px)
- Toggle: sync scroll
- Export all data as JSON backup

---

## 5. Component Inventory

### Header Bar
- Logo + title left
- Search icon (opens modal) center-right
- Theme toggle (🌙/☀️) right
- Settings gear right
- States: default, search-open

### Sidebar
- Search input at top
- Notes list: title + preview snippet + modified date
- Tags section: collapsible, shows count per tag
- Bottom actions: Graph, Import, Export, New Note
- States: default, filtered-by-tag, hidden (mobile)

### Editor Pane
- Plain textarea, monospace
- Line numbers optional (CSS toggle)
- Placeholder: "Start writing... Use [[wikilinks]] and #tags"
- States: empty, editing, saving-indicator

### Preview Pane
- Rendered Markdown via marked.js
- WikiLinks rendered as clickable internal links
- Tags rendered as styled pills
- Code blocks with syntax highlighting (highlight.js)
- States: empty ("Nothing yet"), rendered

### Search Modal
- Overlay with backdrop blur
- Input at top, results below
- Keyboard nav (↑↓ to select, Enter to open, Esc to close)
- States: empty, results, no-results

### Graph Modal
- Full-screen overlay
- Canvas with D3 force simulation
- Legend: "nodes = notes, edges = wikilinks"
- Close button top-right
- States: loading, rendered, empty

### Settings Panel
- Slide-in from right
- Font size slider
- Scroll sync toggle
- Export JSON button
- Close on Esc or outside click

---

## 6. Technical Approach

### Stack
- **Single HTML file**: all CSS + JS inline
- **No build step**: runs directly in browser
- **CDN dependencies** (loaded from jsdelivr):
  - `marked.js` — Markdown parsing
  - `FlexSearch.js` — Full-text search
  - `highlight.js` — Code syntax highlighting
  - `d3.js` — Graph rendering

### Data Model
```javascript
// localStorage key: 'braindrop_notes'
{
  notes: [
    {
      id: "uuid-v4",
      title: "Note Title",
      content: "# Markdown content\n\nWith [[WikiLinks]] and #tags",
      tags: ["tag1", "tag2"],
      created: 1700000000000,
      modified: 1700000000000
    }
  ],
  settings: {
    theme: "dark",
    fontSize: 14,
    syncScroll: true
  },
  lastOpened: "note-id"
}
```

### Key Algorithms
- **WikiLink extraction**: `content.match(/\[\[([^\]]+)\]\]/g)` → map to note titles
- **Tag extraction**: `content.match(/#([a-zA-Z0-9-]+)/g)` → deduped set
- **FlexSearch index**: fielded index on title + content, incremental update
- **Graph layout**: D3 forceSimulation with link, charge, center forces
- **Markdown rendering**: `marked.parse()` with custom renderer for wikilinks/tags

### External Resource URLs
```
https://cdn.jsdelivr.net/npm/marked/marked.min.js
https://cdn.jsdelivr.net/npm/flexsearch@0.7.43/dist/flexsearch.bundle.min.js
https://cdn.jsdelivr.net/npm/highlight.js@11.9.0/lib/core.min.js
https://cdn.jsdelivr.net/npm/d3@7.8.5/dist/d3.min.js
```

### Browser APIs Used
- `localStorage` — persistence
- `File System Access API` — optional native file picker
- `Drag and Drop API` — file import
- `Canvas 2D` — graph rendering
- `window.matchMedia` — system theme detection
