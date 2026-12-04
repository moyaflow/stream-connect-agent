# VEX documents

`<version>.cdx.json` is the CycloneDX VEX for Connect Agent `<version>`. It
states, for each known vulnerability in the components of that release's SBOM,
whether it affects the agent. Download it through
`https://install.moyaflow.de/stream-connect-agent/vex/<version>.cdx.json`.

A document is updated when a new vulnerability is analyzed for its version;
each update increments its `version`. The history of a file shows what was
stated when.

[`../vex-overrides.json`](../vex-overrides.json) lists statements that are not
derived from code analysis, each with its justification.
