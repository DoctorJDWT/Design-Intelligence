# Uncertainty and missing values

Missing observations look like zeros or projections look measured.

**Principle.** Data quality is part of the message.

**Approach.** Separate observed, estimated, missing and suppressed values in labels and accessible summaries. Explain intervals and denominators near the claim.

**Example.** A sensor outage leaves a labeled gap rather than a line dropping to zero. A forecast begins at a labeled boundary.

**Avoid.** Using extra decimal places to imply unsupported accuracy.

**Exception.** An interpolated estimate may be useful if labeled and distinguishable from actual samples.

**Verify.** Inject null, zero, suppressed and projected values. Compare chart, summary and export for consistent interpretation.

Related: [dashboards](../patterns/dashboards.md) / [comparisons](../data-visualization/comparisons.md) / [Index](../INDEX.md)
