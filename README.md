# ArchForesight
This is a research designed to understand when a system ages by asking two questions: is the architecture still relevant for the current purpose, and if not, whether the system could change and how?

## Purpose
Every architecture reflects the constraints that existed when it was designed. As time passes, load patterns may change, dependencies would become old, and the initial assumptions may become obsolete.
As the time passes the maintainers may not realize that the changes necessary are to big and expensive to write.

We are trying to detect earlier such problems when changes would be more manageable like: a small refactoring, architectural bounday violations, replacing a dependency. This is mostly right now a manual process and we want here to determine if the system could be changed earlier with reduced effort.

We want to investigate open-source projects because their code, history and design decisions are public. Our goal is to develop reusable methods, indicators and engineering checks that help teams identify emerging architectural and technological risks and make informed modernization decisions across different technology stacks. Our long-term goals and principles are presented in this document [mission](docs/MISSION.md).

## Audience
- Architects, engineers and maintainers who maintain such systems.
- CTOs and engineering leaders help them to decide when the modernization is feasible.
- Researchers and tool builders who are working on software evolution.

## Research Areas
| ID | Theme | Question |
| --- | --- | --- |
| RT-01 | Suitability | Is the current architecture still suitable when requirements, technology and operating conditions change? |
| RT-02 | Early warnings | How can we find signals about emerging risk, erosion or declining quality and feasability before it becomes hard to change? |
| RT-03 | Balance | Are complexity, capabilities and resource fit for the actual use? Do we need to act now or soon? |
| RT-04 | Modernization decisions | Shall we change the system? When? How much? |
| RT-05 | Generalization | Can we extend the findings, indicators and strategies to other systems? |
| RT-06 | Alternative architectures | Can we suggest alternative architecture patterns which would be mare suitable in the future? |
| RT-07 | Technical Fesability and Ecosystem Maturity | Is it possible to detect the long-term viability of programming languages, frameworks, platforms and technology ecosystems, and forsee when their evolution needs further investigation or adopting alternatives? |

The most important risks are the technology, security, concentrated knowledge by few people, fragmentation, integration, data, operations, knowledge and cost.

### First Investigation: Early Warnings
We begin with RT-02. Here the goal is to identify early signs of decline of architectural or technology fit, find out if the information is available early, find normal evolution, and determine whether such signs are correct and can be reused. We can add here the dependency changes within the architecture, in the programming languages, frameworks, platforms and ecosystems. Our first study here is [AF-001 (Apache Airflow)](investigations/AF-001-airflow/README.md).

## Procedure
There are platforms like AWS Transform that analyze, prioritize and transform code at scale. Our focus here is to provide the early information whether to change, when, and by how much. We do not try to establish something new but to leverage the existing work on evolutionary architecture, architectural debt, repository mining and architecture erosion; see [research foundations](docs/REFERENCES.md).

We try to choose projects which are representative for this area, with usable history and a small scope to help our research. We analyse the system and its history, identify emerging risks, test indicators against the existing results, translate the findings into checks, look at the options for responding, and transfer what we learn into the next investigation. Everything we discover should be reproducible, and we try to discover other explanations before delivering conclusions. Certain indicators could give us reason to look deeper, but not necessary to draw the conclusion to modernize. The result could be to keep the current architecture which can be a valid outcome.

our expectation is to detect a risk areas, tested indicators, independent architecture reviews, reproducible experiments, reusable tools and modernization strategies. The details are in the [research methodology](docs/METHODOLOGY.md).

## Basic rules
We respect project licenses and maintainers' time, and we try to understand the context before judging a design. We avoid collecting contributor data and publish the results without identifying any personal data. We separate the evidence from opinion, and we report vulnerabilities privately. See the [engagement policy](docs/ENGAGEMENT.md) and [security policy](SECURITY.md).

## Contributions
| Channel | Use it for |
| --- | --- |
| [Discussions](https://github.com/archforesight/archforesight/discussions) | Questions, ideas and technical reviews |
| [Issues](https://github.com/archforesight/archforesight/issues) | Investigations, errors and reproducibility problems |
| [Pull requests](https://github.com/archforesight/archforesight/pulls) | Evidence, corrections, experiments and code |
| [Email](mailto:archforesight@gmail.com) | Anything private |

**Founder and maintainer:** @acuzil. We welcome contributions of any kind and they are will be credited. Start with the [contribution guidelines](CONTRIBUTING.md) and [code of conduct](CODE_OF_CONDUCT.md). This is a volunteer effort, so replies can take a while.

## Status
Preliminary investigations. There is no finalized assessment yet. No indicator was validated, and we don't have any results.

## License
Code is licensed under [Apache-2.0](LICENSE). Documentation and other non-code content are licensed under [CC BY 4.0](LICENSE-docs). Third-party material keeps its own license and attribution requirements.