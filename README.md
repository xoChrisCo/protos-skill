# Protos skill for Claude

The help for [Protos](https://protos.photos), a Mac app for Apple Photos libraries, as a
skill for Claude. With it installed, Claude answers how-to questions about
Protos with the app's own labels, and writes SQL for Data Studio, conditions
for the Filter Builder, and `protos` commands and scripts.

## Install in Claude Code

```
/plugin marketplace add xochrisco/protos-skill
/plugin install protos@protos
```

Or from a shell:

```sh
claude plugin marketplace add xochrisco/protos-skill
claude plugin install protos@protos
```

To get a newer copy later, run `claude plugin update protos@protos`, or
turn on auto-update for this marketplace under `/plugin` ▸ Marketplaces.

## Install in the Claude apps

Download [protos.skill](https://protos.photos/protos.skill), then add it under Skills
in Claude's settings.

## What it holds

- `skills/protos/SKILL.md`: how to answer, a few facts to rely on, and an
  index of the help.
- `skills/protos/references/`: every help page from [protos.photos/help](https://protos.photos/help/),
  one file each, and three briefs for writing SQL, filter conditions and
  commands.

This repository is written by a script from the help each time the website is
published, so changes made here are overwritten. To report a mistake, write to
[support@protos.photos](mailto:support@protos.photos).

The skill is under the MIT licence; see [LICENSE](LICENSE).
