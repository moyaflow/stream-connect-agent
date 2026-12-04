# Security policy

Report suspected vulnerabilities in the STREAM Connect Agent to
**security@moyaflow.de**. Do not open a public issue.

Reports are handled under the MOYAFLOW vulnerability disclosure policy:

- English: <https://www.moyaflow.de/en/legal/security/>
- German: <https://www.moyaflow.de/de/legal/sicherheit/>
- Machine-readable: <https://www.moyaflow.de/.well-known/security.txt>

Please include the agent version (`stream-connect-agent version`), the
operating system, and steps to reproduce.

Security fixes are released as new versions; published releases are never
changed. Every release is signed and carries build provenance; see
[README.md](README.md#verify-a-download).

## Vulnerability exploitability (VEX)

For each release, MOYAFLOW publishes a CycloneDX VEX document that states
whether the known vulnerabilities in the agent's components affect it:

```
https://install.moyaflow.de/stream-connect-agent/vex/<version>.cdx.json
```

The SBOM of each release links to it as its `exploitability-statement`. The
document is updated when a new vulnerability is analyzed for that version. A
vulnerability that affects a version is listed as `exploitable` only after the
release that fixes it is published. See
[README.md](README.md#check-for-vulnerabilities) for how to scan with it.
