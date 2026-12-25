# Changing the standard

Checkable Law's [contributing guide](https://github.com/checkablelaw/.github/blob/main/CONTRIBUTING.md) holds the rules for every repository. This file adds VCRS's own.

What holds for every change to the standard in this repository and to the validator, `checkablelaw/vcrs-php`, the standard's reference validator.

## Rules, text and code move together

A change to a grade rule or a level's conditions touches the text, a vector and the grader in one commit, and the suite proves they agree: `VectorsTest` grades every vector and checks its fingerprint, `CheckTest` and `ExampleTest` the example register, and `IndependentTest` runs a second implementation, written from the RFCs alone, over every fingerprint, root, manifest and proof the standard publishes. A reason the grader reports is a row of the table in core 11.5, and `ReasonTest` fails where the `Reason` enum, the table and the vectors disagree; a finding is a row of core 11.6, and `FindingTest` fails where the `Finding` enum and that table disagree. An annex whose rule the fields of its JSON can't express changes the grader in the same commit. A change to the example register, or to anything its manifest hashes, ends with `php artisan vcrs:example`, which seals it again and writes every file made from it.

## Every Required item is cited and quoted

An annex's Required item cites the statute or the published ruling it rests on, with its paragraph, and quotes it in the original language. A quote is a literal substring of the publisher's text, typos included. An item the standard asks beyond the law stands in the second table, with the case law that gives the reason. A SECONDARY source never carries a Required item.

## Figures

A figure in the standard's own words, and in the site's own copy, is written as the DGT English Style Guide writes English (sections 6.5 and 6.10): thousands separated by a non-breaking space (U+00A0), '41 200' and '€1 500', and a point before the decimals, '1.58%'. A count in millions writes the word out, '2.1 million', and a range repeats it, '2.1 million to 2.6 million' (sections 6.7 and 6.15): 'm' and 'bn' are for sums of money alone. A quote keeps its figures as its source writes them.

## Links

The site renders the standard's text, so a link names the document, '[the governance](GOVERNANCE.md)', never its file, 'GOVERNANCE.md'. A file the reader downloads or loads, `records.csv` or a schema, keeps its name.

## What the standard's folder never holds

The standard's folder, this repository outside `releases/` and `jurisdictions/`, is published as it stands, so nothing in it:

- names a tool, an agent, a working file or Steddle's internal systems: a source is named by its publisher (the BWB, rechtspraak.nl, the Diário da República), never by the tool it was read through;
- links out of the folder, to `jurisdictions/` or anywhere else in the repository;
- is an agent file (`CLAUDE.md`, `AGENTS.md`, a hidden folder);
- is a sentence in the first person. The self-assessment's 'Do we' questions are the board's voice and stay.

The site's `tests/Unit/StandardFolderTest.php`, in the repository that serves checkablelaw.org/standards/vcrs, fails on an agent file, a hidden file or a link out of the folder. The names and the first person are for the reviewer: a Dutch quote holds the word 'bron', and an English judgment says 'we'.

## Versions

Versions follow Semantic Versioning, as `GOVERNANCE.md` states, and an export names the exact version it was produced under. `Steddle\Vcrs\Vcrs::VERSION` is the version in code: the validator, `bin/vcrs`, `Statement`, `Report` and the site read it. A release bumps, in one commit:

