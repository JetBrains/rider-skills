---
name: navigating-code
description: "Rider's IDE index for the solution (or Unreal `.uproject`) open in Rider, reached through the `execute_tool` MCP tool. Use it instead of grep and rg for every search in the solution: load it before your first search or file read. Use it to find where a C#, F#, VB, C++, XAML or Razor symbol is declared or used, its callers, implementations, overrides or subclasses. Load it even when the task names a file or a folder: the code that matters is usually in the files it does not name. One index call replaces many greps and finds what text search misses (inherited members, other languages, generated code). It holds the `execute_tool` command syntax; the IDE refuses a guessed tool name or flag, so do not list or probe the tools. If you need ToolSearch for `execute_tool`, call it in the same turn as this skill. Do the searches yourself, not in sub-agents."
allowed-tools: execute_tool
metadata:
  author: JetBrains
---

# Code Search

The IDE index answers "where is X" in one call. A grep loop needs five.

## The call

One MCP tool, `execute_tool`, on the IDE's MCP server. Your client can show it with a prefix, for example `mcp__<server>__execute_tool`. The first word of `command` is the tool name.

Two arguments:
- `command`: the tool and its arguments;
- `rootFolder`: on every call, the directory that holds the `.sln` (or the `.uproject`), usually your working directory.

```json
{"rootFolder": "/path/to/solution", "command": "search_symbol --q OrderService --q IOrderRepository"}
{"rootFolder": "/path/to/solution", "command": "search_text 'ShippingPolicy' Api/** -C 2 --limit 30"}
```

If your client calls tools from code, get the function from the tool list in the same cell as the first call. Do not print the list:

```js
const ide = tools[ALL_TOOLS.find(t => t.name.endsWith("__execute_tool")).name];
const r = await ide({rootFolder: "/path/to/solution", command: "search_symbol --q OrderService"});
```

Send independent calls together: in the same turn, or in one code cell if your client calls tools from code. Each extra turn re-reads the whole context.

A large search can take 10 to 60 s. If a code cell returns `Script running with cell ID <n>`, wait for it once, with a long wait: `wait` with `yield_time_ms: 60000`. Each short poll is another turn.

## The plan: search once, read once, act

1. **One broad search.** Put every name you suspect into ONE call: repeat `--q` (search) or `--symbolName` (find).
2. **Read only what you will change or copy.** One batched read: `read_file A.cs B.cs --offset 40 --limit 80`.
   If the task asks *which* symbols or files, the search result is the answer. Write it. Do not read the hit files.
   If the task asks for lines, take them from what you have: search hits and `read_file` lines carry their line numbers. For the lines around a hit, use `search_text '<text>' <file> -C 5`. Read a file once, with one window. Do not re-read a smaller window to check a line.
3. **Act.** Edit or answer. Do not search again to confirm what a result already says.

Budget before the first edit: **at most 3 search calls and 2 read calls.** If you are over it, you are verifying, not searching.

## Pick the tool

- **Semantic questions go to the IDE:** declarations, usages, implementations, hierarchies. No text search answers them as well, and a shell scan also finds files no project compiles. Do not replace or extend an IDE declaration list with a shell scan.
- `search_symbol` matches name fragments: `Order` also returns `OrderLine`. When you need the declarations of exact names, add `--exact`: `search_symbol --q Foo --q Bar --exact`. Do not page through `search_symbol` folder by folder.
- `--exact` returns every symbol with that name: types, and also methods, properties, fields and enum members. For types only, add `--kind type`: `search_symbol --q Foo --q Bar --exact --kind type`. It is also faster. For members only, add `--kind member`. Do not open the files to check the kind.
- Several `--q` share one `--limit`: 5 names with `--limit 50` get 10 hits each. With `--exact`, leave `--limit` out.
- An unscoped `search_text` or `search_regex` stops after 10 s in a large tree. Give it paths. For an exhaustive text or regex list over the whole tree, a shell `rg` is fine.
- To find where the tests of a class live, search for a sibling test with a fuzzy name: `search_symbol --q <Class>Test --q Test<Class>`. The folder of the hit is the place for a new test. Do not guess test names with `--exact`, and do not walk folders with `ls`. `get_project_modules <Area>` also gives the path of a test project such as `Test.<Area>` or `<Area>.Tests`.

## Tools

| Question | Command |
|---|---|
| where is it declared | `search_symbol <name>`, or `--q A --q B` for several; `--exact` drops name fragments, `--kind type` keeps types only |
| literal text | `search_text <text> [paths] [-C 2]` |
| regex | `search_regex '<re>' [paths]` |
| files by name | `search_file '<glob>'` |
| every usage / call | `find_usages <symbol> <declaringFile>` |
| who implements / overrides (transitive) | `find_implementations <symbol> <declaringFile>` |
| direct subclasses | `find_derived_types <type> <declaringFile> [--transitive true]` |
| base types | `find_type_hierarchy <type> <declaringFile> --direction base` |
| projects of the solution, with the project file path | `get_project_modules <nameFragment>` |
| read files | `read_file <path>...` (at most 20) |

- To copy the style of an existing file, read one file with a limit: `read_file <path> --limit 80`. A whole test file can be 40 kB, and it stays in the context for every later step.
- `find_*` needs the declaring file. Take it from the `search_symbol` hit. Several symbols in one call: `--symbolName A --symbolName B@Other/File.cs`.
- If a `find_*` reply lists overload signatures, pass `--allSignatures true` or `--signature '<one of them>'`.
- `search_file` matches a pattern without `/` against the file name only. To match a folder, put it in the pattern: `search_file '**/Parsers/*Test*.cs'`.
- For several globs, repeat the flag: `--paths 'Api/**' --paths 'Core/**'`.

## Reading a result

Results are grep lines: `path:line:col: text [kind in=... q=...]`.

- A `-- ` line says why the result is incomplete (`limitReached`, `timeout`, `payloadBudget`) or which overloads matched.
- `incomplete result: Project indexing was in progress`: retry once at most.
- `Projects that did not load or lack references can hide a result`: the result is final. Use it as the answer. Do not retry it, and do not check the named projects with a text search unless the task is about them.
- `payloadBudget` or `limitReached`: make the query more specific. Do not split one search into many calls by folder.
- `no matches` with no `--` line is the true answer. Do not retry the same query with other spellings more than once. Change the tool instead.
- Keep `--limit` at 20-50 for a fragment search. A larger list costs more than it tells.

## Unreal Engine projects

For a project opened from a `.uproject`, read [reference/unreal.md](reference/unreal.md) before the first search: engine symbols, C++ hierarchies and writing an Unreal class follow other rules there.

## When a call is refused

The error shows the synopsis. Fix the input once. Run `<tool> --describe` only when the error is not enough. The contracts are also in [reference/tools.md](reference/tools.md).
