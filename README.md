# Terminology Management

> Controlled vocabulary system for hardware documentation: standardized glossaries and terminology conventions across monitor, projector, display, and LED video wall product lines. Reduces translation costs and support friction.

![Status](https://img.shields.io/badge/status-active-brightgreen)
![Localization](https://img.shields.io/badge/localization-glossary%20controlled-blue)

---

## Overview

Terminology drift is the silent killer of documentation quality. When the same feature gets three different names across product lines, customers get confused, translators charge more, and support tickets multiply. This repository holds the controlled vocabulary framework that eliminated that problem for 900+ user manuals over 9 years.

**At a glance:**

| Attribute | Detail |
| :--- | :--- |
| **Role** | Sole author and maintainer |
| **Duration** | Over 9 years of continuous maintenance |
| **Scope** | Multi-product glossaries, term approval workflows, audit method, localization handoff procedures |
| **Product Categories** | Monitors, projectors, large-format displays, LED video walls (DvLED) |
| **Status** | Active |

---

## What's Inside

```
/
├── README.md                          # This file
├── glossaries/
│   ├── approved-terms.md               # Approved terminology list
│   ├── sample-glossary.csv             # Controlled vocabulary spreadsheet
│   └── deprecated-terms.md              # Retired terms with migration notes
├── workflows/
│   ├── term-submission-form.md         # Template for requesting new terms
│   ├── approval-process.md             # How new terms get vetted
│   ├── audit-method.md                 # Quarterly audit: pinned prompt, versioned
│   │                                   # glossary, seeded sampling, deviation log
│   └── localization-handoff.md         # Glossary export for translators
├── product-specific/
│   ├── monitor-terminology.md          # Monitor supplement — sanitized sample
│   ├── projector-terminology.md        # Projector supplement — sanitized sample
│   └── large-format-terminology.md     # Large-format supplement — sanitized sample
└── samples/
    ├── before-after-example.md         # Impact of terminology control (from production)
    └── localization-cost-mechanisms.md # How vocabulary control reduces translation
                                        # cost, and how to measure it
```

The `product-specific/` glossaries are sanitized samples derived from
production supplements: methodology and structure are intact, and specific
product terminology has been generalized (see Notes & Limitations).

---

## Background

Before this system existed, terminology inconsistency created cascading problems:

- **Translation inflation**: Translators charged extra for inconsistent source text, since they couldn't reuse translated segments when the same concept had different names.
- **Customer confusion**: Identical features had different names across product lines (e.g., "On-Screen Display" vs. "OSD Menu" vs. "Screen Menu").
- **Support overhead**: Support teams answered the same questions repeatedly because users couldn't find information using inconsistent terminology.
- **Review friction**: Review cycles stalled on semantic debates rather than technical accuracy.

The constraint shaping the solution was straightforward: one writer maintaining terminology across four hardware product categories, no dedicated localization team, and no enterprise terminology management software budget. Whatever I built had to be manual but scalable.

---
## Approach

Three decisions drove the design.

**1. Master glossary as single source of truth.**
All terminology converged on a central spreadsheet rather than scattered Word documents or InDesign comments. Writers consulted the master before drafting; reviewers checked it during QA.

**2. Product-specific sub-glossaries for edge cases.**
While 80% of terminology overlapped across product lines, the remaining 20% was highly domain-specific. Instead of bloating the master glossary with exceptions, I created product-specific supplements that referenced back to the master.

**3. Localization-first design.**
Glossaries were structured for translator consumption, not just writer reference. Each entry included definition, context examples, and forbidden alternatives.

---

## Auditing at scale

Hand audits don't scale. The quarterly audit method
([`workflows/audit-method.md`](workflows/audit-method.md)) combines an
LLM checker pinned to a specific prompt and glossary version with a
structured deviation log and seeded random sampling. Three consecutive
quarterly audits held compliance at **93–99%** against a **90% target**,
and deviation clustering traced one systemic root cause — an outdated
template — fixed once for all future guides. The deployment story is
documented as a case study in
[llm-tool-examples](https://github.com/tech-robert-pro/llm-tool-examples).

---

## Outcome

- Eliminated **term drift across three product lines** by centralizing vocabulary in a single master glossary.
- Standardized **100+ key technical terms** that appeared consistently across 900+ user manuals.
- Enabled **reusable translation memory segments** that lowered localization costs.
- Quarterly LLM-assisted audits held compliance at 93–99% against a 90%
  target, with a deviation log that traced systemic causes rather than
  chasing instances.

---

## Notes & Limitations

**Sanitized content.** Term definitions and examples have been stripped of brand identifiers and proprietary specifications. The methodology and workflow structure are intact; specific product terminology has been generalized.

**Manual origins, measured outcomes.** This system predates enterprise terminology management platforms. It works because of discipline: glossary consultation before drafting, glossary checks during review, and — since 2026 — a quarterly audit that measures whether that discipline holds (see `workflows/audit-method.md`).

**Enforcement evolved, not disappeared.** Early on, compliance relied on reviewer vigilance with no technical backstop. "What I'd do differently" was lightweight automated term checking; that aspiration later materialized as the LLM-assisted quarterly audit — measurement plus human triage, rather than blind auto-correction.

---

## Related Projects

- [Portfolio and case study](https://tech-robert-pro.github.io)
- [LLM automation tools](https://github.com/tech-robert-pro/llm-tool-examples)
- [Documentation templates](https://github.com/tech-robert-pro/documentation-templates)
- [Documentation wiki](https://github.com/tech-robert-pro/wiki-project)
- [Hardware manual samples](https://github.com/tech-robert-pro/hardware-manual-samples)

---

## License

© 2026 Robert. All rights reserved.

Shared for portfolio and reference purposes. Template architecture and process documentation are my original work. Any content depicting third-party products has been sanitized to remove proprietary information. Not licensed for redistribution or commercial use.

---

<!--
MAINTENANCE
Last reviewed: October 2026
Review cadence: Annually, or when product categories change materially
Contact: tech.robert@protonmail.com
-->
