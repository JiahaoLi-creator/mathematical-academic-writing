# Public Maintenance Boundary

This repository is the public runtime distribution of the accepted v0.4.6 skill. It does not
contain the full private release harness.

Source PDFs, extracted text, evidence registries, blind oracles, source-derived notebook fixtures,
detached approvals, evaluator outputs, signing keys, and trust configuration remain private.

## Public checks

Run:

```bash
python3 -B scripts/verify_public_core.py
```

The check enforces the closed 33-file public allowlist and the accepted seventeen-file core binding
in `provenance/public-release.v1.json`, plus link and limited credential/path checks.

## Behavioral changes

Changes to `SKILL.md`, `agents/openai.yaml`, `references/`, or `project_profiles/` require a new
accepted private candidate and a new public provenance record. Documentation-only changes may
retain the core binding only while all seventeen runtime files remain byte-identical.

The public v0.4.6 runtime is derived from accepted, signed private candidate
`candidate-e235dcc9f11ada19`. Sixteen files are byte-identical. The sole sanitization removes three
local PDF link targets from `references/statistical_source_map.md`, preserving link labels,
bibliographic facts, locators, and routing rules. The exact transformation is bound in provenance.
No additional runtime alteration is authorized by that path-sanitization policy.

The private candidate changes the writing rules, so it was evaluated again in fresh contexts. It
passed one full 4+4 evaluation, completed on 2026-12-23: 118 cases and 362/362 semantic assertions.
This is one passing run, not an estimate of how often the skill passes. Public packaging checks are
not a new behavioral evaluation.

The JSON files under `tests/` are notice-only placeholders. They contain no private cases,
expected answers, evaluator outputs, or source-derived fixtures.

Since v0.4.5 packaging revision r2, the Markdown destination scan also covers ordinary
reference definitions. It conservatively checks all matching one-line labels with same/next-line
destinations, including unused definitions and code examples. Destinations may be bare or
angle-delimited. Review nested definitions, multiline labels, raw HTML, and autolinks separately.
The checker does not render CommonMark, fetch external URLs, or run an exhaustive secret scan.
Since v0.4.6, a provenance core entry that is not an object is reported as a JSON error.
The failed v0.4.5 r1 artifact and its independent review remain outside this public distribution.
