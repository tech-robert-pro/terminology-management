# Quarterly Terminology Audit — Method

> The production-tested audit behind the compliance figures cited across
> this portfolio. De-branded method documentation; the companion case
> study in [llm-tool-examples](https://github.com/tech-robert-pro/llm-tool-examples)
> records the same workflow from the deployment perspective.

## Why an audit at all

Hand review caught drift reactively — a translator or reviewer noticed an
inconsistency, someone fixed that instance. What was missing was a
repeatable measurement: *what percentage of sampled terms are actually
compliant, quarter over quarter* — so drift could be caught systemically
and the number defended to stakeholders.

## The method

1. **Pinned prompt.** The audit prompt is version-controlled. A quarter's
   audit runs on exactly the prompt version it was validated against —
   a prompt edited mid-cycle would silently change what "compliant"
   means.
2. **Versioned glossary.** The checker reads one pinned glossary version
   (exported from `glossaries/`), so a glossary edit never re-biases an
   in-flight audit.
3. **Seeded sampling.** Guides are drawn randomly within product lines
   using a recorded seed — the sample is reproducible and selection bias
   is demonstrably absent.
4. **Structured deviation log.** One row per flag: date, guide, term found,
   preferred term, count, severity. The compliance percentage is *computed
   from the log* — never asserted.
5. **Fixed counting rules.** Edge cases (labels that follow OS
   conventions, device-specific boilerplate) are excluded under a written
   rule applied identically every quarter.
6. **Human triage.** Every flagged term flows to a human for severity
   classification and glossary feedback. The LLM scans; it never decides.

## Results (three consecutive quarterly audits)

- Compliance held between **93% and 99%** against a **90% target**.
- The deviation log identified a **template-level root cause**: guides
   built on an outdated template carried the same stale wording. Fixing
   the template once eliminated the deviation class for all future
   guides — the audit's best outcome was a fix that no longer required
   the audit to find.

## Relationship to the rest of this repo

The master glossary and deprecated-terms list (`glossaries/`) are the
pinnable sources this audit consumes. The approval workflow
(`workflows/approval-process.md`) is what keeps the glossary trustworthy
enough to audit against. The audit is the measurement layer that proves
the whole system works — see the Results section of the main README.
