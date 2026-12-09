# lvlath · Organization & community

**The common entry point for algorithm engineering at [lvlath](https://github.com/lvlath).**

lvlath develops mathematical software whose assumptions, results and computational limits remain visible to the caller. The current maintained implementation is [lvlath/go](https://github.com/lvlath/go): a single pure-Go module with domain-oriented packages for graph optimization, numerical computing, time series, fitted inference, stochastic computation, econometrics, indicators, market structure and evaluation.

This `.github` repository has a different responsibility from the algorithm repositories. It maintains the public organization presentation and shared community standards; it does not define a second algorithm API, contain mathematical kernels or own project-specific release policies.

## Repository contents

| File | Responsibility |
| --- | --- |
| [`profile/README.md`](profile/README.md) | Public organization profile: project identity, current capabilities, engineering principles and entry points. GitHub renders it on the organization page. |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Organization-wide expectations for constructive, respectful participation. |
| [`README.md`](README.md) | This repository's scope, navigation and maintenance responsibilities. |

## Where to start

| I want to… | Go to |
| --- | --- |
| Explore the maintained library or choose an algorithm | [lvlath/go](https://github.com/lvlath/go) · [Package index](https://github.com/lvlath/go/blob/main/docs/README.md) |
| Understand package boundaries and interactions | [Package layout](https://github.com/lvlath/go/blob/main/docs/PACKAGE_LAYOUT.md) · [Composition maps](https://github.com/lvlath/go/blob/main/docs/PACKAGE_COMPOSITION.md) |
| Read a public API at a selected module version | [Go Reference](https://pkg.go.dev/github.com/lvlath/go) |
| Learn through complete programs | [Tutorial](https://github.com/lvlath/go/blob/main/docs/TUTORIAL.md) · [Composite examples](https://github.com/lvlath/go/blob/main/examples/README.md) |
| Understand the engineering standard | [UES](https://github.com/lvlath/go/blob/main/docs/lvlath_UES.md) · [AGENTS.md](https://github.com/lvlath/go/blob/main/AGENTS.md) |
| Report a defect or propose a change | [Library issues](https://github.com/lvlath/go/issues) · [Contribution guide](https://github.com/lvlath/go/blob/main/CONTRIBUTING.md) |
| Discuss organization presentation or community standards | [This repository's issues](https://github.com/lvlath/.github/issues) · [Code of conduct](CODE_OF_CONDUCT.md) |

## Governance and maintenance

The organization profile summarizes implemented capabilities; the owning repository and its selected revision define the actual contracts. Keep `profile/README.md` aligned with the public package inventory, source layout and navigation links. Do not present research hypotheses, proposed languages or unpublished features as released functionality.

Algorithm correctness, numerical semantics, API compatibility, testing, security reporting, licensing and releases are governed by the relevant repository. Changes to an algorithm or its contract belong there. For a security concern, follow that repository's current reporting guidance rather than publishing exploit details in a public issue.

Community-wide guidance complements project-specific engineering rules; it does not replace them. The [code of conduct](CODE_OF_CONDUCT.md) defines participation expectations, while mathematical claims and software guarantees must be supported by the owning source, documentation and verification evidence.

## Licensing

The maintained Go implementation is distributed under [AGPL-3.0-only](https://github.com/lvlath/go/blob/main/LICENSE). Check each repository and its notices for the terms applicable to its own contents. This README does not establish a separate organization-wide license or modify those terms.
