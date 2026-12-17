# Management summary

# **Set minPoolCost to 0 and minPoolMargin to 7.0%**

### The proposed reform

This Parameter Change Governance Action proposes replacing Cardano’s compulsory fixed-fee floor of 170 ADA per epoch with a proportional minimum margin of 7%. Both parameters must change together in one indivisible update: `minPoolCost` \= 0 ADA and `minPoolMargin` \= 7.0%. Operators remain free to register higher margins and voluntary fixed fees. No other protocol parameters change.

Mandatory fixed fees disproportionately burden delegators to smaller pools and create incentives for established operators to split stake across multiple pools. A proportional fee instead scales with earned rewards, improving competitive fairness and rewarding growth toward saturation. A common minimum margin mitigates race-to-zero fee competition and supports the economic sustainability of independent operators. As Cardano evolves into a security provider for partner chains such as Midnight, sustainable operator compensation also supports broad participation in additional networks for the benefit of delegators and ecosystem decentralization.

### Evidence: the economics of independent pool operation

The analysis combines the Cardano Foundation’s [2026 SPO infrastructure and cost survey](https://cardanofoundation.org/blog/infrastructure-survey-2026), published cost models, documented operating expenses and 90 days of observed mainnet rewards. It distinguishes three cost components: infrastructure expenditure, business administration and operator labor. The first two represent recurring financial obligations, whereas operator labor varies considerably in time commitment, valuation and accounting treatment. The survey captures infrastructure separately but combines the latter two into a single cost category, limiting comparability across respondents and motivating their separate assessment.

Among 61 single-pool survey respondents, the reported median monthly cost is \$200, while the median for the 20 respondents reporting positive work, administration or other costs is \$465. The remaining 41 report zero additional costs. Zero reported expenditure does not establish the absence of economic costs, and long-term network sustainability should not depend on operators subsidizing operations through unpaid labor or personal resources.

As Figure 1 illustrates, applying explicit administration and labor allowances raises the modeled medians to \$415–686, depending on assumptions. The documented STR8 operating model illustrates the distinction between \$744 in recurring cash expenditure and \$959 in assessed economic costs, including imputed labor.

![][image1]
<p align="center">
  <em><strong>Figure 1.</strong> Author’s analysis of the Cardano Foundation’s 2026 SPO infrastructure and cost survey.</em>
</p>

### Why 7%?

A comparative assessment of margins from 4% to 10% identifies 7% as the lowest evaluated margin covering all modeled survey cost medians at approximately 50% saturation under the November 2026 reference valuation of \$0.144/ADA, assuming zero fixed fees. However, financial headroom against the two reference survey medians is only \$12–52 per month. Economic break-even alone provides neither financial headroom nor a profit incentive. At approximately 75% saturation, 7% also covers the documented \$959 economic cost model, leaving \$150 per month in financial headroom, increasing to \$481 at full saturation. This establishes a credible path toward economic sustainability before saturation while preserving incentives to grow toward it.

Margins of 4–6% can be sufficient for lower-cost operating models; 8% extends coverage to both reference upper quartiles at approximately 50% saturation. The proposed 7% balances these alternatives, reducing estimated break-even stake by 14.3% relative to 6%, while providing additional protection against declining reward purchasing power and emerging resource requirements from Linear Leios and post-quantum migration.

### Impact on delegators

The margin applies to rewards after fixed fees, not delegated principal. With zero fixed fees and an illustrative gross annual staking return of 2.2%, each additional percentage point of margin costs delegators 2.2 ADA annually per 10,000 ADA staked. Replacing the compulsory fixed fee can substantially improve effective fees at smaller pools. The reform redistributes existing rewards without increasing monetary expansion.

### Implementation and safeguards

Submission follows Dijkstra and enactment of the corresponding constitutional amendment and updated Guardrails Script, observing applicable advance-notice requirements. The proposed combination satisfies the combined fee-floor guardrail. An initial evaluation approximately 36 epochs (180 days) after enactment, followed by periodic monitoring, supports evidence-based recalibration in either direction.

**A YES vote supports a single economic reform: fairer staking incentives and a credible path toward sustainable independent pool operation before saturation.**

[image1]: figure1.svg
