# Research with the checked-out library

Start with the target's own instructions, supported environments, current vocabulary, implementation and representative content. Seek evidence from existing tests, documented needs, observed behavior and supplied feedback. Do not invent personas, analytics or research findings. A missing answer warrants a question only if it materially affects safety, scope or a costly decision; otherwise state a reasonable assumption.

## Pick depth by risk

- **Question or component:** find the symptom in the [index](../INDEX.md). Read the closest article including its exception and test. Follow a related link if the first does not resolve the decision.
- **Feature or system:** read the [principles](../PRINCIPLES.md), relevant pattern, controls, interaction, failure states and platform guidance. Compare an existing neighbor with the proposed behavior.
- **Full pass or broad audit:** scan every category in the index. For each, identify affected journeys or explain why it does not apply. Read every applicable article, including cross-cutting accessibility, content, adaptive layout and anti-patterns. If explicitly asked for exhaustive library coverage, read every indexed article and track it individually. Do not equate opening the index with reviewing articles.

## Make the reasoning usable

Connect **observation → consequence → applicable guidance → change → test**. For example: a stale response replaces a newer query, so people can act on the wrong results; apply [search](../patterns/search.md), keep the latest query authoritative and reverse response order in a fixture. If the product requires explicit submission, distinguish edited text from the submitted query instead.

When suggestions conflict, favor safety, access and the intended task. Explain the trade-off using the [evidence vocabulary](../PRINCIPLES.md). Examples are illustrative, not style prescriptions. No outside corpus or online lookup is needed to follow this procedure.
