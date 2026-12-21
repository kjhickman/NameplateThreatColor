# Agent notes

## `wow` MCP tools

- `wow_lua_lint` checks calls only against C API globals. It reports functions from Blizzard's own Lua as `api/unknown`, for example `"CreateColorFromHexString" is not a known API in WoW Forever (Camelot)`. Before you act on an `api/unknown` warning, search for the definition with `wow_ui_grep`, for example the pattern `function CreateColorFromHexString\b`. If Blizzard defines the function, pass its name in `knownGlobals`.
- Ignore the `unitid-string-concat` warning on the `raidUnits` loop in `Nameplates.lua`. The loop runs once at load and builds the cache that the rule asks for.
- `wow_cvar_search` misses CVars that Blizzard reads through a constant, for example `nameplateThreatDisplay`. Search for the quoted name with `wow_ui_grep` before you treat a CVar as missing.
- The `wow` tools have no data for the WoW Forever PTR. To see what a PTR build changes, diff the `forever` and `forever_ptr` branches of `Gethe/wow-ui-source`.
