# Contributing to AOSAR

[简体中文](CONTRIBUTING.zh-CN.md) | English

This is the canonical contribution and change-record policy for the AOSAR
repositories. `aosar` owns shared policy and project direction; `aosar-classic`
owns Classic design, code, tests, and its own changelog. Change this policy here
and link to it elsewhere instead of copying it. The two language editions are
equivalent: update both in the same change and resolve disagreements in review.

AOSAR-owned code and documentation use [Apache-2.0](LICENSE). Submit only material
you are entitled to contribute under these terms. Do not submit vendor SDK/MCAL
sources, proprietary product information, or material you are not entitled to
share. External operating systems, SDK/MCAL components, AUTOSAR specifications,
and other third-party material retain their own terms; this repository does not
relicense them. Review provenance and licensing before accepting contributions.

## Third-party dependencies

For dependency changes, follow the [shared policy](dependencies/README.md)
and update the [local register](dependencies/registry.csv).
Tools and host tests need no form.
Reference a rights decision for firmware, delivery or proprietary sublicensing.
CI runs routine checks. Before release, verify declarations with
`python tools/check_dependencies.py --release`.
Sync checker changes to consumers and run `python -B tools/test_dependencies.py`.

Ruff is optional. The root `pyproject.toml` sets a 100-character line length
for Python formatting.

## Propose and review changes

Explain the problem, scope and user impact. Before designing a BSW interface
or configuration, check the applicable requirements in the target release.
Identify their conditions, project limits and deviations. Define expected
behavior and acceptance cases before implementation. Distinguish proposals
from verified behavior.

Use a focused branch and the PR checklist. Chinese and English are both welcome
in discussion, descriptions, commit messages, and PRs. Update English/Chinese
documentation together; do not translate API identifiers or command syntax.
Draft PRs are appropriate while design or validation remains unresolved.

## Commit messages

Use [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/).
The project format for authored commits and PR titles is:

```text
type(optional-scope)!: 简明描述或 concise description

Optional body explaining why and observable effects.

BREAKING CHANGE: incompatible contract and migration, when applicable
```

Scope and `!` are optional. Separate a body or footer from the subject with a
blank line. Mark a breaking change with `!`, a `BREAKING CHANGE:` footer, or a
`BREAKING-CHANGE:` footer; any commit type can be breaking. Explain the old/new
contract and migration in the body/PR even when `!` alone is used. This is a
project review requirement, not an extra footer requirement of the specification.

Our type vocabulary is `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `build`,
`ci`, `style`, `chore`, and `revert`. This vocabulary is a project choice, not a
closed list imposed by the specification. Prefer lowercase types for consistency;
parsing is case-insensitive. A scope can name a module or concern, for example
`canif`, `config`, `host`, or `architecture`. Chinese descriptions are welcome.

Examples of hypothetical future changes (not current capabilities):

```text
feat(canif): handle receive indications for reviewed routes
fix(config): reject an out-of-range route identifier
docs(architecture): 明确尚未决定的执行上下文
refactor(config)!: remove the legacy configuration field

BREAKING-CHANGE: replace the old field with the reviewed schema; regenerate configuration
```

Group changes by purpose and fold review fixes into the corresponding
unpublished commits. Rewriting published history requires explicit approval
from the repository owner. Pre-policy history is not retroactively linted.
Git-generated merge/revert messages are exceptions to the
authored-message convention; an authored revert may use `revert:` and identify
the reverted commit and resulting behavior in its body.

No merge method is mandated or configured by this document. A conventional PR
title alone does not validate commits: with squash, review the final squash
message; with rebase/merge, review authored commits that will enter history.
Maintainers apply the applicable review before merging.

## Release workflow

Routine PRs need no changelog edits. Before a release, maintainers summarize
user-visible changes by hand in [English](CHANGELOG.md) and
[Chinese](CHANGELOG.zh-CN.md). Follow
[Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/), omit empty
categories and describe migration steps for incompatible changes.

1. Below `## [Unreleased]`, add one `## [X.Y.Z] - YYYY-MM-DD` section per
   release. Use the same version and calendar date in both files. Use `###`
   for categories and include at least one visible bullet in each edition.
   Use inline links with absolute URLs so links work in the release body.
2. Review both editions for completeness, matching content and working links.
   Update both README version badges and commit the release changes before tagging.
3. Push a new `vX.Y.Z` tag in the repository being released. The
   [release workflow](.github/workflows/release.yml) publishes the full
   English and Chinese sections for that version in one GitHub Release.

The workflow checks the version, date and presence of a nonempty unordered
list in both files. Before publishing, it verifies that the remote tag still
points to the commit that triggered the workflow.

Protect release tags against updates and deletion. Publish corrections under
a new version.

## Versioning and validation

No software release is declared.
[Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html) is a proposed
release
scheme; the pre-1.0 compatibility policy and first release version are undecided.
Approve them before the first tag. Commit types and breaking markers provide
input for that decision, not an automatic version bump. CMake's `0.0.0` is a
skeleton project value, not a published release.

Run the documented build/tests for code changes and review bilingual facts,
relative links, licensing status, and architectural claims.
