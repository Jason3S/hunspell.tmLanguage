# hunspell.tmLanguage

TextMate grammars that add syntax highlighting for [Hunspell](https://hunspell.github.io/) files:

| Grammar                                        | Name                | Files  | Scope name            |
| ---------------------------------------------- | ------------------- | ------ | --------------------- |
| [`aff.tmLanguage.json`](./aff.tmLanguage.json) | Hunspell Affix      | `.aff` | `source.hunspell.aff` |
| [`dic.tmLanguage.json`](./dic.tmLanguage.json) | Hunspell Dictionary | `.dic` | `source.hunspell.dic` |

The grammars highlight the parts they can detect. They don't check that a file is valid.

## Use it in VS Code

Install the
[Hunspell extension](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.hunspell). It includes both
grammars, so you don't need anything from this repository.

## Use the grammars in another project

Install the [npm package](https://www.npmjs.com/package/hunspell.tmlanguage):

```sh
npm install hunspell.tmlanguage
```

It contains the two grammars, `aff.tmLanguage.json` and `dic.tmLanguage.json`.

To download a single file without npm, replace `<tag>` in this URL with a release tag, such as `v1.0.0`:

```text
https://raw.githubusercontent.com/Jason3S/hunspell.tmLanguage/<tag>/aff.tmLanguage.json
```
