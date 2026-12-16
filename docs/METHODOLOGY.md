# Methodology

We investigate real software systems, identify emerging architectural and technological risks, and develop practical ways to detect and address them continuously.

## 1. Explore

Select a project based on its relevance, accessible development history, quality of evidence, manageable scope and a license that allows this kind of work.

- Review architecture documentation, design decisions, specifications and roadmaps.
- Explore source code, component boundaries, interfaces and dependencies.
- Examine release history, issues, pull requests, mailing lists and design proposals.
- Investigate the evolution of underlying technologies and their ecosystems.
- Record missing or unreliable evidence. The absence of documented problems does not mean that architectural problems are absent.

Prefer projects with traceable architectural decisions, but recognize the selection bias this introduces. Findings from well-documented projects may not transfer directly to systems with limited documentation. Record the case choice and the explanation.

## 2. Identify

Look for changing requirements, emerging constraints, outdated assumptions and opportunities for improvement.

Don't rely on commit messages alone; combine them with structural and historical evidence:

| Method | Purpose |
| --- | --- |
| Structural snapshots | Compare dependency graphs and architectural boundaries across releases. |
| Architecture recovery | Reconstruct architectural structure when documentation is missing or outdated. |
| Change coupling | Identify components that frequently change together using file-level change history. |
| Dependency history | Track technology adoption, replacement and dependency evolution through manifests and release tags. |
| Decision history | Understand architectural changes through proposals, issues, reviews and discussions. |
| Ecosystem monitoring | Track technology support, compatibility, maintenance and emerging alternatives. |

Combine evidence from multiple sources. Distinguish documented facts from architectural interpretations and unknowns.

## 3. Experiment

Develop repeatable measurements and warning criteria using existing tools where possible.

Before measuring, write down the question, each indicator's hypothesis and calculation, its expected direction, likely confounders and what result would count as a warning. Label anything decided after seeing the data as exploratory.

- Apply measurements to successive historical versions.
- Establish baselines from periods of normal evolution, and compare against simple baselines such as size or the previous value.
- Set thresholds on calibration periods only, never on the outcome being tested.
- Manually check a sample to confirm that a measurement reflects the intended problem rather than a coding convention.
- Compare signals with independently documented architectural problems and decisions.
- Check whether warnings could have appeared before the problem was recognized.
- Test against separate periods or comparable systems, including cases where modernization was unnecessary.
- Record false alarms, missed risks, warning lead time and limitations.
- Assess whether an indicator provides useful information beyond simpler, less expensive checks.

### Avoiding hindsight

At each historical cutoff, use only information that was available at the time. Issue labels, documentation, diagrams and thresholds created later must not leak into earlier periods. Be clear whether a warning came before the problem was recognized or only before it was acted on. If historical versions can't be recovered, say so.

With a single exploratory case, report what was observed, not predictive accuracy or general applicability.

### Repository analysis checklist

Before interpreting historical measurements, account for:

- Squash merges, merge commits and rewritten or incomplete history.
- File renames, moves and architectural restructuring.
- Bulk formatting, mechanical refactoring and automated changes.
- Generated code, vendored dependencies and unrelated files.
- Changes in repository structure, size and development practices.

Document filtering rules, measurement units, analyzed revisions and tools so that results can be reproduced. Minimize personal data collection and follow our [engagement policy](ENGAGEMENT.md).

## 4. Integrate

Turn useful indicators into configurable checks with documented criteria, baselines, triggers, applicability conditions and execution frequency.

Run checks continuously, periodically or when relevant changes occur. Retain measurement history to identify trends and persistent deviations.

Notifications should explain what was detected, provide supporting evidence, communicate uncertainty and suggest what to investigate next. Avoid repeated notifications for unchanged conditions.

Evaluate the execution cost, maintenance effort and usefulness of each check. Experimental checks remain advisory until their reliability has been established.

## 5. Respond

An indicator points at something worth investigating; it is not a diagnosis. Evaluate alternatives: retain, simplify, adapt, prepare for migration or replace.

Consider the benefits, costs, risks, timing and reversibility of each option. Assess them separately rather than combining them into a single risk score. Recommend changes only when justified; retaining the architecture or monitoring it is a valid outcome.

## 6. Learn and reuse

Publish findings, measurements, implementations and limitations. Invite independent review and use investigation outcomes to improve future checks.

Distinguish proposed indicators, observed findings, independently reproduced results and findings evaluated across multiple cases.

Retain negative results and identify the conditions under which findings can be reused.

Maintain reusable investigation methods, indicator definitions and executable checks. Refine or retire indicators that no longer provide sufficient value.

See our [research foundations](REFERENCES.md) for supporting research and techniques.