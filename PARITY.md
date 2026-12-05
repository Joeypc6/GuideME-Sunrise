# GuideME for Sunrise: parity with Java GuideME

**Parity: 28%** (30 of 108 features the same). Audited 2026-12-05.

Version 0.1.6-alpha.1 (Dev `814d486`, not yet released) changes no row: it adds no Java feature, and R/U to JEI is a port extra that is not counted.

Compared: the released **v0.1.5** (Sunrise Dev `ba1f24e`) against the Java mod [AppliedEnergistics/GuideME](https://github.com/AppliedEnergistics/GuideME) `main` (its docs and source, read 2026-12-05).

Same 30, Differs 27, Missing 48, Engine-blocked 1, Untested 2.

Evidence: "in game" means seen in an offscreen game test (2026-11-26 to 2026-11-29, mostly on the same page code, some on Sunrise main `54595dff31`); "unit test" means covered by `src/tests.rs`; "code" means read from the source only. Port-only extras (Home gallery, JEI R/U, animated scenes, `<IfMods>`) are not counted.


## Pages and loading

| Feature | Status | Difference | Evidence |
|---|---|---|---|
| Pages read from resource packs | Differs | Folder is `assets/<ns>/ae2guide/` (the old AE2 layout), not `guides/<ns>/<guide>/` | in game |
| Several guides per namespace | Missing | One guide per namespace | code |
| Data-driven guide definition (`guideme_guides/*.json`) | Differs | Own `ae2guide/guide.json` (title, start page, recipe types) | code |
| Guide definition: item name, tooltip lines, item model | Missing | Not read | code |
| Guide definition: `default_language` | Missing | Default pages are always treated as English | code |
| Guide definition: `custom_colors` | Missing | Not read | code |
| Front matter: navigation title, parent, position, icon | Same |  | in game |
| Front matter: `item_ids` | Same |  | in game |
| Front matter: `categories` | Same |  | in game |
| Front matter: `max_depth` and the two-level sidebar limit | Missing | Every level is shown | code |
| Translated pages in `_<lang>/` | Same |  | in game (zh_cn, es_es) |
| Translated pictures in `_<lang>/` | Missing | Pictures come from the default folder only | code |
| Error text on the page for broken tags, ids and recipes | Missing | A broken tag draws nothing or keeps its inner text | code |

## Markdown

| Feature | Status | Difference | Evidence |
|---|---|---|---|
| Headings | Differs | Bold with an underline, all one text size | in game |
| Setext headings (underlined with `===`) | Missing |  | code |
| Bold and italic | Same |  | in game |
| Strikethrough | Missing | The tildes show as text | code |
| Inline code | Same |  | in game |
| Fenced code blocks | Untested | Drawn; no game or test evidence recorded | code |
| Indented code blocks | Missing |  | code |
| Bullet, numbered and nested lists | Same |  | in game |
| Blockquotes | Differs | Each line is its own quote; no blocks inside a quote | code |
| Horizontal rules | Same |  | in game |
| Tables | Same |  | in game |
| Hard line breaks | Untested | Two trailing spaces or a backslash; not checked | code |
| Links to pages (relative, `/` from the guide root) | Same |  | in game |
| Links to another guide (`ns:page.md`) | Missing | The namespace is not recognised | code |
| Links to a heading (`page.md#anchor`) | Missing | The page opens at the top | code |
| Links to web pages | Missing | Drawn as a link, clicking does nothing | code |
| Link title tooltips | Missing |  | code |
| Reference links and autolinks | Missing |  | code |
| PNG pictures | Same |  | in game |
| JPG pictures | Missing |  | code |
| Comments `{/* ... */}` | Missing | The comment shows as text | code |

## Custom tags

| Feature | Status | Difference | Evidence |
|---|---|---|---|
| `<ItemLink>` | Same |  | in game |
| `<ItemLink>` `components`, `optional`, `fallback` | Missing |  | code |
| `<CommandLink>` | Differs | No command or title tooltip; always closes the guide | in game |
| `<RecipeFor>` and `<Recipe>` | Same |  | in game |
| `<RecipesFor>` (all recipes) | Missing |  | code |
| Recipe `fallbackText` | Missing |  | code |
| Vanilla recipe types | Differs | Campfire and smithing-trim recipes are not looked up | code |
| `<ItemGrid>` and `<ItemIcon>` | Same | Without `components` | in game |
| `<ItemImage>` (scale, float, components) | Differs | Scale only, from a different base size | code |
| `<BlockImage>` (3D block, perspective, block states) | Differs | Draws the item icon, not a 3D block | in game |
| `<Row>` and `<Column>` | Differs | Only item pictures inside them are laid out; no gap, alignment or full width | code |
| `<FloatingImage>` with text wrapping | Differs | A picture on its own line, no wrapping | unit test |
| `<br clear>` | Missing | A plain line break only | code |
| `<a>` and `<div>` | Missing |  | code |
| `<Color>` and symbolic colours | Missing | Text keeps its normal colour | code |
| `<CategoryIndex>` | Same |  | in game |
| `<SubPages>` | Same |  | in game |
| `<SubPages>` `alphabetical` and `icons` | Differs | Always navigation order, with icons | code |
| `<KeyBind>` | Same |  | in game |
| `<PlayerName>` | Differs | Shows "you": there is no client read of the player name | in game |
| `<OptionalSection modId>` | Missing | The content always shows; the port has its own `<IfMods>` instead | code |

## 3D scenes

| Feature | Status | Difference | Evidence |
|---|---|---|---|
| `<GameScene>` with `<Block>` | Same |  | in game |
| `<GameScene zoom>` | Same | The box is capped to the visible page | in game |
| `<GameScene background>` | Missing |  | code |
| Scenes only interactive when `interactive` is set | Differs | Every scene can be turned and zoomed | code |
| `<ImportStructure>` of `.snbt` | Same |  | in game |
| `<ImportStructure>` of binary `.nbt` | Missing |  | code |
| `<ImportStructure pos>` | Missing | Structures are placed at the origin | code |
| Block state properties (`p:name`) on `<Block>` | Missing | The attribute is ignored | code |
| `<RemoveBlocks>` | Missing |  | code |
| `<Entity>` | Differs | Living mobs only, at most 16; other default position and facing; no `rotationX` | in game |
| `<IsometricCamera>` yaw and pitch | Same |  | in game |
| `<IsometricCamera roll>` | Missing |  | code |
| `<BlockAnnotation>` | Differs | All of x, y and z must be given | in game |
| `<BoxAnnotation>` | Same | Apart from depth, below | in game |
| `<LineAnnotation>` | Same | Apart from depth, below | in game |
| `<DiamondAnnotation>` | Same |  | in game |
| Annotations hidden behind blocks (`alwaysOnTop` off) | Engine-blocked | Marks are always on top: [sunrise#6045](https://github.com/sunrise-org/sunrise/issues/6045) | code |
| Rich content in annotation tooltips | Differs | Plain text only | code |
| `<BlockAnnotationTemplate>` | Missing |  | code |
| Turn, move and zoom a scene, reset | Same |  | in game |
| Hover a block in a scene | Same |  | in game |
| Block entities in scenes | Differs | Only the ones a page names; a renderer cannot see the scene around it | in game |

## Guide screen

| Feature | Status | Difference | Evidence |
|---|---|---|---|
| Navigation sidebar | Differs | Always shown, all levels | in game |
| Back and Forward | Same |  | in game |
| History kept per guide after closing | Missing | A reopened guide starts fresh | code |
| Close button and Escape | Same |  | in game |
| Full-width toggle (and `fullWidthLayout`) | Missing |  | code |
| Scroll wheel and scrollbar | Differs | The scrollbar cannot be dragged; scrolling is not smoothed | code |
| Adaptive GUI scaling | Missing |  | code |
| Item tooltips and recipe slots in pages | Same |  | in game |

## Search

| Feature | Status | Difference | Evidence |
|---|---|---|---|
| Full-text search | Differs | Plain word matching over all guides; no language-specific stemming or query syntax | in game |

## Hotkey, item and commands

| Feature | Status | Difference | Evidence |
|---|---|---|---|
| Open-guide hotkey on an item tooltip | Differs | W pressed once, not G held with a progress bar | in game |
| Hotkey hint in item tooltips | Differs | One line of text, no progress bar | code |
| Generic guide item opens its guide | Same |  | in game |
| `guideme:guide_id` item component | Differs | Stored in `custom_data`; on the released build Java's `/give` form disconnects the client ([sunrise#6083](https://github.com/sunrise-org/sunrise/issues/6083), fixed in later Sunrise) | in game |
| `/guideme open <players> <guide> [page]` | Missing |  | code |
| `/guideme give <players> <guide>` | Missing |  | code |
| `/guidemec open <guide> [page#anchor]` | Differs | `/guideme <namespace> [page]`, no anchor | in game |
| `/guidemec <guide> export` | Missing |  | code |
| Structure authoring commands (place, import, export) | Missing |  | code |

## Configuration and authoring tools

| Feature | Status | Difference | Evidence |
|---|---|---|---|
| `ignoreTranslatedGuides` option | Missing |  | code |
| `hideMissingRecipeErrors` option | Missing |  | code |
| `showDebugGuiOverlays` option | Missing |  | code |
| Live preview from a folder on disk | Missing |  | code |
| Show a guide at startup | Missing |  | code |
| Website export from the game | Missing |  | code |
| Website generator | Missing |  | code |

## Mod API

| Feature | Status | Difference | Evidence |
|---|---|---|---|
| Create a guide from code | Differs | Guides are files only | code |
| Open a guide or page from code | Differs | Own small API: `has_page`, `open_item`, `open_page` | code |
| Custom tags | Missing |  | code |
| Custom recipe layouts | Differs | Described in `guide.json`, not code | in game |
| Custom symbolic colours | Missing |  | code |
| Custom page indices and front matter | Missing |  | code |
