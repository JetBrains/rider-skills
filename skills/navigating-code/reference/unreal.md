# Unreal Engine projects

An Unreal project opens from its `.uproject`, often with no `.sln`. Paths are relative to the `.uproject` directory: `Source/**`, `Plugins/**`. These rules were checked on a live Unreal project with Rider 1088549482; follow them over the general rules in `SKILL.md`.

- **The engine is outside the project.** Engine symbols need `--include_external true`. Their paths start with `../`, for example `../<engine root>/Engine/Source/Runtime/Engine/Classes/GameFramework/Pawn.h`. Pass that path as the declaring file to `find_usages`.
- **`search_symbol` gives `file:line:col` for C++,** with the line text. A class name also matches its constructors; the `class <Name>` line in the header is the declaration.
- **Hierarchies: `find_implementations <Class> <header>`** lists every subclass, the whole tree, in one call. `find_derived_types` gives the direct level. Engine classes work too: pass the engine header (`../…`) as the declaring file.
- **Take the locations from `search_symbol`, not from `find_implementations`.** Some `find_implementations` items point at a forward declaration (`class <Name>;` in another header), not at the class. So after it lists the names, run `search_symbol --q <A> --q <B> … --exact` with all of them (at most 20 names per call), and report the `class <Name>` line of each (skip the constructor lines). `find_derived_types` prints the line text, so drop its items that end in `;`.
- **Blueprint subclasses** come back as `:1:1: [inherits sym='C++ class inheritor inside blueprint <Name>.uasset']`, with no file. Leave them out when the question is about C++ classes.
- **Overrides of an engine virtual:** `find_implementations <Class>.<Method> <engine header>` lists every override, engine ones included (absolute `/…/Engine/…` paths). Keep the project paths. The line is the header declaration or the `.cpp` definition; either one names the override.
- **Calls:** `find_usages <Method> <header> --line <declaration line>` resolves one overload and prints `-- resolved symbol: <Class>::<Method>(...)`. Use it when several classes declare the same method name.
- `get_project_modules <fragment>` gives a module's `.Build.cs` or `.uplugin` path. Always pass a fragment: without one it lists every engine module (3,000+).
- Never read, cite or edit generated files: `Intermediate/**`, `*.generated.h`, `*.gen.cpp`.

## Writing an Unreal class

1. Find one sibling of the same kind (same base class, same folder). Read its `.h` and `.cpp` in one `read_file` call.
2. Header: `#pragma once`, the includes, then `#include "<FileName>.generated.h"` as the LAST include. Then `UCLASS(...)` with the sibling's specifiers, `class [<MODULE>_API] <Name> : public <Base>`, and `GENERATED_BODY()`. Use the `_API` macro only if the sibling does.
3. Copy each override's signature exactly from the base class header, including `const` and `override`. Copy the property macros (`UPROPERTY(...)`) from the sibling.
4. `.cpp`: include the own header first, with the path style the siblings use, then `#include UE_INLINE_GENERATED_CPP_BY_NAME(<FileName>)`.
5. In a plugin module, put the header in `Public/` and the `.cpp` in `Private/` when the siblings are split that way.
6. The new class's `<FileName>.generated.h` does not exist yet; UnrealHeaderTool makes it at build time. The IDE does not report it, so do not create it.
7. Check each written file once: `post_edit_quality_check --file <path> --reformat false`. Do not run UnrealBuildTool or a build: it takes many minutes.
