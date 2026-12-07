# Set minPoolCost to 0 and minPoolMargin to 7.0%

A Cardano Parameter Change Governance Action proposing the replacement of the compulsory fixed-fee floor with a proportional minimum margin.

## Proposed parameter changes

| Protocol parameter | Current value | Proposed value |
|---|---:|---:|
| `minPoolCost` | 170 ADA | 0 ADA |
| `minPoolMargin` | 0% | 7.0% |

Both parameters are to be changed together in one indivisible governance action. Operators remain free to register higher margins and voluntary fixed fees. No other protocol parameters are modified.

The objective is a fairer staking marketplace with a credible path toward economic viability for independent stake pool operators before saturation, while balancing delegator rewards, infrastructure diversity and evolving network requirements.

## Documents

- **[Management Summary](management-summary.pdf)** — Concise overview of the proposed reform, its economic justification and the rationale for selecting 7%.
- **[Governance Proposal](governance-proposal.pdf)** — Comprehensive analysis, empirical evidence, comparative assessment of margins from 4% to 10%, constitutional compliance, implementation safeguards and references.
- **[Governance Metadata](proposal.jsonld)** — CIP-108 JSON-LD representation of the governance proposal.
- **[Figure 1](figure1.svg)** — Original vector graphic illustrating single-pool operating costs and cost-accounting sensitivities, based on the Cardano Foundation's 2026 SPO infrastructure and cost survey.

## Governance process

The proposal is intended for on-chain submission following the Dijkstra hard fork, enactment of the corresponding constitutional guardrails and deployment of the updated Guardrails Script, subject to applicable advance-notice requirements.

## Review and contributions

The Markdown versions of both documents are provided to facilitate transparent community review. Constructive feedback, corrections and evidence-supported suggestions are welcome through GitHub Issues and Pull Requests.

## Author

Chris [STR8] — Independent Cardano stake pool operator, Cardano and Midnight Ambassador.
