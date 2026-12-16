# Research foundations

This is a starting reading list, not a systematic review. What we're trying to add is the link between early warning signs, architectural assumptions that stop holding, and modernization decisions sized to the actual problem. Whether that link is new or useful still has to be shown.

## Papers and books

| Work | Why it matters here |
| --- | --- |
| Kazman, Klein & Clements (2000), [ATAM: Method for Architecture Evaluation](https://sei.cmu.edu/library/atam-method-for-architecture-evaluation/), SEI | Evaluating an architecture against its quality-attribute trade-offs. |
| Roeller, Lago & van Vliet (2006), [Recovering architectural assumptions](https://doi.org/10.1016/j.jss.2005.10.017) | Uncovering the assumptions behind architectural decisions. |
| Ford, Parsons & Kua (2017), [Building Evolutionary Architectures](https://www.oreilly.com/library/view/building-evolutionary-architectures/9781491986356/), O'Reilly | Evolving an architecture in small, guided steps, with fitness functions to keep it on track. |
| Besker, Martini & Bosch (2018), [Managing architectural technical debt: A unified model and systematic literature review](https://doi.org/10.1016/j.jss.2017.09.025), JSS 135, 1–16 | A shared model of architectural technical debt and how its parts relate. |
| Li, Liang, Soliman & Avgeriou (2022), [Understanding software architecture erosion: A systematic mapping study](https://doi.org/10.1002/smr.2423), JSEP 34(3), e2423 | What erosion is, how it shows up, why it happens and what it costs. |
| Sas, Avgeriou & Uyumaz (2022), [On the evolution and impact of architectural smells—an industrial case study](https://doi.org/10.1007/s10664-022-10132-7), EMSE 27(4), 86 | How architectural smells develop over time in an industrial codebase, and what they cost. |
| Avgeriou et al. (2024), [Technical Debt Management: The Road Ahead for Successful Software Delivery](https://arxiv.org/abs/2403.06484) | Open problems and where technical debt management should go next (preprint). |
| Carvalho et al. (2026), [Technical Debt Management in Continuous Software Engineering: State of the Art and Research Agenda](https://doi.org/10.1002/smr.70161), JSEP 38(8), e70161 | Managing technical debt continuously, and the open research questions. |

## Mining repository history

| Work | Why it matters here |
| --- | --- |
| Gall, Hajek & Jazayeri (1998), [Detection of logical coupling based on product release history](https://doi.org/10.1109/ICSM.1998.738508), ICSM, 190–198 | Historical change coupling and logical dependencies. |
| Bird et al. (2009), [The promises and perils of mining git](https://doi.org/10.1109/MSR.2009.5069475), MSR, 1–10 | How reliable repository history is, and how to interpret it. |
| Kouroshfar et al. (2015), [A study on the role of software architecture in the evolution and quality of software](https://doi.org/10.1109/MSR.2015.30), MSR, 246–257 | Architecture recovery, cross-module change coupling and software quality. |

## Running and reporting studies

- Runeson & Höst (2009), [Guidelines for conducting and reporting case study research in software engineering](https://doi.org/10.1007/s10664-008-9102-8).
- [ACM SIGSOFT Empirical Standards](https://www2.sigsoft.org/EmpiricalStandards/).

## Practitioner guidance and related tools

- Paul & Wang (2019), [Fitness function-driven development](https://www.thoughtworks.com/en-de/insights/articles/fitness-function-driven-development): a practitioner's take on fitness functions.
- [CodeScene](https://codescene.io/): change history analysis and maintenance hotspots.
- [Arcan](https://docs.arcan.tech/): architectural smells and structural debt.
- [Konveyor](https://konveyor.io/): assessing and transforming applications for modernization.
- [AWS Transform continuous modernization](https://docs.aws.amazon.com/transform/latest/userguide/continuous-modernization.html): recurring analysis, prioritization and automated remediation. We focus on whether, when and how much to change; we're not building a competing transformation platform.

These tools overlap with our questions, and we expect to use some of them in our investigations. Listing them isn't an endorsement, and we're not claiming they lack decision support. Where an existing tool already does the job, we'd rather use it than build our own.