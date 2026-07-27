# claude-skill-ab-testing-plus

![hero](assets/hero.png)

![License: MIT](https://img.shields.io/badge/license-MIT-blue) ![Works with Claude Code](https://img.shields.io/badge/works%20with-Claude%20Code-orange) ![Skill version 2.1.0](https://img.shields.io/badge/skill-v2.1.0-blue) ![Zero dependencies](https://img.shields.io/badge/dependencies-zero-orange)

> **Built on [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)** by @coreyhaines31 (41,966 stars, MIT). All credit for the original idea to them. This fork improves and repackages it; upstream license preserved in [UPSTREAM_LICENSE](UPSTREAM_LICENSE).

**Plan, evaluate, and operationalize trustworthy experiments with a single-file Claude Code skill.**

Built for product managers, growth teams, marketers, analysts, engineers, and founders who need measured decisions instead of subjective comparisons. It plugs into your existing Claude Code workflow with no dependencies or external services.

## 🎯 Why

Experiments fail when the hypothesis is vague, assignment leaks, metrics drift, or stopping rules change after results appear.

This skill helps Claude identify the decision, experimental unit, exposure, primary metric, guardrails, feasibility constraints, and harm risks before recommending a design.

It covers planning through analysis without pretending weak evidence is certain.

It works only with user-provided data and local project context. No analytics, telemetry, or third-party requests.

## ⚡ Install

Replace `YOUR_GITHUB_USERNAME` with the repository owner, then run this single command:

```bash
mkdir -p ~/.claude/skills/ab-testing-plus && curl -fsSL https://raw.githubusercontent.com/YOUR_GITHUB_USERNAME/claude-skill-ab-testing-plus/main/skill/SKILL.md -o ~/.claude/skills/ab-testing-plus/SKILL.md
```

## 🧪 Usage

Ask Claude Code for help with an experiment:

```text
Plan an A/B test for a shorter signup form.

The current signup completion rate is 24%.
We expect 40,000 eligible new visitors per month.
Randomize by user.
The test must detect whether completion improves by at least 3 percentage points.
Protect activation rate, accessibility, and page performance.
```

Expected output:

```text
Decision: Whether to ship the shorter signup form
Method: User-randomized A/B test
Primary metric: Completed signups / eligible exposed users
MDE: 3 percentage points
Guardrails: Activation, accessibility, page performance
Plan: Precommitted sample size, runtime, exclusions, stopping rules,
harm thresholds, and decision criteria
```

Claude will state missing inputs and assumptions instead of inventing baseline data. It may also recommend a different method when randomization, measurement, traffic, safety, or timing makes an A/B test unsuitable.

## 🔧 What we changed vs upstream

- Expanded the scope to include test analysis and operationalization, while simplifying and tightening trigger language.
- Bumped the version from 2.0.0 to 2.1.0 and added open-source attribution and license-preservation requirements.
- Added explicit privacy constraints: no analytics, telemetry, third-party requests, or external service calls.
- Strengthened test planning with experimental units, exposure, feasibility, harm, MDE, power, stopping rules, and precommitted decision criteria.
- Replaced rigid “test one thing” guidance with nuanced treatment of bundled variants, attribution limits, and multivariate interactions.

## 📄 License

Released under the [MIT License](LICENSE). The upstream MIT license and attribution are preserved in [UPSTREAM_LICENSE](UPSTREAM_LICENSE).