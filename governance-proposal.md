# Governance Proposal

# **Set minPoolCost to 0 and minPoolMargin to 7.0%**

## Abstract

This Parameter Change Governance Action proposes replacing the compulsory fixed-fee floor with a proportional minimum margin: `minPoolCost` \= 0 ADA and `minPoolMargin` \= 7.0%, enacted together in one indivisible update. Operators remain free to choose higher margins or fixed fees.

The reform removes a disproportionate competitive disadvantage for smaller pools, reduces incentives for pool splitting and limits race-to-zero margin competition. Its objective is a fairer staking marketplace with a credible path toward economic viability for independent operators before saturation, while balancing delegator rewards, operational diversity and the costs of evolving network infrastructure. Based on a comprehensive comparative assessment of margins from 4% to 10%, it proposes 7% as an initial calibration.

# 1\. Structural problem and proposed parameter change

## 1.1 Exact parameter change

| Parameter | Current value | Proposed value |
| :---- | :---- | :---- |
| `minPoolCost` | 170 ADA (170,000,000 lovelace) | 0 ADA (0 lovelace) |
| `minPoolMargin` | 0% (0.00) | 7.0% (0.07) |

Both changes must be contained in the same governance action and take effect together. Neither change is proposed independently. No other parameters, including `k`, `a0`, `L`, `rho` or `tau`, are modified.

## 1.2 Advertised and effective fees

A pool first deducts its registered fixed fee from gross rewards, then applies its effective margin to the remainder. Consequently, the effective fee as a proportion of gross rewards may be higher than the advertised pool margin. Normal staking rewards attributable to the operator's own stake are not operator fees.

The effective fee is calculated as follows:

**Effective fee** \= \[min(C, R) \+ m × max(R − C, 0)\] / R, for R \> 0

where:

- **R** \= gross epoch rewards (ADA)  
- **C** \= registered fixed fee (ADA)  
- **m** \= max(registered pool margin, `minPoolMargin`), expressed as a fraction

Boundary conditions:

- If 0 \< R ≤ C, the effective fee is 100%.  
- If R \= 0, no fees are earned and the effective fee is undefined.

For example, at 1,000 ADA in gross epoch rewards, a 170 ADA fixed fee plus 2% margin yields 186.60 ADA in fees (18.66% effective), versus 70 ADA (7%) with zero fixed fee and a 7% margin.

| Gross pool rewards / epoch | Fixed fee | Margin | Operator fee | Effective fee |
| :---- | ----: | ----: | ----: | ----: |
| 300 ADA | 170 ADA | 0% | 170 ADA | 56.67% |
| 300 ADA | 0 ADA | 7% | 21 ADA | 7.00% |
| 3,000 ADA | 170 ADA | 0% | 170 ADA | 5.67% |
| 3,000 ADA | 0 ADA | 7% | 210 ADA | 7.00% |
| 10,000 ADA | 170 ADA | 0% | 170 ADA | 1.70% |
| 10,000 ADA | 0 ADA | 7% | 700 ADA | 7.00% |

Replacing a 170 ADA fixed fee and 0% margin with zero fixed fee and 7% reduces fees at lower reward levels and increases them at higher levels. Actual outcomes depend on registered fees and reward performance; voluntary fixed fees increase effective fees, particularly for smaller pools. A 7% margin applies to rewards remaining after the fixed fee, not delegated principal or a seven-percentage-point reduction in annual yield. Section 5 quantifies the delegator impact.

## 1.3 Why remove the compulsory fixed fee?

Mandatory fixed fees disproportionately burden smaller pools, increasingly so as reserve-funded rewards decline. An earlier proposal to reduce the floor to 75 ADA was not ratified \[1\]. Setting it to zero eliminates the compulsory disadvantage rather than merely reducing it, consistent with CIP-74 \[2\].

Input Output identified in 2022 that fixed fees incentivize established operators to create more pools \[3\]: under a fixed-fee-only model, once a pool reliably earns enough to collect its fee, additional blocks yield no additional fee income. Splitting stake across multiple pools can therefore increase aggregate fees (fixed-fee farming). Input Output Research's 2026 mainnet analysis further documents the structural economic advantages of expanding fleets instead of growing individual pool revenue \[4\].

A proportional fee instead grows with earned rewards, encouraging operators to attract stake toward saturation. CIP-23 \[5\] combined with a zero fixed-fee floor reduces incentives for fragmentation.

With zero registered fixed fees, the same proportional margin results in the same effective fee for delegators, regardless of pool stake size.

The reform removes the compulsory fixed-fee incentive for pool splitting.

**The proposal neither abolishes fixed fees nor removes `minPoolCost` as a governable parameter.** Voluntary non-negative fixed fees can provide predictable income in block-producing epochs, especially for smaller pools with irregular rewards. Market competition determines their attractiveness; higher margins likewise remain possible.

## 1.4 Why retain a common proportional floor?

Input Output Research reports a **2% median declared margin**, **17.9% of analysed pools at 0%**, and flat fees accounting for **60% of retail operator fee revenue** \[4\]. Advertised zero margins therefore do not imply zero fees.

Removing the fixed-fee floor without introducing a minimum proportional fee risks intensifying a competitive race to zero, placing downward pressure on operator compensation.

The freedom to register higher fees does not resolve the underlying economic problem: intense fee competition makes attracting and retaining stake at higher fees particularly challenging.

While fee competition can encourage genuine efficiency gains, excessive competitive pressure may also force operators to compromise on redundancy, resource guarantees and infrastructure diversity, with potentially adverse consequences for network resilience \[6\]. A minimum proportional fee \[5\] helps mitigate this pressure while preserving operators' architectural and pricing choices.

# 2\. Economic requirements of independent pool operation

The economics of stake pool operation are determined by three principal cost components:

1. **Technical infrastructure:** hosting, hardware, connectivity, redundancy and monitoring.  
2. **Business administration and compliance:** accounting, taxation, regulatory compliance and other administrative expenses.  
3. **Operator labor:** deployment, maintenance, monitoring, incident response, security and protocol upgrades.

Technical infrastructure and business administration generally involve cash expenditure, while the economic cost of operator labor may or may not be explicitly accounted for. Operators who contribute their own time without assigning it a monetary value still incur an opportunity cost.

Not every operating model incurs all three components as separate cash expenses. Automation and efficient node implementations can reduce costs without eliminating operational responsibilities.

## 2.1 Infrastructure: published benchmarks and operational capabilities

Input Output Research's *The Operator's Cut* (June 2026\) estimates **US\$110–270/month** for a block producer, two geographically separated relays, monitoring, DNS and backups using common hosting prices \[4\]. Carlos Lopez de Lara's *Analysis of Cardano's Incentive Mechanism* (November 2025\) estimates **US\$667/month** for one block producer and two relays, using cloud compute, networking and storage prices; the study cross-checks this against reported operator costs of US\$150–1,200/month \[8\]. Neither benchmark explicitly includes geographically separate block-producer failover or separately quantifies business overhead. Complementary empirical evidence from the Cardano Foundation's 2026 SPO infrastructure and cost survey is examined in Section 4\.

Cardano's mainnet operational guidance recommends one block producer (BP) and at least two relays \[7\]\[9\]. Relays reduce the risk of isolating the BP, separate public interfaces from production and, with geographical separation, support propagation. Relay redundancy also enables rolling upgrades and planned maintenance while maintaining network connectivity.

Improvements in node implementations are reducing infrastructure requirements. Amaru publishes minimum requirements of two CPU cores at ≥2 GHz, 2 GiB RAM and 20–300 GiB storage depending on retained history \[10\]. The Haskell node is becoming more efficient through UTxO-HD, its LSM-tree backend and Ledger-HD \[11\]. These developments lower costs and barriers without necessarily reducing capabilities.

On 1 December 2026, Cardano Foundation CEO Frederik Gregaard illustrated a three-node Amaru deployment at **€21.22/month including German VAT (\~US\$23)**: €9.50 for the BP and €5.86 per relay \[12\]\[13\]. This is an advertised-price illustration, not a verified production benchmark.

### Computing-resource guarantees

Gregaard's hosting-cost illustration uses Netcup VPS Lite 2 (four shared vCPUs, 8 GB RAM, 160 GB SSD) and two Lite 1 relays (two shared vCPUs, 4 GB RAM, 80 GB SSD each) \[12\]\[13\]. Amaru's minimum specifications do not address dedicated versus shared CPUs.

Cardano's guidance warns against physical-resource sharing among pools and relays because synchronized block diffusion can cause correlated contention, impairing validation, propagation and production \[7\]. Historical Contabo incident reports illustrate reported operational problems consistent with this risk \[6\]. Neither Netcup's nor Contabo's actual oversubscription ratios are established.

Akamai/Linode recommends dedicated CPUs for Ethereum staking and limits sustained shared-CPU use; DigitalOcean recommends dedicated resources for time-critical production workloads \[14\]. MultiversX requires dedicated CPUs for VPS validators, Polkadot warns of overprovisioning, Ethereum recommends dedicated hardware and Solana prefers bare metal \[15\]. Although workloads differ, the common concern is predictability, supported by Ethereum and virtualization research on processing bottlenecks and performance interference \[16\].

Comparable advertised vCPU counts do not establish comparable performance. Production suitability requires representative measurements of scheduling latency, CPU steal, disk performance, recovery and block diffusion. Oversubscription and neighboring workloads can change without changes to specifications; today's adequate performance does not guarantee tomorrow's.

### Resilience, workload and diversity

In Gregaard's configuration, each relay has half the CPU and RAM of the block producer. However, public-facing relays typically maintain more peers and handle heavier networking workloads, concurrent messaging, historical requests and block diffusion. Linear Leios introduces additional validation and diffusion workloads under strict timing constraints \[17\]\[18\].

Depending on their workload, relays may therefore require equal or greater resources than the BP. Resource provisioning should account for peak workloads, recovery scenarios and future capacity requirements rather than minimum specifications or average utilization alone.

Network liveness and individual operator reliability are distinct. A temporary pool outage may have negligible network-level impact but missed blocks reduce income and delegator rewards, risking reputation and stake retention. As stake grows, slot leadership becomes more frequent: a one-hour outage may miss multiple blocks at a large pool and none at a small pool. Greater stake increases both financial exposure and responsibility. Geographically separated BP failover, dedicated resources, independent monitoring and secure key backups are legitimate investments. Collective resilience also depends on provider, geography, physical failure-domain and architectural diversity. Individual redundancy and network decentralization are complementary.

**The \$23 hosting configuration represents an advertised minimum-cost deployment rather than a credible benchmark for resilient mainnet operation.** Its reliance on shared CPU resources, asymmetric relay provisioning and restricted control over server placement raises substantial concerns about predictable performance, operational resilience and the ability to accommodate increasing network resource requirements.

### History retention and genuine resource efficiency

Amaru supports rapid Mithril-based bootstrap without replay from genesis, using three consecutive epoch snapshots reported at \~1.7 GB each in September 2026 \[10\]. The author's Amaru mainnet relay used \~11 GiB on 1 December 2026 (2.8 GiB ledger, 3.9 GiB chain, 4.4 GiB snapshots). Preliminary optional historical import figures indicate a \~191 GB mainnet chain database \[10\]. Reduced-history nodes may decline unavailable historical requests, forward requests through archival providers, or retain retrieved blocks; these options respectively reduce serving capabilities, introduce external dependencies and networking work, or increase storage.

Reduced-history operation is legitimate; not every SPO must retain the full chain. Universal adoption, however, would shift access to historical data to other infrastructure, without which new nodes could not independently synchronize from genesis. The 2025 Node Diversity Workshop recognized independent genesis replay as valuable. Tweag's history-expiry work identifies the difficulty of incentivizing history provision without direct on-chain visibility, proposing on- and off-chain incentives and lower archival distribution costs via the Genesis Sync Accelerator \[19\].

**Full-history operation should remain an economically viable architectural choice for independent SPOs.** Independent genesis replay requires complete data and implementations capable of validating historical ledger transitions; alternative infrastructure can reduce but not eliminate these costs.

## 2.2 Hosting-market evidence and price stability

The following advertised-price comparison examines Gregaard's asymmetric topology (BP ≥4 vCPUs, 8 GB RAM, 160 GB disk; each relay ≥2 vCPUs, 4 GB RAM, 80 GB disk) alongside three equally provisioned BP-specification nodes. The comparison is based on nominal resources rather than measured production performance. Selected offers are not a statistical market sample; contracts, taxes, geography, availability and workload policies vary. Prices reviewed 1–6 December 2026 \[13\]\[21\].

