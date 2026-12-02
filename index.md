---
description: Jackson Smith is a software engineer who spent a decade operating production infrastructure and now builds reliable automation, testable code, and systems that don't page someone at 3am.
---

<img class="avatar-hero" src="/assets/img/avatar-240.webp" width="120" height="120" fetchpriority="high" alt="Jackson Smith">

# Hi, I'm Jackson

I'm a Philadelphia-based software engineer with a background in infrastructure and DevOps. I value correctness, testability, and reliability, and I'd rather build the boring thing that fits than the impressive thing that looks good on my résumé.

On this site, I discuss work, principles, projects, what's gone well, and what hasn't. If you're hiring, the [experience page](/experience/) has my résumé.

Always happy to talk shop or offer advice if you're looking for any. [Email me](mailto:jackson@jacksonasmith.com) or find me on [LinkedIn](https://www.linkedin.com/in/jackson-a-smith/).

## Impact

<ul class="impact">
  <li><strong>8 SDKs</strong><span>my retry-safety fix, <a href="/writing/2026/one-retry-fix-eight-sdks/">merged into Microsoft’s Kiota</a> in every language</span></li>
  <li><strong>24 scripts</strong><span>(47 call sites) now running on the internal standard library I built for my team</span></li>
  <li><strong>$400K+</strong><span>annual outsourcing cost eliminated, and 70% less vulnerability exposure, through automated patching</span></li>
  <li><strong>40–60% → 99.99%</strong><span>availability on a 1,200-server platform our ops team stabilized</span></li>
</ul>

Context for each number is on the [experience](/experience/) page.

## Principles I work by

1. [Reliability is a feature](/principles/#1-reliability-is-a-feature)
2. [Automation must reduce risk, not create it](/principles/#2-automation-must-reduce-risk-not-create-it)
3. [Modernize incrementally](/principles/#3-modernize-incrementally)
4. [Governance should enable engineers](/principles/#4-governance-should-enable-engineers)
5. [Testing comes before trust](/principles/#5-testing-comes-before-trust)
6. [Documentation is engineering work](/principles/#6-documentation-is-engineering-work)

## Current focus

I'm currently focused on internal platforms, developer tooling, reliability engineering, and observability.

At work I'm:

* Bringing test coverage and CI quality gates to existing codebases
* Building reliable, unattended API integrations for Microsoft Graph, GitHub, and identity platforms
* Managing GitHub Enterprise governance while ensuring a good developer experience
* Developing software with AI assistance, making sure the AI and I agree on what needs to be done and how before it writes any code, then reviewing the code it writes

## Selected work

* [gh-baseline](/projects/gh-baseline/) is a read-only `gh` extension that audits GitHub repositories against a tiered security baseline. I built it in Go after auditing my own repositories by hand.
* [Keel](/projects/keel/) is a pair of PowerShell modules for unattended automation, CI-tested on Windows PowerShell 5.1 and PowerShell 7. It retries HTTP calls within limits, and its Graph-first mail won't resend after an ambiguous failure.
* The [email alignment checker](/projects/email-alignment-checker/) is a scheduled GitHub Actions workflow that monitors this domain's SPF, DKIM, and DMARC records.

[All projects and case studies →](/projects/)

Outside of work you'll find me skiing, cooking, on a yoga mat, or suffering through another Ferrari strategy call.
