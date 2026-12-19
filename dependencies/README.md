# AOSAR third-party dependencies

[简体中文](README.zh-CN.md) · [Register](registry.csv) · [Delivery review](REVIEW.md)

## Daily development

- **No dependency changes?** No form or manual check is needed.
- **CI, tools, documentation builds and host tests** need a source and license
  check and one entry in the consuming repository. Reuse the same row across
  workflows. Action tags such as `@v7` are fine. On upgrade, check for changed
  terms and update the version and evidence. Remove the row after the last use.
- **Firmware, customer delivery or proprietary sublicensing** require a rights
  decision first. Reference the PR or internal decision. Use the
  [short form](REVIEW.md) only if helpful.
  Classic records CMock, Unity and CException separately for tests. Check
  notices again before giving customers the test binaries.

Pause affected uses when origin or terms are unclear or conflicting. Keep
vendor SDKs, MCAL and customer material outside the repository. Review code,
templates and static assets incorporated in tool output separately.

## Direct dependencies

Use one row per source and version in `dependencies/registry.csv`. Record the
most restrictive applicable use when sharing an input. For example, a Git
revision used in both CI and firmware needs just one runtime decision
covering both uses. A revision shared by `tests/` and `tools/` only needs
one development row (`test`, `tool` or `build`). Adding a product use
requires a new decision.

- `scope` takes ci, docs, test, build or tool. Use runtime for running product
  code, ship for bundled material and commercial for proprietary sublicensing.
- `source` and `revision` follow the declaration. Use the GitHub URL and
  version tag or commit for Actions, PyPI project URL and version for Python,
  and the upstream URL and indexed Git commit for submodules. GitHub repository
  roots match regardless of case or a trailing `.git`. Action subpaths stay
  distinct. The release CSV keeps each declaration's original URL.
- `license` takes an identifier such as `MIT`, an expression such as
  `MIT OR Apache-2.0` or a documented `LicenseRef-…`. Link upstream terms
  in `evidence`. The check rejects common placeholders, misplaced parentheses,
  missing operands and empty `LicenseRef-` identifiers. Verify the actual
  licenses and their compatibility during review.
- Leave `review` blank for development. For runtime, ship and commercial, cite
  a positive decision with an HTTPS link or an ID like `PR-42` or
  `review-2026-07` (alphanumeric prefix starting with a letter, then
  hyphenated numbers). Keep contracts and personal data private.
  Reassess changes in use, rights or version.

Classic records its site distribution as a group in
[the site inventory][site] and [the distribution review][decision].
Keep the build tools in the CSV. Review bundled libraries, icons, search
sources and optional coverage assets together when they change. Keep the
site inventory with the release evidence. The offline site includes a copy
of the matching inventory. A new use needs its own review.

## Checks and releases

Run offline from the repository root with Git and Python 3.10+.

```sh
python tools/check_dependencies.py
python tools/check_dependencies.py --release
```

Development checks flag tool version drift, missing and obsolete entries as
warnings. Unclear licenses, scope conflicts or missing delivery decisions fail.
The main project runs admission CI. Classic checks once in Linux host CI.
Pages checks the site independently. Its inventory is separate from the CSV
printed by `--release`.

Release checks require initialized recursive submodules and matching entries.
They print CSV by declaration path.

- Give each Action its own line, e.g. `- uses: actions/checkout@v7`.
  Inline mappings and multiline Action references are unsupported.
- Pin Python packages as `name==version` in `requirements.txt`, `requirements.in`
  or `.txt` and `.in` files under `requirements/`. Files such as
  `requirements-dev.txt` and `test-requirements.txt` are checked when they
  contain package declarations. Keep prose outside `requirements/`.
- A `pyproject.toml` containing only Ruff, Black or isort settings needs no
  register entry. On Python 3.10 the exemption covers simple Ruff and Black
  line-length settings only. Dependency or build declarations, unknown
  sections and unreadable TOML need review before release.
- Resolve unsupported manifests, CMake downloads and vendored copies before
  release. A `find_package` lookup alone is advisory. The system Threads
  lookup is silent.

Checks cannot authenticate decisions or find all indirect dependencies.

At delivery, reconcile actual packages, link maps and build records. Complete
the version snapshot, transitives, SBOM, notices and required source. Tags can
move. Record resolved Action commits from run logs when replay matters.
Separate third-party rights from proprietary grants on project-owned code.

Maintain the checker in the main repository. Sync changes to consumers and run
`python -B tools/test_dependencies.py`.

[site]: https://github.com/aosars/aosar-classic/blob/main/docs/site/third-party.json
[decision]: https://github.com/aosars/aosar-classic/blob/main/docs/third-party.md
