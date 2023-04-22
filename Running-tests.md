## Registering tests

To register your mod with Factorio Test, add this to the end of your control.lua:

```lua
if script.active_mods["factorio-test"] then
    require("__testorio__.init")(
            {--[[  list of test files(require paths)  --]]},
            {--[[  test config (optional, see below   --]]}
    )
end
```

You do _not_ have to add `Factorio Test` as a dependency of your mod.

The test files will only be loaded if both the `Factorio Test` mod is active _and_ your mod is selected for testing. You
should not import test files in "regular" code, as Factorio Test may not always be active.

If your import files in test files that are not loaded elsewhere, make sure this does not affect mod behavior, or you
may run into inconsistencies depending on if Factorio Test is active or not.

## Running tests

1. Make sure both `Factorio Test` and your mod is enabled
2. Open/create a world/scenario
3. Click the "tests" button in the upper left corner, and select your mod from the list. If you do not see your mod
   listed, double check that you have added the above code to your control.lua.
4. Click "Reload mods and run tests"

## Test output

An in-game gui will appear which displays the test output.
The test output will also be printed to the factorio log file.
If [factorio DebugAdapter](https://github.com/justarandomgeek/vscode-factoriomod-debug) is detected, the output will
instead be printed to the debug console with clickable links instead.

## Test run config

You can optionally pass a config table as a second parameter to `require("__testorio__/init")`:

| field                       | Default value | Description                                                                                                                                                                     |
|-----------------------------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| default_timeout             | 3600          | Default timeout for "asynchronous" tests                                                                                                                                        |
| default_ticks_between_tests | 1             | Default ticks to wait between tests                                                                                                                                             |
| game_speed                  | 1000          | Game speed to set when tests are run. This is only set once at the beginning of a test run.                                                                                     |
| log_passed_tests            | true          | If passed tests should be shown in test output                                                                                                                                  |
| log_skipped_tests           | false         | If skipped tests should be shown in test output                                                                                                                                 |
| test_pattern                | none          | If specified, only tests with a path matching the given string pattern are run. Test paths are in the form `(file) > (describe block names ) > (more if nested) > (test name)`. |
| tag_whitelist               | none          | A list of string tags. If specified, only tests with all these tags will be run                                                                                                 |
| tag_blacklist               | none          | A list of string tags. If specified, tests with any of these tags will be skipped                                                                                               |
| before_test_run             | none          | A function called immediately before tests are run                                                                                                                              |
| after_test_run              | none          | A function called immediately after a test run completes                                                                                                                        |
