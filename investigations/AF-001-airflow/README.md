# AF-001: Early detection of abstraction leakage

**Research theme:** RT-02 (Early warnings)  
**Subject:** Apache Airflow  
**Status:** Proposed exploratory investigation  

## Research questions

- **RQ1:** Did references from core Airflow modules to concrete executor implementations show a measurable trend before executor coupling was first documented as an architectural concern?
- **RQ2:** How does the same indicator behave for other pluggable abstractions that did not go through a comparable decoupling?

## Objective

Find out whether growing implementation-specific coupling across architectural boundaries can serve as an early warning, and whether it is worth turning into a reusable engineering check. With a single project, we report what we observe; we don't claim predictive accuracy or general applicability.

## Scope

The investigation covers the executor abstraction and two candidate comparison abstractions:

- Secrets backends.
- Task logging handlers.

Before measuring, check that they are architecturally comparable: a base class or interface, several concrete implementations, and selection through configuration. Search them for equivalent coupling problems and modernization initiatives. An abstraction without documented modernization is not necessarily a healthy abstraction. If a comparison abstraction turns out to have the same kind of coupling problem, treat it as an additional case, not as a comparison.

The primary sample is the first release of each minor version from Airflow 1.10.0 through 2.5.0, plus 1.10.10, where secrets backends were introduced. Because the 1.10 line spans more than two years, also measure the remaining 1.10.x releases as a secondary sample to check how sensitive the results are to sampling; the evaluation criteria apply to the primary sample only. Use the same releases for every applicable abstraction. Measure the minor releases from 2.6.0 through 2.10.0 separately to examine the modernization outcome.

Releases published after the recognition date count as post-recognition. With the provisional date below, the pre-recognition window ends at 2.4.0 (19 September 2022), and 2.5.0 (2 December 2022) falls after it.

Record exact release dates, Git tags and commit hashes. Missing or inapplicable observations must not be treated as zero.

## Reconstructing architectural boundaries

For each release, determine architectural boundaries using only information available at that time:

- Source structure and package organization.
- Version-specific documentation and design decisions.
- Base classes, interfaces and extension mechanisms.
- Concrete implementations and their registration mechanisms.

Define core as shared production code outside implementation-specific components; tests, examples and documentation are excluded. Record the classification and the evidence behind it for each release.

Do not use AIP-51 or later architectural documentation to reconstruct earlier architectural intentions.

## Establishing first recognition

First recognition means the earliest recoverable public evidence in which a maintainer explicitly identifies implementation-specific executor logic in core as a design or extensibility problem.

Search:

- GitHub issues, pull requests and discussions.
- Apache Airflow development mailing list archives.
- Historical Apache Jira issues.
- Architectural proposals and available revision histories.

Search for executor coupling, hardcoded executors, custom executor limitations, executor extensibility and concrete executor names.

Record search terms, sources, dates and qualifying evidence. Distinguish problem recognition, formal modernization proposals, implementation and completion.

On 24 October 2022 the decoupling was formally proposed, in a GitHub discussion and on the development mailing list. A formal proposal implies the problem was already recognized, so this date is an upper bound and our provisional recognition date. Earlier qualifying evidence takes precedence. If historical evidence is incomplete, report the earliest documented recognition found rather than claim the actual first recognition.

## Measurements

Distinguish implementation-specific behavior from legitimate implementation selection, registration and configurable defaults.

| ID | Measurement |
| --- | --- |
| M01 | Number of implementation-specific reference occurrences in core modules. |
| M02 | Percentage of core modules containing implementation-specific references. |
| M03 | Number of implementation-specific references per concrete implementation. |
| M04 | Percentage of possible core-module-to-implementation relationships that exist. |

M04 is the primary normalized indicator. It counts each distinct module-to-implementation relationship once and divides the result by the number of eligible core modules multiplied by the number of concrete implementations known at that release.

Measure imports, class references, hardcoded identifiers such as executor names compared as strings, and implementation-specific conditional logic. Ignore comments and docstrings. Record legitimate defaults, registration references and unresolved references separately.

Retain raw counts, core module counts, implementation counts and source lines of code.

## Initial predictions

We expect:

- Implementation-specific coupling to increase before documented recognition.
- Configuration, scheduling and command-line components to contain a substantial share of the coupling.
- Comparable abstractions to show different coupling trends where equivalent architectural constraints are absent.
- Relevant coupling to decline after decoupling.

We already know how the executor story ended, so these predictions are exploratory.

## Evaluation criteria

Fix these experimental criteria before extracting measurements:

| Criterion | Initial definition |
| --- | --- |
| Sustained trend | M04 increases over three consecutive applicable release observations, with a cumulative relative increase of at least 20%. For a zero starting value, require a positive increase that persists across those observations. |
| Useful lead time | The warning is available at least 90 days before documented recognition. |
| Additional value | The increase can't be explained by growth in core modules or concrete implementations alone, and it tells us more than raw counts and simple previous-value comparisons. |
| Discrimination | The same warning criteria are applied to the comparison abstractions without adjustment. |
| Modernization response | Relevant implementation-specific coupling decreases after the intervention. |

Don't adjust the criteria afterwards to match the known outcome. Report insufficient observations, false alarms, missed signals and inconclusive results.

These are experimental criteria, not validated warning thresholds.

## What could distort the results

Account for:

- Module moves, renames and changing package boundaries.
- Architectural restructuring, such as the provider split in Airflow 2.0 (AIP-8) and the later move of executors into provider packages, both of which change what counts as core.
- Growth in codebase size and in the number of implementations, which changes the M04 denominator.
- Legitimate defaults and registration mechanisms.
- Dynamic Python references that static analysis may miss.
- Incomplete documentation and historical records.
- Differences in responsibility and maturity between abstractions.
- Prior knowledge of the modernization outcome, and the limits of a single-project investigation.

Manually check a sample of detected and excluded references to estimate false positives and misses. Document classification decisions and measurement limitations.

## Deliverables

- Historical architectural boundary definitions.
- Recognition and modernization timeline with supporting evidence.
- Reproducible extraction and measurement scripts.
- Release-level measurement data and visualizations.
- Investigation report, including negative or inconclusive findings.
- A prototype advisory check, if the measurements prove meaningful enough.

The investigation follows the ArchForesight [methodology](../../docs/METHODOLOGY.md) and [engagement policy](../../docs/ENGAGEMENT.md). It needs no contributor-level data. Before publishing the report, we will offer the Airflow maintainers a chance to correct facts and add missing context.

## References

- [Apache Airflow repository](https://github.com/apache/airflow)
- [Executor decoupling proposal on GitHub (24 October 2022)](https://github.com/apache/airflow/discussions/27241)
- [AIP-51: Removing Executor Coupling from Core Airflow](https://cwiki.apache.org/confluence/spaces/AIRFLOW/pages/231118379/AIP-51%2BRemoving%2BExecutor%2BCoupling%2Bfrom%2BCore%2BAirflow)
- [AIP-8: Split Providers into Separate Packages for Airflow 2.0](https://cwiki.apache.org/confluence/spaces/AIRFLOW/pages/100827303/AIP-8%2BSplit%2BProviders%2Binto%2BSeparate%2BPackages%2Bfor%2BAirflow%2B2.0)
- [Airflow development mailing list](https://lists.apache.org/list.html?dev@airflow.apache.org)
- [Historical Airflow Jira](https://issues.apache.org/jira/projects/AIRFLOW)
- [Airflow release notes](https://airflow.apache.org/docs/apache-airflow/stable/release_notes.html)