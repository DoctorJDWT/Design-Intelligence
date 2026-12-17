# Design Intelligence

A field guide for people and agents making interface decisions. Start with a problem, not a particular aesthetic or framework. **No installation, account, scripts, network access or private references required.**

**[Start here](DESIGN.md)** · [Browse by problem](INDEX.md) · [Compare examples](examples/README.md) · [Review a product](checklists/full-review.md)

## One short prompt

Open your application and give your agent read access to this folder. Then ask:

> Use Design Intelligence to do a full design pass on this application.

For narrower tasks:

> Use Design Intelligence to audit the invitation flow.

> Use Design Intelligence to improve this dropdown.

## Make the guide visible once

Download or clone the **whole** repository. For example, place `Design-Intelligence/` beside `my-app/`. If your agent cannot discover sibling folders, allow access to both and add this line to its project instructions, adjusting the path as needed:

> When I ask for Design Intelligence, read `../Design-Intelligence/DESIGN.md` and follow the matching workflow on this project.

Alternatively, point to [DESIGN.md](DESIGN.md) directly or use the optional [skill](SKILL.md). No automatic discovery across unrelated folders is assumed. For chat-only models attach the guide, selected workflow and linked articles as needed; supply screens or code for review. Reading instructions cannot grant a model file access, editing tools or a browser.

The library itself works offline. Implementing and testing a product still needs that product's normal tools, authorized test data and a way to see the result. Missing access produces a partial report, not a claim of success. [Try the routing exercises](evaluations/routing.md) or [walk through a full pass](examples/full-pass.md).

For a single question, try [how to distinguish a failed save from an unknown outcome](states/error.md). When tools are unavailable, share the article and describe the product. A model cannot verify behavior it cannot observe.

## Scope

The library offers heuristics, not a conformance certificate or an official vendor standard. It supplies no runtime, telemetry or required workflow. [SKILL.md](SKILL.md) is an optional discovery entry, not a prerequisite. Copy the whole folder, not the entry file alone.

**0.2.0 · workflow draft.** [Changes](CHANGELOG.md) · [Contribute](CONTRIBUTING.md) · [Evaluate](evaluations/README.md) · [License](LICENSE.md)

Design Picks is a separate blind-preference benchmark, not a dependency. Preference alone does not establish usability.