| Provider / selected product | BP / relay monthly list price | Original topology (USD equivalent) | Equal provisioning (USD equivalent) | Conditions |
| :---- | :---- | ----: | ----: | :---- |
| Contabo Cloud VPS 6 / 4 | €7.50 / €5.50 | \$20.35 | \$24.75 | Advertised undiscounted rates; first-24-month promotional totals €14.80 / €18.00 respectively; tax and location surcharges not verified |
| Netcup VPS Lite 2 / 1 | €9.50 / €5.86 | \$19.62 | \$26.34 | 3-/6-month contracts; 19% German VAT removed for comparison |
| Hetzner CPX32 / CPX22 | €30.49 / €16.99 | \$70.92 | \$100.62 | Helsinki pricing excluding VAT and optional IPv4 charges; availability subject to confirmation |
| DigitalOcean Basic | \$48 / \$24 | \$96.00 | \$144.00 | Advertised USD rates before applicable taxes |
| Akamai/Linode Shared | \$48 / \$24 | \$96.00 | \$144.00 | Advertised USD rates before applicable taxes |
| **Median of five priced examples** |  | **\$70.92** | **\$100.62** |  |

*EUR/USD conversion assumption: 1.10. Subsequent economic sensitivities use Gregaard's rounded gross figure of \$23/month. Contabo's tax normalization is provisional. OVHcloud and Vultr are excluded due to unconfirmed comparable pricing.*

Contabo demonstrates that Netcup is not uniquely inexpensive. However, concentration on the same low-cost shared infrastructure increases the risk of correlated resource contention, particularly with Leios's concurrent workloads \[6\]\[7\].

### Hosting-price stability and availability

Netcup attributes Lite pricing partly to reduced bandwidth and interface speeds, automatic placement and discounted longer contracts. Its September 2026 adjustment raised new-order Lite prices by up to 20%, regular x86 VPS up to 40%, and root servers 70–110%, preserving existing contracts and renewals. In March, management rejected higher overbooking ratios as an alternative to higher prices \[22\].

Hetzner's April and June 2026 increases cited hardware procurement and operating costs. June prices for new orders and rescales rose \~144–175% for shared CPX and 113–173% for dedicated CCX; the matching three-node configuration in Falkenstein and Helsinki rose from €29.97 to €74.47/month excluding VAT (\~148%). In November, Helsinki CPX/CCX prices for new orders and rescales fell 15% \[23\].

June–November provisioning restrictions due to demand and limited hardware also demonstrate that inexpensive hosting offers depend on available capacity.

Infrastructure efficiency gains must therefore be considered alongside hosting-market price developments and resource availability.

### Infrastructure provisioning and architectural choices

Netcup Lite automatically places servers according to availability in Nuremberg, Vienna or Amsterdam; deliberate location separation requires other products \[13\]. The following alternatives illustrate the additional expenditure associated with equal provisioning, location choice, dedicated CPU resources and standby block production. All configurations retain a shared provider dependency.

| Netcup configuration | Monthly EUR (incl. German VAT) | Approx. USD | Characteristics |
| :---- | ----: | ----: | :---- |
| Original VPS Lite | €21.22 | \$23 | Shared CPU; automatic location |
| Three VPS Lite 2 | €28.50 | \$31 | Equal nominal resources; automatic location |
| Three VPS 1000 with chosen locations | €42.54 | \$47 | Shared CPU; 128 GB SSD each |
| Three RS 1000 with chosen locations | €63.75 | \$70 | Four dedicated cores, 8 GB RAM, 128 GB NVMe each |
| Four RS 1000 with chosen locations | €85.00 | \$94 | Additional standby BP; same provider |

*Regular VPS and root-server examples use 24-month prepaid offers and published surcharges (€1.86/€2.78 per node for Nuremberg or Vienna), subject to availability \[13\]. Their 128 GB disks do not match the original BP's 160 GB capacity. Storage expansions, independent monitoring, backups and provider diversity are not priced.*

Akamai/Linode's G6 dedicated plans provide another illustrative price point: \$72 for four dedicated vCPUs, 8 GB RAM and 160 GB disk, and \$36 for two dedicated vCPUs, 4 GB RAM and 80 GB disk, giving \$144 for the asymmetric three-node topology or \$216 with BP failover (also \$216 for three equally provisioned four-vCPU nodes) \[21\]. Prices are before applicable taxes.

## 2.3 Business, accounting and compliance

Professional validation can entail recurring accounting, tax preparation, statutory reporting, administration and legal/regulatory compliance, varying by jurisdiction, legal structure and operating model. A small or single-person operation is not necessarily a non-commercial hobby.

Germany's March 2025 Federal Ministry of Finance guidance classifies sustained block production with an intention and realistic prospect of profit as commercial activity under §15(2) EStG: repeated production is sustained participation in economic activity, not private asset management; no minimum annual revenue threshold applies \[24\]. UK HMRC considers organization, scale, risk and commerciality when assessing whether staking is a trade \[25\]; the US IRS recognizes mining as a potential trade/business, while proof-of-stake classification depends on applicable facts and rules \[26\]; Canada recognizes business income from mining and staking \[27\].

Commercial activity does not require incorporation. Sole proprietorships generally simplify administration and lower recurring costs but expose operators to greater personal liability. A limited-liability company can separately own cryptocurrency, hardware and contractual rights, segregating existing private holdings from business assets and enabling operators to assess and, if necessary, discontinue the business without commingling them. It can limit business-liability exposure and aid continuity, but protection is not absolute and incorporation entails accounting, tax, reporting and corporate administration obligations \[28\]. Incorporation is a risk-management choice.

Even self-administered businesses may need external tax or compliance expertise; automation and unpaid work cannot necessarily eliminate those costs. Annual expenses should be prorated and establishment costs separated from recurring expenditure. Published German GmbH pricing examples start at \~€2,000/year for accounting, annual statements and tax returns; a more extensive operating-company example is €3,500/year (\~€292/month), or **\$321/month** at the November 2026 exchange rate \[29\]. The latter is the reference overhead used in constructed models. Bundesbank research finds that non-scaling regulatory obligations disproportionately burden smaller businesses \[30\]. Business overhead is thus economically distinct from infrastructure, with substantial variation between structures.

## 2.4 Operator labor

Even automated pools require human oversight: monitoring, incident response, upgrades and hard forks, security decisions, cold-key management and KES rotation. A compromised cold key cannot be replaced while preserving the pool ID; a new identity loses continuity of its established on-chain history and existing delegations, requiring every delegator to redelegate \[31\]. Years of reputation and business development may be jeopardized, making direct human control of cold-key operations particularly important even with AI and automation.

Input Output Research estimates **5–15 hours/month** of steady-state work and cites DevOps/sysadmin rates starting at **\$43/hour** \[4\]. The illustrative valuation uses only five hours at \$43, or **\$215/month**, excluding major upgrades, exceptional incidents and work beyond that baseline. This is imputed economic cost.

## 2.5 Future resource requirements: Linear Leios

The Intersect Technical Steering Committee's provisional *Linear Leios: SPO cost impact* (October 2026\) models additional monthly infrastructure expenditure relative to Praos for one BP and two relays \[20\]:

| Throughput capacity relative to Praos | Bare metal | Hyperscaler (fixed costs) | Hyperscaler (full utilization) |
| :---- | ----: | ----: | ----: |
| 1.5× | \$4 | \$9 | \$22 |
| 3× | \$14 | \$36 | \$90 |
| 5× | \$28 | \$72 | \$180 |
| 10× | \$64 | \$162 | \$404 |
| 15× | \$99 | \$252 | \$629 |

These are provisional cost estimates excluding one-time hardware upgrades and migration expenditure. On 3 December 2026, MusashiNet reached a reported transaction-data throughput of 200 kB/s over a five-minute averaging window, approximately 40× current mainnet throughput \[54\].

**Some capacity-related expenditure arises before corresponding transaction demand and fee income.**

The model assumes full-history retention, relay fan-out of three to five, 95% space efficiency and additional compute capacity. It implies \~50 GB extra monthly chain growth per full-history node at 5× and 175 GB at 15×, excluding existing history and baseline growth. Pruning can reduce local storage, but these costs remain relevant for operators preserving complete history and decentralized data availability \[19\]. The TSC estimates are not Amaru-specific.

The TSC recommends reviewing compensation as capacity increases: low margins constrain participation in additional fees. It considers a higher minimum fixed fee as an interim response and capacity-linked compensation longer term, without prescribing a margin. Section 5 tests incremental margin income using its 8M ADA pool example and separate no-new-revenue stress cases.

## 2.6 Future resource requirements: post-quantum signatures and cryptography

Cardano's post-quantum transition introduces a separate cost driver. CPS-0030 identifies vulnerabilities in cryptographic primitives governing pool operational control, slot leadership, block production and aggregate signatures, including those used by Leios, Peras and Mithril \[32\]. Input Output Research identifies post-quantum migration as a structural consensus-architecture change affecting validation time and node resources \[33\].

On 3 December 2026, Charles Hoskinson presented a draft migration roadmap, emphasizing that substantially larger post-quantum signatures and other cryptographic artifacts could enlarge transactions and absorb some of Leios's throughput gains. He identified SPOs as likely bearing much of the operational burden through more capable hardware and faster network connections \[34\]. Verification and storage requirements will depend on the primitives and implementation chosen.

Consequently, higher network data-processing capacity may partly preserve existing transaction throughput while strengthening security rather than accommodate new economic activity. Higher hardware, networking or validation expenditure need not produce corresponding fee income. The impact depends on cryptographic choices, implementation efficiency, transaction demand, fee parameters and migration strategy.

**Post-quantum migration represents an emerging cost driver for SPOs that remains too uncertain to quantify reliably at this stage. The initial minimum margin should therefore provide financial headroom beyond current economic cost recovery to accommodate additional resource requirements.**

# 3\. Sustainability objective and incentive design

## 3.1 Economic viability before saturation

Cardano's reward-sharing mechanism targets an equilibrium of `k` fully saturated pools (`k = 500`) \[35\]\[36\]. The Shelley incentive specification distinguishes reimbursement of operating costs from compensation for operator effort and risk \[35\]; IOG emphasizes maximizing sustainable pools while balancing costs and delegated-stake rewards \[37\]. **The intended saturation equilibrium is not a requirement that independent operators reach saturation before becoming viable.** Baseline infrastructure is largely independent of stake, while fee income strongly depends on it; larger pools have greater incentives and resources to invest in resilience.

Operator fees must be distinguished from stake-proportional returns on the operator's own capital, generally obtainable through passive delegation without the responsibilities of running infrastructure \[4\]\[35\]. Pledge can influence pool rewards but does not replace compensation for operating services. Skilled independent operators should have a credible economic reason to maintain infrastructure rather than delegate elsewhere.

Three sustainability levels matter: **cash-cost recovery** (recurring bills), **economic cost recovery** (including operator labor), and **long-term operational sustainability** (headroom for hardware replacement, incidents, upgrades and reinvestment). Cash-positive operation can consume capital or rely on unpaid labor. Economic break-even alone provides neither financial headroom nor profit as an entrepreneurial incentive. Compensation for operator labor is an economic cost component, not a return on entrepreneurial risk.

Community and volunteer pools, shared corporate infrastructure and lean business structures are legitimate operating models. However, not every operator has access to existing business structures or shared resources, and operators differ in how they value the opportunity cost of their time.

**If Cardano aspires to become a global financial operating system, the economic sustainability of its decentralized infrastructure must not depend on operators subsidizing operations through external business activities or sacrificing their personal time without adequate compensation.**

At minimum, efficiently operated, legally compliant pools should be economically viable at saturation, with a credible path before it. Input Output Research finds 42% of delegators have remained with the same pool for more than 2.7 years and redelegation frequency has declined \~75% since early Shelley \[38\]. Persistent delegation relationships can delay emerging pools' growth and make established pools vulnerable to stake losses. If viability required full saturation, operators might retire before reaching or regaining it, raising barriers to entry and risking concentration of stake and block production. This conflicts with Cardano's decentralization objective, a dimension assessed by the Edinburgh Decentralisation Index (EDI) \[39\].

## 3.2 Operator attrition and diversity

Registered pools declined from 3,117 in May 2024 to \~2,883 in November 2026 (−234; −7.5%) \[40\]\[41\]. Independent on-chain research identifies declining block-producing participation and greater retirement likelihood for smaller pools \[42\]. Retirements have multiple causes and pool counts do not directly measure independent operator counts. Nevertheless, continued attrition risks reducing infrastructure diversity.

**Sustainable operating economics are a prerequisite for preserving independent operator participation and long-term infrastructure diversity.**

## 3.3 Partner-chain incentives and competitive dynamics

Cardano's partner-chain vision envisages new blockchain networks leveraging Cardano's established security and infrastructure \[57\]. The emergence of partner chains introduces additional economic opportunities for Cardano stake pool operators and their delegators. Midnight's proposed block production reward mechanism distributes NIGHT rewards to participating Cardano SPOs and their delegators, applying the pool's registered Cardano margin without applying its fixed ADA fee \[55\].

Additional partner-chain rewards could strengthen the overall economic incentive to delegate ADA, partially or fully offsetting reductions in ADA staking yields. Participating operators may also benefit from additional revenue streams and shared infrastructure efficiencies.

