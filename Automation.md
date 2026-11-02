# <img src="https://raw.githubusercontent.com/nikomarinovic/awesome-links/main/.github/icons/code-xml.svg" width="26" height="26" alt="" align="absmiddle"> Automation

Awesome Links uses automation to keep contributing fast and the collection consistent. This page describes the main parts.

> **Note:** Fill in workflow file names and exact behavior from your `.github/workflows` folder where marked.

## Pull request checks

When a pull request is opened, automated checks verify the contribution rules:

- Only `README.md` is changed, and only new lines are added.
- No more than 10 links are added.
- Each new line follows the format `- [Name](https://example.com) — short description.`
- Links work and are not duplicates.

Workflow file: `.github/workflows/<name>.yml` *(add)*

## Auto-merge

Pull requests that pass all checks are **merged automatically**. Pull requests that fail receive feedback so the contributor can fix them and push again.

## Bot

The project bot handles repetitive tasks such as validating pull requests, commenting with results, and merging approved changes. *(Describe exact bot behavior and name here.)*

## Link health

Links can be re-checked to find broken or redirected resources. Problems found are handled as described in the [Quality Standards](Quality-Standards).

## Release workflow

Releases are used to mark notable states of the collection. *(Describe how a release is created: manual or automatic, tag format, release notes generation.)*

Results are recorded in [Release History](Release-History).

## Troubleshooting

- **Checks fail:** read the bot or workflow message, correct your change, and push again.
- **Something looks wrong with the automation:** open an [issue](https://github.com/nikomarinovic/awesome-links/issues).
