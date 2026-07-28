# Vizco After the Prisma AIRS AI Gateway GA: Why We Still Win, and the Squawk Box Ammo

**Author:** Co-founder review (technical)
**Date:** 2026-07-28
**Context:** Panos (XRC Ventures) flagged that Palo Alto Networks shipped [Prisma AIRS AI Gateway to GA on July 16, 2026](https://www.paloaltonetworks.com/blog/2026/07/announcing-general-availability-of-prisma-airs-ai-gateway/) — a self-hosted runtime proxy, 3,000+ models/MCP servers/tools, identity checks, inline policy, built on the Portkey acquisition. He's right that the June deck can no longer imply Palo Alto has nothing in this lane, and he's going on Bloomberg Squawk Box. This doc is the sharpened position and his ammo.

---

## TL;DR

Palo Alto just proved our thesis and vacated our seat in the same week. Proved the thesis: the biggest security company in the world now agrees the enforcement point for enterprise AI is a control plane in the traffic path — their GA blog literally calls the gateway *"the AI control plane for the enterprise."* Vacated the seat: the moment the network-perimeter vendor owns the AI checkpoint, the **independent governance and evidence layer** — the party with no conflict of interest, covering the vectors no checkpoint can see — becomes structurally impossible for Palo Alto to be, and mandatory for someone to be. That someone is Vizco.

The one-line version for TV: **"Palo Alto built the checkpoint. We're the system of record. Checkpoints inspect traffic; systems of record testify."**

And the seat comes with an engine the pure-security players don't have: because we sit at the policy decision point, we right-size AI spend as a byproduct — routing every workload to the cheapest *compliant* model. Governance that pays for itself is a different sale than governance bought under duress.

And the market just told us what the neutral seat is worth: Google paid **$32B for Wiz** in March precisely because it was the independent security layer across clouds — and analysts called the deal ["the end of the neutral era" in cloud security](https://securitybrief.com.au/story/google-s-usd-32b-wiz-acquisition-sparks-concerns-over-cloud-security-neutrality). In AI governance, that seat is still open.

---

## 1. Concede first, precisely (Panos is right — this makes the rest credible)

What Palo Alto genuinely has as of July 16:

- A **self-hosted** AI gateway (~1ms p50 added latency) near agents and workloads, fronting 3,000+ LLMs, MCP servers, and tools, with usage limits, policy checks, agent identity verification, and sensitive-data blocking. Portkey's gateway is the foundation; Idira is the agent-identity roadmap.
- Prisma AIRS 3.0 real-time discovery of MCP servers, plugins, and tool interactions — unsanctioned agents come into view.
- AI Access Security: 4,000+ GenAI app dictionary, 80+ attributes, 300+ inline ML classifiers.
- Gartner's "company to beat" in AI security platforms, twice running.

So on Panos's six vectors: **shadow AI (1), consumer accounts (2), and copy-paste (6)** are now meaningfully addressable by Palo Alto for managed devices on inspected paths. We do not claim otherwise — on stage, in the deck, or on TV. Overclaiming there is how we lose the room; conceding it is how the structural claims land.

The deck fix is mechanical: kill any slide implying Palo Alto is absent from the lane; replace with the coverage matrix in §4, which concedes vectors 1/2/6 and shows 3/4/5 as structural.

---

## 2. The reframe: they commoditized the checkpoint and made the umpire's seat unownable — by them

Three things became true on July 16 that were only trends before:

**1. The data plane is now a platform feature.** Our January thesis said standalone gateways would become features of security platforms (Portkey → Palo Alto was the signal). GA completes it. Nobody should build a company on proxying tokens anymore — including us. This costs us nothing: our position was already *gateway as wedge, governance as product, evidence as moat*. The wedge narrows; the product and moat don't.

**2. "AI control plane" is now contested language — which makes it worthless as a differentiator.** Chompute calls itself the AI control plane. Palo Alto now uses the identical phrase. When a $100B incumbent and a seed-stage FinOps startup both claim your category name, the category name is over. The scarce, unclaimed position is the one the incumbent *cannot* take: the **independent trust and evidence layer** — what we've been calling the AI trust plane. Palo Alto can't claim it, structurally: you cannot be the neutral system of record for controls you yourself operate. The vendor grading its own homework is not an audit.

**3. Neutrality just got priced.** Wiz's entire premise was being the independent security layer that treated AWS, Azure, and GCP as peers. Google paid $32B for it, and the market's immediate reaction was anxiety that the neutrality dies with the deal. Two lessons: the neutral cross-platform seat is the most valuable position in a platform-dominated security market, and that seat in AI is currently **empty**. Every gateway is now owned by, or being absorbed into, a platform with its own agenda — Palo Alto (Portkey), the hyperscalers (native offerings), Cisco/Kong/Cloudflare (network incumbents). The independent layer above all of them is the open position.

---

## 3. Why Vizco is still different — six pillars

### Pillar 1: Independence is a feature Palo Alto cannot ship

The umpire argument. Enterprises have always split *enforcement* from *attestation*: the firewall team doesn't write the audit report; the trading desk doesn't run compliance; the auditor doesn't own the ledger. Post-GA, Palo Alto is simultaneously your network perimeter, your AI routing layer, your DLP inspector, and — per their blog — your auditability layer. Four hats, one vendor, and the fourth hat attests to the other three. When the EU AI Act auditor, the board's AI committee, or opposing counsel asks *"prove your AI controls worked,"* an artifact generated by the vendor being evaluated is self-attestation. Vizco's logs are worth more than Palo Alto's logs *for the identical event*, because of who holds them. That's not a feature gap they can close in a release; it's a structural property of being the enforcement vendor.

There's a second, commercial edge to this: real enterprises are multi-vendor. Palo Alto in the data center, Zscaler or Netskope in SASE, Microsoft Purview on data, LiteLLM or Kong in the platform team's stack, and now Prisma AIRS at the AI edge. A control plane welded to one perimeter vendor will never be the policy system of record across the others — Zscaler will not report into Palo Alto. A neutral layer can sit above all of them. Which is Pillar 5.

### Pillar 2: We govern the three vectors that have no network path — as product, not roadmap

Panos's structural gaps are our core product surface. The precise claim: **a gateway governs traffic you route through it; roughly half of enterprise AI exposure never crosses a network you control.**

- **Embedded SaaS AI (vector 3).** SAP AI Core → Bedrock, Workday → Vertex, ServiceNow → Azure. The second leg happens inside the SaaS vendor's cloud; there is nowhere to put a Palo Alto sensor, at any price. Panos calls the remaining controls "procurement and vendor risk management, not security architecture" — and that is exactly the point: **it's governance architecture, and it's ours.** Vizco productizes it: a vendor-AI registry (which SaaS products invoke which models, in which regions, under which DPA terms), attestation tracking with expiry and drift alerts, per-tenant AI configuration captured as policy-as-code and monitored via the vendors' own admin APIs, and contract-control mapping into the same audit spine as everything else. No packet inspection required, because the control plane here is legal + configuration + evidence, not network.

- **Agentic API access (vector 4).** The gateway governs agents you route through it. The developer's laptop MCP server, the workload calling `api.anthropic.com` with a service principal, the agent embedded inside a SaaS product — none traverse it. Two Vizco answers. First, **enforce at the point of agency, not the point of transit**: our policy decision point embeds at the application layer (SDK, sidecar, MCP-server middleware), so the agent carries its governance with it wherever its traffic goes — including paths certificate pinning and QUIC push off the decrypt list. Second, the **authority chain**: Entra shows the service principal; nobody shows *whose human authority the agent is exercising*. Our agent registry binds agent → owning human → delegated scope → action policy. Palo Alto's answer to this is Idira — an integration roadmap. Ours is the product we already build. And for bypass: you don't need packets to detect off-gateway usage — reconcile provider-side billing and API logs against gateway-side logs; the delta *is* your shadow-agent inventory. That's an evidence-plane control no proxy can perform.

- **RAG and fine-tuning pipelines (vector 5).** East-west inside the tenant: labeled documents are chunked into vector indexes, the Purview label lives in file metadata and doesn't survive the chunker, the access model flattens, and no packet ever crosses a perimeter. The control has to travel *with the data through the pipeline* — provenance tracking from source document → chunk → index → retrieval, so sensitivity survives transformation and policy applies at retrieval and at fine-tune ingestion. This is a data-plane governance problem. Network vendors see, in Panos's words, essentially none of it — because there is no network event to see.

### Pillar 3: Evidence is the product, because there is no recall

Panos's sharpest line — *detection produces a compliance artifact, not a remediation* — is our business model stated as a limitation. Once a prompt reaches a provider, exposure is governed by that provider's retention terms; nothing un-sends it. Therefore the only control that matters is **provable pre-egress policy enforcement**, and the only durable asset is the **evidence that it happened**: who (human or agent, with whose authority) used what model, with what data, under which policy, with what outcome — mapped to EU AI Act, ISO 42001, NIST AI RMF, SOC 2, and replayable for an auditor. Security products sell fear and produce alerts. Governance systems of record sell obligations and produce evidence. The regulatory calendar (EU AI Act obligations phasing in through 2026–27, board-level AI oversight, model-risk expectations spreading beyond banks) is a demand curve for evidence, not for another inspection engine. Systems of record also outlive enforcement vendors — you can swap the firewall; you can't swap five years of audit history.

### Pillar 4: The inspection paradox — our deployment model is the answer to their architecture

Panos's most under-appreciated point: AI Access Security and Enterprise DLP are SASE services — **prompt content is inspected in Palo Alto's cloud.** For the top sensitivity tier, the inspection layer is itself a third-party processor in the path of exactly the material being contained. The self-hosted gateway softens this; the DLP engine behind it does not. Vizco's policy engine is deployable fully in-tenant: classification and policy decisions execute where the data lives, and what leaves the tenant is a decision record, not content. "Can anyone outside your tenant read your highest-sensitivity prompts?" is a question we want asked in every deal — our answer is no, and theirs is footnoted.

### Pillar 5: We're additive to the ecosystem — including to Palo Alto

This is the "regardless of Palo Alto's gateway" answer, and it should be said without hedging: **every gateway that ships makes Vizco more valuable, because every gateway is another enforcement point that needs one policy source and one evidence spine above it.** Write the policy once in Vizco; distribute it to Prisma AIRS, Zscaler, Purview, LiteLLM, Kong; collect the enforcement telemetry back into one audit record. That's the OPA/Okta pattern — the decision layer is separate from, and multiplies the value of, every enforcement point beneath it. Concretely: a Prisma AIRS customer with SAP, Workday, home-grown agents, and a RAG platform still has three uncovered vectors and no independent evidence layer — *that customer is our best prospect, not a lost one.* Palo Alto closing vectors 1/2/6 cleans up the noise and leaves the structural gaps lit. We should build the Prisma AIRS integration and say so publicly; nothing communicates "different layer" faster than integrating with the thing everyone assumes is your competitor.

### Pillar 6: Cost optimization is the Trojan horse — governance that pays for itself

The cost work we're already doing moves to the front of the story now, and it's not a pivot into FinOps — it's the same engine wearing a second hat. Three claims, in order of strength:

**The mechanics are free.** Whoever sits at the policy decision point already sees every request's identity, model, token counts, and outcome. Cost telemetry, per-team/per-agent/per-use-case attribution, chargeback, and spend-anomaly detection ("this agent's consumption 40×'d overnight" — which is a *security* signal as much as a cost one) are exhaust from rails we've already built. Chompute needs a product to see this; we get it as a byproduct. No second integration, no second agent, no second procurement cycle.

**Ours is the only risk-aware cost optimization.** Chompute and the gateway routers optimize to the cheapest token. We optimize to the cheapest **compliant** token: the policy engine constrains the candidate set first — data class, residency, provider terms, model risk tier — then optimizes price and latency inside that boundary. A pure cost router will happily send your M&A memo to whichever provider is running a discount this week; that isn't optimization, it's a liability with a coupon. Constraint-first routing is a *harder* technical problem than price-first routing, and it's one neither the FinOps players (no policy engine) nor Palo Alto (no cost mandate — they charge for inspection, they don't save you inference spend) is positioned to own. Right-sizing models per use case routinely takes 20–40% out of inference bills in this market; doing it *inside* the compliance boundary is the version an enterprise can actually deploy.

**It transforms the sale.** Governance software has always been a cost center bought under duress after an incident or before an audit. A governance layer that shows up with hard-dollar savings funds itself: the CFO co-signs the CISO's purchase order, and renewal is defended by the P&L, not by fear. Strategically this closes two doors at once — it neutralizes Chompute ("we do that, as exhaust, with policy attached") and takes the cost narrative off Palo Alto's table before they reach for it. Discipline stays intact: we're not building commitment management or spend forecasting depth, and cost is a first-class *output* of the platform, not a separate SKU.

The line: **"Security products get renewed out of fear. Ours gets renewed out of the P&L."**

---

## 4. The six-vector coverage matrix (the slide Panos asked for)

Per vector, post-AI-Gateway: **Tunable** (closeable with effort/spend), **Partial** (real coverage, real residual), **Structural** (no amount of spend fixes it — no network path or no independent standing).

| # | Vector | Palo Alto post-GA | Why | Vizco role |
|---|--------|-------------------|-----|------------|
| 1 | Shadow AI (unsanctioned apps) | **Tunable** | App dictionary + browser + tenant restrictions work on managed devices, inspected paths | *Additive:* consume their discovery telemetry into the AI system of record; unify with vectors 3–5 into one inventory |
| 2 | Consumer accounts on sanctioned apps | **Partial** | Account-tier blindness; vendor tenant-restriction headers are a per-vendor treadmill; decrypt exceptions (pinning, QUIC, mTLS) are silent holes | *Additive:* identity-anchored use policy and evidence of enforcement; the exception list itself becomes a governed, reviewed artifact |
| 3 | Embedded SaaS AI (SAP→Bedrock, Workday→Vertex) | **Structural** | Palo Alto is not a party to the network path; no place for a sensor in another vendor's cloud | **Core:** vendor-AI registry, attestation tracking, per-tenant AI config as policy-as-code, contract-control mapping, unified evidence |
| 4 | Agentic API access | **Partial → Structural** | Gateway governs only routed traffic; laptop MCP servers, direct service-principal calls, SaaS-embedded agents bypass it; Idira (identity) is roadmap | **Core:** agent registry + human authority chain, application-layer policy enforcement (SDK/sidecar/PDP), bypass detection via provider-log ↔ gateway-log reconciliation |
| 5 | RAG / fine-tuning pipelines | **Structural** | East-west, in-tenant; labels stripped at chunking; no packet crosses the perimeter — no network event exists | **Core:** provenance-aware pipeline policy; sensitivity travels source→chunk→index→retrieval; policy at retrieval and fine-tune ingestion |
| 6 | Copy-paste exfiltration | **Tunable/Partial** | Browser + inline DLP catch structured data (SSNs, PANs, credentials); no signature exists for high-value unstructured content (the M&A rationale paragraph) | *Additive:* purpose- and context-aware policy at point of use; semantic classification for unstructured value; we don't replace inline network DLP and shouldn't claim to |

Bottom row for the slide: **Palo Alto: 2 tunable, 2 partial, 2 structural — and self-attested. Vizco: additive on the tunables, core on the structurals — and independent on all six.** The matrix does the arguing; Panos never has to say "Palo Alto can't."

---

## 5. The precedent argument (for an investor audience)

The pattern investors already know: **platforms ship native controls; the independent cross-platform layer still becomes the category-defining company.**

- AWS shipped GuardDuty, Security Hub, Config; Azure shipped Defender. **Wiz** still went 0→$32B in eight years as the neutral layer across them — and its sale to Google is being read as ending cloud security's neutral era, not as proof the seat was worthless. The seat was the value.
- Microsoft owned Active Directory; **Okta** became a public company as the independent identity layer across clouds the incumbent couldn't be neutral about.
- AWS shipped CloudWatch; **Datadog** became the observability system of record across environments.

The AI version writes itself: the perimeter vendors (Palo Alto), the clouds (Bedrock/Vertex/Azure guardrails), and the FinOps players (Chompute) are all shipping controls welded to their own platforms and incentives. The independent governance and evidence layer across all of them is unclaimed. That's the Vizco seat — and the Wiz outcome is the comp for what it's worth.

---

## 6. The lines that lock it in

Definitive statements. Each stands alone; each closes a specific door. Use them to end an answer, not to open one — the aura comes from landing the line and stopping.

**On independence — why Palo Alto's entry doesn't touch us:**

1. **"Enforcement can be bought. Independence can't."**
2. **"Checkpoints inspect traffic. Systems of record testify."**
3. **"Nobody has ever been audited by their firewall."**
4. **"You can swap your firewall. You can't swap five years of audit history."**
5. **"The vendor grading its own homework is not an audit. That's not an insult — it's a definition."**

**On coverage — why the gateway can't reach our ground:**

6. **"The gateway sees packets. We see purpose."**
7. **"You can't put a firewall inside someone else's cloud. We never needed to."**
8. **"Palo Alto wins the network path. We win the question the regulator asks."**
9. **"There's no recall button on a prompt. There is a record of whether it was allowed to leave — if you have us."**

**On position — why the market comes to us:**

10. **"When everyone claims the control plane, the market pays for the trust plane."**
11. **"Every gateway that ships makes us more valuable. That's not resilience — that's position."**
12. **"The last neutral layer sold for thirty-two billion dollars. We're building the next one."**

**On cost — the door-opener:**

13. **"The cheapest token is the one that doesn't cost you a lawsuit."**
14. **"Security products get renewed out of fear. Ours gets renewed out of the P&L."**
15. **"Everyone else makes AI cheaper or safer. We're the layer that refuses to make you choose."**

**The closer — why we win regardless of what ships next:**

16. **"Models change every quarter. Vendors get acquired every year. The obligation to prove what your AI did never goes away. We sell the part that never goes away."**

---

## 7. Squawk Box ammo

Bloomberg's audience is investors, not CISOs. The job is one clean thesis, three soundbites, and clean answers to the two hostile questions. No acronyms (PDP, PEP, SASE, DSPM stay off air).

### The 15-second core message

> "Palo Alto shipping an AI gateway is the best thing that's happened to us. It confirms every enterprise needs a checkpoint for AI — and it makes the question we answer unavoidable: who *independently* governs and proves what your AI is doing? The checkpoint vendor can't audit itself, and half of enterprise AI never touches a checkpoint at all — it runs inside SAP's cloud, inside your data pipelines, between machines. Vizco is the system of record for all of it."

### Soundbites (pick three, land them twice)

1. **"Palo Alto built the checkpoint. We're the system of record. Checkpoints inspect traffic; systems of record testify."**
2. **"A gateway governs what you route through it. Three of the six ways AI data leaves an enterprise never touch a network you control. You can't put a firewall inside someone else's cloud."**
3. **"Your firewall vendor just became your AI routing vendor and your AI auditor. We think the auditor should be independent — you don't let the referee own a team."**
4. **"There's no recall button on a prompt. Once your M&A memo reaches a model, no security product on earth gets it back. Governance has to happen before the data leaves — and someone independent has to be able to prove it did."**
5. **"Four months ago the neutral layer in cloud security sold to Google for thirty-two billion dollars. That's the market price of the independent seat. In AI, that seat is still open."**
6. **"Everyone now calls themselves the AI control plane — Palo Alto's launch blog uses those exact words. When everyone claims the control plane, the scarce thing is the trust plane: the one party in the stack with no conflict of interest."**
7. On regulation: **"Regulators don't ask for your firewall logs. They ask for your AI inventory, your policies, and proof they were enforced. That's not a security product — that's a system of record, and it has to come from someone the regulator can treat as independent of the controls it's attesting."**
8. On cost: **"The same engine that enforces our customers' AI policies right-sizes their AI spend — because we already see every request. We route to the cheapest *compliant* model, not just the cheapest one. The cheapest token is the one that doesn't cost you a lawsuit."**

### The four questions (Panos's three, sharpened, plus ours — for "what should a CISO ask?")

1. Do you want your AI routing decisions owned by the same vendor as your network perimeter?
2. Is data-sensitivity-aware policy a first-class primitive, or a bolt-on to packet inspection?
3. Can anyone outside your own tenant read your highest-sensitivity prompts? (Their DLP engine is cloud-delivered; ours runs in your tenant.)
4. When the regulator asks for proof your AI controls worked — whose logs count: the vendor grading its own homework, or an independent system of record?

### Hostile Q&A

**"Isn't Palo Alto just going to crush you / build this?"**
> "They're a phenomenal network security company, and for the network path they'll win plenty. But two things they can't build: independence — you cannot be the neutral audit layer for controls you operate; that's structural, not a feature gap — and presence where there's no network: inside SAP's connection to Amazon's models, inside a customer's data pipelines. Their own architecture concedes those. We integrate with their gateway; we don't compete with it. Every checkpoint they deploy needs a governance layer above it, and that layer can't be them."

**"Aren't you just a feature of their platform, or an acquisition target?"**
> "Wiz was called a feature of AWS right up until Google paid thirty-two billion for it. The independent layer across platforms is historically where the category-defining company gets built — Okta next to Microsoft, Datadog next to AWS, Wiz next to all of them. We're building that layer for AI governance. What buyers pay for is precisely that it's *not* inside any one platform."

**"How is this different from Chompute / other 'AI control planes'?"**
> "Chompute helps the CFO control AI spend — a real problem, cost seat. The gateways help route traffic — enforcement seat. We hold the risk-and-evidence seat: which data, which authority, which policy, and can you prove it to a regulator or a board. And because we sit at the decision point, we do the cost piece as a byproduct — with one difference that matters: we optimize spend *inside* the compliance boundary. A pure cost router sends your deal memo to whoever's cheapest this week. Different buyer, different budget, and it's the budget regulation is growing."

**"What's the market?"**
> "Every company subject to the EU AI Act, model-risk rules, or board AI oversight — which is every large enterprise — needs an AI inventory, enforced policy, and audit evidence within the next two years. That budget line didn't exist in 2024. It's the fastest-forming line item in enterprise software, and it isn't the firewall budget."

**"What's the ROI? Governance sounds like a cost center."**
> "It was, historically — that's exactly what we changed. Because our platform sees every AI request to enforce policy, it also right-sizes the spend: routing each workload to the most economical model that's compliant for that data typically cuts inference bills by double digits. Our customers' CFOs co-sign the purchase, and renewals are defended by the P&L, not by fear of an audit. Security products get renewed out of fear. Ours gets renewed out of the P&L."

### What NOT to say on air

- Don't say Palo Alto "can't do governance" — their GA copy claims governance and auditability; the counter is *self-attested vs. independent* and *routed traffic vs. no network path*, not "they can't."
- Don't cite their specs from our mouth (3,000 models, 1ms latency) — praising their datasheet with our airtime, and a fact-check risk if it shifts.
- Don't name Idira or say "roadmap dependency" on air — too inside; that argument is for CISO rooms, not TV.
- Don't overclaim vectors 1/2/6 — if pressed on shadow AI: "the network vendors are genuinely good at that part; it's the part with no network we cover."
- Don't trash-talk Wiz/Google — the deal is our comp, not our cautionary tale.

---

## 8. Actions this week

1. **Deck:** replace the competitive slide with the §4 matrix (Palo Alto column: tunable/partial/structural per vector; Vizco column; independence row). Send Panos the matrix today — it's the slide he asked for, built to concede first.
2. **Product:** prioritize the Prisma AIRS AI Gateway integration (policy distribution + telemetry ingestion) and say so publicly — nothing establishes "different layer" faster than shipping the integration everyone assumed was a rivalry.
3. **Cost story:** package the cost work as proof, not promise — a one-slide savings dashboard (per-team attribution, compliant-routing savings %) and an ROI calculator for the deck. Pilot metric to standardize: *inference savings achieved within policy*. This is the CFO's slide; the matrix is the CISO's.
4. **Language:** retire "AI control plane" from all our materials (both Chompute and Palo Alto now claim it verbatim); standardize on **the independent AI governance layer / the AI trust plane** — "governed, proven, independent."
5. **Panos prep:** 30-minute run-through against the Hostile Q&A above; he leads with soundbite 1, lands 5 (the Wiz comp) and 8 (cost) for the investor audience, closes on §6 line 16 ("we sell the part that never goes away"). The matrix goes with him as the leave-behind if producers want a graphic.

---

## Appendix: sources

- Prisma AIRS AI Gateway GA (July 16, 2026; "AI control plane for the enterprise"): [Palo Alto Networks blog](https://www.paloaltonetworks.com/blog/2026/07/announcing-general-availability-of-prisma-airs-ai-gateway/), [product page](https://www.paloaltonetworks.com/ai-security/ai-gateway), [May 2026 unified-gateway blog](https://www.paloaltonetworks.com/blog/2026/05/securing-and-governing-ai-agents-at-scale-through-a-unified-ai-gateway/)
- Portkey acquisition into Prisma AIRS: [GovCon Wire](https://www.govconwire.com/articles/palo-alto-networks-portkey-acquisition-prisma-airs)
- Prisma AIRS 3.0 (MCP/agent visibility): [Palo Alto blog](https://www.paloaltonetworks.com/blog/2026/03/prisma-airs-3-0-autonomous-ai/), [Help Net Security](https://www.helpnetsecurity.com/2026/03/24/palo-alto-networks-prisma-airs-3-0-closes-visibility-gaps-in-autonomous-ai-systems/)
- Google–Wiz close ($32B, March 2026) and neutrality debate: [SecurityBrief](https://securitybrief.com.au/story/google-s-usd-32b-wiz-acquisition-sparks-concerns-over-cloud-security-neutrality), [CSA research note](https://labs.cloudsecurityalliance.org/research/csa-research-note-wiz-google-cnapp-market-consolidation-2026/), [Forrester](https://www.forrester.com/blogs/google-to-acquire-cnapp-specialist-unicorn-wiz-for-32bn)
- Six-vector framework and Palo Alto capability detail: Panos's memo (internal), July 28, 2026

*Verify all third-party figures (deal sizes, dates, specs) against primary sources before they're spoken on air.*