However, partner-chain operation introduces its own infrastructure and operational costs. Applying Cardano's registered margin to additional reward streams could extend competitive pressure on margins beyond Cardano itself. Partner-chain participation could become a de facto competitive requirement for retaining ADA delegation, while operators simultaneously face pressure to reduce their margins to zero. This dynamic is already emerging, with a stake pool operator publicly promoting a 0% margin to maximize delegators' NIGHT rewards while explicitly acknowledging the associated sustainability and centralization risks \[56\]. Such incentives could force independent operators to subsidize additional network infrastructure merely to remain competitive on Cardano, structurally favoring capital-rich operators capable of absorbing these costs.

**Cardano's infrastructure must remain economically sustainable independently of participation in additional networks. Partner-chain rewards should complement sustainable Cardano staking economics rather than substitute for them. A minimum margin framework should encourage broad participation in partner-chain validation for the benefit of delegators and ecosystem decentralization, rather than create economic incentives that deter independent operators or favor those capable of subsidizing infrastructure. As Cardano evolves into a security provider and launch platform for partner chains, its staking incentive framework gains strategic importance beyond Cardano itself.**

## 3.4 Calibration criteria and analytical benchmarks

A common proportional floor should balance delegator rewards against independent operator viability, reasonable compensation for work, operational diversity and capacity to absorb upcoming technical requirements. Additional mandatory transfers must be justified by their incremental benefits relative to lower alternatives and assessed alongside removal of the fixed-fee floor.

The analysis uses approximately 50%, 75% and full saturation as illustrative reward benchmarks, not protocol-defined profitability thresholds, and extrapolates smaller-pool economics separately. It distinguishes published models, observed survey and on-chain data, documented expenses, advertised prices and counterfactual assumptions.

# 4\. Empirical evidence and analytical inputs

## 4.1 Cardano Foundation 2026 SPO infrastructure survey

Unlike the 2024 infrastructure survey \[43\], the Cardano Foundation's 2026 SPO infrastructure and cost survey \[44\], which closed on 30 November 2026, includes operating costs. It received 71 voluntary responses representing 105 mainnet pools: 61 single-pool operators and ten multi-pool operators representing 44 pools.

The author contributed to the analysis of the survey's operating cost data.

The survey records monthly USD costs for server infrastructure (Q8a) and work, administration and other costs (Q8b). Q8b combines two components of the economic model in this proposal and explicitly permits zero when personal maintenance time or other expenses are not factored in. Zero is valid, not missing data or proof of omitted costs; positive responses may also exclude labor or other costs. Reported totals therefore need not represent complete economic or exclusively cash costs. Totals are calculated per respondent before aggregation, retaining all valid zeros.

**Policy-relevant findings** \[44\]:

- **Cost and provisioning heterogeneity.** Single-pool median infrastructure costs range from \$110 to \$200 across stake bands, and median total costs from \$185 to \$350; neither increases monotonically. Median infrastructure expenditure rises across relay-count categories, but ranges overlap and means are non-monotonic. Shared workloads do not consistently imply lower expenditure.  
- **Operator type.** Multi-pool respondents report approximately 30% lower median total costs per pool, after normalizing costs per pool and weighting operators equally. This is consistent with economies of scale, although provisioning and accounting differences may also contribute.  
- **Accounting scope.** 48/71 respondents (67.6%) report zero Q8b. Among single-pool respondents, median reported totals are \$200 overall (n \= 61), \$150 for zero Q8b (n \= 41\) and \$465 for positive Q8b (n \= 20).  
- **Upgrade affordability.** 32/71 (45.1%) report difficulty financing future resource increases or existing resource demands already exceeding pool earnings; all nine in the latter category operate a single pool. Financial constraints appear across all four stake bands.

## 4.2 Documented operating model and cost-accounting sensitivities

The author operates STR8, an established independent single pool averaging \~70% saturation during the reward observation period. Its infrastructure comprises a primary BP, geographically separate dedicated failover BP, two geographically separated relays, independent monitoring in another data center and a separately hosted website. It combines owned enterprise-grade bare metal in colocation with rented dedicated-CPU VPSs for BPs/relays, using inexpensive Netcup hosting for independent monitoring.

Dedicated CPUs and geographically separated block-producer failover are deliberate investments in operational reliability and resilience. The German limited-liability company was established to enable continued stake pool operation in compliance with German tax and commercial law, while managing business risk and separating business assets from private holdings.

| Cost component | Monthly cost (USD) | Basis |
| :---- | ----: | :---- |
| Infrastructure and hosting | \$413 | Actual recurring expenditure |
| Business, accounting and compliance | \$331 | Actual expenditure; annual obligations prorated |
| **Recurring cash costs (reported in survey)** | **\$744** | **Actual operating expenses** |
| Operator labor | \$215 | Illustrative: 5 hours × \$43 |
| **Assessed economic costs** | **\$959** | **Cash costs plus imputed labor** |

The \$959 assessment excludes hardware replacement reserves, major upgrades, extraordinary expenses and work beyond the five-hour baseline. Ownership of physical hardware lowers recurring hosting expenditure but involves upfront investment and eventual replacement costs.

Figure 1 brings these findings together, illustrating how alternative treatments of business administration and operator labor affect reported single-pool operating costs.

![][image1]
<p align="center">
  <em><strong>Figure 1.</strong> Author’s analysis of the Cardano Foundation’s 2026 SPO infrastructure and cost survey.</em>
</p>

**Method.** Retain all 61 single-pool observations. Apply monthly administration allowances of \$0, \$150 (illustrative lean model) or \$321 (reference model \[29\]) to respondents reporting zero Q8b costs. Imputed labor of \$215/month \[4\] is applied either to the zero-Q8b group alone or to both groups, with possible double-counting in the positive-Q8b group. Section 5.3 evaluates the resulting cost sensitivities and coverage.

**Data provenance and verification**. The author contributed to the survey's statistical analysis and visualization. Calculations use the exact underlying cost observations. The published Chart 4B \[44\] allows independent graphical plausibility checks, but not exact numerical reproduction. Quartiles use inclusive linear interpolation.

**Reconciliation of reported and economic costs.** The author deliberately reported only actual infrastructure and administrative expenditure to improve comparability across survey responses. Combining administration and labor in a single survey question limits comparability, as operators differ substantially in time commitment, technical expertise and valuation of their own time. Future surveys should therefore capture all three economic cost components separately.

Adding \$215 in imputed operator labor to STR8's reported cash costs of \$744 results in an assessed economic cost of \$959. Together with the 41 zero-Q8b responses, this establishes that at least 42 of 61 single-pool respondents (68.9%) did not include a positive labor valuation in Q8b.

### Constructed published-cost models

Adding the same \$321 reference business overhead \[29\] and \$215 labor \[4\] to published infrastructure estimates produces constructed economic models.

| Cost model | Infrastructure | Business costs | Labor | Combined USD/month |
| :---- | ----: | ----: | ----: | ----: |
| Input Output Research \[4\] | \$110–270 | \$321 | \$215 | \$646–806 |
| Lopez de Lara \[8\] | \$667 | \$321 | \$215 | \$1,203 |
| **Documented operator model (actual plus imputed)** | **\$413** | **\$331** | **\$215** | **\$959** |

STR8's actual administration differs from the reference by \$10/month (\~3%). Its infrastructure costs are below the cloud-based \$667 model despite geographically separate BP failover, partly reflecting hybrid hosting and upfront hardware investment.

## 4.3 Observed on-chain reward histories

Blockfrost stake pool history data cover **18 consecutive epochs (650–667), 90 days from 17 August to 15 November 2026** \[45\]. Three distinct pools with relatively stable active stake provide reward observations near 50%, 75% and at/above saturation; identities, IDs and methodology appear in \[45\].

| Observation metric | \~50% saturation | \~75% saturation | Saturated (≥100%) |
| :---- | :---- | :---- | :---- |
| Average active stake | 39.93M ADA | 58.65M ADA | 83.62M ADA |
| Blocks produced | 721 | 1,137 | 1,583 |
| **Gross rewards, 18 epochs** | **204,646.58 ADA** | **325,314.17 ADA** | **422,366.41 ADA** |
| **Gross rewards / average month** | **69,210.34 ADA** | **110,019.44 ADA** | **142,841.97 ADA** |

The analysis uses observed on-chain gross rewards, incorporating reserve emissions, transaction fees and actual block production. These reward observations provide a common empirical basis for evaluating operator income across different margins.

Published cost benchmarks, survey-derived cost distributions and constructed economic models are evaluated against the same reward observations, enabling direct comparisons of cost recovery and financial headroom across different operating models and saturation levels.

Reward observations and cost models are independent analytical inputs.

Cardano's reward formula caps stake for optimal pool rewards at `z₀ = 1/k`; actual rewards also reflect performance and slot-assignment luck. Pledge differences have only a minor impact at the sampled pools' relatively low pledge under `a0 = 0.3`.

### Epoch-by-epoch gross pool rewards

| Epoch | \~50% saturation (ADA) | \~75% saturation (ADA) | Saturated, ≥100% (ADA) |
| :---- | ----: | ----: | ----: |
| 650 | 11,865.09 | 17,926.29 | 26,278.81 |
| 651 | 10,323.57 | 17,940.34 | 24,418.93 |
| 652 | 12,969.85 | 18,659.38 | 24,432.66 |
| 653 | 12,781.30 | 21,051.21 | 26,640.06 |
| 654 | 8,624.58 | 15,830.50 | 24,446.49 |
| 655 | 10,634.77 | 20,986.18 | 21,995.53 |
| 656 | 10,605.86 | 14,929.81 | 23,470.86 |
| 657 | 13,733.46 | 18,917.81 | 21,568.64 |
| 658 | 12,767.03 | 17,441.72 | 23,926.50 |
| 659 | 13,522.21 | 17,930.60 | 20,736.86 |
| 660 | 15,951.01 | 14,396.53 | 21,822.01 |
| 661 | 10,924.81 | 19,248.72 | 25,856.76 |
| 662 | 9,117.20 | 17,366.31 | 21,160.04 |
| 663 | 11,108.49 | 25,399.44 | 22,270.23 |
| 664 | 9,103.76 | 15,961.69 | 20,902.37 |
| 665 | 9,670.30 | 17,382.51 | 24,663.42 |
| 666 | 8,749.91 | 14,941.71 | 22,565.59 |
| 667 | 12,193.37 | 19,003.43 | 25,210.65 |
| **Total** | **204,646.58** | **325,314.17** | **422,366.41** |

*Individual values are rounded to two decimals for display; calculations use the original precision from Blockfrost. Pool identities, IDs and retrieval methodology are documented in \[45\].*

## 4.4 ADA valuation and common calculation methodology

Operator fees are earned in ADA while infrastructure and business expenses are overwhelmingly payable in fiat. Lower ADA prices can undermine sustainability even with unchanged rewards and costs. The analysis holds observed ADA rewards and monthly USD costs constant across four valuations:

| Valuation scenario | ADA/USD | Interpretation |
| :---- | ----: | :---- |
| Downside stress case | \$0.10000 | Hypothetical low-price environment |
| 21 November 2026 reference | \$0.14400 | Point-in-time benchmark assumption |
| 90-day historical TWAP approximation | \$0.21507 | Hourly ADA/USD prices, 18 August–15 November 2026 \[46\] |
| 365-day historical TWAP approximation | \$0.25844 | Hourly ADA/USD prices, 16 November 2025–15 November 2026 \[46\] |

The TWAP approximations are arithmetic means of Coinbase Exchange ADA-USD hourly closes (2,160 observations over 90 days; 8,760 hourly intervals over 365 days). Five missing hours on 8 May 2026 (02:00–06:59 UTC) during the documented outage are filled with the last close \[46\]. The 90-day valuation corresponds to the reward period, while the annual valuation provides a longer-term sensitivity applied to the same rewards. The \$0.100 case represents a downside stress scenario.

Monthly gross reward R \= 90-day observed total × 30.4375/90 (365.25 days/year). At zero registered fixed fees, hypothetical monthly operator fee income in ADA \= R × m; in USD \= R × m × ADA/USD. Break-even margin \= monthly cost / monthly gross reward in USD. Headroom \= fee income less the specified cost. Gross rewards include operator and stakeholder shares; operator fees exclude normal returns attributable to operator stake. Changing fees reallocates existing rewards, not monetary expansion. Unless indicated otherwise, Section 5 uses these common assumptions.

# 5\. Evaluation of alternatives: margins of 4–10%

## 5.1 Operator fee income and valuation-dependent break-even

| Margin | \~50% saturation (ADA/month) | \~75% saturation (ADA/month) | Saturated, ≥100% (ADA/month) |
| :---- | ----: | ----: | ----: |
| 4% | 2,768.41 | 4,400.78 | 5,713.68 |
| 5% | 3,460.52 | 5,500.97 | 7,142.10 |
| 6% | 4,152.62 | 6,601.17 | 8,570.52 |
| **7%** | **4,844.72** | **7,701.36** | **9,998.94** |
| 8% | 5,536.83 | 8,801.56 | 11,427.36 |
| 9% | 6,228.93 | 9,901.75 | 12,855.78 |
| 10% | 6,921.03 | 11,001.94 | 14,284.20 |

