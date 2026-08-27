# Contributing

## Editing via browser

This is the quickest (and also dirtyest, sadly) way to edit the play book.
If you plan to contribute heavily to the project, please consider reading the [editing locally](HowToEdit#editing-locally) section.

But if this is not your case, here is how you can contribute to the project via your browser.

1. Sign in/Log in GitHub
2. Navigate to the page you want to edit
3. Click on the `Edit` button on the top right
4. Edit while following the [format guidelines](HowToEdit#Format)

## Editing locally

If you plan to contribute heavily to this project, and you don't mind taking some time to set up a workflow, this is the way to go.

1. Clone the wiki repo: `https://github.com/iceknith/BOTC-Play-Book.wiki.git` 
    (If you don't know how to do it, consider reading [this guide](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository))
2. Make the changes locally, while following the [format guidelines](HowToEdit#Format), using your favorite markdown editor (Vim, Neovim, Obsidian, VSCodium, ...)
3. Commit and push
    (If you don't know how to do it, consider reading [this guide](https://docs.github.com/en/get-started/using-git/pushing-commits-to-a-remote-repository))

# Format

*This section is currently work in progress, it might not be completly up to date*

## Structure

The pages are stored as [markdown](https://markdown.org/basics/) files.
Every described script is stored in the `scripts/` directory of the wiki and named after the script it describes,
(which to my knowledge you can't be done while editing via browser, so please while creating files consider [editing locally](HowToEdit#editing-locally)).

Here is the general structure used:
```NameOfTheScript.md
# Name of the script - Creator name
[link to the script json]

---

Description & general discussion

---

- option 1 (often role category):
    - 90: sub-option 1 90% likely
    - 10: sub-option 2 10% likely
- option 2:
    - sub-option 1: what to do
    - sub-option 2: what to do
- ...
```
(Every option/sub option doesn't need to be mutually exclusive)


For a more concrete example, please check out the [Trouble Brewing page](TroubleBrewing)

## Used lexic

To be more concise, we use abreviations, you can see them in detail here:

- `nX` : night X
- `dX` : day X
- `i=` : obtained info equals
- `CI` : Claim information
- `CR` : Claim role
- `EC` : False Claim
- `FC` : False Claim
- `PbC` : Public Claim
- `PvC` : Public Claim
