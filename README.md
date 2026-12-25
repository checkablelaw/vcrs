<img src=".github/assets/header.webp" width="840" alt="VCRS, the Verified Claimant Register Standard">

# VCRS

The Verified Claimant Register Standard: how a claimant register shows who stands behind a collective action.

Drafted by [Steddle](https://steddle.com). VCRS is a draft for consultation and not legal advice. Read it at [checkablelaw.org/standards/vcrs](https://checkablelaw.org/standards/vcrs), where every section of the core has an address of its own.

The latest release is 0.2.0-beta.1. This folder holds [the draft of 0.2.0-beta.2](https://checkablelaw.org/standards/vcrs/draft/core), which is open for comment and changes until it is released. [The versions page](https://checkablelaw.org/standards/vcrs/versions) lists every release at its own address. To check a register, start with [the guide](https://checkablelaw.org/docs/checking-a-register).

## What it is

A court asks the party that brings a collective action who supports it, and later who gets paid. VCRS sets how a register answers: every record graded by fixed rules, every sign-up flow and document traceable, coverage measured against a stated class size at a stated date, and an independent auditor who checks the count without trusting the operator. A jurisdiction-neutral core, and one annex per jurisdiction with what its law and courts require and what the standard asks beyond them, each item cited.

## What it asks

Every record gets a grade, set by fixed rules from the facts on it:

| Grade | A record is this grade when |
|---|---|
| D, not counted | Withdrawn, a duplicate, outside the class, anonymous, not told apart from a namesake, unconfirmed contact, joined through a flow that didn't say what the claim is, or without an opt-in made in time where the annex requires one |
| C, identified | A distinct, named person who confirmed a contact channel and joined through an informing flow |
| B, evidenced | C, and a document or an outside source places them in the class |
| A, corroborated | B, checked against an outside source, with identity verified through eIDAS or a scheme the annex names |

The register as a whole claims one level, which sets what it keeps and how the auditor checks it: **Registered** (grade C or better counted, sample tracing by the auditor), **Identified** (grade C or better counted and grade B reported, full recomputation, regenerated before each hearing) or **Verified** (grade B or better counted and grade A reported, the reproduction test on the live system). [The core](core.md) holds the rules.

## Apply it

1. **Pick the annex and the level.** The annex for the court's country; the level its section 7 recommends for your action.
2. **Define the class and its size.** The board approves a versioned class definition. State the denominator with its source, method and date.
3. **Make the sign-up flow inform.** Every version states the representative, the defendant, the claim and the period, and is captured when it goes live.
4. **Grade every record.** Export the facts ([`templates/records.csv`](templates/records.csv) for a spreadsheet, [`schema/export.schema.json`](schema/export.schema.json) for a system) and grade each record by section 4 of the core. The [test vectors](vectors) hold the grade each record must get.
5. **Fix the snapshot, audit, publish.** Anchor the snapshot's manifest (core 5.4), have the board's auditor check it, and publish the [conformance statement](templates/conformance-statement.md), filled in as [the example](templates/conformance-statement-example.md) shows.

The [self-assessment](checklist/self-assessment.md) is the same list as questions for the board.

## Check it

The standard comes with a fictional register. [Install Checkable CLI](https://checkablelaw.org/docs/installation), then check it:

```sh
git clone --depth 1 https://github.com/checkablelaw/vcrs
check register vcrs/templates/register.json --records=vcrs/templates/records.csv
```

The report grades every record, measures the coverage and ends with:

```text
Export conditions met for: Verified
The auditor's check, regeneration before each hearing and the representative's control are for the statement to attest.
```

The first line covers what a program can read from the export. An auditor and the representative's board establish whether the register meets a level. [Checking a register](https://checkablelaw.org/docs/checking-a-register) explains the report. From PHP, use [VCRS for PHP](https://checkablelaw.org/docs/vcrs-php).

## Jurisdictions

| | Regime | Annex |
|---|---|---|
| Austria | Verbandsklage auf Abhilfe, §§ 623 to 635 ZPO | [Annex AT](annexes/at.md) |
| Belgium | Action en réparation collective, Livre XVII CDE | [Annex BE](annexes/be.md) |
| Czech Republic | Hromadné řízení, zákon č. 179/2024 Sb. | [Annex CZ](annexes/cz.md) |
| Finland | Ryhmäkanne, ryhmäkannelaki 444/2007 | [Annex FI](annexes/fi.md) |
| Germany | Verbandsklage under the VDuG | [Annex DE](annexes/de.md) |
| Ireland | Representative action, Act No. 22 of 2023 | [Annex IE](annexes/ie.md) |
| Italy | Azione di classe and azione rappresentativa | [Annex IT](annexes/it.md) |
| Netherlands | WAMCA, art. 3:305a BW | [Annex NL](annexes/nl.md) |
| Poland | Postępowanie grupowe, ustawa z dnia 17 grudnia 2009 r. | [Annex PL](annexes/pl.md) |
| Portugal | Ação popular, DL 114-A/2023 | [Annex PT](annexes/pt.md) |

The core's residence rule (4.6) follows the Representative Actions Directive, so it holds in every member state.

## Citing

'VCRS 0.2.0-beta.1, core and Annex NL, <https://checkablelaw.org/standards/vcrs/v/0.2.0-beta.1>'. A released version stays unchanged at its own address, as core section 13 sets out.

## Contents

- [`core.md`](core.md), [`annexes/`](annexes): the text
- [`schema/`](schema), [`vectors/`](vectors): the JSON Schemas, and the records with the grade each must get
- [`templates/`](templates), [`checklist/`](checklist): the forms, the example register and the self-assessment
- [`CHANGELOG.md`](CHANGELOG.md): what changed per version

## Contributing

[The contributing guide](CONTRIBUTING.md) says how to comment and propose a change, and [the governance](GOVERNANCE.md) who writes the text and how versions change. [These people](CONTRIBUTORS.md) have worked on it.

## Security

Report a vulnerability privately, as [the security policy](SECURITY.md) says. Never put a real register in an issue.

## Licence

The text, the schemas, the test vectors, the templates and the checklist are under CC BY 4.0. See [the licence](LICENSE.txt). The commands in this README's code blocks are under [the Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). [A separate notice](.github/assets/NOTICE.md) covers the names in `.github/assets`.

## Part of Checkable Law

Two tools check a register against VCRS, and SEAL defines the fingerprints it uses:

<a href="https://github.com/checkablelaw/cli"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/wordmark-cli-dark.png"><img src=".github/assets/wordmark-cli-light.png" height="50" alt="Checkable CLI"></picture></a>
<a href="https://github.com/checkablelaw/vcrs-php"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/wordmark-vcrs-php-dark.png"><img src=".github/assets/wordmark-vcrs-php-light.png" height="50" alt="VCRS for PHP"></picture></a>
<a href="https://github.com/checkablelaw/seal"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/wordmark-seal-dark.png"><img src=".github/assets/wordmark-seal-light.png" height="50" alt="SEAL"></picture></a>

[Read the guides](https://checkablelaw.org/docs) or see [all standards and tools](https://github.com/checkablelaw).
