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

The extension's source is in
[vscode-cspell-dict-extensions](https://github.com/streetsidesoftware/vscode-cspell-dict-extensions/tree/main/extensions/hunspell-syntax).

## Use the grammars in another project

Copy the two `.tmLanguage.json` files from the
[latest release](https://github.com/Jason3S/hunspell.tmLanguage/releases/latest). They are in its source code archive.
The grammars are not published to npm.

To download a single file, replace `<tag>` in this URL with a release tag, such as `v1.0.0`:

```text
https://raw.githubusercontent.com/Jason3S/hunspell.tmLanguage/<tag>/aff.tmLanguage.json
```

## Work on the grammars

You need Node.js 22.18.0 or later. It is used only for development.

```sh
npm ci              # install the development tools
npm test            # compare the highlighting with the snapshots
npm run caret:check # compare the highlighting with the caret files
npm run typecheck   # check the types in the test code
```

The tests highlight each file in [`samples`](./samples) and compare the result with the `.snap` file next to it. A
snapshot shows the scopes below the text they apply to:

```text
>PFX A 0 re .
#^^^ keyword
#    ^ variable
#      ^ string
#        ^^ string
#           ^ constant.regexp
```

Each sample also has a `.caret` file, written by
[`tmlanguage-to-caret`](https://github.com/streetsidesoftware/toolbox/tree/main/packages/tmlanguage-to-caret). It shows
the same scopes, and repeats the source line after every three marks:

```text
> PFX A 0 re .
# ^^^ keyword
#     ^ variable
#       ^ string
^ PFX A 0 re .
#         ^^ string
#            ^ constant.regexp
```

To change a grammar or add a sample:

1. Edit the grammar, or add an `.aff` or `.dic` file to `samples`.
2. Update the snapshots and the caret files:

   ```sh
   npm run test:update
   npm run caret:write
   ```

3. Check that the changes to the `.snap` and `.caret` files are what you expect, and commit them with your change.

Pull requests are also spell checked. If the spell checker rejects a correct word, such as a Hunspell option name, add
it to [`.cspell/hunspell.txt`](./.cspell/hunspell.txt).

## Releases

When there is something to release, [Release Please](https://github.com/googleapis/release-please) opens a pull request
with the next version and the changelog, and keeps it up to date. Merging it creates a version tag and a GitHub Release.

Pull requests are squash-merged, so the title of a pull request decides whether it leads to a release. Use `feat:` for
new highlighting and `fix:` for a correction. Add `!`, as in `feat!:`, for a breaking change. Types such as `docs:` and
`test:` don't lead to a release.

The VS Code extension copies the grammars from the latest release, so a change reaches it only after a release here.
