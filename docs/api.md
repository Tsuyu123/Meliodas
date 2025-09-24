# API Reference

> Note: The current source is obfuscated with MoonSec V3. Function names, parameters, and return types are unrecoverable without the original sources.

## How to generate full API docs when sources are available

1. Replace `/workspace/Meliodas2` with unobfuscated `.lua` files organized by modules.
2. Run the documentation generator (see below).
3. Commit the generated docs under `docs/`.

### Suggested structure

```
src/
  core/
    init.lua
    foo.lua
  utils/
    string.lua
    table.lua
```

### Example doc blocks (LuaDoc/EmmyLua)

```lua
--- Initializes the system.
-- @tparam table config Configuration options
-- @treturn boolean ok True if initialization succeeded
function init(config) end

--- Runs the main routine.
-- @tparam any input Input data
-- @treturn any result Result value
function run(input) end
```

### Generating docs

- With LDoc:

```bash
ldoc .
```

- With EmmyLua annotations and Sumneko tooling, IDEs will surface inline docs automatically.

## Placeholders

- Module: core.init — pending source
- Module: core.foo — pending source
- Module: utils.string — pending source
- Module: utils.table — pending source
