Welcome to the conformr-project wiki!

## Planned classes & functions

### xmap subclasses

- `xmap_df`
- `xmap_tbl`
- `xmap_igraph`
- `xmap_matrix`

### links generics & methods

| generic\method     | data.frame | tibble | igraph | matrix |
|--------------------|---------|----------|-------------|-------------|
| `new_xmap_*` | | | | |
| `as_xmap()`        |         |          |             |             |
| `as_*_xmap()`      |         |          |             |             |
| `validate_as_xmap()`|         |          |             |             |
| `df_check_*()`        |         |          |             |             |

new_xmap: xmap_ (construction)

- [ ] `new_xmap_df()`
- [ ] `new_xmap_tbl()`
- [ ] `new_xmap_igraph()`
- [ ] `new_xmap_matrix()`

validate: <self>
- [ ] `validate_as_xmap()`
- [ ] `has_<condition>`
- [ ] `check_<condition>`

as_xmap: xmap_ (coercion)
- [ ] `as_xmap()`
- [ ] `as_<maptype>_()`
  - [ ] `recode`
  - [ ] `agg`
  - [ ] `disagg`
  - [ ] `unit`

### xmap generics & methods

is_xmap: bool
- [ ] `is_xmap()`
- [ ] `is_xmap_<subclass>()`

has_links: bool
- [ ] `has_<linktype>_links`
   - [ ] `1to1`, `recode`
   - [ ] `1fromM`, `collapse`, `Mto1`
   - [ ] `1toM`, `split`

modify_xmap: xmap_
- [ ] `reverse()`
- [ ] `switch_<attr>` 
  - [ ] `from`
  - [ ] `to`
  - [ ] `weights`
- [ ] `xmap_bind()`

print/plot:
- [ ] `print()`
- [ ] `viz_as_<viztype>()`: ggplot; `xmap_graph_viz()`
  - [ ] `graph`
  - [ ] `matrix`

| generic\method | xmap_df | xmap_tbl | xmap_igraph | xmap_matrix |
|----------------|---------|----------|-------------|-------------|
| `is_xmap_*()`  |         |          |             |             |
| `has_*_links()`|         |          |             |             |
| `print()`      |         |          |             |             |
| `switch_*()`   |         |          |             |             |
| `reverse()`    |         |          |             |             |
| `xmap_bind()`  |         |          |             |             |
| `as_xmap_*()`  |         |          |             |             |
| `viz_as_*()`   |         |          |             |             |

## Gitmoji

A rough guide to what emojis in commit messages mean (somewhat inspired by [gitmoji.dev](https://gitmoji.dev)

- 📦 package related changes: modify extras, render docs, build package, bump version etc.
- 🔥 remove code/content (also: `remove`
- (🚚 reorganise/move files, content etc.)
- 💬 add/modify cli messages
- 🚧 WIP: code that doesn't yet work properly
- 🦴 add placeholder sections, skeleton code
- 🐛 fix minor code bugs
- ✏️ fix typos, minor content additions, renaming sections
- 📝 add extended documentation, design notes (also: `add note`)
- `docs:` add/modify roxygen2 strings