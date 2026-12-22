# Writing rules that depend on other variables

Some settings matter only when a feature is switched on. This guide shows how to express that in `env.schema.toml`, and how brimsy decides whether a rule applies.

## Requiring a value when a switch is set

Suppose a service can cache in memory or in Redis:

```toml
[CACHE]
type = "enum"
values = ["memory", "redis"]
default = "memory"

[REDIS_URL]
type = "url"
schemes = ["redis", "rediss"]
required_if = { CACHE = "redis" }
```

With no `CACHE` line at all, the default applies and `REDIS_URL` may be absent. Once someone writes `CACHE=redis`, the address becomes mandatory.

## Combining conditions

Pairs in one table are joined with "and". This requires a certificate only for encrypted traffic in production:

```toml
[TLS_CERT]
type = "path"
required_if = { APP_ENV = "production", TLS = "true" }
```

A list of tables is joined with "or":

```toml
[AWS_REGION]
type = "string"
required_if = [ { EVENTS = "aws" }, { MEDIA = "cloud" } ]
```

## Groups that travel together

Some credentials are useless alone. Declare them as a set on any one member:

```toml
[OAUTH_CLIENT_ID]
type = "string"
together = ["OAUTH_CLIENT_ID", "OAUTH_CLIENT_SECRET"]
```

Leaving both unset disables nothing and reports nothing. Setting just the identifier produces a finding that names the missing partner.

## How values are compared

Comparison happens after parsing, using the declared type of the controlling variable. For a boolean, `true`, `yes`, `on` and `1` are one and the same, in any letter case. For integers, `007` equals `7`. Strings and enum members must match exactly, including case.

When the controlling variable holds an invalid value, dependent rules are not evaluated. You will see the type error first; fix it and run the check again to reveal anything that follows from it.

## Common mistakes

Referring to a variable that the schema does not declare is an error, even if the env file happens to define it. Without a declaration there is no type to compare with.

Do not combine `required = true` and `required_if` on one entry. The unconditional flag wins and the condition is dead text, so the loader rejects the pair.

Avoid long chains in which one switch enables another that enables a third. They work, but the person reading a finding has to trace several steps to learn why a value is suddenly demanded. Two levels is usually plenty.

## Checking a schema change

Keep one small env file per supported setup in an `examples/` folder, for instance one with the Redis cache and one without, and check them all after editing rules:

```sh
for f in examples/*.env; do
  brimsy check "$f" --unknown error || echo "failed: $f"
done
```

A rule that is too strict shows up immediately on the minimal file, and a rule that never fires can be spotted by deleting the value it is supposed to guard.

## Reading a finding

A conditional finding always states which variable and value caused it. Start by asking whether that switch is set as you intended. A surprising number of reports turn out to be a feature left enabled in a local override file, and the fix is to remove that line instead of inventing a credential to satisfy the rule.
