# Tool contracts

Read this only after a call was refused. Values in `<>` are positional: no flag name is needed.

| Tool | Synopsis | Notes |
|---|---|---|
| `search_symbol` | `<q> [paths] [--exact] [--include_external true] [--limit N]` | A second bare value is a path. Repeat `--q` for several names; each hit then carries `q=`. `--exact` keeps only names equal to the query, case-sensitive; for `Ns.Foo` the name is `Foo`. |
| `search_text` | `<q> [paths] [-C N] [-B N] [-A N] [--limit N]` | Literal, case-sensitive. Context at most 20 lines. |
| `search_regex` | `'<re>' [paths] [-C N] [--limit N]` | Single-quote the pattern: `'\bFoo\b'`, not `"\\bFoo\\b"`. An over-escaped pattern that matches nothing is refused with the fix. |
| `search_file` | `'<glob>' [paths] [--includeExcluded true]` | A glob without `/` means `**/glob`. |
| `find_usages` | `<symbolName> <filePath> [paths] [--usageKinds call --usageKinds write] [--allSignatures true] [--signature S]` | Kinds: `call`, `read`, `write`, `readWrite`, `instantiation`. `--line N [--column N]` picks the symbol at a position instead. |
| `find_implementations` | `<symbolName> <filePath> [paths] [--transitive false]` | Transitive by default. |
| `find_derived_types` | `<type> <filePath> [paths] [--transitive true]` | Direct level by default. |
| `find_type_hierarchy` | `<symbol> <filePath> --direction derived\|base\|both [--transitive true]` | |
| `read_file` | `<path>... [--offset N] [--limit N] [--total_limit N]` | `offset`/`limit` apply per file. A batch has `== path` headers and a `-- files:` trailer. |
| `get_project_modules` | `[<nameFragment>] [--limit N]` | Case-insensitive name filter. Default limit 200. |

## Errors

| Error | Fix |
|---|---|
| `unknown parameter(s): x` | Use a flag from the synopsis in the error. |
| `Nothing was searched: no path in '...' exists` | The scope is wrong. The error lists what exists: take a path from it. |
| `Symbol 'X' not found in F` | `F` does not declare `X`. Take the file from a `search_symbol` hit. |
| `At most 20 ...` | Split the batch in two calls. |
| `offset exceeds file length (N lines)` | Ask for a window inside `N`. |
