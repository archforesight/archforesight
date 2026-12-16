# Mission

## Ambition

 We want to discover whether an architecture is still valid to be a normal part of engineering work, not something that happens only once a system is already in trouble. The aim is to help teams adapt their systems before architectural and technological constraints become hard to undo.

## Assumptions

Architecture is a set of decisions shaped by the requirements, constraints, knowledge and technology of their time. When these change, or new evidence becomes available, the decisions deserve another look. We want to understand when a decision stops fitting, why, how early that can be seen, and which response gives the most value for the effort.

Modernization is a decision, not an obligation.

- **Context decides.** No architecture or technology is better in every situation.
- **Act while there are options.** Look at emerging constraints while there are still several ways to respond, not just one expensive one.
- **Change must pay for itself.** The expected benefit has to justify the cost, complexity and risk.
- **Keep what works.** Retain existing capabilities and investments for as long as they still serve the system.
- **Follow the evidence.** Back claims with evidence, question popular patterns without technology or vendor bias, publish negative results and change our conclusions when the evidence says so.

## Success Criteria

Our work should help engineering teams:

- Spot architectural and technological risks while there is still time to act.
- Tell real modernization needs apart from trends and change for its own sake.
- Make decisions they can defend about keeping, adapting or replacing parts of an architecture.
- Find better architectural alternatives.
- Apply what we learn to systems beyond the ones we studied.

We measure success by how well our findings hold up and how useful they are in practice, using the evidence levels in the [methodology](METHODOLOGY.md). We don't measure it by the number of modernization recommendations we make.

## Follow-up

As we investigate and validate indicators, we want to progressively turn them into practices teams can use in their existing workflows:

- A catalogue of tested early-warning indicators, covering both a system's own evolution and the technology ecosystems it depends on.
- Configurable checks with documented criteria, baselines, thresholds and the conditions under which they apply.
- Scheduled or continuous checks that flag emerging risks with the supporting evidence and suggest what to investigate next.
- Support for deciding when to modernize, how much, and which alternatives to consider.
- A feedback mechanism that captures investigation outcomes, false alarms and the effectiveness of interventions to improve future checks.

These capabilities should integrate with existing engineering tools and CI/CD platforms, be adaptable across technology stacks, and reuse existing tools where practical. A flag supports an architect's judgment; it never triggers modernization on its own. We'll evaluate the usefulness, accuracy and operational cost of these checks through application to real systems.

## Notes

Research themes and current priorities are in the [README](../README.md). Procedures and validation requirements are in the [methodology](METHODOLOGY.md).