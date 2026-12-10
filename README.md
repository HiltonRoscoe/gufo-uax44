# gUFO-Unicode Character Database

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/uax44#`. Turtle prefix `uax44`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary.

The pinned edition is Unicode Standard Annex #44, *Unicode Character Database*, revision 38, dated 2026-09-02, for Unicode 18.0.0. This version is <https://www.unicode.org/reports/tr44/tr44-38.html>. The pin is `references/tr44-38.html`. No corrigendum of revision 38 is pinned. The gate re-extracts that HTML file and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. The annex states no RFC 2119 requirement sentence, so the provisions table is empty.

The ontology is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The pinned annex text remains the Unicode Consortium's.

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` and `cq/properties-cq.ttl` are the question list. A negative is an inconsistency probe. A phase passes only when all of them pass. The sibling checkout `../gufo-markup` supplies the markup import.

Definitions in the Turtle are original wording. `uax44:specQuote` is declared and unused. Ordered walks, such as a loose-match character transform or a validation pass, are recorded with an expressivity rationale. They are not classes.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

```
references/tr44-38.html          pinned edition
ontology/foundational.ttl        spine. Imports gUFO and markup. No domain class
ontology/foundational-abox.ttl   the annex, and T4 citations
ontology/properties.ttl          property types, the property table, value sets
ontology/references.ttl          T2 citation records. Not reasoned
ontology/clauses.ttl             leaf manifest
ontology/coverage.ttl            one Coverage- entry per leaf
ontology/extracted-manifest.txt  re-extraction of the pin
ontology/provisions.tsv          requirement rows from that extraction
cq/                              competency-question catalogs the gate executes
docs/clause-map.md               clause to phase map
tests are under src/test/java
skills/ontology-inconsistency-triage/
ci/gate.ps1
```

`ci/upstream.lock` names `main` for gufo-coverage, gufo-harness, and gufo-markup. Callers of gufo-ci use `@main`.