These are hypothetical fee amounts, not actual historical operator earnings. The primary controlled comparison applies the documented economic cost model of \$959 (\$744 actual cash expenditure \+ \$215 imputed labor) to all three reward observations.Most of its recurring expenses are fixed and need not change proportionally with delegated stake. Other models are tested separately.

| ADA valuation | \~50%: break-even margin | \~75%: break-even margin | Saturated (≥100%): break-even margin |
| :---- | ----: | ----: | ----: |
| Downside scenario (\$0.100) | 13.86% | 8.72% | 6.71% |
| 21 November reference (\$0.144) | 9.62% | 6.05% | 4.66% |
| Historical 90-day TWAP (\$0.21507) | 6.44% | 4.05% | 3.12% |
| Historical 365-day TWAP (\$0.25844) | 5.36% | 3.37% | 2.60% |

*Break-even margin \= monthly assessed economic costs divided by monthly gross pool rewards valued in USD, assuming zero fixed fees. All three reward levels are observed on-chain and evaluated against the same cost model. Capital reserves and extraordinary expenditure are excluded.*

At both historical valuations, 5% covers \$959 at \~75% and full saturation but not \~50% (break-even 6.44% and 5.36%); 7% covers all three. At \$0.144, required margins are 9.62%, 6.05% and 4.66%; at \$0.100, even 7% covers costs only at saturation.

## 5.2 Cross-model and administrative-cost sensitivity

At the November reference valuation, the same reward observations test the constructed models and a \$628 zero-administration sensitivity (\$413 documented infrastructure plus \$215 labor).

| Economic cost model | Monthly costs | \~50% saturation | \~75% saturation | Saturated (≥100%) |
| :---- | ----: | ----: | ----: | ----: |
| Documented infrastructure \+ labor, **zero administrative expenditure** (sensitivity) | \$628 | 6.30% | 3.96% | 3.05% |
| IOR lower estimate \+ reference overhead and labor \[4\]\[29\] | \$646 | 6.48% | 4.08% | 3.14% |
| **Documented recurring cash costs, excluding imputed labor** | **\$744** | **7.47%** | **4.70%** | **3.62%** |
| IOR upper estimate \+ reference overhead and labor \[4\]\[29\] | \$806 | 8.09% | 5.09% | 3.92% |
| **Documented operator model (actual plus imputed)** | **\$959** | **9.62%** | **6.05%** | **4.66%** |
| Lopez de Lara \+ reference overhead and labor \[8\]\[29\] | \$1,203 | 12.07% | 7.59% | 5.85% |

*Break-even margins assume \$0.144/ADA, zero fixed fees and observed pool rewards. The zero-administration sensitivity does not separately value administrative labor. Hardware replacement and extraordinary expenditure are excluded.*

At \~50% saturation, the zero-administration model requires a margin of 6.30%; 7% provides approximately \$70/month in financial headroom. At \~75%, break-even margins across the six operating models range from 3.96% to 7.59%. A 6% margin covers four models, 7% covers five, and 8% covers all six. At full saturation, 6% already covers all six models.

The comparison demonstrates the economic significance of administrative expenditure independently of infrastructure costs. Lower margins can suffice for lower-overhead operating models, particularly at higher reward levels, while higher margins provide greater financial headroom.

## 5.3 Survey-based cost and accounting sensitivities

The survey's reported cost benchmarks \[44\] and conditional cost distributions from Figure 1 are evaluated against the three reward histories at \$0.144/ADA and zero fixed fees. This enables comparison of cost recovery across different margins, accounting practices and saturation levels. Cost coverage does not establish sufficient financial headroom or profitability.

| Survey cost benchmark | Monthly reported cost | \~50% saturation | \~75% saturation | Saturated (≥100%) |
| :---- | ----: | ----: | ----: | ----: |
| All single-pool — Q1 | \$100 | 1.00% | 0.63% | 0.49% |
| Zero additional costs — median | \$150 | 1.51% | 0.95% | 0.73% |
| All single-pool — median | \$200 | 2.01% | 1.26% | 0.97% |
| Positive additional costs — Q1 | \$260 | 2.61% | 1.64% | 1.26% |
| All single-pool — Q3 | \$450 | 4.52% | 2.84% | 2.19% |
| Positive additional costs — median | \$465 | 4.67% | 2.94% | 2.26% |
| Positive additional costs — Q3 | \$617.25 | 6.19% | 3.90% | 3.00% |

At the November valuation, 4% covers the overall median at all three reward levels and the positive-Q8b Q3 at \~75% and saturation. At \~50%, 5% covers the positive subgroup median but not Q3 (\$617.25; 6.19%); 7% covers Q3 with \~\$80 headroom. At \$0.100, the subgroup's median and Q3 require respectively 6.72% and 8.92% at \~50%, and 4.23% and 5.61% at \~75%; 7% does not cover Q3 at \~50%. Higher valuations improve recovery at all margins. **4–5% covers many reported benchmarks, particularly at higher reward levels.**

### Conditional economic-cost sensitivity (Figure 1\)

The cost-accounting scenarios introduced in Figure 1 are evaluated across all three reward levels to determine the corresponding break-even margins.

| Cost-accounting scenario | Median (IQR), USD/month | \~50% saturation | \~75% saturation | Saturated (≥100%) |
| :---- | ----: | ----: | ----: | ----: |
| Reported costs, unchanged | \$200 (\$100–450) | 2.01% | 1.26% | 0.97% |
| Labor only; zero-Q8b group | \$415 (\$295–500) | 4.16% | 2.62% | 2.02% |
| Lean administration \+ labor; zero-Q8b group | \$500 (\$425–615) | 5.02% | 3.16% | 2.43% |
| Reference administration \+ labor; zero-Q8b group | \$646 (\$561–756) | 6.48% | 4.08% | 3.14% |
| Lean administration; labor in both groups | \$565 (\$465–695) | 5.67% | 3.57% | 2.75% |
| Reference administration; labor in both groups | \$686 (\$611–786) | 6.88% | 4.33% | 3.34% |

*Author's calculations based on the survey \[44\] and the cost-accounting methodology described in Section 4.2.*

At \~50% saturation, 5% covers the labor-only median (\$415) and nearly covers the lean administration and labor median (\$500). A 6% margin also covers the lean scenario with labor applied to both groups (\$565), while 7% covers both reference administration and labor medians (\$646 and \$686). An 8% margin additionally covers both reference upper quartiles (\$756 and \$786).

At \~75% saturation, 5% covers all modeled medians and upper quartiles, although financial headroom remains limited against the higher cost benchmarks. At the 90-day historical valuation of \$0.21507/ADA, 5% covers all modeled medians even at \~50% saturation.

**The results demonstrate the economic significance of cost-accounting scope and reward purchasing power, independently of the documented \$959 operating model.**

### Distribution-level coverage across margins of 4–10%

Median comparisons conceal the distribution of cost profiles across fee-income thresholds. The following tables count cost profiles whose monthly costs do not exceed operator fee income at each reward benchmark, using the same 61 cost observations and Figure 1 adjustments.

**\~50% saturation reward observation**

| Cost-accounting scenario | 4% | 5% | 6% | 7% | 8% | 9% | 10% |
| :---- | ----: | ----: | ----: | ----: | ----: | ----: | ----: |
| Reported costs, unchanged | 42 | 47 | 53 | 54 | 55 | 57 | 57 |
| Labor only; zero-Q8b group | 28 | 43 | 50 | 51 | 54 | 56 | 56 |
| Lean administration \+ labor; zero-Q8b group | 10 | 30 | 45 | 50 | 52 | 55 | 56 |
| Reference administration \+ labor; zero-Q8b group | 7 | 11 | 23 | 36 | 48 | 52 | 53 |
| Lean administration; labor in both groups | 6 | 25 | 37 | 46 | 51 | 53 | 55 |
| Reference administration; labor in both groups | 3 | 6 | 15 | 32 | 47 | 50 | 52 |

**\~75% saturation reward observation**

| Cost-accounting scenario | 4% | 5% | 6% | 7% | 8% | 9% | 10% |
| :---- | ----: | ----: | ----: | ----: | ----: | ----: | ----: |
| Reported costs, unchanged | 54 | 55 | 57 | 58 | 60 | 60 | 60 |
| Labor only; zero-Q8b group | 51 | 54 | 56 | 57 | 60 | 60 | 60 |
| Lean administration \+ labor; zero-Q8b group | 47 | 52 | 55 | 56 | 59 | 60 | 60 |
| Reference administration \+ labor; zero-Q8b group | 25 | 48 | 53 | 55 | 58 | 59 | 60 |
| Lean administration; labor in both groups | 41 | 51 | 53 | 56 | 57 | 59 | 60 |
| Reference administration; labor in both groups | 19 | 47 | 51 | 55 | 56 | 58 | 60 |

*Coverage counts out of 61 cost profiles, based on the survey \[44\] and the methodology in Section 4.2. Calculations use \$0.144/ADA and unrounded monthly fee income.*

At \~50% saturation, reported-cost coverage changes little above 6%. However, under reference administration and labor assumptions for the zero-Q8b group, coverage increases substantially from 23 profiles at 6% to 36 at 7% and 48 at 8%, with diminishing gains at 9–10%. The both-group labor scenario exhibits a similar pattern.

**The economic benefits of higher margins become substantially more pronounced when administration and operator labor are included in the cost models.**

At \~75% saturation, 5% already covers 48 of the 61 profiles under the zero-group reference scenario, increasing to 55 at 7% and 58 at 8%. At the 90-day historical valuation, 5% covers 45 of these profiles even at \~50% saturation.

**Higher reward levels and favorable ADA valuations reduce the margin required for economic cost recovery.**

## 5.4 Infrastructure efficiency and combined low-cost sensitivities

The first test varies infrastructure alone, holding reference overhead (\$321) and labor (\$215) constant (\$536/month combined). Lower hardware costs need not lower business expenses or work. The scenarios use the illustrative hosting configurations in Section 2; hosting costs are rounded to whole dollars and documented infrastructure is standardized using reference overhead.

| Infrastructure scenario | Infrastructure | Total economic cost | \~50% sat. | \~75% sat. | Saturated (≥100%) |
| :---- | ----: | ----: | ----: | ----: | ----: |
| Gregaard hosting | \$23 | \$559 | 5.61% | 3.53% | 2.72% |
| Equal VPS Lite | \$31 | \$567 | 5.69% | 3.58% | 2.76% |
| Selected locations, shared | \$47 | \$583 | 5.85% | 3.68% | 2.83% |
| Selected locations, dedicated | \$70 | \$606 | 6.08% | 3.83% | 2.95% |
| Dedicated \+ standby BP | \$94 | \$630 | 6.32% | 3.98% | 3.06% |
| Akamai G6 dedicated, three nodes | \$144 | \$680 | 6.82% | 4.29% | 3.31% |
| Akamai G6 \+ standby BP | \$216 | \$752 | 7.55% | 4.75% | 3.66% |
| IOR upper infrastructure estimate | \$270 | \$806 | 8.09% | 5.09% | 3.92% |
| Documented infrastructure (standardized) | \$413 | \$949 | 9.52% | 5.99% | 4.61% |

At \~50%, 4%, 5%, 6% and 7% yield \~\$399, \$498, \$598 and \$698. Gregaard's \$23 hosting with reference overhead/labor requires 5.61%; 6% already covers it, 7% provides more headroom. At \~75% even 4% covers several reduced-cost scenarios.

A separate no-new-revenue stress test starts with \$94 four-node hosting. Adding \$28 or \$99 (TSC bare-metal increments at 5× and 15× for its three-node architecture, used only as stress amounts) raises costs to \$658 or \$729 and \~50% break-even margins to 6.60% or 7.31%. A 50% hosting-price increase alone, below some 2026 increases \[22\]\[23\], produces \$677 and 6.79%. These are separate counterfactuals, not additive forecasts or Amaru-specific costs; additional transaction-fee revenue is held at zero.

### Combined low-cost sensitivity

The next scenarios vary all three components, including cash-cost models without imputed labor.

| Infrastructure | Administration | Labor | Total | \~50% sat. | \~75% sat. | Saturated (≥100%) |
| ----: | ----: | ----: | ----: | ----: | ----: | ----: |
| \$23 | \$0 | \$0 | \$23 | 0.23% | 0.15% | 0.11% |
| \$23 | \$0 | \$215 | \$238 | 2.39% | 1.50% | 1.16% |
| \$94 | \$0 | \$215 | \$309 | 3.10% | 1.95% | 1.50% |
| \$144 | \$0 | \$215 | \$359 | 3.60% | 2.27% | 1.75% |
| \$23 | \$321 | \$0 | \$344 | 3.45% | 2.17% | 1.67% |
| \$23 | \$321 | \$215 | \$559 | 5.61% | 3.53% | 2.72% |
| \$413 | \$331 | \$215 | \$959 | 9.62% | 6.05% | 4.66% |

