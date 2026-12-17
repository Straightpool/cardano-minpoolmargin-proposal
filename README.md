# Set minPoolCost to 0 and minPoolMargin to 7.0%

A Cardano Parameter Change Governance Action proposing the replacement of the compulsory fixed-fee floor with a proportional minimum margin.

## Proposed parameter changes
  
| Protocol parameter | Current value | Proposed value |
|---|---:|---:|
| `minPoolCost` | 170 ADA | 0 ADA |
| `minPoolMargin` | 0% | 7.0% |

Both parameters are changed together in one indivisible governance action. Operators remain free to register higher margins and voluntary fixed fees. No other protocol parameters are modified.

The objective is a fairer staking marketplace with a credible path toward economic viability for independent stake pool operators before saturation, while balancing delegator rewards, infrastructure diversity and evolving network requirements.

## Documents

- **[Management Summary](management-summary.pdf)** — Concise overview of the proposed reform, its economic justification and the rationale for selecting 7%.
- **[Governance Proposal](governance-proposal.pdf)** — Comprehensive analysis, empirical evidence, comparative assessment of margins from 4% to 10%, constitutional compliance, implementation safeguards and references.
- **[Governance Metadata](proposal.jsonld)** — CIP-108 JSON-LD representation of the governance proposal.
- **[Figure 1](figure1.svg)** — Original vector graphic illustrating single-pool operating costs and cost-accounting sensitivities, based on the Cardano Foundation's 2026 SPO infrastructure and cost survey.

## Governance process

The initial off-chain publication on 17 December 2026 initiates the community consultation and advance-notice period.

The proposal is intended for on-chain submission following the Dijkstra hard fork, enactment of the corresponding constitutional guardrails and deployment of the updated Guardrails Script.

On-chain submission will occur no earlier than 18 epochs (90 days) after initial publication, subject to all applicable governance and advance-notice requirements.

## Review and contributions

The Markdown versions of both documents are provided to facilitate transparent and collaborative community review.

GitHub is the preferred channel for submitting feedback:

- **[GitHub Issues](https://github.com/Straightpool/cardano-minpoolmargin-proposal/issues):** Questions, constructive criticism, alternative interpretations and additional evidence.
- **[Pull Requests](https://github.com/Straightpool/cardano-minpoolmargin-proposal/pulls):** Specific corrections, suggested wording changes and evidence-supported amendments to the documents.

This approach enables structured discussion, transparent change tracking and precise references to individual sections, ensuring that community feedback can be systematically evaluated and incorporated where appropriate.

## Community discussions

The proposal was published off-chain on 17 December 2026, with accompanying community discussions on:

- **[DRepTalk](https://dreptalk.com/t/set-minpoolcost-to-0-and-minpoolmargin-to-7-0-6coz8a/)** — Full governance proposal and discussion. (TODO: Add publication link)
- **[Cardano Forum](https://forum.cardano.org/t/pcp-set-minpoolcost-to-0-and-minpoolmargin-to-7-0/158991)** — Management summary and community discussion. (TODO: Add publication link)
- **[X](https://x.com/Straightpool4/status/2133628852937048557)** — Public announcement and discussion. (TODO: Add publication link)

While GitHub is the preferred channel for structured feedback and proposed amendments, contributions and discussions on these platforms are equally welcome.

## Author

Chris [STR8] — Independent Cardano stake pool operator, Cardano DRep, Cardano and Midnight Ambassador.
