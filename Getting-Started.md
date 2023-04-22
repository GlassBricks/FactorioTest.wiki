## Quickstart

1. Add one or more test files to your mod, such as:

```lua
-- my-first-test.lua
test("Hello, World!", function()
    assert.not_equal("Hello", "World")
    assert.are_equal(game.surfaces[1].name, "nauvis")
end)
```

2. Add the following to the bottom of your `control.lua`:

```lua
if script.active_mods["factorio-test"] then
    require("__factorio-test__/init")({ "my-first-test" })
    -- the first argument is a list of test files (require paths) to run
end
```

3. Open factorio and install the mod `factorio-test` from the mod portal.
4. Open/create a save.
5. Click the "Tests" button in the top left corner, and select your mod
6. Click "Reload mods and run tests"

## Next steps

See the sidebar for more information on particular topics.
