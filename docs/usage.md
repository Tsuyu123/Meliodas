# Usage

## Running

- Ensure Lua 5.1+ is installed.
- Execute the script directly:

```bash
lua /workspace/Meliodas2
```

If the script expects a specific runtime (e.g., Roblox/Luau, FiveM, or a custom loader), follow that platform's instructions.

## Integrating

Because the script is obfuscated, its public API cannot be reliably detected. If the script exposes globals or returns a module table when `require`-d, usage typically looks like:

```lua
local mod = dofile('/workspace/Meliodas2') -- or require('Meliodas2') if packaged

-- Hypothetical usage patterns
-- mod.init(config)
-- local result = mod.run(input)
-- mod.on('event', function(payload) end)
```

Replace with the actual, unobfuscated API when available.
