## Remote interface

If a mod is registered with Factorio Test _and_ is selected to be run, the `"factorio-test"` `remote` interface is available. This may be useful if you want to control test running in your own scripting.

Example usage:

```lua
if remote["Factorio Test"] then
    local mod_under_test = remote.call("Factorio Test", "modName") 
end
```

---

The following functions are available. Other functions are considered internal and may change without notice in the future.

### `modName()`

Get the name of the mod to be tested.

### `runTests()`

Start running tests, if not already running.

### `isRunning()`

Returns `true` if tests are currently running, `false` otherwise.

### `getResults()`

Returns a table with the following fields:

- `ran: number`: how many tests were run (so far)
- `passed: number`: how many tests passed
- `faile: numberd`: how many tests failed
- `skippe: numberd`: how many tests were skipped
- `todo: number`: how many todo tests were encountered
- `describeBlockErrors: number`: how many describe blocks failed
- `status: string?` one of the following values:
    - `nil` if tests have not yet finished running
    - `"passed"` if all tests passed, and there are no todo tests
    - `"failed"` if any tests failed
    - `"todo"` if all tests passed, but there are todo tests
