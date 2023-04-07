**Disclaimer:** _This document is a work in progress and will get updates until all related issues are linked and this disclaimer is removed._

// Detailed Roadmap is available at [Wiki](https://github.com/slovnicki/beamer/wiki/v2-Roadmap). This and related issues serve as a discussion point for the work being done.

If you wish to support this work, feel free to join discussions here or on any related issue, create new issues, open PRs or sponsor this project through https://github.com/sponsors/slovnicki. See [Contributing](#contributing) for more details.

## TL;DR

All of the presented changes are open for discussion either here or in their corresponding issues linked below.  
_(some issues listed are still a placeholder and **will** be linked when created)_

In no particular order;

- Rename `BeamLocation` to `BeamStack`
- Rework `BeamGuard`
- More power to `BeamState`; types and notifiers
- Route Structure and "declarative infinite pushes"
- Storage strategies
- Tab control
- Logging with levels

For more details, supplemental work and ideas behind v2, see specific issues or continue reading / [Roadmap Wiki](https://github.com/slovnicki/beamer/wiki/Roadmap).

## Table of Contents

- [Motivation](#motivation)
- [Prerequisites](#prerequisites)
- [Supplements](#supplements)
  - [Examples](#examples)
  - [Articles](#articles)
  - [Website](#website)
- [Timeline](#timeline)
- [Contributing](#contributing)

## [Motivation](#motivation)

As we crossed 1000 likes on pub and 500 stars on GitHub, the timing feels perfect for new adventures. Big thanks to everyone who has contributed to the project!

Over the past few months, I’ve had some new ideas and have been collecting various experiences from developers and companies using Beamer. Most of it will be documented in this roadmap to v2 that should bring various improvements and some breaking changes, mostly in how BeamLocation works (reduced responsibility, name change)

## [Prerequisites](#prerequisites)

Before the development of main new features start, I would like to review and cleanup the current state of the package.

## [Supplements](#supplements)

As a part of this journey, there are a couple of areas of Beamer ecosystem that should also recieve care. Most directly related is the Beamer website at beamer.dev that should be upgraded and filled with interactive examples.

### [Examples](#examples)

Over time, we collected a lot of examples from various cintributors. I would like to organize them a bit to provide some guided structure from basic to complex ones and signify which use cases they best suit.

### [Articles](#articles)

I plan to start a Medium series about navigation, covering topics from simple to advanced. I would like to start with basics of vanilla Router API and go from there, eventually using examples with Beamer once we cover how Beamer anstracts the original concepts.

All of the articles will be linked here, but also in Wiki.

### [Website](#website)

Currently, the website at beamer.dev looks quite ugly and outdated. It would be great if we could improve the design (help needed) and include all the examples, nested and interactive withing the website.

## [Timeline](#timeline)

Some rough estimate for the release of v2 is 1.7.2023. Depending on various factors, mostly contributors and sponsors, this may come sooner.

In no particular order, here we list the most important things that will be worked on. Most of them are not defined fully, which will be done over time.

## [Contributing](#contributing)

Any helpful discussion is beneficial.

If someone would like to take one of the issues on themselves, I’d be happy to assist you in anything you might need.

For new ideas, please create a new issue and we could add it to this milestone or some minor release after it, depending on timing, scope and complexity.

Open-source is one of the greatest things there is in software development, but contrary to popular belief, people that maintain these projects do in fact eat, drink and sleep :).

If you are interested in supporting this project, you can sponsor it through https://github.com/sponsors/slovnicki or donate some coffee.