1. `src/Vcrs.php` in `checkablelaw/vcrs-php`.
2. `core.md`: the line under its title, and the citation and the addresses in section 13. While the version is a draft, section 13 says so and links to `/draft/core`. In the commit that releases it, the citation and the section link take the version's own `/v/{version}` address and the paragraph on the draft goes.
3. Every annex and `annexes/_template.md`: the line under the title.
4. Each schema in `schema/`: its `$id`, its description, and in `export` and `conformance` the `const` of `vcrs`.
5. `templates/register.json` (`vcrs`), `templates/conformance-statement.md` (the line under its title) and `templates/conformance-statement-example.md` (the line under its title), then `php artisan vcrs:example`, which seals the example register under the new version and writes the files made from it.
6. The citation and its address in the standard's `README.md`, and the line near its top that names the latest release and the version in the folder.
7. `CHANGELOG.md`: `## [Unreleased]` becomes `## [{version}] - YYYY-MM-DD`, the day `/versions` gives the release.
8. `php artisan vcrs:release {version}`, once the folder names the version: it copies the folder into `releases/{version}/`, which goes in the same commit. It refuses a version the folder doesn't name, one `CHANGELOG.md` doesn't date, and one that is released already.

`tests/VersionTest.php` in `checkablelaw/vcrs-php` fails until every 'VCRS x.y.z' and every `checkablelaw.org/standards/vcrs/v/x.y.z` in the folder except in `README.md`, which must cite the latest release or the folder's version, every schema `$id` and `const` and the example register name the constant's version. `GOVERNANCE.md` names `0.1.0-beta.1` as an example of a pre-release and stays.

A released version never changes: `releases/{version}/` is never edited, and the site serves it at `/v/{version}`, its annexes at `/v/{version}/annexes/{code}`, its vectors at `/v/{version}/vectors/{set}/{name}.json` and its schemas at `/schema/{version}/{name}.schema.json`, all below `https://checkablelaw.org/standards/vcrs`. The `$id`s in the releases up to 0.2.0-beta.1 name another host and stay as released. When the address in the `$id`s changes, raise the major version of `checkablelaw/vcrs-schemas` in this `composer.json` and in the one of `checkablelaw/vcrs-php`. The site outside `/draft` serves the latest release, its core at `/core` byte for byte the text at its `/v/{version}`, and the standard's folder, the next version as it stands, answers only under `/draft`, at the same paths, kept out of search, the sitemap and the llms files; before the first release the root serves the folder. Until the first change after a release the folder is that release, so the site offers no draft. Until a version is released, its schemas answer at their `$id` from the standard's folder, and its text is under `/draft`. The tag `v{version}` is set on Mischa's word, after the lawyer review of every annex the release carries; it is set on `checkablelaw/vcrs` and on `checkablelaw/vcrs-php`, which requires the standard at its own version.

Composer reads the standard and the validator separately, so two moves of `main` never reach a project at once. This `composer.json` therefore refuses `checkablelaw/vcrs-php` on `dev-main`. A draft is installed from the branch `draft-{version}`, which carries the same name in both repositories, and a release from its tag. The validator requires the standard at `self.version`, so Composer pairs only equal names. In a clone, Composer would take a draft branch for a feature of `main` and name it `dev-main`, so `non-feature-branches` in both `composer.json` files names the draft branches. When a change to the draft makes one package fail with the other's earlier commit, give both repositories a new branch name instead of moving the branches. Keep a published draft branch, because lock files name its commits.

9. The first change after the tag moves the folder to the next pre-release, `0.1.0-beta.2` after `0.1.0-beta.1`, through steps 1 to 5 and the README's line on the version in the folder, and opens a new `## [Unreleased]`, in the commit that makes the change. Until then there is no next version: the folder is the release and the site offers no draft. `vcrs:release` prints this step. The current text carries a released number only while it is that release, byte for byte: `StandardTest` fails on the first change under it.

## Jurisdiction files and annexes

No annex is drafted from a jurisdiction file until every citation in that file has been checked against its original. Checked: `jurisdictions/at.md`, `be.md`, `cz.md`, `de.md`, `fi.md`, `ie.md`, `it.md` and `pl.md`. The other files are not yet; Annex NL and Annex PT were checked citation by citation against the originals themselves.

- `vcrs-verify-sources` checks a file's citations against the originals: a jurisdiction file, an annex or the core.
- `vcrs-draft-annex` drafts an annex from a checked jurisdiction file with `annexes/_template.md`.