4% or less can suffice for lean or volunteer models, particularly at higher saturation. Low reported survey costs \[44\] and Figure 1's labor-only scenario support the inclusion of these models in the analysis. Favorable ADA valuations expand the range of models viable at low margins.

## 5.5 Smaller pools and break-even stake

Lopez de Lara identifies \~3M ADA as the stake required for a 95% probability of at least one block per epoch \[8\], a regular-production rather than economic threshold. The TSC's Leios analysis uses 8M ADA (\~10% saturation) \[20\]. The following extrapolates proportionally from the \~50% reward observation (69,210.34 ADA/month at 39.93M ADA).

Gross rewards are approximately 5,200 ADA/month at 3M stake and 13,866 ADA/month at 8M stake.

| Margin | 3M stake (ADA/month) | 3M stake (USD/month) | 8M stake (ADA/month) | 8M stake (USD/month) |
| :---- | ----: | ----: | ----: | ----: |
| 4% | 208 | \$30 | 555 | \$80 |
| 5% | 260 | \$37 | 693 | \$100 |
| 6% | 312 | \$45 | 832 | \$120 |
| 7% | 364 | \$52 | 971 | \$140 |
| 8% | 416 | \$60 | 1,109 | \$160 |
| 9% | 468 | \$67 | 1,248 | \$180 |
| 10% | 520 | \$75 | 1,387 | \$200 |

*Illustrative proportional extrapolation from observed mainnet rewards, assuming zero fixed fees and the November reference valuation of \$0.144/ADA.*

At both stake levels, none of the illustrated 4–10% margins covers the \$628 zero-administration model. While the \$23 hosting configuration alone is covered at 4%, its suitability for reliable production operation is highly questionable for the reasons established in Section 2.1. At 8M ADA, margins of 6–10% cover the lower end of IOR's \$110–270 infrastructure benchmark \[4\] before other costs.

At 7%, estimated monthly fee income of \$52 at 3M ADA and \$140 at 8M ADA remains substantially below the reported median costs of \$185 and \$350 in the corresponding survey stake bands \[44\].

As stake grows, the difference between margins becomes more consequential. Under proportional rewards, break-even stake is inversely proportional to the margin. Increasing 5% to 7% reduces estimated required stake by **28.6%**; increasing 6% to 7% reduces it by **14.3%**, and increasing 7% to 8% by **12.5%**, holding costs, ADA valuation and the reward rate constant.

**Break-even stake (million ADA), ADA \$0.144**

| Economic cost model | 4% | 5% | 6% | 7% | 8% | 9% | 10% |
| :---- | ----: | ----: | ----: | ----: | ----: | ----: | ----: |
| Gregaard hosting only (\$23/month) | 2.3 | 1.8 | 1.5 | 1.3 | 1.2 | 1.0 | 0.9 |
| Gregaard hosting \+ labor, zero administration (\$238/month) | 23.8 | 19.1 | 15.9 | 13.6 | 11.9 | 10.6 | 9.5 |
| Gregaard hosting \+ reference overhead and labor (\$559/month) | 56.0 | 44.8 | 37.3 | 32.0 | 28.0 | 24.9 | 22.4 |
| Survey all single-pool median (\$200/month) | 20.0 | 16.0 | 13.4 | 11.4 | 10.0 | 8.9 | 8.0 |
| Survey positive additional-cost median (\$465/month) | 46.6 | 37.3 | 31.1 | 26.6 | 23.3 | 20.7 | 18.6 |
| Survey positive additional-cost Q3 (\$617.25/month) | 61.8 | 49.5 | 41.2 | 35.3 | 30.9 | 27.5 | 24.7 |
| Zero administration (\$628/month) | 62.9 | 50.3 | 41.9 | 35.9 | 31.5 | 28.0 | 25.2 |
| IOR lower estimate \+ reference overhead and labor (\$646/month) | 64.7 | 51.8 | 43.1 | 37.0 | 32.4 | 28.8 | 25.9 |
| Documented cash costs (\$744/month) | 74.5 | 59.6 | 49.7 | 42.6 | 37.3 | 33.1 | 29.8 |
| IOR upper estimate \+ reference overhead and labor (\$806/month) | — | 64.6 | 53.8 | 46.1 | 40.4 | 35.9 | 32.3 |
| Documented operator (\$959/month) | — | 76.8 | 64.0 | 54.9 | 48.0 | 42.7 | 38.4 |
| Lopez de Lara \+ reference overhead and labor (\$1,203/month) | — | — | — | 68.9 | 60.2 | 53.6 | 48.2 |

**Break-even stake (million ADA), ADA \$0.21507**

| Economic cost model | 4% | 5% | 6% | 7% | 8% | 9% | 10% |
| :---- | ----: | ----: | ----: | ----: | ----: | ----: | ----: |
| Gregaard hosting only (\$23/month) | 1.5 | 1.2 | 1.0 | 0.9 | 0.8 | 0.7 | 0.6 |
| Gregaard hosting \+ labor, zero administration (\$238/month) | 16.0 | 12.8 | 10.6 | 9.1 | 8.0 | 7.1 | 6.4 |
| Gregaard hosting \+ reference overhead and labor (\$559/month) | 37.5 | 30.0 | 25.0 | 21.4 | 18.7 | 16.7 | 15.0 |
| Survey all single-pool median (\$200/month) | 13.4 | 10.7 | 8.9 | 7.7 | 6.7 | 6.0 | 5.4 |
| Survey positive additional-cost median (\$465/month) | 31.2 | 24.9 | 20.8 | 17.8 | 15.6 | 13.9 | 12.5 |
| Survey positive additional-cost Q3 (\$617.25/month) | 41.4 | 33.1 | 27.6 | 23.7 | 20.7 | 18.4 | 16.6 |
| Zero administration (\$628/month) | 42.1 | 33.7 | 28.1 | 24.1 | 21.1 | 18.7 | 16.8 |
| IOR lower estimate \+ reference overhead and labor (\$646/month) | 43.3 | 34.7 | 28.9 | 24.8 | 21.7 | 19.3 | 17.3 |
| Documented cash costs (\$744/month) | 49.9 | 39.9 | 33.3 | 28.5 | 24.9 | 22.2 | 20.0 |
| IOR upper estimate \+ reference overhead and labor (\$806/month) | 54.1 | 43.2 | 36.0 | 30.9 | 27.0 | 24.0 | 21.6 |
| Documented operator (\$959/month) | 64.3 | 51.5 | 42.9 | 36.8 | 32.2 | 28.6 | 25.7 |
| Lopez de Lara \+ reference overhead and labor (\$1,203/month) | — | 64.5 | 53.8 | 46.1 | 40.3 | 35.9 | 32.3 |

*Break-even stake is estimated using proportional extrapolation of observed mainnet rewards and zero fixed fees. Survey benchmarks use reported costs \[44\]; research-based economic models are constructed as described in Section 4.2. A dash (—) indicates that the estimated break-even stake exceeds the reference saturation limit (\~78.1M ADA).*

At \$0.144/ADA, the positive-Q8b median requires 37.3M ADA at 5%, 31.1M at 6% and 26.6M at 7%; its upper quartile requires 49.5M, 41.2M and 35.3M respectively. Figure 1's \$646 zero-group reference scenario requires 51.8M, 43.1M and 37.0M, while the \$686 both-group reference scenario requires 55.0M, 45.8M and 39.3M.

Under the proportional reward model, 7% is the lowest evaluated margin that enables break-even before saturation across all twelve cost models at the November reference valuation. At the 90-day historical valuation, 5% already achieves this.

**Higher proportional margins reduce the stake required for economic viability, shortening the potential path toward sustainable independent pool operation in a persistent delegation market \[38\].**

## 5.6 Prospective Leios cost recovery

The TSC's worked example \[20\] assumes 8M ADA active stake (\~10% saturation), 5× Praos capacity, full utilization and \$0.20/ADA. The pool would receive \~\$393/month in additional transaction-fee rewards. Cardano mainnet currently has underutilized capacity, so full utilization and corresponding revenue cannot be assumed immediately after Leios; post-quantum transaction growth could also absorb throughput gains \[32–34\].

| Operator margin | Additional monthly operator fee income | Recovery of additional bare-metal costs (\$28/month) |
| :---- | ----: | ----: |
| 2% | \$7.86 | 28% |
| 4% | \$15.72 | 56% |
| 5% | \$19.65 | 70% |
| 6% | \$23.58 | 84% |
| **7%** | **\$27.51** | **98%** |
| 8% | \$31.44 | 112% |
| 9% | \$35.37 | 126% |
| 10% | \$39.30 | 140% |

*Calculations extending the TSC's illustrative reward projection, excluding rewards attributable to operator pledge. These figures represent incremental operator fee income and infrastructure cost recovery, not overall pool profitability.*

Even at full utilization and the TSC's assumed valuation of \$0.20/ADA, 6% leaves \$4.42 of the modeled bare-metal increment uncovered, versus \$0.49 at 7%; 8% covers the increment with \$3.44 remaining. None of the tested margins recovers the \$180/month hyperscaler increment from additional margin fees alone.

At the November reference valuation of \$0.144/ADA, additional fee income falls to \$19.81 at 7% and \$22.64 at 8%, covering only 71% and 81% of the additional bare-metal costs, respectively.

**Even at full capacity utilization, recovery of additional infrastructure costs remains highly sensitive to ADA valuation.**

Smaller operators face new resource requirements despite earning smaller shares of network rewards. **Even where a pool voluntarily subsidizes current operation, scaling should not require progressively larger subsidies merely to maintain participation.**

## 5.7 Financial headroom and exchange-rate sensitivity

The following balances after \$959 assessed economic costs show the effect of margins of 4–10% under all three reward observations and four valuations.

| Reward level | Margin | ADA \$0.100 | ADA \$0.144 | ADA \$0.21507 | ADA \$0.25844 |
| :---- | ----: | ----: | ----: | ----: | ----: |
| \~50% saturation | 4% | −\$682 | −\$560 | −\$364 | −\$244 |
| \~50% saturation | 5% | −\$613 | −\$461 | −\$215 | −\$65 |
| \~50% saturation | 6% | −\$544 | −\$361 | −\$66 | \+\$114 |
| \~50% saturation | **7%** | **−\$475** | **−\$261** | **\+\$83** | **\+\$293** |
| \~50% saturation | 8% | −\$405 | −\$162 | \+\$232 | \+\$472 |
| \~50% saturation | 9% | −\$336 | −\$62 | \+\$381 | \+\$651 |
| \~50% saturation | 10% | −\$267 | \+\$38 | \+\$530 | \+\$830 |
| \~75% saturation | 4% | −\$519 | −\$325 | −\$13 | \+\$178 |
| \~75% saturation | 5% | −\$409 | −\$167 | \+\$224 | \+\$463 |
| \~75% saturation | 6% | −\$299 | −\$8 | \+\$461 | \+\$747 |
| \~75% saturation | **7%** | **−\$189** | **\+\$150** | **\+\$697** | **\+\$1,031** |
| \~75% saturation | 8% | −\$79 | \+\$308 | \+\$934 | \+\$1,316 |
| \~75% saturation | 9% | \+\$31 | \+\$467 | \+\$1,171 | \+\$1,600 |
| \~75% saturation | 10% | \+\$141 | \+\$625 | \+\$1,407 | \+\$1,884 |
| Saturated (≥100%) | 4% | −\$388 | −\$136 | \+\$270 | \+\$518 |
| Saturated (≥100%) | 5% | −\$245 | \+\$69 | \+\$577 | \+\$887 |
| Saturated (≥100%) | 6% | −\$102 | \+\$275 | \+\$884 | \+\$1,256 |
| Saturated (≥100%) | **7%** | **\+\$41** | **\+\$481** | **\+\$1,191** | **\+\$1,625** |
| Saturated (≥100%) | 8% | \+\$184 | \+\$687 | \+\$1,499 | \+\$1,994 |
| Saturated (≥100%) | 9% | \+\$327 | \+\$892 | \+\$1,806 | \+\$2,363 |
| Saturated (≥100%) | 10% | \+\$469 | \+\$1,098 | \+\$2,113 | \+\$2,733 |

*All scenarios apply the observed monthly gross rewards and the documented economic cost model of \$959/month, assuming zero fixed fees.*

At \~50%, balances at 5%, 6% and 7% are −\$215, −\$66 and \+\$83 at the 90-day valuation; at the 365-day valuation they are −\$65, \+\$114 and \+\$293. At \~75%, all three cover costs historically, but at \$0.144 the first two fall short and 7% leaves \$150. At that price both 7% and 8% cover costs at \~75% and saturation but not \~50%; 10% narrowly covers the latter. At \~75%, 8% increases the 7% headroom of \$150 to \~\$308. Headroom helps fund replacement, incidents, upgrades and reinvestment.

