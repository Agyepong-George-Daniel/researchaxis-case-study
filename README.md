# ResearchAxis — Architecture & Engineering Case Study

**Live platform:** [researchaxis.org](https://researchaxis.org) · **Role:** Founder / Architect / Sole operator
**Stack:** Angular 22 · Django 6 · MySQL 8.4 · Docker · Azure App Service · GitHub Actions

> The source repositories are private by design: the platform's data-governance
> model treats its database as a commercial asset, so code, infrastructure
> naming and history stay internal. This case study documents the
> architecture, the engineering decisions, and the problems solved along the
> way. I'm happy to walk through the private repos live in an interview.

![ResearchAxis homepage](./assets/homepage.png)

---

## TL;DR — What I Built

- A production web platform on a custom domain with managed SSL, running as
  Docker containers on Azure App Service (production + staging environments)
- A complete **CI/CD pipeline**: every push runs Django tests, builds four
  Angular apps, builds the Docker image, pushes it to a private registry and
  deploys — staging on the staging branch, production only via reviewed PRs
  to a protected main branch
- A **three-tier database governance model** (production / shared sandbox /
  disposable local instances) with least-privilege accounts and
  owner-approved data flows
- **Private networking end-to-end**: databases have no public endpoints; app
  containers reach them through VNet integration, peering and private DNS
- A **component design system** with a Storybook catalog, co-located stories
  and a producer/consumer working agreement between frontend sub-teams
- **Monitoring and alerting**: availability probes from three world regions,
  error-rate alerts, logs centralized in Log Analytics
- **Team scalability without me as the bottleneck**: per-repository
  self-service onboarding docs, CODEOWNERS review routing, an owner's
  operations manual and runbooks

## System Overview

An interactive diagram of the full system is in this repository:
**[architecture.html](./architecture.html)** (open it in any browser).

```
Developers (VS Code, local Docker MySQL with synthetic data)
   -> GitHub (4 private repos, teams, protected branches, PR-only merges)
   -> GitHub Actions (tests -> Angular builds -> Docker build -> registry -> deploy)
   -> Azure App Service containers (staging + production)
   -> private MySQL 8.4 servers over VNet peering + private DNS
   + Brevo (transactional email), Stripe (payments),
     Application Insights (availability + alerting)
```

## The Decisions I'd Defend in a Design Review

### 1. Three databases, three trust levels (A/B/C)
Production data (A) is touched only by the production app itself, through an
account that can read/write rows but **cannot alter schema**. Engineers work
on a shared sandbox (B); developers get disposable local instances (C) with
synthetic data. Schema reaches production exclusively as reviewed Django
migrations through a release process — never manual SQL, never a "copy of
the sandbox". Data leaves the platform only as owner-approved, de-identified
exports, each one logged.

**Why:** the database is the business. This design makes production data
unreachable by any individual mistake — or any individual, full stop.

### 2. Monorepo frontend with a design-system boundary
Four Angular applications and a shared component library live in one
workspace. Separation of concerns comes from **ownership, not repository
splits**: CODEOWNERS routes reviews (library -> components sub-team, apps ->
apps sub-team), Storybook is the contract between them, and breaking
component changes must update all consuming apps in the same PR.

**Why:** a split would force package publishing and version matrices on a
small team; a monorepo gives atomic cross-cutting changes with none of that
overhead.

### 3. The pipeline is the only road to production
No manual deployments. Humans merge PRs; machines test, build, scan (Trivy)
and ship. Production containers even refuse to run schema migrations
(`RUN_MIGRATIONS=false`) — a deliberate guardrail that turns "oops" into
"blocked".

### 4. Self-service operations
Each team's repository contains its own ONBOARDING.md (role, setup,
workflow, rules, first-week checklist). An owner's manual covers releases,
rollbacks, database administration, incident runbooks and on/offboarding
checklists. A new hire needs a GitHub invite and one sentence: *"read the
onboarding doc."*

## War Stories (problems actually solved)

**The crash-looping migration.** First deployment against the cloud
database crash-looped with `Table already exists`. Root causes, plural: the
platform killed containers mid-migration (startup time limit), MySQL DDL
isn't transactional (half-created tables), and the app's database role was
missing `REFERENCES`/`INDEX` privileges so foreign-key creation failed
partway. Fix: raise the container start limit, repair the privilege model,
wipe and rerun cleanly — then codify migration execution rules so it can't
recur.

**CSRF 403s that only happened in production.** Sign-up worked locally,
returned 403 Forbidden deployed. Diagnosis chain: Django behind Azure's
proxy sees plain HTTP, so same-origin checks compared `https://` against
`http://`. The fix was enabling trusted proxy-header handling — but the
real lesson was the diagnosis method: reproduce with curl, binary-search
the middleware behavior, read the framework source.

**The Debian/Ubuntu Docker trap.** CI Docker builds failed on package
names that worked in dev docs (`libmysqlclient-dev` is Ubuntu;
`python:slim` is Debian — it wants `default-libmysqlclient-dev`). Bonus
find in the same image: Python packages installed to `/root/.local` while
the container ran as a non-root user who couldn't read them. Both fixed,
plus a same-tag image-caching quirk on the PaaS that required tag rotation
to force re-pulls.

**A major-version database upgrade with a hidden precondition.** The ORM
required MySQL 8.4; the managed server was 8.0 — and the upgrade API
silently failed until I discovered (via the async operation's status
endpoint) that burstable-tier servers can't do major upgrades. Solution:
scale up -> upgrade -> scale back down, with a backup gate before touching
anything.

## Operating It

- **Availability tests** ping both environments every 5 minutes from three
  continents; severity-1 alerts email on multi-region failure
- **Error alerts** on HTTP 5xx bursts; HTTP/console/platform logs stream to
  Log Analytics for forensics
- **Runbooks** exist for site-down triage, bad-release rollback (image tag
  pinning) and database restore

## What I'd Do Next

Stripe webhook completion for the payment flow, visual regression testing on
the Storybook catalog, blue/green deployment slots, and per-person database
credentials as the team grows.

---

*Want the deep dive? I can screen-share the private repositories — the PRs,
pipeline runs, Storybook and monitoring — in a conversation:
**george@researchaxis.org***
