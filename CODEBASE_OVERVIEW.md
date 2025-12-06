# Todo Tree Codebase Overview

## Project Description

**Todo Tree** is a VS Code extension that searches your workspace for comment tags like `TODO`, `FIXME`, `BUG`, etc., and displays them in a tree view in the activity bar. It uses [ripgrep](https://github.com/BurntSushi/ripgrep) for fast file searching and provides highlighting of found TODOs in open files.

---

## Project Structure

```
todo-tree/
├── src/                          # Main source code
│   ├── extension.js              # Extension entry point & orchestration
│   ├── tree.js                   # Tree view data provider
│   ├── ripgrep.js                # Ripgrep search wrapper
│   ├── searchResults.js          # Search results storage
│   ├── highlights.js             # Editor highlighting logic
│   ├── config.js                 # Configuration management
│   ├── utils.js                  # Utility functions
│   ├── attributes.js             # Tag attribute resolution
│   ├── icons.js                  # Icon generation & management
│   ├── colours.js                # Colour validation
│   ├── colourNames.js            # HTML/CSS colour name list
│   ├── themeColourNames.js       # VS Code theme colour names
│   ├── codiconNames.js           # VS Code codicon names
│   └── productIconNames.js       # VS Code product icon names
├── resources/                    # Static assets (icons, images)
├── test/                         # Test files
├── package.json                  # Extension manifest & configuration schema
├── package.nls.json              # Localization strings (English)
├── package.nls.zh-cn.json        # Localization strings (Chinese)
└── webpack.config.js             # Webpack bundling configuration
```

---

## Architecture Overview

### Core Modules

| Module | Purpose |
|--------|---------|
| `extension.js` | Main entry point, orchestrates all components, registers commands and event handlers |
| `tree.js` | Implements `TreeDataProvider` for the sidebar tree view |
| `ripgrep.js` | Wrapper around ripgrep binary for file searching |
| `searchResults.js` | In-memory storage for search results |
| `highlights.js` | Applies text decorations to highlight TODOs in editor |
| `config.js` | Centralized configuration access |
| `utils.js` | Regex building, glob matching, colour utilities |
| `attributes.js` | Resolves highlight attributes per tag |
| `icons.js` | Generates and caches SVG icons for tree items |

---

## Data Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              EXTENSION ACTIVATION                            │
│                               (extension.js)                                 │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              INITIALIZATION                                  │
│  1. Initialize config, highlights, utils, attributes modules                 │
│  2. Create TreeNodeProvider (tree.js)                                        │
│  3. Create TreeView and register with VS Code                                │
│  4. Register commands and event listeners                                    │
│  5. Trigger initial scan (rebuild)                                           │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              SEARCH FLOW                                     │
│                                                                              │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐                   │
│  │   rebuild()  │───▶│   search()   │───▶│  ripgrep.js  │                   │
│  │              │    │              │    │              │                   │
│  │ - Clear tree │    │ - Build opts │    │ - Spawn rg   │                   │
│  │ - Get roots  │    │ - Call rg    │    │ - Parse out  │                   │
│  │ - Iterate    │    │ - Collect    │    │ - Format     │                   │
│  └──────────────┘    └──────────────┘    └──────────────┘                   │
│         │                                       │                            │
│         │                                       ▼                            │
│         │            ┌──────────────────────────────────────┐               │
│         │            │         searchResults.js             │               │
│         │            │  - Store matches in memory           │               │
│         │            │  - Filter by globs                   │               │
│         │            │  - Track added state                 │               │
│         │            └──────────────────────────────────────┘               │
│         │                                       │                            │
│         ▼                                       ▼                            │
│  ┌──────────────────────────────────────────────────────────┐               │
│  │                   addResultsToTree()                      │               │
│  │   searchResults.addToTree(provider) → provider.add()      │               │
│  └──────────────────────────────────────────────────────────┘               │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           TREE CONSTRUCTION                                  │
│                              (tree.js)                                       │
│                                                                              │
│  provider.add(result) builds tree structure based on view settings:          │
│                                                                              │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐              │
│  │   Tree View     │  │   Flat View     │  │  Tags Only      │              │
│  │                 │  │                 │  │                 │              │
│  │ workspace/      │  │ file1.js (dir)  │  │ TODO            │              │
│  │ └─ folder/      │  │ file2.js (dir)  │  │ └─ item 1       │              │
│  │    └─ file.js   │  │ file3.js (dir)  │  │ └─ item 2       │              │
│  │       └─ TODO   │  │                 │  │ FIXME           │              │
│  └─────────────────┘  └─────────────────┘  │ └─ item 3       │              │
│                                            └─────────────────┘              │
│                                                                              │
│  Node Types:                                                                 │
│  - PATH: folder/file nodes (type="path")                                     │
│  - TODO: actual todo items (type="todo")                                     │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           TREE RENDERING                                     │
│                                                                              │
│  TreeNodeProvider implements TreeDataProvider interface:                     │
│  - getChildren(node) → returns child nodes                                   │
│  - getTreeItem(node) → returns TreeItem with label, icon, command           │
│                                                                              │
│  Icons resolved via icons.js:                                                │
│  - Octicons (GitHub icons)                                                   │
│  - Codicons (VS Code icons)                                                  │
│  - Custom SVGs generated and cached                                          │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         EDITOR HIGHLIGHTING                                  │
│                           (highlights.js)                                    │
│                                                                              │
│  Triggered on:                                                               │
│  - Document change                                                           │
│  - Editor switch                                                             │
│  - Configuration change                                                      │
│                                                                              │
│  Process:                                                                    │
│  1. Get document text                                                        │
│  2. Execute regex to find all matches                                        │
│  3. For each match:                                                          │
│     - Extract tag                                                            │
│     - Resolve highlight attributes (foreground, background, etc.)            │
│     - Create TextEditorDecorationType                                        │
│  4. Apply decorations to editor                                              │
│                                                                              │
│  Highlight Types:                                                            │
│  - tag: just the tag text                                                    │
│  - text: tag + text after                                                    │
│  - line/whole-line: entire line                                              │
│  - tag-and-comment: comment chars + tag                                      │
│  - capture-groups: specific regex groups                                     │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Key Components Deep Dive

### 1. Extension Entry Point (`extension.js`)

The main orchestrator that:
- Initializes all modules
- Creates the `TreeNodeProvider`
- Registers 40+ commands (refresh, filter, expand, collapse, etc.)
- Sets up event listeners for:
  - File changes (`onDidChangeTextDocument`)
  - Editor changes (`onDidChangeActiveTextEditor`)
  - Configuration changes (`onDidChangeConfiguration`)
  - Workspace changes (`onDidChangeWorkspaceFolders`)
- Manages status bar indicator
- Handles periodic Git refresh and auto-refresh timers

### 2. Tree Provider (`tree.js`)

Implements VS Code's `TreeDataProvider` interface:
- **Node Types**: `PATH` (folders/files) and `TODO` (actual items)
- **View Modes**: Tree, Flat, Tags-Only
- **Grouping**: By tag, by sub-tag, or none
- **Sorting**: By filename/line or alphabetically
- **Filtering**: Text filter on TODO labels
- **Compact Folders**: Respects VS Code's compact folder setting

### 3. Ripgrep Integration (`ripgrep.js`)

Modified version of `ripgrep-js`:
- Locates ripgrep binary from VS Code installation
- Builds command with regex, globs, and options
- Supports multiline matching
- Parses output in format: `{file}:{line}:{column}:{match}`
- Returns `Match` objects with file path, line, column, and matched text

### 4. Search Results (`searchResults.js`)

Simple in-memory store:
- `add(result)`: Store a match
- `remove(uri)`: Remove matches for a file
- `addToTree(tree)`: Push results to tree provider
- `filter(fn)`: Apply glob filtering
- Tracks `added` state to avoid duplicates

### 5. Highlighting (`highlights.js`)

Creates editor decorations:
- Resolves colours (named, hex, RGB, theme colours)
- Creates `TextEditorDecorationType` per tag
- Supports gutter icons and ruler markers
- Handles opacity and colour mixing
- Caches decorations per editor

### 6. Configuration (`config.js`)

Centralized access to all settings:
- General: tags, schemes, status bar, debug
- Filtering: globs, workspaces, scan mode
- Highlights: default/custom highlights, colour scheme
- Tree: view style, sorting, badges
- Regex: pattern, case sensitivity, multiline
- Ripgrep: path, args, buffer size

---

## Scan Modes

| Mode | Description |
|------|-------------|
| `workspace` | Scan workspace + open files (default) |
| `workspace only` | Scan workspace only |
| `open files` | Scan only open files |
| `current file` | Scan only the active file |

---

## Scan Modes Deep Dive: Ripgrep vs In-Memory Search

A critical insight into how Todo Tree works is that **ripgrep is NOT always used**. The extension uses two completely different search strategies depending on the scan mode:

| Scan Mode | Ripgrep (Disk) | In-Memory Regex | Source |
|-----------|----------------|-----------------|--------|
| `workspace` | ✅ Yes | ✅ Yes | Files on disk + open document buffers |
| `workspace only` | ✅ Yes | ❌ No | Files on disk only |
| `open files` | ❌ No | ✅ Yes | Open document buffers only |
| `current file` | ❌ No | ✅ Yes | Active editor buffer only |

### Why Two Search Strategies?

1. **Ripgrep** (`ripgrep.js`): Fast file system search using the `rg` binary. Searches files on disk. Used for workspace scanning.

2. **In-Memory Regex** (`refreshFile()`): JavaScript regex executed against `document.getText()`. Searches the VS Code document buffer. Used for open files.

The in-memory approach is necessary because:
- Open files may have unsaved changes not yet on disk
- It provides real-time updates as you type
- Files opened from remote sources may not be on the local filesystem

---

### The `rebuild()` Flow

```
rebuild()
    │
    ├─► searchList = getRootFolders()     // Custom root folder if configured
    │
    ├─► searchWorkspaces(searchList)       // Add workspace folders based on scan mode
    │   │
    │   └─► if (scanMode === 'workspace' || scanMode === 'workspace only')
    │           searchList.push(workspaceFolders...)
    │       else
    │           // searchList stays empty - no ripgrep needed
    │
    ├─► iterateSearchList()                // Run ripgrep for each path
    │   │
    │   └─► if (searchList.length > 0)
    │           for each path: search(getOptions(path))  // ← RIPGREP
    │       else
    │           // Skip ripgrep entirely
    │
    └─► refreshOpenFiles()                 // Scan open document buffers
        │
        └─► if (scanMode !== 'workspace only')
                for each openDocument: refreshFile(document)  // ← IN-MEMORY
```

---

### How `searchWorkspaces()` Controls Ripgrep Usage

```javascript
// extension.js lines 451-469
function searchWorkspaces( searchList )
{
    var scanMode = config.scanMode();
    
    // ONLY add workspace folders for these two modes
    if( scanMode === SCAN_MODE_WORKSPACE_AND_OPEN_FILES || 
        scanMode === SCAN_MODE_WORKSPACE_ONLY )
    {
        vscode.workspace.workspaceFolders.map( function( folder )
        {
            searchList.push( folder.uri.fsPath );
        } );
    }
    // For 'open files' and 'current file' modes, searchList stays empty
    // This means iterateSearchList() won't call ripgrep at all
}
```

---

### How Ripgrep is Called (Workspace Scanning)

When `searchList` has entries, `iterateSearchList()` calls `search()` for each path:

```javascript
// extension.js lines 323-351
function search( options )
{
    // Calls the ripgrep wrapper
    return ripgrep.search( "/", options ).then( matches => {
        matches.forEach( match => {
            match.uri = vscode.Uri.file( match.fsPath );
            searchResults.add( match );  // Store results
        } );
    } );
}
```

The `getOptions()` function builds the ripgrep command options:

```javascript
// extension.js lines 392-449
function getOptions( filename )
{
    var options = {
        regex: utils.getRegexSource(),      // The TODO regex pattern
        rgPath: config.ripgrepPath(),       // Path to rg binary
        globs: buildGlobsForRipgrep(...),   // Include/exclude patterns
        filename: filename,                  // Directory/file to search
        additional: '--max-columns=1000 --no-config',
        multiline: hasNewlineInRegex || config.enableMultiLine
    };
    
    if( config.includeHiddenFiles )  options.additional += ' --hidden ';
    if( !config.regexCaseSensitive ) options.additional += ' -i ';
    
    return options;
}
```

The actual ripgrep command executed looks like:
```bash
rg --no-messages --vimgrep -H --column --line-number --color never \
   --max-columns=1000 --no-config \
   -e "(//|#|<!--|;|/\\*|^)\\s*(TODO|FIXME|BUG)" \
   -g "!**/node_modules/*/**" \
   /path/to/workspace
```

---

### How In-Memory Search Works (Open Files)

When scanning open files, `refreshFile()` uses JavaScript regex directly:

```javascript
// extension.js lines 777-861
function refreshFile( document )
{
    searchResults.remove( document.uri );  // Clear old results for this file
    
    // Get the document text from VS Code's buffer (may have unsaved changes)
    var text = document.getText();
    
    // Build regex from same pattern used by ripgrep
    var regex = utils.getRegexForEditorSearch( true );  // global flag
    
    var match;
    while( ( match = regex.exec( text ) ) !== null )
    {
        var result = {
            uri: document.uri,
            line: position.line + 1,
            column: position.character + 1,
            match: lineText
        };
        
        searchResults.add( result );
    }
    
    addResultsToTree();
}
```

The regex is built from the same configuration:
```javascript
// utils.js
function getRegexForEditorSearch( global )
{
    var flags = 'm';
    if( global ) flags += 'g';
    if( !caseSensitive ) flags += 'i';
    if( multiLine ) flags += 's';
    
    // Same pattern as ripgrep: "(//|#|<!--|;|/\\*)\\s*(TODO|FIXME|BUG)"
    return RegExp( getRegexSource(), flags );
}
```

---

### How `refreshOpenFiles()` Controls In-Memory Scanning

```javascript
// extension.js lines 471-480
function refreshOpenFiles()
{
    // Skip for 'workspace only' mode - don't scan open files
    if( config.scanMode() !== SCAN_MODE_WORKSPACE_ONLY )
    {
        Object.keys( openDocuments ).map( function( document )
        {
            refreshFile( openDocuments[ document ] );
        } );
    }
}
```

The `openDocuments` object is populated by event handlers:
```javascript
// When editor becomes active
onDidChangeActiveTextEditor: function( editor ) {
    openDocuments[ editor.document.uri.toString() ] = editor.document;
}

// When document is opened
onDidOpenTextDocument: function( document ) {
    openDocuments[ document.uri.toString() ] = document;
}

// When document is closed
onDidCloseTextDocument: function( document ) {
    delete openDocuments[ document.uri.toString() ];
}
```

---

### Scan Mode Behavior Summary

#### `workspace` (default)
```
1. searchWorkspaces() → adds workspace folders to searchList
2. iterateSearchList() → runs ripgrep on each workspace folder
3. refreshOpenFiles() → runs in-memory regex on all open documents
4. Results merged → tree updated
```

#### `workspace only`
```
1. searchWorkspaces() → adds workspace folders to searchList
2. iterateSearchList() → runs ripgrep on each workspace folder
3. refreshOpenFiles() → SKIPPED (scanMode check fails)
4. Only disk results shown → tree updated
```

#### `open files`
```
1. searchWorkspaces() → searchList stays EMPTY (scanMode check fails)
2. iterateSearchList() → SKIPPED (searchList is empty, no ripgrep)
3. refreshOpenFiles() → runs in-memory regex on all open documents
4. Only buffer results shown → tree updated
```

#### `current file`
```
1. searchWorkspaces() → searchList stays EMPTY
2. iterateSearchList() → SKIPPED (no ripgrep)
3. refreshOpenFiles() → runs in-memory regex on open documents
4. refreshFile() → additional check: only process if document === activeTextEditor
5. Only active file results → tree updated
```

---

### Real-Time Updates

For open files, the extension also responds to document changes for live updates:

```javascript
// extension.js
onDidChangeTextDocument: function( e ) {
    documentChanged( e.document );
}

function documentChanged( document ) {
    // Trigger highlighting
    highlights.triggerHighlight( editor );
    
    // Refresh tree (with debounce)
    if( shouldRefreshFile() ) {
        clearTimeout( fileRefreshTimeout );
        fileRefreshTimeout = setTimeout( refreshFile, 500, document );
    }
}
```

This means:
- **Workspace files**: Updated only on manual refresh or file save
- **Open files**: Updated in real-time as you type (500ms debounce)

---

## Configuration Schema

The `package.json` defines extensive configuration under `contributes.configuration`:

- **General**: `todo-tree.general.*` (tags, debug, status bar)
- **Filtering**: `todo-tree.filtering.*` (globs, workspaces)
- **Highlights**: `todo-tree.highlights.*` (colours, styles)
- **Tree**: `todo-tree.tree.*` (view options, sorting)
- **Regex**: `todo-tree.regex.*` (search pattern)
- **Ripgrep**: `todo-tree.ripgrep.*` (binary path, args)

---

## Event Flow

```
User Action           →   Event Handler         →   Result
─────────────────────────────────────────────────────────────
Open file             →   onDidOpenTextDocument →   refreshFile()
Edit file             →   onDidChangeTextDocument → refreshFile() + highlight()
Switch editor         →   onDidChangeActiveTextEditor → highlight() + showInTree()
Save file             →   onDidSaveTextDocument →   refreshFile()
Close file            →   onDidCloseTextDocument →  remove from tree
Config change         →   onDidChangeConfiguration → rebuild() or refresh()
Click tree item       →   revealInFile command  →   open file at line
Refresh button        →   todo-tree.refresh     →   rebuild()
Filter button         →   todo-tree.filter      →   provider.filter()
```

---

## Dependencies

| Package | Purpose |
|---------|---------|
| `@primer/octicons` | GitHub icons for tree items |
| `comment-patterns` | Detect comment syntax per language |
| `fast-strftime` | Date formatting for export paths |
| `find` | Find files (for git submodules) |
| `micromatch` | Glob pattern matching |
| `regexp-match-indices` | Regex capture group indices |
| `treeify` | Format tree for export |

---

## Build & Development

```bash
# Install dependencies
npm install

# Development build with watch
npm run webpack-dev

# Production build
npm run vscode:prepublish

# Run tests
npm test
```

---

## Key Files Summary

| File | Lines | Purpose |
|------|-------|---------|
| `extension.js` | ~1935 | Main entry, command registration, event handling |
| `tree.js` | ~1205 | Tree data provider, node management |
| `utils.js` | ~573 | Regex, colours, formatting utilities |
| `highlights.js` | ~385 | Editor decoration logic |
| `ripgrep.js` | ~250 | Search execution |
| `config.js` | ~302 | Configuration access |
| `icons.js` | ~165 | Icon generation |
| `attributes.js` | ~116 | Tag attribute resolution |
| `searchResults.js` | ~77 | Result storage |