**Sensitivity to declining reward purchasing power.** With zero fixed fees, a 7% margin provides a 14.3% purchasing-power buffer (1 − 6/7) relative to a 6% margin, absorbing a corresponding decline in ADA rewards, ADA valuation or a combination of both before fee income falls below its previous level.

The following table compares break-even ADA valuations for two economic cost models across all three saturation levels.

| Margin | \$646 model, \~50% sat. | \$646 model, \~75% sat. | \$646 model, ≥100% sat. | \$959 model, \~50% sat. | \$959 model, \~75% sat. | \$959 model, ≥100% sat. |
| :---- | ----: | ----: | ----: | ----: | ----: | ----: |
| 4% | \$0.23335 | \$0.14679 | \$0.11306 | \$0.34641 | \$0.21792 | \$0.16784 |
| 5% | \$0.18668 | \$0.11743 | \$0.09045 | \$0.27713 | \$0.17433 | \$0.13427 |
| 6% | \$0.15556 | \$0.09786 | \$0.07537 | \$0.23094 | \$0.14528 | \$0.11190 |
| **7%** | **\$0.13334** | **\$0.08388** | **\$0.06461** | **\$0.19795** | **\$0.12452** | **\$0.09591** |
| 8% | \$0.11667 | \$0.07340 | \$0.05653 | \$0.17320 | \$0.10896 | \$0.08392 |
| 9% | \$0.10371 | \$0.06524 | \$0.05025 | \$0.15396 | \$0.09685 | \$0.07460 |
| 10% | \$0.09334 | \$0.05872 | \$0.04522 | \$0.13856 | \$0.08717 | \$0.06714 |

*Break-even ADA/USD \= monthly USD cost / (monthly gross ADA rewards × margin). The \$646 model represents Figure 1's reference administration and labor scenario for the zero-Q8b group; the \$959 model represents the documented economic costs.*

At the November reference valuation of \$0.144/ADA, 7% enables economic cost recovery for the \$646 model at \~50% saturation and the \$959 model at \~75% saturation. At full saturation, lower margins suffice for both models.

**Higher proportional margins reduce exposure to declining ADA valuations and reward purchasing power across all operating models and saturation levels.**

## 5.8 Delegator impact and fixed-fee alternatives

The operator margin applies to rewards remaining after the fixed fee, not delegated principal. With zero fixed fees and an illustrative gross annual ROS of 2.2%, staking 10,000 ADA earns 220 ADA annually before operator fees.

| Margin | Net annual ROS | Annual rewards per 10,000 ADA | Delegator rewards vs. 7% | Operator margin income vs. 7% |
| :---- | ----: | ----: | ----: | ----: |
| 4% | 2.112% | 211.2 ADA | \+6.6 ADA | −42.9% |
| 5% | 2.090% | 209.0 ADA | \+4.4 ADA | −28.6% |
| 6% | 2.068% | 206.8 ADA | \+2.2 ADA | −14.3% |
| **7%** | **2.046%** | **204.6 ADA** | **—** | **—** |
| 8% | 2.024% | 202.4 ADA | −2.2 ADA | \+14.3% |
| 9% | 2.002% | 200.2 ADA | −4.4 ADA | \+28.6% |
| 10% | 1.980% | 198.0 ADA | −6.6 ADA | \+42.9% |

*Assumes zero fixed fees and unchanged gross rewards. Relative differences use the proposed 7% margin as the common reference.*

Under these assumptions, each additional percentage point of operator margin reduces annual delegator yield by 0.022 percentage points, equivalent to 2.2 ADA per 10,000 ADA delegated.

At the observed reward levels and the 90-day historical ADA valuation, each additional percentage point of margin generates approximately \$149, \$237 and \$307/month in operator fee income at \~50%, \~75% and full saturation, respectively.

These reward transfers also affect already economically viable pools wherever the new floor raises their effective margin. Pools already operating at or above the new floor are unaffected by the margin change itself.

**Fixed-fee alternatives.** At the \~75% reward observation, 0 ADA \+ 5% generates broadly similar operator fee income to 170 ADA \+ 4% or 340 ADA \+ 3%. If competition drives voluntary fixed fees down, the new margin floor may partly replace rather than add to existing operator compensation.

**Relatively small changes in annual delegator yield can translate into substantial differences in operator income and financial headroom.**

## 5.9 Network-wide operator fee simulations

An independent simulation by community member Markus G \[48\], using recent mainnet reward data, examines how different minimum margins and fixed-fee policies affect aggregate operator revenue.

The analysis distinguishes between setting `minPoolCost` to zero while preserving voluntary fixed fees, as proposed here, and eliminating fixed-fee earnings entirely.

Under the latter scenario, a minimum margin of approximately 8% would maintain aggregate operator fee revenue at current levels. Under an alternative scenario in which operators currently charging below 200 ADA reduce their fixed fees to zero while others retain theirs, a 7% minimum would increase aggregate operator fees by approximately 9% relative to the baseline.

Importantly, any increase in aggregate operator fees does not imply additional withdrawals from Cardano's reserves or higher total staking rewards. It represents a redistribution of existing rewards between operators and delegators, without changing monetary expansion.

These scenarios provide economic reference points for the proposed 7% minimum. Actual outcomes depend on how operators and delegators respond to the new fee structure.

**The objective is not to preserve current aggregate operator revenue, but to support the long-term economic sustainability of independent stake pool operators whose continued participation and infrastructure investment are essential to Cardano's decentralization.**

# 6\. Calibration: why 7%?

## 6.1 Comparative assessment of margins from 4% to 10%

The combined lower bound described in Section 7 requires a minimum margin of 4% when `minPoolCost` is zero. This defines a constitutional safety boundary rather than an economically calibrated fee floor. The policy decision is how to balance economic cost recovery, financial headroom and independent operator participation against delegator returns.

At \$0.144/ADA, margins of 4–10% generate monthly operator fee income ranging from approximately \$399 to \$997 at \~50% saturation and \$634 to \$1,584 at \~75% saturation.

### Economic cost recovery and delegator impact

The following assessment synthesizes the cost models, survey distributions, reward observations and delegator impact examined in Chapter 5\.

| Margin | Economic assessment at \$0.144/ADA | Cost-profile coverage at \~50% saturation (reported / reference) | Annual rewards per 10,000 ADA |
| :---- | :---- | ----: | ----: |
| **4%** | Covers the overall reported survey median at all three reward levels. Can support lean or volunteer models, but provides limited coverage of broader economic costs. | 42 / 7 | 211.2 ADA |
| **5%** | Covers the positive-Q8b median at \~50% and all modeled survey medians at \~75%. Falls short of several economic cost benchmarks at lower saturation. | 47 / 11 | 209.0 ADA |
| **6%** | Covers both lean administration and labor medians at \~50%, but falls short of both reference administration and labor medians. Nearly covers the documented economic costs at \~75%. | 53 / 23 | 206.8 ADA |
| **7%** | Covers all modeled survey medians at \~50% and the documented economic costs at \~75%, with \$150/month in financial headroom. Represents the lowest evaluated margin covering both reference administration and labor medians at \~50%. | 54 / 36 | 204.6 ADA |
| **8%** | Covers both reference upper quartiles at \~50% and the higher \$1,203/month research-based economic model at \~75%. Substantially extends conditional cost coverage beyond 7%. | 55 / 48 | 202.4 ADA |
| **9%** | Provides greater financial headroom across operating models, but yields diminishing gains in conditional survey cost coverage. Remains below documented economic break-even at \~50%. | 57 / 52 | 200.2 ADA |
| **10%** | Narrowly covers the documented economic costs at \~50% and provides the greatest financial headroom among the evaluated margins, with the largest reduction in delegator rewards. | 57 / 53 | 198.0 ADA |

*Coverage counts out of 61 cost profiles compare reported costs with the reference administration and labor scenario for the zero-Q8b group (Section 5.3). Annual delegator rewards assume zero fixed fees and an illustrative gross annual ROS of 2.2% (Section 5.8).*

**Calibrating the minimum margin on reported expenditure alone risks understating the economic requirements of independent stake pool operation. When administration and operator labor are included, 7% emerges as the lowest evaluated margin that covers all modeled survey cost medians at approximately 50% saturation under the November reference valuation. An 8% margin extends coverage to both reference upper quartiles and provides greater financial headroom, but requires a larger compulsory transfer from delegators.**

At approximately 50% saturation, a 7% margin leaves only \$52 and \$12 per month in financial headroom against the two reference survey cost medians, respectively. Meeting these cost-recovery thresholds therefore does not imply meaningful profitability or sufficient capacity for reinvestment.

### Break-even stake and reward purchasing power

Under the proportional reward model, increasing the margin from 5% to 7% reduces estimated break-even stake by 28.6%, from 6% to 7% by 14.3%, and from 7% to 8% by 12.5%.

For example, at \$0.144/ADA, the \$646 reference economic cost model requires approximately 51.8M ADA at 5%, 43.1M at 6%, 37.0M at 7% and 32.4M at 8% (Section 5.5).

With zero fixed fees, a 7% margin can absorb a 14.3% decline in the fiat value of gross rewards before operator fee income falls below that previously earned at 6% (Section 5.7).

**The initial calibration should therefore address not only current economic cost recovery but also the financial resilience of independent operators against declining reserve emissions and unfavorable ADA valuations.**

### Future resource requirements

Linear Leios and post-quantum migration introduce additional infrastructure requirements whose costs may arise before or without corresponding increases in transaction-fee revenue.

In the TSC's 5× capacity example at full utilization and \$0.20/ADA, margins of 4–6% recover 56–84% of additional bare-metal costs, 7% recovers 98%, and 8–10% recover 112–140%. At less favorable ADA valuations, cost recovery deteriorates correspondingly (Section 5.6).

**The initial minimum margin should provide financial headroom beyond current economic cost recovery to accommodate the upcoming technical transition.**

### Policy trade-off

The evaluated alternatives reflect different policy priorities:

- **4–5%:** Prioritize delegator returns and economic recovery for lower-cost operating models.  
- **6%:** Provides intermediate economic protection while limiting the compulsory reward transfer.  
- **7%:** Represents the lowest evaluated margin covering all modeled survey cost medians at \~50% saturation under the November reference valuation, while providing greater protection against declining reward purchasing power.  
- **8%:** Extends economic protection to higher cost profiles, including both reference upper quartiles at \~50%.  
- **9–10%:** Provide greater financial headroom but with diminishing gains in conditional survey cost coverage and larger compulsory reward transfers.

**The calibration is a balance between delegator returns, economic viability before saturation, infrastructure diversity and the financial capacity to accommodate evolving network requirements.** The consequences of under- and over-calibration are examined in Section 6.3.

## 6.2 Community evidence and historical context

The Cardano Incentives Working Group's Ekklesia ballot closed 15 June 2026\. Its highest option, “greater than 5%,” had the highest mean rating among both SPO and DRep respondents (3.59 and 3.36 respectively). Although participation was limited, the results support considering minimum margins above 5% \[49\]. Historical registrations of IOG-operated Shelley pools included 3% (IOG17), 5% (IOG8) and 7% (IOG1); RATS, associated with Charles Hoskinson, provides a 10% example \[50\]\[51\].

**Both community feedback and historical pool registrations demonstrate that margins in the upper half of the evaluated range have precedents within the Cardano ecosystem.**

## 6.3 Timing, governance asymmetry and transition risk

**Initial calibration matters because the technical transition is approaching.** Intersect's 4 December 2026 update reports Musashi w49 and planned hard-fork, constitutional and throughput testing toward the targeted node 11.3 hard-fork release candidate \[52\]. Mainnet readiness and enactment remain subject to testing and governance. Post-quantum readiness is an approved Cardano 2030 objective; Hoskinson presented a draft migration roadmap on 3 December \[34\], and the TSC scheduled a discussion with IO Research for 9 December \[52\]. These are active engineering/governance priorities, but post-quantum delivery, primitives and costs remain uncertain; the upgrades do not have equally certain schedules.

Leios may increase processing, validation, networking and storage costs before transaction demand \[20\]. Larger post-quantum signatures, artifacts and transactions could consume part of its throughput gains, increasing resource needs without proportional revenue \[32–34\]. Combined cost pressure is plausible; its extent depends on implementation, capacity and migration choices. Financial constraints already exist: 32/71 survey respondents (45.1%) selected current or prospective resource-affordability concerns, including nine whose existing resource demands exceed earnings, all single-pool operators (Section 4.1). This supports assigning weight to financial headroom.

Since introduction, `minPoolCost` has only decreased (340 → 170 ADA); the proposed further reduction to 75 ADA failed \[1\]. Published NO rationales cited race-to-zero competition and reducing operator compensation before introducing a minimum margin.

Future adjustments to the minimum margin face similar governance challenges. An increase immediately reduces affected delegators' rewards, while its benefits for operator diversity and network resilience are less directly visible. A decrease immediately improves affected delegators' rewards but reduces operator income and may face resistance from operators who have planned their investments around the existing floor.

