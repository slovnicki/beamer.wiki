**Disclaimer:** _This document is a work in progress and will get updates until all related issues are linked and this disclaimer is removed._

// Detailed Roadmap is available at [Wiki](https://github.com/slovnicki/beamer/wiki/v2-Roadmap). This and related issues serve as a discussion point for the work being done.

If you wish to support this work, feel free to join discussions here or on any related issue, create new issues, open PRs or [sponsor this project](https://github.com/sponsors/slovnicki). See [Contributing](#contributing) for more details.

## TL;DR

All of the presented changes are open for discussion either here or in their corresponding issues linked below.  
_(some issues listed are still a placeholder and **will** be linked when created)_

Prerequisites:

- Resolve hanging issues and questions
- Review doc comments and tests
- Clean up and renew the issue board

Supplemental ecosystem work:

- Improve and organize examples
- Write article series
- Improve website

Package work, in no particular order:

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
  - [Website](#website)
  - [Articles](#articles)
- [Timeline](#timeline)
- [Contributing](#contributing)

## [Motivation](#motivation)

As we crossed 1000 likes on pub and 500 stars on GitHub, the timing feels perfect for new adventures. Big thanks to everyone who has contributed to the project!

Over the past few months, I’ve had some new ideas and have been collecting various experiences from developers and companies using Beamer. Most of it will be documented in this roadmap to v2 that should bring significant improvements and some minor breaking changes. Main focus will be on additional features that should bring even more power to the developer and simultaneously remove the need for somewhat unintuitive workarounds that are currently necessary for certain routing scenarios.   

## [Prerequisites](#prerequisites)

First and foremost, some issues and questions needs to be addressed and entire issue board cleaned up. Before the development of main new features start, I would like to review and cleanup the current state of the package; mostly doc comments and tests.

## [Supplements](#supplements)

As a part of this journey, there are a couple of areas of Beamer ecosystem that should also receive care. Most directly related are examples and Beamer website at beamer.dev that should be upgraded and filled with interactive examples.

### [Examples](#examples)

Over time, we collected a lot of examples from various contributors. I would like to organize them a bit to provide some guided journey from basic to complex ones and signify which use cases they best suit. If some important examples are missing, they will be created so the flow of the "guided journey" is as fluent as possible.

### [Website](#website)

Currently, the website at beamer.dev looks quite ugly and outdated. It would be great if we could improve the design (help needed) and include all the examples, nested and interactive withing the website. Later, we may also add articles to the website, but this is not in focus at the moment.

### [Articles](#articles)

I plan to start a Medium series about navigation, covering topics from simple to advanced. I would like to start with basics of vanilla Router API and go from there, eventually using examples with Beamer once we cover how Beamer abstracts the original concepts. Every articles would be composed of 2 articles - the main one and extended version. In the extended version, we'll go deeper into implementation details and expand on core ideas used. 

All of the articles will be linked in the Wiki and in project's README.

## [Timeline](#timeline)

Some rough estimate for the release of v2 is 1.7.2023. Depending on various factors, mostly contributors and sponsors, this may come sooner.
In no particular order, here we list the most important things that will be worked on. Most of them are not defined fully, which will be done over time. When a corresponding issues is linked, the main description and ideas will be written there, but we'll keep some abstract here too.

- Rename `BeamLocation` to `BeamStack`
- Rework `BeamGuard`
- More power to `BeamState`; types and notifiers
- Route Structure and "declarative infinite pushes"
- Storage strategies
- Tab control
- Logging with levels

## [Contributing](#contributing)

Any helpful discussion is beneficial.

If someone would like to take one of the issues on themselves, I’d be happy to assist you in anything you might need.

For new ideas, please create a new issue and we could add it to this milestone or some minor release after it, depending on timing, scope and complexity.

Open-source is one of the greatest things there is in software development, but contrary to popular belief, people that maintain these projects do in fact eat, drink and sleep :).

If you are interested in supporting this project, you can sponsor it through https://github.com/sponsors/slovnicki or donate some coffee.