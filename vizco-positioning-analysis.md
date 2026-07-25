# VizCo Positioning Analysis: Chompute, the "Gateway" Idea, and Where the Value Actually Is

**Author:** Co-founder review (technical)
**Date:** 2026-07-25
**Context:** Alan spoke to a fund with [Chompute](https://chompute.ai) in its portfolio. His read: Chompute is focused on controlling costs and use of open-source models. His suggestion: VizCo could be "a gateway" — like Nesa.ai is a Web3 gateway to open-source models — for Fireworks.ai, DeepInfra, and Groq, for corporations. "Could be easy logical extension?"

---

## TL;DR

Alan is right about the **position** and wrong about the **business**. The crux of his message is that enterprises want *one governed front door* to many models and providers — and whoever owns that front door owns the relationship. But "become a gateway to Fireworks/DeepInfra/Groq" as a literal business is a commodity reseller play with thin margins, in a market that's already crowded and consolidating. The gateway is the **wedge and the enforcement point**; the **product is the policy engine and the audit spine**; the **moat is the compliance evidence** that makes any model, provider, or agent safe for a regulated enterprise to turn on.

Chompute is not the threat it looks like — it validates the category. The real strategic warning inside Alan's message is different: Chompute sits in the traffic path for *cost* reasons. Anyone who owns the enforcement point can add the other guy's features. We should own it for *risk* reasons, first.

---

## 1. Decoding the message — what Alan is actually saying

Strip the message to its load-bearing claims:

1. **A fund is actively funding "AI control plane" companies.** Chompute exists, is funded, and is describing itself in category-creating language ("The AI Control Plane for the Enterprise"). That's validation that the problem — enterprises can't see or control their AI consumption — is now considered investable at portfolio scale. This is good news for us, not bad.

2. **Alan sees Chompute as cost-focused, and implicitly sees us as something else.** He's drawing the line himself: Chompute = spend control + open-source model optimization. That leaves the question "so what's VizCo's version of sitting in the traffic path?" — which is what leads him to…

3. **The gateway idea.** His mental model: Nesa aggregates open-source model supply for Web3 demand; someone should aggregate inference supply (Fireworks, DeepInfra, Groq) for *corporate* demand. He's pattern-matching on shape: *aggregator in the middle of a fragmenting supply side*.

**The crux, stated plainly:** the enterprise AI stack is fragmenting on the supply side (dozens of providers, hundreds of open models, agents multiplying consumption), and enterprises will pay for a single point of access, visibility, and control. The strategic question is *which layer of that middle position captures durable value* — moving the tokens, or governing them.

That's the whole message. Everything below is about answering that question correctly.

---

## 2. The landscape — who's actually standing where

### Chompute (the trigger for this conversation)

Chompute's public positioning: monitor, control, and optimize AI consumption across every model, agent, and team — spend, policy, governance. Their framing of the problem is accurate and worth internalizing: *once AI moves from pilot to production, inference becomes the dominant cost layer; scattered keys and disconnected provider bills leave enterprises with no unified view.* Their three pillars are access control, continuous optimization (right-size, route, review), and audit-readiness.

Read carefully, though: this is a **FinOps-first** company that has annexed governance language. The buyer they resonate with is the CFO/platform-eng leader staring at an exploding inference bill. "Policy" in their world means budget policy, model allow-lists, and routing rules that save money.

### VizCo

We are **risk-first**: enforcing data, access, and action policies across AI systems — centralized policy enforcement, model monitoring, audit management. Our buyer is the CISO, the GC, the head of model risk. "Policy" in our world means *which data can reach which model, which identity (human or agent) can take which action, and can you prove it afterward.*

Cost is a reporting problem. Governance is a trust problem. These are different products sold to different people — **but they converge at the same architectural point**: the place where AI traffic is intercepted and decisions are enforced. That's why Alan's message matters. More on this in §4.

### The inference providers Alan named

These are not small companies looking for a distributor:

- **Fireworks.ai** — reportedly ~$800M ARR with talks of a $15B valuation; 400+ models, managed fine-tuning, HIPAA. They have their own enterprise sales motion.
- **DeepInfra** — $107M Series B (Nvidia, Samsung Next); competes on price (25–33% cheaper per token than Fireworks on shared models); widest catalog of current open models.
- **Groq** — Nvidia licensed its LPU technology for a reported ~$20B in Dec 2025; Groq is pivoting from chipmaker to inference cloud.

Two implications. First: **they don't need a reseller — they need an enterprise-trust layer.** Their weakness isn't distribution or performance; it's that a bank's third-party-risk team takes nine months to approve them. Second: **any pure pass-through gateway gets disintermediated** the moment the provider's own enterprise team shows up with a discount for going direct.

### The existing gateway market (the part Alan's message skips)

The "unified API in front of many providers" product already exists, several times over:

- **LiteLLM** — open-source, self-hosted, the default for teams that want control. Notably, it suffered a confirmed supply-chain attack in March 2026 (backdoored PyPI releases with a credential-stealing payload). Remember this — it's an opening, not just a data point.
- **Portkey** — the most feature-complete commercial gateway (200+ providers, guardrails, budgets, observability) — and it **agreed to be acquired by Palo Alto Networks in April 2026** to become the AI-gateway component of Prisma AIRS.
- **OpenRouter** — the broadest catalog, the fastest start, effectively the consumer/prosumer version of Alan's idea. It already *is* "a gateway to Fireworks/DeepInfra/Groq."
- **Kong, Cloudflare, TrueFoundry, Helicone, Tetrate** — the API-infrastructure incumbents all bolted on AI gateways.

The Portkey acquisition is the single most important signal in this list: **the market has already decided that the standalone gateway is not a company — it's a feature of a security platform.** A security giant didn't buy Portkey for its token-proxying; it bought the enforcement point to attach its security product to. That is precisely the thesis I'm arguing VizCo should run — from the governance side, before more of the enforcement points get absorbed.

### Nesa.ai (the analogy)

Nesa is a blockchain L1 for decentralized, encrypted AI inference — verifiable, privacy-preserving compute across distributed nodes, with its own novel crypto (Equivariant Encryption). As a *mechanism*, it's irrelevant to enterprise buyers: no CISO in a regulated industry is routing inference through a tokenized decentralized network this decade, and "Web3" is a negative signal in an enterprise procurement process.

But as a *shape*, the analogy is instructive, and I think it's what Alan actually meant: **Nesa aggregates open-model supply and wraps it in the trust property its demand side cares about (verifiability/privacy for crypto-native users).** The enterprise analog is: aggregate inference supply and wrap it in the trust property *our* demand side cares about — **policy compliance, data protection, and auditability.** The aggregation is the commodity. The trust wrapper is the product. Nesa's moat attempt is cryptography; ours is compliance evidence.

---

## 3. Data plane vs. control plane — where value accrues

This is the technical judgment call at the center of everything, so let me make it explicit.

Any "gateway" has two separable parts:

| | Data plane | Control plane |
|---|---|---|
| **What it does** | Moves tokens: receives the request, forwards to provider, streams the response | Decides: is this identity allowed to send this data to this model for this purpose? Records: what happened, provably |
| **Economics** | Margin on pass-through traffic; races to zero | Per-seat / per-policy / per-audit SaaS; compounds |
| **Competition** | LiteLLM (free), OpenRouter, every API vendor | Genuinely sparse for *risk-grade* enforcement |
| **Switching cost** | An hour — it's an OpenAI-compatible base URL | High — policies, audit history, and compliance evidence accumulate |
| **Failure mode** | You're in the hot path; latency and uptime SLAs own you | Can run inline *or* as a sidecar/decision point; fail-open is possible |
| **Who's buying it** | Developers (who default to free) | CISOs, GCs, model-risk teams (who have budget and a mandate) |

The data plane is where you *stand*; the control plane is where you *charge*. Regulatory pressure (EU AI Act obligations phasing in, ISO 42001 adoption, sector regulators asking "show me your AI inventory and controls") is pushing budget toward exactly the thing we build — and none of it is satisfied by a cheaper token or a unified API key. It's satisfied by **evidence**: who used what model, with what data, under what policy, with what outcome.

**Owning an enforcement point without governance is a commodity proxy. Owning governance without an enforcement point is a dashboard.** The company that wins this category has both — which is the correct, steelmanned version of Alan's idea.

---

## 4. Chompute: honest threat assessment

- **Today:** minimal overlap. They sell to the budget owner; we sell to the risk owner. A shared prospect could rationally buy both. Their existence *helps* us evangelize the category ("yes, an AI control plane — we're the risk half of that").
- **Structurally:** real convergence risk, in both directions. They sit in the traffic path to meter spend; adding data-policy checks to a proxy you already operate is an engineering project, not a moat crossing. The reverse is also true — we can add spend visibility almost for free once we see the traffic (cost per token is arithmetic; *policy* is the hard part — which is why the convergence race favors us on product depth, and favors them only on time-in-account).
- **The actual lesson from Alan mentioning them:** funds are placing bets on who owns the enterprise AI enforcement point. The window in which that point is unclaimed inside any given enterprise is short. Losing an account to Chompute doesn't mean losing a cost-dashboard deal — it means someone else's proxy is now the place where policy *would* be enforced, and we're selling a dashboard against an incumbent pipe.

**Posture:** don't attack them, don't copy their FinOps depth. Beat them to the risk budget, and make sure that in any account where both of us show up, *our* component is the one in the enforcement path. Basic spend visibility should be a checkbox feature for us — enough to blunt "Chompute does that," not enough to distract the roadmap.

---

## 5. What VizCo can actually offer (the concrete version)

### Product: the Governed Gateway — a wedge, not a pivot

Ship an OpenAI-compatible endpoint that fronts Fireworks, DeepInfra, Groq — *and* the closed providers (Anthropic, OpenAI, Bedrock, Vertex), because no enterprise is open-source-only — with our policy engine inline:

1. **Identity-aware access** — every request tied to a human or agent identity (SSO/SCIM; per-agent service identities). *Which team, which agent, which purpose* — not just which API key.
2. **Data policy enforcement** — classify what's leaving (PII, PHI, source code, MNPI) and enforce *this data class may not reach that provider/region/model tier*. This is the control neither the gateways nor the inference providers do at risk-grade, and it's our home turf.
3. **Action policy for agents** — as consumption shifts from chat to agents, govern tool calls and actions, not just prompts. Nobody in the gateway market is credible here yet; this is the visionary line in the story and the natural extension of what we already build.
4. **Model registry + routing** — approved-model catalog with risk tiering; route by policy first, then cost/latency. (Cost-aware routing is where we absorb the Chompute checkbox.)
5. **The audit spine** — immutable, replayable logs mapped to compliance frameworks (EU AI Act, ISO 42001, NIST AI RMF, SOC 2). Push-button evidence packs for auditors and third-party-risk reviews. **This is the moat.** Every month of accumulated evidence makes us harder to rip out.

Architecture note, because it determines who can buy us: the policy engine must be **deployable as (a) our hosted gateway, (b) a self-hosted proxy, or (c) a policy-decision-point plugged into a gateway the customer already runs** (LiteLLM, Kong, Portkey/Prisma). Mode (c) is strategically underrated — it means we *never* lose a deal because the platform team already picked a gateway, and it decouples our product from hot-path SLA risk. Fail-open vs. fail-closed must be a per-policy customer choice; a governance layer that takes down production inference gets ripped out in a week.

### GTM: partner with the supply side Alan named — don't resell it

Flip Alan's idea inside out. Instead of being a gateway *to* Fireworks/DeepInfra/Groq (buying from them, reselling to enterprises), be their **enterprise-compliance partner**:

- Their pain: phenomenal infra, hundreds of open models, and a 6–9 month third-party-risk gauntlet at every bank, insurer, and hospital system they try to sell to.
- Our pitch to them: *"VizCo-governed" makes you procurable. We bring the data controls, audit trail, and evidence pack that gets you through the risk review — you close enterprise revenue faster.*
- Mechanism: co-sell agreements, a "governed by VizCo" reference architecture in their enterprise docs, possibly rev-share on referred enterprise deals. Start with **one** design partner — Fireworks has the largest enterprise motion and therefore the most acute compliance pain; Groq's post-Nvidia-deal pivot to inference cloud makes them a strong second conversation.

This gets us distribution through their sales teams instead of margin-thin arbitrage on their tokens. And it's the honest answer to "could be easy logical extension?" — yes, *as channel*, not as revenue model.

### The market openings to move on now

- **LiteLLM's supply-chain attack** hands us the enterprise narrative: "your AI front door is an open-source proxy that shipped a credential stealer — who's governing it?" We sell governance *on top of* their installed base (mode (c) above), not against it.
- **Portkey → Palo Alto** starts the consolidation clock. Every remaining independent enforcement point becomes an acquisition target; every security platform without one becomes a buyer. Being the risk-grade policy layer with a deployed footprint is exactly the position that gets bought — or that wins the category independently if we move fast enough.

---

## 6. What we should NOT do

1. **Don't become "OpenRouter for enterprises."** It exists, it's good, and its economics (pass-through margin, zero switching cost) are a treadmill. If our pitch ever leads with "unified API" or "cheaper tokens," we've walked into the commodity lane where LiteLLM is free and Portkey is backed by Palo Alto's balance sheet.
2. **Don't chase Nesa's mechanism.** Web3 rails are a procurement non-starter for our buyer. Take the shape of the analogy (aggregate supply, wrap it in trust), leave the blockchain.
3. **Don't out-FinOps Chompute.** Spend optimization is a deep product (commitments, right-sizing, forecasting). We need spend *visibility* as a feature, not FinOps as a strategy.
4. **Don't take exclusive dependence on any one provider.** Fireworks/DeepInfra/Groq are consolidating and being circled by Nvidia and hyperscalers. Multi-provider neutrality is a core part of our value; exclusivity would trade our position for a partner logo.

---

## 7. Recommended reply to Alan (the short version)

> "Chompute validates the category — enterprises need a control plane for AI — but they've taken the cost seat; we're taking the risk seat, and risk budgets are bigger and stickier than savings tools. On the gateway idea: you're right that whoever sits in the traffic path wins, and we will sit there — but reselling Fireworks/DeepInfra/Groq tokens is a commodity business (OpenRouter/LiteLLM already do it for free). The version that works: we're the *governed* gateway — the policy and audit layer that makes those providers procurable by regulated enterprises — and we partner *with* Fireworks et al. as their compliance layer rather than reselling them. Gateway is the wedge, governance is the product, audit evidence is the moat. If the fund likes Chompute, they should love the risk-side twin — happy to talk to them."

That last clause matters: Alan's message is also a warm path to a fund that has already underwritten this category. Use it.

## 8. Next steps

1. **This quarter:** ship the governed-gateway MVP behind our existing policy engine — OpenAI-compatible endpoint, identity + data policy + audit on Fireworks/DeepInfra/Groq + one closed provider. Two design customers.
2. **In parallel:** one partnership conversation with Fireworks' enterprise team (compliance-layer co-sell), and build the LiteLLM plugin (policy-decision-point mode) to meet platform teams where they already are.
3. **Positioning work:** claim the language before it's claimed for us — "AI control plane" is being defined as FinOps by Chompute; our counter-frame is **"the AI trust plane"** (or "the risk-side control plane"): policy, data, actions, evidence.
4. **Investor motion:** have Alan broker the intro to the fund. Best case it's a term sheet; worst case it's free intel on how Chompute is really doing.

---

## Appendix: sources consulted

- Chompute positioning: [chompute.ai](https://chompute.ai/)
- VizCo category description: [PitchBook profile](https://pitchbook.com/profiles/company/1153939-60)
- Nesa: [nesa.ai](https://nesa.ai/), [docs.nesa.ai](https://docs.nesa.ai/nesa), [github.com/nesaorg](https://github.com/nesaorg/nesa)
- Gateway landscape 2026 (incl. Portkey→Palo Alto Networks, LiteLLM supply-chain incident): [TrueFoundry gateway guide](https://www.truefoundry.com/blog/a-definitive-guide-to-ai-gateways-in-2026-competitive-landscape-comparison), [Braintrust gateway comparison](https://www.braintrust.dev/articles/ai-gateway-comparison-2026), [Deepak Gupta: Top 5 AI Gateways 2026](https://guptadeepak.com/tools/top-5-ai-gateways-2026/)
- Inference providers (Fireworks ARR, DeepInfra Series B, Groq/Nvidia): [Fireworks vs Groq](https://www.morphllm.com/comparisons/fireworks-vs-groq), [Fireworks vs DeepInfra](https://www.morphllm.com/comparisons/fireworks-vs-deepinfra), [Infrabase provider comparison](https://infrabase.ai/blog/ai-inference-api-providers-compared)

*Figures (ARR, valuations, acquisition terms) are from public reporting and comparison sites as of July 2026; verify before repeating externally.*