**Both directions of adjustment face governance friction, making the initial calibration particularly consequential.**

**Parameter reversibility is distinct from economic reversibility.** An excessive floor transfers additional rewards from delegators, including at viable pools; those foregone rewards are not restored by later reductions. While higher margins reduce ADA staking yields, emerging partner-chain rewards could strengthen overall staking incentives (Section 3.3).

An insufficient floor risks intensifying race-to-zero competition and leaving operators unable to fund essential upgrades or sustain participation before governance can respond. Later increases restore prospective compensation but cannot automatically recover past shortfalls, deferred investment, lost independent businesses, expertise or delegation relationships.

Neither direction is economically frictionless; the possibility of losing operational capacity motivates weighting under-calibration more heavily during the technical transition.

At the illustrative 2.2% gross ROS and zero fixed fees, each additional percentage point of margin reduces annual delegator rewards by 2.2 ADA per 10,000 ADA delegated at affected pools. Increasing the margin from 6% to 7% reduces estimated break-even stake by 14.3%, while increasing it from 7% to 8% reduces it by a further 12.5% and provides additional financial headroom.

**The upcoming technical transition favors an initial calibration that provides sufficient economic protection rather than depending on a later increase after financial constraints have materialized.** Monitoring and evidence-supported adjustments (Section 7\) permit correction in either direction.

## 6.4 Calibration conclusion

**A minimum margin of 7% is proposed as the initial calibration when `minPoolCost` is reduced to zero.** It is the lowest evaluated margin that covers all modeled survey cost medians at approximately 50% saturation under the November reference valuation, providing a credible path toward economic viability before saturation.

Compared with 4–6%, a 7% margin provides broader economic cost coverage, substantially reduces the stake required for economic viability and offers greater protection against declining reward purchasing power and emerging infrastructure requirements.

An 8% margin is an economically defensible alternative that extends coverage to both reference upper quartiles and provides additional financial headroom. However, 7% achieves the modeled median cost-recovery thresholds with a smaller compulsory transfer from delegators. Margins of 9–10% provide further financial headroom but yield diminishing gains in conditional survey cost coverage.

The proposed calibration balances delegator returns, independent operator viability, infrastructure diversity and the financial capacity to accommodate the upcoming technical transition. 

**The simultaneous elimination of the minimum fixed fee and introduction of a 7% minimum margin establishes a more equitable reward-sharing mechanism while providing an economic foundation for sustainable independent stake pool operation.**

# 7\. Implementation readiness, safeguards and request to voters

## 7.1 Simultaneous enactment

Reducing `minPoolCost` alone removes the existing protocol-wide fee floor and risks intensified near-zero fees if operators reduce their registered fixed fees. Raising `minPoolMargin` alone preserves the compulsory fixed-fee disadvantage. Sequential enactment also risks a subsequent margin increase being perceived primarily as a reduction in delegator rewards rather than part of a balanced reform. Both parameters must therefore take effect together, replacing rather than layering mandatory floors.

## 7.2 Activation and constitutional compliance

CIP-23 recommends introducing `minPoolMargin` at 0% at the hard fork, then establishing a positive value via parameter update \[5\]. This action follows that route: on-chain submission occurs after Dijkstra and enactment of the corresponding constitutional amendment and updated Guardrails Script. Both changes must take effect in the same update.

The constitutional guardrails \[47\] coordinate both parameters through MPC-03a and MPM-03, requiring consideration of operating costs, delegator rewards and operator viability. MPM-04 establishes the mandatory combined lower bound for the resulting parameter values whenever either or both parameters are changed:

**(minPoolCost / 170\) \+ (minPoolMargin / 0.04) ≥ 1**

Here, `minPoolCost` is expressed in ADA and `minPoolMargin` as a fraction between 0 and 1\. This constraint permits fixed, proportional and hybrid minimum-fee structures while preventing arbitrarily low combined fee floors. A zero minimum pool cost requires a minimum margin of at least 4%, while a zero minimum margin requires a minimum pool cost of at least 170 ADA.

The proposed parameter combination satisfies MPM-04:

**(0 / 170\) \+ (0.07 / 0.04) \= 1.75 ≥ 1**

The proposed values satisfy the individual bounds (MPM-01 and MPM-02: 0–50%; MPC-01 and MPC-02: 0–500 ADA). Under the draft guardrails, zero `minPoolCost` permits `minPoolMargin` of 4–50%; 7% is three percentage points above the safety minimum, independently justified by Section 6\.

MPM-05 recommends at least 18 epochs (90 days) of advance notice for a margin increase with an assessment of pool and delegator rewards. This proposal supplies that analysis and was published off-chain on GitHub, with discussions on the Cardano Forum, DRepTalk and X, on December 17th, 2026\. On-chain submission will be no earlier than 18 epochs after publication and will observe applicable `minPoolCost` notice requirements. MPM-06 prohibits changes to `minPoolMargin` more than once in any 36 epochs (\~six months); this action establishes its first positive value.

## 7.3 Ledger behavior and transparency

The Dijkstra ledger deliberately differs from CIP-23's original specification by permitting registration and update certificates below the minimum \[53\]. The reward calculation applies the greater of registered and minimum margins, as reflected in the constitutional guardrails \[47\]:

**Effective margin \= max(registered pool margin, minPoolMargin)**

Existing and new registrations below 7% therefore automatically receive the enforced effective margin without certificate changes. Where gross rewards exceed the fixed fee, this raises operator fee income; above-floor registered margins are unaffected. Registered fixed fees do not automatically change. Smaller pools may voluntarily reduce them to improve effective-fee competitiveness, potentially lowering immediate revenue; larger pools may receive more absolute margin income because rewards scale with stake.

Wallets, explorers and delegation interfaces should display effective rather than registered margins, with fixed fees shown separately, to support informed comparisons. PDF copies of the proposal and executive summary are provided as supplementary CIP-108 metadata references, each with a separate file hash for integrity verification; the on-chain anchor authenticates the metadata.

## 7.4 Monitoring and evaluation

An initial evaluation should take place approximately 36 epochs (180 days) after enactment, followed by periodic reviews. The 2026 survey \[44\] provides a pre-reform baseline for subsequent surveys and on-chain analysis. Evaluations should account for changes in ADA valuation, rewards and wider network developments.

A calibration review should be initiated when evidence indicates:

- Persistent economic shortfalls, deferred investment or declining independent operator participation.  
- Opportunities to reduce the minimum margin while preserving operational sustainability, resilience and infrastructure diversity.  
- Material changes in Leios or post-quantum resource requirements, fee income or reward purchasing power.

Monitoring should focus on three areas:

- **Staking economics and decentralization:** Registered fees, effective fees by pool size, delegator returns, stake concentration, block-producing participation, pool retirements and independent operator participation.  
- **Infrastructure and operational resilience:** Infrastructure costs, node implementations, resource provisioning, provider and geographic diversity, operational performance and measured resource requirements.  
- **Economic cost accounting:** Future surveys should separately capture infrastructure expenditure, administration, paid and unpaid labor, depreciation and resilience investments. Genuine zero costs should be distinguished from omitted costs. Matched cost and reward observations would improve economic viability assessments.

**The minimum margin should evolve with the network's economic and technical requirements. Sustained infrastructure efficiencies should support reductions where operational sustainability can be maintained, while increasing resource requirements or declining reward purchasing power may justify increases.**

Adjustments remain subject to evidence-based governance rather than automatic triggers or expiry.

## 7.5 Evidence-supported reversion and recovery

If monitoring identifies significant adverse effects on network sustainability, operator economics or delegator rewards, governance may restore `minPoolCost` \= 170 ADA and `minPoolMargin` \= 0%, or adopt another constitutionally compliant combination.

Simultaneous restoration of both parameters satisfies the combined lower bound established by MPM-04:

**(170 / 170\) \+ (0 / 0.04) \= 1**

The constitutional Reverting Changes provision (Appendix I, Section 1\) exempts evidence-supported restoration of previous parameter values from applicable notice, frequency and rate-of-change guardrails where the original change caused security, performance, functionality or long-term sustainability problems. This permits qualifying reversions without waiting 36 epochs under MPM-06.

**The reform is technically reversible without a further hard fork. Governance retains the ability to recalibrate or restore both parameters in response to observed economic and operational developments.**

## 7.6 Request to voters

A YES vote supports a single, indivisible economic reform: `minPoolCost` \= 0 ADA and `minPoolMargin` \= 7%. A NO vote rejects that combination. The proposal is not authorization to enact either change on its own.

DReps voting NO or ABSTAIN are encouraged to indicate in their voting rationale whether their concerns relate to the proposed 7% minimum margin or to the reform itself. Where the margin level is the concern, stating their preferred value and the reasoning behind it would provide valuable guidance for future governance discussions and potential revisions.

## AI Diligence Statement

In developing this proposal, I collaborated with OpenAI's ChatGPT and xAI's Grok to support research, quantitative modelling, data analysis, visualisation, evaluation of alternative policy scenarios, adversarial review and editorial refinement. All AI-generated and co-created content underwent iterative critical review, source verification and evaluation. The final proposal reflects my understanding, domain expertise and policy judgment. While AI assistance was instrumental in the development process, I retain full responsibility for the content, its accuracy, presentation and recommendations. This disclosure is made in the interest of transparency and to acknowledge the role of AI in the creation of this proposal.

# References

