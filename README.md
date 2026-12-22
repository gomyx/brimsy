# brimsy: a .env file schema validator CLI

brimsy is a .env file schema validator CLI: you describe the variables your application needs, and it reports every one that is missing, malformed or unexpected before the process starts. Without that check, a forgotten `DATABASE_URL` tends to surface as a stack trace several minutes into a deployment.

## Install

brimsy is a Python package supporting 3.10 and later. From a clone of the repository:

```sh
pipx install .
```

It depends only on the standard library.

## Describe your variables

The schema is a TOML file, by default `env.schema.toml`, with one table per variable:

```toml
[PORT]
type = "int"
min = 1
max = 65535
default = "8080"

[DATABASE_URL]
type = "url"
schemes = ["postgres", "postgresql"]
required = true
secret = true

[LOG_LEVEL]
type = "enum"
values = ["debug", "info", "warn", "error"]
```

Supported types are `string`, `int`, `float`, `bool`, `url`, `enum`, `duration` and `path`. Strings accept a `pattern` key holding a regular expression that must match the whole value.

## Check a file

```sh
$ brimsy check .env
.env:4  PORT          expected int, got "80a"
.env    DATABASE_URL  required but not set
.env:9  LOG_LEVL      not in schema (did you mean LOG_LEVEL?)
3 problems
```

Values of variables marked `secret` are never printed, not even in error messages.

Generate a starting point from an existing file, then tighten it by hand:

```sh
brimsy init .env > env.schema.toml
brimsy example env.schema.toml > .env.example
```

## Options

- `--schema PATH` chooses a different schema file.
- `--unknown ignore|warn|error` sets the treatment of undeclared keys; the default is `warn`.
- `--environ` validates the variables of the current process instead of a file, which suits containers that receive configuration from the orchestrator.
- `--overlay PATH` may be repeated; later files win, the same way most loaders layer `.env.local` on `.env`.
- `--report json` prints structured findings.
- `--quiet` prints nothing and communicates only through the exit status.

## Exit status

| Code | Meaning |
|---|---|
| 0 | all declared rules satisfied |
| 1 | one or more values violate the schema |
| 2 | schema or env file could not be read or parsed |
| 64 | command line usage error |

## Parsing rules

Lines look like `KEY=value`, optionally prefixed with `export`. Single quotes preserve text literally. Double quotes process `\n`, `\t`, `\"` and `\\`, and may span lines, which is convenient for PEM keys. An unquoted `#` starts a comment only when preceded by whitespace, so `COLOR=#ff0000` keeps its value. A repeated key is reported, and the last occurrence is the one checked.

## Limitations

brimsy does not expand `${OTHER}` references; it validates the literal text and warns that interpolation was found. Because dotenv libraries disagree about edge cases, a file that passes here could still be read differently by your loader, especially around inline comments and escaped quotes. It does not contact databases or verify that a URL is reachable, and it cannot tell whether a secret is the correct one, only that it has the declared shape. YAML and JSON configuration files are out of scope.

## License

Apache 2.0.

## Schema keys common to all types

`required`, `default`, `secret`, `allow_empty` and `description` work on every variable. A default is checked against the same rules as a real value, so a schema cannot quietly supply something it would reject from you. Supplying both `required = true` and a default is allowed; the default satisfies the requirement.
