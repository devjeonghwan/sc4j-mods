# SC4J mod catalog

**English** | [한국어](README.ko.md)

`mods.json` lists the mods the [SC4J](https://github.com/fogofwarlabs/sc4j) launcher offers in Install mod. The launcher reads the file from `main` and installs a mod from the GitHub releases of its repository. A mod that is not listed can be installed by typing its repository.

## Format

```json
{
  "format": 1,
  "mods": [
    {"name": {"en": "My Mod", "ko": "내 모드"}, "repository": "owner/my-mod", "description": {"en": "...", "ko": "..."}}
  ]
}
```

| Field | Required | Value |
|---|---|---|
| `format` | yes | `1` |
| `mods` | yes | entries, in the order the launcher shows them |
| `name` | yes | name shown, per language as in the mod manifest: `{"en": "...", "ko": "..."}` |
| `repository` | yes | GitHub `owner/repo` |
| `description` | no | short description, per language like `name` |

- Language keys are language codes such as `en`, `ko` or `pt-BR`.
- Each text is one non-empty line without leading or trailing spaces.
- Other keys are not allowed.
- Names (the `en` text, else the first) and repositories are unique, ignoring case.

## Adding a mod

1. Publish each version of the mod as a GitHub release, not a draft or pre-release, tagged with its version such as `v1.2.0`.
2. Attach the mod jar `<id>.jar` (`<id>` from its `sc4j-mod.json`) and its checksum file `<id>.jar.sha256` with the `sha256sum` output.
3. Open a pull request that adds the entry to `mods.json`.
4. The pull request's `validate` check runs `python3 scripts/validate_mods.py` and has to pass; run it locally before you open the pull request.

## Licence

[Apache License 2.0](LICENSE). Each listed mod has its own licence.