\[1\] PCP-006, *minPoolCost reduction from 170 to 75 ADA*: [Proposal](https://forum.cardano.org/t/pcp-006-minpoolcost-cerkoryn/153833); [unsuccessful governance action](https://adastat.net/governances/75e7882a8ef2bc39517bffbfb654e89f525def5a8364d81e11fc5facafc6dd9b00)

\[2\] CIP-74, *Set minPoolCost to 0*: [CIP](https://cips.cardano.org/cip/CIP-74)

\[3\] Input Output, [Staking parameters and network optimization – where next for k and min fee?](https://www.iog.io/news/staking-parameters-and-network-optimization-where-next-for-k-and-min-fee) (27 October 2022), “Minimum fee: brief overview.”

\[4\] Input Output Research, *The Operator's Cut* (June 2026): [Study](https://input-output-hk.github.io/spo-incentives/operator.html); [GitHub repository](https://github.com/input-output-hk/spo-incentives)

\[5\] CIP-23, *Fair Min Fees* (June 2026): [CIP](https://cips.cardano.org/cip/CIP-23)

\[6\] SPO incident reports: [Contabo hosting issues](https://forum.cardano.org/t/node-frozen-contabo-high-cpu/85733/4); [missed slot leadership](https://forum.cardano.org/t/missed-slot-leader/114363).

\[7\] Cardano Docs, [Guidelines for operating large stake pools](https://docs.cardano.org/stake-pool-operators/guidelines-for-large-spos).

\[8\] Carlos Lopez de Lara, [Analysis of Cardano's Incentive Mechanism](https://cdck-file-uploads-us1.s3.dualstack.us-west-2.amazonaws.com/flex023/uploads/cardano/original/3X/d/9/d97c1a7975562a3d1348899e02e6e92a12ce5287.pdf) (November 2025), Section 3.1.

\[9\] Cardano Developer Portal, [Minimum hardware requirements to run a stake pool](https://developers.cardano.org/docs/operators/basics/hardware-requirements/); [Understanding the Relay and Block Producer topology](https://developers.cardano.org/docs/operators/basics/stake-pool-networking/).

\[10\] PRAGMA, [Amaru release notes and hardware requirements](https://github.com/pragma-org/amaru/releases); [Bootstrap documentation](https://github.com/pragma-org/amaru/blob/main/docs/BOOTSTRAP.md); [FAQ](https://amaru.global/faq/); [Development roadmap](https://amaru.global/roadmap/); [Draft PR \#1548 – Historical block import](https://github.com/pragma-org/amaru/pull/1548); [September 2026 Ambassador Call – Amaru technical presentation](https://forum.cardano.org/t/public-september-2026-ambassador-call-recap-amaru-rust-node-45b-enablement-9th-anniversary/157018).

\[11\] Input Output, [What Input Output delivered for Cardano in 2025 and 2026](https://www.iog.io/news/a-record-run-what-io-delivered-for-cardano-2025-and-2026); Intersect, [Performance & Tracing Update, 29 April 2026](https://updates.cardano.intersectmbo.org/2026-04-29-performance-and-tracing/).

\[12\] Frederik Gregaard, [Amaru hosting-cost illustration (X)](https://x.com/F_Gregaard/status/2127702218111361037) (1 December 2026).

\[13\] Netcup, [VPS Lite product family and location policy](https://www.netcup.com/en/server/vps-lite); [VPS Lite 1 G12.5s, six months](https://www.netcup.com/en/server/vps/vps-lite-1-g12.5s-iv-6m); [VPS Lite 2 G12.5s, three months](https://www.netcup.com/en/server/vps/vps-lite-2-g12.5s-iv-3m); [VPS 1000 G12.5, 24 months](https://www.netcup.com/en/server/vps/vps-1000-g12.5-iv-24m-eu); [RS 1000 G12.5, 24 months](https://www.netcup.com/en/server/root-server/rs-1000-g12.5-iv-24m-eu). Accessed 1 December 2026\.

\[14\] Akamai/Linode, [Choosing between shared and dedicated CPUs](https://techdocs.akamai.com/cloud-computing/docs/choosing-between-shared-and-dedicated-cpus), [support forum guidance on Ethereum staking](https://www.linode.com/community/questions/24980/can-i-use-a-shared-cpu-as-a-staking-ethereum-node); DigitalOcean, [Choosing the Right CPU Droplet Plan](https://docs.digitalocean.com/products/droplets/concepts/choosing-a-plan/); Hetzner, [Cloud service agreement](https://www.hetzner.com/legal/cloud-server/).

\[15\] Cross-ecosystem operational guidance: [MultiversX validator system requirements](https://docs.multiversx.com/validators/system-requirements/); [Polkadot validator requirements](https://developers.polkadot.com/node-infrastructure/run-a-validator/requirements/); [Ethereum validator checklist](https://launchpad.ethereum.org/en/checklist); [Solana: High-Performance Solana Validators Run on Bare Metal Hardware](https://solana.com/news/high-performance-solana-validators-run-on-bare-metal-hardware).

\[16\] *The impact of connectivity and software in Ethereum validator performance*, [Cluster Computing (2025)](https://link.springer.com/article/10.1007/s10586-025-05153-y); *Exploring Performance Degradation in Virtual Machines Sharing a Cloud Server*, [Applied Sciences (2023)](https://www.mdpi.com/2076-3417/13/16/9224); *Performance Interference of Virtual Machines: A Survey*, [ACM Computing Surveys](https://doi.org/10.1145/3573009).

\[17\] [CIP-164: Ouroboros Linear Leios](https://cips.cardano.org/cip/CIP-0164).

\[18\] [Leios technical design and implementation plan](https://leios.cardano-scaling.org/leios-design.pdf).

\[19\] Tweag, [The History of History Expiry](https://www.tweag.io/news/2025-12-01-history-expiry/) (1 December 2025); Cardano Docs, [Ouroboros overview](https://docs.cardano.org/about-cardano/learn/ouroboros-overview), Ouroboros Genesis.

\[20\] Intersect Technical Steering Committee, *Linear Leios: SPO cost impact — A straw-man for the Hard Fork Working Group* (27 October 2026), provisional assessment. [CAP-12 discussion](https://cap.intersectmbo.org/#/detail/12). [Presentation](https://docs.google.com/presentation/d/12EL4KWMUdv2wqHp_Cpxr-FfoyoT69nxK9uik9RYO5Io/edit).

\[21\] Hosting price sources: [Contabo Cloud VPS](https://contabo.com/en/vps/); [DigitalOcean Droplet pricing](https://www.digitalocean.com/pricing/droplets); [Akamai Cloud CPU pricing](https://www.akamai.com/cloud/pricing/cpu), [regional price schedules](https://www.akamai.com/cloud/pricing/north-america); Netcup \[13\]; Hetzner [regular performance](https://www.hetzner.com/cloud/regular-performance/), [cost-optimized plans](https://www.hetzner.com/cloud/cost-optimized/), [CPX22 regional pricing and availability](https://vpsprice.data-and-ai.hu/plan/hetzner/cpx22/), [CPX32 regional pricing and availability](https://vpsprice.data-and-ai.hu/plan/hetzner/cpx32/). Additional providers reviewed: [OVHcloud VPS](https://www.ovhcloud.com/en/vps/), [Vultr pricing](https://www.vultr.com/pricing/). Accessed 1–6 December 2026\.

\[22\] Netcup management, [March 2026 price adjustment](https://forum.netcup.de/thread/21892-rampocalypse-we-need-to-talk-about-pricing/?postID=262884); [September 2026 price adjustment](https://forum.netcup.de/thread/22999-rampocalypse-we-need-to-talk-about-pricing-again/); [General Terms and Conditions](https://www.netcup.com/en/terms-and-conditions).

\[23\] Hetzner, [April 2026 price adjustment](https://www.hetzner.com/pressroom/statement-price-adjustment/); [June 2026 server price adjustment](https://www.hetzner.com/pressroom/standardization-and-price-adjustment-of-our-server-products/); [Historical cloud price comparison](https://trackvps.com/hetzner-price-increase); [November 2026 Helsinki price reduction](https://www.hetzner.com/pressroom/price-reduction-cloud-servers-in-helsinki-now-15-percent-cheaper/), [Limited availability of cloud instances, 26 June–27 November 2026](https://status.hetzner.com/incident/0a75c7ae-3377-41dc-aabe-601063724d24).

\[24\] German Federal Ministry of Finance, [Einzelfragen zur ertragsteuerrechtlichen Behandlung bestimmter Kryptowerte](https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Einkommensteuer/2025-03-06-einzelfragen-kryptowerte.html) (6 March 2025), paragraphs 33–45.

\[25\] HM Revenue & Customs, [CRYPTO40250 – Cryptoassets for businesses: staking](https://www.gov.uk/hmrc-internal-manuals/cryptoassets-manual/crypto40250).

\[26\] US Internal Revenue Service, [Notice 2014-21](https://www.irs.gov/irb/2014-16_IRB), Q\&A 8–9.

\[27\] Canada Revenue Agency, [Reporting income from crypto-asset mining and staking activities](https://www.canada.ca/en/revenue-agency/programs/about-canada-revenue-agency-cra/compliance/cryptocurrency-guide/income-crypto-mining-staking-activities.html) (10 November 2025).

\[28\] IHK Frankfurt am Main, [Gesellschaft mit beschränkter Haftung (GmbH)](https://www.frankfurt-main.ihk.de/hauptnavigation/gruendung-und-foerderung/rechtsinformationen-fuer-gruender/rechtsformen-gesellschaftsrechtsformen/gmbh-5249392).

\[29\] Fideus, [GmbH gründen: Kosten 2026 von Notar bis zum ersten Jahr](https://www.fideus.de/wissen/gmbh-gruenden-kosten) (2026).

\[30\] Deutsche Bundesbank, [Bureaucratic burdens in Germany's corporate sector: causes and effects](https://www.bundesbank.de/en/tasks/topics/bundesbank-monthly-report-measurable-increase-in-bureaucracy-costs-in-germany-1004118) (July 2026).

\[31\] Cardano Docs, [Delegation](https://docs.cardano.org/learn/delegation/); Cardano Developer Portal, [Cardano Key Pairs](https://developers.cardano.org/docs/operate-a-stake-pool/basics/cardano-key-pairs/).

\[32\] CPS-0030, *Quantum-secure settlement layer* (2 April 2026, updated 19 August 2026): [Cardano Problem Statement](https://cips.cardano.org/cps/CPS-0030).

\[33\] Input Output Research, *Researchers and network operators: aligning Cardano’s long-term vision with on-chain reality* (22 December 2025): [Article](https://www.iog.io/news/researchers-and-network-operators-aligning-cardano-s-long-term-vision-with-on-chain-reality), section "Preparing for post-quantum readiness."

\[34\] Charles Hoskinson, *A Post-Quantum Migration Roadmap for Cardano* (3 December 2026): [Video](https://www.youtube.com/watch?v=bxMLaKIzETA&t=168s), approximately 2:48 onwards.

\[35\] Philipp Kant, Lars Brünjes and Duncan Coutts, [Design Specification for Delegation and Incentives in Cardano](https://resources.cryptocompare.com/asset-management/12/1741690351047.pdf), Shelley Ledger SL-D1, v1.21 (23 July 2020), Section 5.1.

\[36\] Cardano Docs, [Cardano Monetary Policy](https://docs.cardano.org/about-cardano/explore-more/monetary-policy), “Incentives mechanism.”

\[37\] Input Output, [The decline and fall of centralization](https://www.iog.io/news/the-decline-and-fall-of-centralization) (2020).

\[38\] Input Output Research, [The Mainnet Diagnostic](https://input-output-hk.github.io/spo-incentives/diagnostic.html), CEN.O4 (2026).

\[39\] University of Edinburgh, Blockchain Technology Laboratory, [Edinburgh Decentralisation Index (EDI)](https://informatics.ed.ac.uk/blockchain/edi/).

\[40\] Climate Neutral Cardano, [The Cardano (Layer 1\) Carbon Footprint](https://climateneutralcardano.org/wp-content/uploads/2025/03/White-paper-Cardano-Layer-1-Carbon-Footprint-v1-Mar2025.pdf) (March 2025), Table 7\.

\[41\] Cardanoscan, [Registered Stake Pools](https://cardanoscan.io/) (November 2026).

\[42\] Adrem, [Decentralisation Matters](https://forum.cardano.org/t/decentralisation-matters/143603) (February–April 2025).

\[43\] Cardano Foundation, [Infrastructure Survey 2024](https://cardanofoundation.org/blog/infrastructure-survey-2024) (17 April 2024).

\[44\] Cardano Foundation, [Cardano Infrastructure Survey 2026](https://cardanofoundation.org/blog/infrastructure-survey-2026)

\[45\] Blockfrost, [Stake Pool Epoch History API](https://docs.blockfrost.io/), `GET /pools/{pool_id}/history`, epochs 650–667:

- **\~50% saturation:** VIPER, `pool166dkk9kx5y6ug9tnvh0dnvxhwt2yca3g5pd5jaqa8t39cgyqqlr`  
- **\~75% saturation:** EDEN, `pool103455uc7a3477q8pdmzvny884qtlv9vhm2csxvqx2cadwuk36sq`  
- **≥100% saturation:** LBF2, `pool1f2wfjqkf2wx6jq93pdck6hgmy9zgw32lmvrq9zejl7scqxjqfze`

\[46\] Coinbase Exchange, [Historical Candles API](https://docs.cdp.coinbase.com/api-reference/exchange-api/rest-api/products/get-product-candles), ADA-USD hourly closing prices (90- and 365-day TWAPs); [May 2026 trading outage postmortem](https://www.coinbase.com/blog/a-postmortem-of-our-may-7-2026-outage).

\[47\] [Cardano Constitution](https://cardano.org/constitution/) and proposed amendments: [CAP-12, Dijkstra era parameters](https://cap.intersectmbo.org/#/detail/12) (draft v7, 30 November 2026).

\[48\] Markus G, [Input for potential minMargin settings](https://forum.cardano.org/t/input-for-potential-minmargin-settings/158414).

\[49\] Cardano Incentives Working Group, [Ekklesia ballot results](https://app.ekklesia.vote/ballots/69fb4bef11b259b0b192d40b/proposals/69fb4bef11b259b0b192d410/results) (June 2026).

\[50\] IOG-operated Shelley pool records: [IOG1 (7%)](https://adastat.net/pools/d9812f8d30b5db4b03e5b76cfd242db9cd2763da4671ed062be808a0); [IOG8 (5%)](https://cardanoscan.io/pool/pool1rcj4kw3nepfpwr6s2tzgq3x3emw45n9w58063j98h38rse482k0); [IOG17 (3%)](https://cardanoscan.io/pool/pool17038jcq6xdgjn0xsjx7m79rx52r7sucqwtr5j20tk23w5mjank3)

\[51\] [RATS stake pool](https://pool.pm/pool1tcmk6at0dmkytxgq5j4u7fgsx9kytvfu7gz22lrs8hp9ztu7arw), historical 10% margin.

\[52\] Intersect, [Weekly update \#140](https://intersectmbo.org/intersect-weekly-update-140-dec-4-2026/) (4 December 2026), sections on Dijkstra hard-fork progress and post-quantum readiness.

\[53\] IntersectMBO, *cardano-ledger*: [Issue \#5954 – CIP-23 Fair Min Fees](https://github.com/IntersectMBO/cardano-ledger/issues/5954); [merged PR \#6197 – Effective cost and margin in reward calculations](https://github.com/IntersectMBO/cardano-ledger/pull/6197) (23 October 2026).

\[54\] Sebastian Nagel, Leios architect, [MusashiNet throughput update](https://x.com/ch1bo_/status/2128526489826005366) (3 December 2026). Reports transaction-data throughput of up to 200 kB/s on a five-minute average.

\[55\] Midnight Improvement Proposal MIP-0024 — Block Production Rewards Payout on Cardano. [https\://github.com/midnightntwrk/midnight-improvement-proposals/blob/main/mips/mip-0024-block-production-rewards.md](https://github.com/midnightntwrk/midnight-improvement-proposals/blob/main/mips/mip-0024-block-production-rewards.md)

\[56\] CryptoRich (CRICH), [Discussion of Midnight reward distribution, zero-margin incentives and validator sustainability](https://x.com/CryptoRichBlog/status/2118267072941642179) (X, 5 November 2026).

\[57\] Input Output, [Partner chains are coming to Cardano](https://www.iog.io/news/partner-chains-are-coming-to-cardano) (November 2023).

[image1]: figure1.svg
