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

Supplementals:

- Improve and organize examples
- Write article series
- Improve website

Features, in no particular order:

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
- [Features](#features)
- [Contributing](#contributing)

## [Motivation](#motivation)

As we crossed 1000 likes on pub and 500 stars on GitHub, the timing feels perfect for new adventures. Big thanks to everyone who has contributed to the project!

Over the past few months, I’ve had some new ideas and have been collecting various experiences from developers and companies using Beamer. Most of it will be documented in this roadmap to v2 that should bring significant improvements and some minor breaking changes. Main focus will be on additional features that should bring even more power to the developer and simultaneously remove the need for somewhat unintuitive workarounds that are currently necessary for certain routing scenarios.   

## [Prerequisites](#prerequisites)

First and foremost, some issues and questions needs to be addressed and entire issue board cleaned up. Before the development of main new features start, I would like to review and cleanup the current state of the package; mostly doc comments and tests.

## [Supplements](#supplements)

As a part of this journey, there are a couple of areas of Beamer ecosystem that should also receive care. Most directly related are examples and Beamer website at beamer.dev that should be upgraded and filled with interactive examples.

### Examples

Over time, we collected a lot of examples from various contributors. I would like to organize them a bit to provide some guided journey from basic to complex ones and signify which use cases they best suit. If some important examples are missing, they will be created so the flow of the "guided journey" is as fluent as possible.

### Website

Currently, the website at beamer.dev looks quite ugly and outdated. It would be great if we could improve the design (help needed) and include all the examples, nested and interactive withing the website. Later, we may also add articles to the website, but this is not in focus at the moment.

### Articles

I plan to start a Medium series about navigation, covering topics from simple to advanced. I would like to start with basics of vanilla Router API and go from there, eventually using examples with Beamer once we cover how Beamer abstracts the original concepts. Every articles would be composed of 2 articles - the main one and extended version. In the extended version, we'll go deeper into implementation details and expand on core ideas used. 

All of the articles will be linked in the Wiki and in project's README.

## [Features](#features)

In no particular order, here we list the most important things that will be worked on. Most of them are not defined fully, which will be done over time. When a corresponding issues is linked, the main description and ideas will be written there, but we'll keep some abstract here too.

### Rename `BeamLocation` to `BeamStack`

This is something I've been thinking about for years. Most of the people think about word "location" representing a single route. This opinion is also strengthened when we see that `RouteInformation` has a property called `location`. In Beamer, `BeamLocation` was never meant to mean route, but something like "Beam World", i.e. a region in your application that is identifiable by a combination of routes and page stacks. Building a page stack was always the most important part of its functionality, so renaming it to `BeamStack` should be better. Now the opportunity of v2 makes this breaking change possible so we are going for it.

### Rework `BeamGuard`

`BeamGuard`s are static rules that determine what should happen when we beam somewhere. It is often needed to guard routes that are more easily defined as a complement of some other, smaller, set of routes, instead of listing them all. Then we use `guardNonMatching: true` which as gained a lot of questions marks from developers when they see it for the first time. We will rework the logic of how guard targets are defined and how guards are applied.

### More power to `BeamState`; types and notifiers

The goal of Router API was to have declarative routing which is guided by state instead of imperative calls. But, in practice, most developers want completely imperative routing and some scenarios require it. Beamer can be used in both ways, where simple imperative API (`Beamer.beamTo*`) is default, but we have the ability to create our own states whose change will guide the beaming. We will keep the current imperative high-level API, but will rework the internals slightly so the changes on `BeamState`s guide beaming directly, instead of them being just a collection of current routing parameters. Another thing that would be nice to have is strong types on the routing parameter, such as being able to declare that the `:id` in route should be an integer.

### Route Structure and "declarative infinite pushes"

An interesting problem in declarative routing is being able to handle infinite pushes. If we imagine a shop application that has a product details page. From that page, we can see related products and go to their details page, and so on, inifinitely deep. A natural thing to expect is to have the URI always be `/product/:id`, but stack of pages arbitrarily long. This is very challenging to when we need to declare routes before runtime. There is a workaround that I found and successfully applied in some projects so I want to bring that feature into Beamer internally.

### Storage strategies

### Tab control

### Logging with levels

Some rough estimate for the release of v2 is 1.7.2023.
Depending on various factors, mostly contributors and sponsors, this may come sooner.

## [Contributing](#contributing)

Any helpful discussion is beneficial.

If someone would like to take one of the issues on themselves, I’d be happy to assist you in anything you might need.

For new ideas, please create a new issue and we could add it to this milestone or some minor release after it, depending on timing, scope and complexity.

Open-source is one of the greatest things there is in software development, but contrary to popular belief, people that maintain these projects do in fact eat, drink and sleep :).

If you are interested in supporting this project, you can sponsor it through https://github.com/sponsors/slovnicki or donate some coffee.