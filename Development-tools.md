## CLI

A CLI tool for launching Factorio and running tests from the command line is available via the "factorio-test-cli" npm package. This can be used for CI/CD.

Run `npx factorio-test --help` for more details.

## Type definitions
Type definitions are available for IDE support:

If you are using `Lua` and type documentation comments (e.g. sumenko lua, emmyLua, luanalysis): copy `Factorio Test.def.lua` at the root of this repository somewhere, and include it in your project.

If you're using [TypescriptToLua](https://github.com/TypescriptToLua/TypescriptToLua)
with [typed-factorio](https://github.com/GlassBricks/typed-factorio), you can install the `factorio-test` npm package for type definitions:

```bash
npm install --save-dev factorio-test
```

Add this to your `tsconfig.json`:

```json
{
    "compilerOptions": {
        "types": ["factorio-test"]
    }
}
```
Type definitions are available for Factorio Test for IDE support:

If using `lua` and type documentation comments (e.g. sumenko lua, emmyLua, luanalysis):

- Copy the `Factorio Test.def.lua` at the root of this repository somewhere, and include it in your project.
