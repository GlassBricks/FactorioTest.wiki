Factorio Test takes inspiration from other popular testing frameworks such as [jest](https://jestjs.io/)
and [busted](https://olivinelabs.com/busted/).

## Defining tests

Use `describe` to define test blocks, and `test`/`it` to define tests:

```lua
test("a file-level test", function()
    assert.are_equal("nauvis", game.surfaces[1].name)
end)

describe("a block", function()
    test("inside describe", function()
    end)

    -- you can have many nested describe blocks:
    describe("nested", function()
        describe("the factory", function()
            it("must grow", function()
            end)
        end)
    end)
end)
```

Tests will be run from top to bottom.

For assertions, Factorio Test bundles the [luassert](https://github.com/Olivine-Labs/luassert) library and exposes the
api as global variables.

Code that interacts with the game or needs to be run in an event should be put in `test`
or a lifecycle hook (see below) instead of a describe block.
Code in describe blocks or at the root level will run when the file is loaded.

## Setup and teardown

You can use `before_each` and `after_each` to add code that will be run before/after each test in a file or describe block.
Similarly, you can use `before_all` and `after_all` for code that will be run before/after _all_ tests in a file or describe block.

Additionally, you can use `after_test` _inside_ a test to run code after the test completes.

`after_xxx` hooks will always run regardless of if a test passed or failed.

Example usage:

```lua
before_all(function()
    setup_the_world()
end)

after_all(function()
    clean_up_the_world()
end)

before_each(function()
    prepare_the_factory()
end)

after_each(function()
    reset_the_factory()
end)

test("some test", function()
    after_test(function()
        clean_up_for_this_test_only()
    end)

    assert(...)
end)

test("another test", function()
    assert(...)
end)
```

## Skipping tests

Use `test.skip`/`it.skip` to (temporarily) skip a single test. Use `describe.skip` to skip an entire describe block.

```lua
test.skip("skipped", function()
    ...
end)
describe.skip("a block", function()
    -- everything in here will be skipped
end)
```

## Focused tests

Use `test.only`, `it.only`, or `describe.only` to only run those tests in the next test run.

```lua
test.only("this one", function()
    ...
end)
describe("a block", function()
    -- everything in here will be skipped unless it also has .only
end)
```

If a describe block with `.only` has nested items with `.only`, only the inner `.only` items will be run.
This allows you to narrow the test focus without having to remove the outer `.only`.

```lua
describe.only("a block", function()
    test.only("this one", function()
        ...
    end)
    test("this one will be skipped", function()
        ...
    end)
end)
```

## Todo tests

You can use `test.todo(description)` to create a placeholder for tests you plan to implement later. 
These will show up as TODO items in the test output.

```lua
test.todo("find more iron")
```

## Each tests

To run a test on multiple pieces of data, you can use `test.each` or `describe.each` with a list of values, as shown below. 
The name of the test/describe block will be formatted with `string.format` with each test argument, and the arguments will be passed to your test function:

```lua
test.each({ 2, 6, 8 })("%d is even", function(v)
    assert.are_equal(0, v % 2)
end)
```

If all arguments are lists, they are treated as lists of parameters:

```lua
test.each({
    { 1, 1, 2 },
    { 3, 4, 7 },
    { 2, 2, 5 }
})("%d + %d = %d", function(a, b, c)
    assert.are_equal(c, a + b)
end)
```

## "Asynchronous" tests

"Asynchronous" tests are tests that run across multiple game ticks.

To make a test async, call `async()` within the test and `done()` when the test is complete.
You can pass a timeout in ticks to `async` to change the default timeout of 60\*60 ticks.

Alternatively, call `after_ticks(ticks, fn)` to run a function after a certain number of ticks. The test is finished when all `after_ticks` functions have been called.

To assist in async tests, `on_tick(fn)` will add a function that runs every tick during this test.
If the passed function returns `false`, it will be removed from the list of functions to run.

```lua
test("Items appear if I wish for it", function()
    local chest = a_surface.find_entities_filtered { name = "iron-chest" }
    wish_for_items()
    after_ticks(80, function()
        assert.is_true(chest.get_inventory(defines.inventory.chest).get_item_count() > 1)
    end)
end)

test("custom async test", function()
    async(1000)
    on_tick(function()
        if chest.get_inventory(defines.inventory.chest).get_item_count() > 1 then
            done()
        end
    end)
    -- if the inner condition is never met in 1000 ticks, the test will fail
end)
```

**The default timeout of an async test is 60\*60 ticks, or 1 minute in-game.** This can be changed by passing a custom timeout to `async(timeout)`, or the default timeout can be changed in the [[test run config|Test run config]].

## Tags

You can add tags to a test or describe block by calling `tags` right before the definition:

```lua
tag("tag1", "tag2")
test("a tagged test", function()
    ...
end)
```

Adding a tag to a block will affect all the tests/blocks inside it.

Tests can be whitelisted/blacklisted by tag via the [[test run config|Test run config]].

## Ticks between tests

By default, tests are run 1 tick apart. You can use `ticks_between_tests(ticks)` to specify a different wait time
between tests (including 0 ticks). This will affect the rest of the describe block/file only.

```lua
ticks_between_tests(2)
test("a test", function()
end)
test("a different test", function()
    -- this will wait 2 tick after the completion of the previous test before running
end)
ticks_between_tests(3)
test("a another test", function()
    -- this will wait 3 ticks
end)
```

You can specify a different default ticks_between_tests in the [[test run config|Test run config]].

## Testing save/reload behavior

You can test save/reload behavior by adding `after_mod_reload(fn)` or `after_script_reload(fn)` after the definition of
a test. These call `game.reload_mods()` and `game.reload_script()`, respectively.

This will also add the [tag](#Tags) `"after_mod_reload"` or `"after_script_reload"` to the test.

**WARNING**: A save/reload will **rerun** all files, meaning _anything not stored in global or in-game_, such as local variables, will be reset.

```lua
test("reload test", function()
    -- setup
end).after_mod_reload(function()
    -- This will run after game.reload_mods()
    assert.not_nil(getmetatable(global.foo))
end)
```

```lua
local foo = 0
test("reload test", function()
    foo = 1
end).after_mod_reload(function()
    -- The effect of foo = 1 is lost after the game is reloaded
    assert.equal(0, foo)
end)
```

This works internally by saving some data to the global table on where to resume running tests.
