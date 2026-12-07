<p align="center">
  <img src="assets/banner.svg" alt="Chris Timms, product manager in payments and hospitality commerce." width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/chris-timms-b0749996/"><img src="https://img.shields.io/badge/LinkedIn-Chris%20Timms-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="Chris Timms on LinkedIn"></a>
</p>

I get products from a customer's problem to a measured result faster. I can step into any stage, from discovery to rollout, so the work keeps moving and the specialists around me stay on the problems that need them.

My [portfolio](https://github.com/sirk-code87/portfolio) holds the product decisions I've made and the things I've built, from a UK hospitality commerce company and, before that, a restaurant ordering and payments platform. The originals and their code belong to those companies.

## Product case studies

Calls I've made as a product manager, each written up as the problem, what I did and what changed.

- **[Retuning fraud rules that were turning away good guests](https://github.com/sirk-code87/portfolio/tree/main/product-case-studies/fraud-rules-blocking-good-guests)**<br>
  A fraud rule was declining genuine guests, some of them eight times on one booking. I narrowed it live, wrote down when I'd reverse it before any results came in, and cut its blocks by 95% with no rise in fraud warnings.
- **[Killing my own quick win: 3DS exemptions](https://github.com/sirk-code87/portfolio/tree/main/product-case-studies/checkout-authentication-losses)**<br>
  I proposed letting more card payments skip the extra bank check at checkout (3DS). The numbers showed Stripe already asked for every exemption the rules allow, so I killed my own idea in four days, before it reached the roadmap.
- **[Scoring the roadmap when nearly all capacity is committed to customers](https://github.com/sirk-code87/portfolio/tree/main/product-case-studies/roadmap-scorecard)**<br>
  Two parts of the business each brought their own top five, with room for about three. I introduced a scorecard that weighed delivery confidence as much as value, giving one ranked roadmap the whole business could see, and learned that a scorecard can't settle a disagreement about goals.
- **[An upsell engine operators would trust with their margins](https://github.com/sirk-code87/portfolio/tree/main/product-case-studies/upsell-engine)**<br>
  Restaurant operators lost a working day or more every menu cycle building upsell lists by hand. I chose a machine learning engine that learned from real orders, and when the pilot showed operators wouldn't trust a black box, the second release gave them an audit trail and their own rules. Average transaction value rose 8% to 12% against control groups.
- **[An integration hub that products would choose to use](https://github.com/sirk-code87/portfolio/tree/main/product-case-studies/integration-hub)**<br>
  A software group sold one connected suite, but each acquired product ran its own integrations. I designed a shared hub where products keep their own swap-in connectors, named adoption as the real risk, and proved the architecture on a low-risk reservations use case before anything was sold on it.

## What I've built

Tools I designed and shipped to unblock my teams, each written up with the decisions behind it.

- **[Payments operations console](https://github.com/sirk-code87/portfolio/tree/main/account-ops-console)**<br>
  A tool I built during a payments incident that grew, in about five weeks, into the operations team's console for every merchant payment account.
- **[Insight coach](https://github.com/sirk-code87/portfolio/tree/main/insight-coach)**<br>
  A two-to-three question chat that turns "something I noticed" into an evidenced product insight, credited to the customer and the colleague who raised it. It runs on the web, in Slack and inside internal tools.
- **[Feedback relay](https://github.com/sirk-code87/portfolio/tree/main/insight-relay)**<br>
  One intake for about ten feedback sources, 96% accurate on hand-checked call notes. People confirm what they file; automated sources pass an AI judge and a trial run before anything reaches the roadmap.
- **[AI workspace for product work](https://github.com/sirk-code87/portfolio/tree/main/pm-agent-os)**<br>
  Agents that read, draft and keep the record, with every outgoing message held for my approval, in daily use for nine months. The [reusable design behind it](https://github.com/sirk-code87/portfolio/tree/main/ai-product-blueprint) works with any AI agent.
- **[Product work as reusable facts](https://github.com/sirk-code87/portfolio/tree/main/work-records)**<br>
  Decisions, risks, open questions and work logs captured once, where the work happens, as small structured records. Project pages, steering pre-reads, AI agents and the weekly report to leadership all draw on the same facts, and none may claim more than the record says.
- **[Testing whether an AI judge can be trusted](https://github.com/sirk-code87/portfolio/tree/main/building-evals)**<br>
  How I test an AI tool that makes a judgement, walked through the agent that decides whether a case study here can go public. It misses at most one in eight planted faults, where a checker reading the text alone misses about half.
- **[Simphony ordering test bench](https://github.com/sirk-code87/simphony-sts-harness)**<br>
  An open-source local test bench for the ordering API of Oracle Simphony, a restaurant point-of-sale system. It walks an order from login to paid, shows every request and response in full, and runs against a built-in mock server with no credentials needed.

## How I work

- **Build to learn.** A working version in front of real users answers more than a spec, so I start with the smallest version that tests the idea.
- **Measure before claiming.** Every outcome I report traces back to evidence, and anything still open is labelled as open.
- **Decisions on paper.** Every decision is written down with who made it, when, and how easily it can be reversed.
- **AI drafts; a person decides.** I use AI agents heavily, and every outgoing message or code change waits for a person to approve it.
