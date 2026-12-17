# Contributing

## Use of AI

All use of AI in contributions must follow the
[AI Policy](https://github.com/BurntSushi/ripgrep/blob/master/AI_POLICY.md).

Contributions not following the AI Policy will be closed.

## Vocabulary

The docs naming standard is `vocabulary.json`; the table below is generated from it by
`vocab table --write CONTRIBUTING.md` and checked by `vocab table --check CONTRIBUTING.md`.
It replaces the old whitelist/blacklist wording in the docs; code identifiers keep their names.

| canonical | means | retires | notes |
| --- | --- | --- | --- |
| **include glob** | a glob that selects matching files; also a negated ignore rule that re-includes a path | *whitelist* | replaces the old whitelist wording in the docs; code identifiers keep their names |
| **exclude glob** | a glob that skips matching files (a negated glob, or --type-not for file types) | *blacklist* | replaces the old blacklist wording in the docs; code identifiers keep their names |
