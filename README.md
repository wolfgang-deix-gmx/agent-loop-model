# agent-loop-model

> **Normative description:** the release pinned by the accepted cutover decision
> [ADR-011](https://github.com/wolfgang-deix-gmx/wdeix/blob/main/docs/adr/adr-011-gate-model-cutover.md)
> (in a private repository; access is restricted)
> describes the gate contract. The immutable release asset retains its original
> `prepared` and `normative: false` metadata; the ADR establishes its normative
> status. This is a description cutover, not an operational gate cutover.
> Do not pin this branch; pin only the release specified by the applicable ADR
> (see [docs/versioning.md](docs/versioning.md)).

A machine-readable and human-readable description of the **gate lifecycle** used
by an issue-driven agent loop: modes, labels, gate chains, classification,
claim pools and label transitions. It contains **no implementation**: no runtime,
no write path, no GitHub access.

The first consumer is the Agent Loop Control Panel (ALCP).

## Contents

| Path | Content |
|---|---|
| [`model/gate-model.json`](model/gate-model.json) | the model file |
| [`schema/gate-model.schema.json`](schema/gate-model.schema.json) | JSON Schema (Draft 2020-12) of the model, including the condition language |
| [`schema/fixture.schema.json`](schema/fixture.schema.json) | JSON Schema of one fixture |
| [`fixtures/`](fixtures) | examples with expected classification and static transitions |
| [`docs/`](docs) | overview, labels, classification, transitions, consumer contract, versioning, provenance |
| [`tools/check.py`](tools/check.py) | structure and coverage check |
| [`tools/conformance/`](tools/conformance) | test-only interpreter and comparison runner; not a consumer runtime |

Start with [docs/overview.md](docs/overview.md).

## Running the check

Requires Python 3.11 or newer.

```bash
python -m venv .venv
.venv/bin/python -m pip install -r tools/requirements.txt
.venv/bin/python tools/check.py
```

On Windows the interpreter is `.venv\Scripts\python`.

The script validates the model and every fixture against their schemas and
checks internal consistency and coverage. It exits `0` on success and `1` on any
finding.

**Exit 0 attests structure and coverage only.** The script computes no
classification. Whether the decision tables produce the fixture expectations,
whether those match the agent-loop evaluator, and whether the tables match
ADR-010, is checked separately with a test-only interpreter before a release.

## Conformance

The interpreter is test-only, not normative, and is not a runtime for consumers.
Point the runner at external copies of the evaluator and label manifest:

```bash
python tools/conformance/run.py --evaluator <path>/gate-contract.lib.sh --label-manifest <path>/gate-labels.manifest.json
```

Exit 0 covers fixture classification, static transition expectations, the
evaluator comparison and label manifest only (D1, D1t, D2 and D5). It does not
replace the ADR, write-path or quorum reviews (D3, D4 and D6). Static transition
pre-checks are never authorisation; external conditions still apply.

## License

[MIT](LICENSE)
