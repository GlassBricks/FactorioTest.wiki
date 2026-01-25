The Factorio Test CLI runs tests from the command line, suitable for CI/CD pipelines and local development.

Run `npx factorio-test run --help` for usage info and examples.

## Installation

```bash
npm install -g factorio-test-cli
# or, as a dev dependency
npm install -D factorio-test-cli
```

## Config File

Options can be specified in a config file instead of on the command line. The CLI looks for configuration in:
1. Path specified via `-c, --config <path>`
2. `factorio-test.json` in the current directory
3. `"factorio-test"` key in `package.json`

Config file options use camelCase (e.g., `modPath`, `dataDirectory`). Test execution options are nested under a `test` key using snake_case:

```json
{
  "modPath": "./my-mod",
  "dataDirectory": "./factorio-test-data",
  "test": {
    "tag_blacklist": ["slow"],
    "game_speed": 10
  }
}
```
