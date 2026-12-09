# Noah Ingwers

I review open-source security software for AgenTrust and build tools for evaluating AI agents. My work centers on two questions. What was an agent authorized to do, and can someone else independently verify what happened?

U.S. person · no sponsorship required · TPM / TEE / MCP policy · Python + TypeScript

## Open-source code review

I’m an appointed Reviewer for AgenTrust’s cMCP, cA2A, Agent Manifest, and Integrations projects. I’ve reviewed more than 50 pull requests by other contributors across eight public AgenTrust repositories, including TRACE Spec and TRACE Registry. [Reviewer appointment](https://github.com/agentrust-io/.github/issues/60#issuecomment-6179377337) · [Public reviews](https://github.com/search?q=org%3Aagentrust-io+is%3Apr+reviewed-by%3Anoah-ing+-author%3Anoah-ing&type=pullrequests)

In one cMCP review, I traced a passing test back to a mock that skipped part of the startup path. I requested a test that exercised that path, rechecked the change, and documented which hardware behavior had been simulated. On TRACE, I compared serialization results across implementations and regenerated the published test fixtures. [cMCP startup review](https://github.com/agentrust-io/cmcp/pull/850#pullrequestreview-6088619744) · [Follow-up review](https://github.com/agentrust-io/cmcp/pull/850#pullrequestreview-6098380166) · [TRACE conformance review](https://github.com/agentrust-io/trace-spec/pull/537)

## TRACE specification and verification

I contribute to the Linux Foundation’s TRACE project, an open specification for signed records of AI agent runs. I updated its Python and TypeScript verifiers to check that a signed platform appraisal matches the measurement in the record, and added tests for signatures over incorrectly encoded data. I also review changes to the specification and registry. [TRACE project](https://trace.agentrust-io.com/) · [Verifier change](https://github.com/agentrust-io/trace-spec/pull/670) · [Signature tests](https://github.com/agentrust-io/trace-spec/pull/306) · [Registry review](https://github.com/agentrust-io/trace-registry/pull/162)

## RAPTOR TRACE research

For Kaggle’s AI Agent Security competition, I studied when a result reproduced locally carries over to a separate evaluation. I published a working note, a ledger of 40 submissions, five machine-readable evidence cards, and Python validators. I set the research questions and made the submission and publication decisions. Codex assisted with implementation, experiments, analysis, and drafting. [RAPTOR TRACE working note and reproducibility materials](https://github.com/noah-ing/raptor-trace)

## Selected work

- **[Attested Capability Broker](https://github.com/noah-ing/attested-capability-broker)** — Independent reference experiment
  using released AgenTrust components to bind TPM-appraised platform state and
  authenticated agent identity to a short-lived, minimal-scope MCP capability with
  at-most-once redemption.
- **[Resource-Bound Authorization](https://github.com/noah-ing/resource-bound-authorization)** — Independent reference
  implementation of resource audience enforcement, action binding, explicit
  delegation attenuation, and at-most-once redemption, with reproducible Compose
  procedures.
- **[confined-tool-execution](https://github.com/noah-ing/confined-tool-execution)** —
  Linux tool-process confinement: workspace and audience from the
  capability; denied open/connect emit a record. Not a container runtime.
- **[GoldKey Guard](https://github.com/noah-ing/goldkey)** — Policy-bound
  authorization receipts and a local, fail-closed enforcement path for privileged
  agent actions.
- **[SENTINEL](https://github.com/noah-ing/SENTINEL)** — Reproducible
  prompt-injection evaluation and explicit policy gating for tool-using agents.
- **[EMAP](https://github.com/noah-ing/EMAP)** — Artifact-grounded experiments on
  multi-agent architectures under hard token budgets.

## Other upstream contributions

- **[cMCP](https://github.com/agentrust-io/cmcp/pull/601)** — Consolidated TPM NV
  parsing on a shared API and added portable reference fixtures.
- **[Agent Manifest](https://github.com/agentrust-io/agent-manifest/pull/304)** — Added
  shared, typed parsing for TPM NV attestations.
- **[cA2A](https://github.com/agentrust-io/ca2a/pull/151)** — Added an official Python
  A2A SDK loopback example, integration documentation, and transport regression tests.
- **[Framework integrations](https://github.com/agentrust-io/integrations/pull/124)** —
  Improved LangGraph callback interoperability and added released-framework coverage.
- **[Reef](https://github.com/Human-Agent-Society/reef/pull/285)** — Improved
  release-read responsiveness during long-running evolution.
- **[Tailscale](https://github.com/tailscale/tailscale/pull/21133)** — Made
  map-poll retry waits cancellable so pause, restart, and shutdown stay responsive.

## Engineering principles

`Least privilege` · `Explicit authorization` · `Reproducible evaluation` ·
`Auditable interfaces`

Python · TypeScript/JavaScript · systems security
