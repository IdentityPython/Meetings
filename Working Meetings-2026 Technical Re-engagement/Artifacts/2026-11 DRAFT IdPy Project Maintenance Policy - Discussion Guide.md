# DRAFT — Setting a project maintenance policy across IdentityPython: a discussion guide

_For the Governance & Fork Review workstream · facilitated by Laura Paglione · draft 25 Nov 2026_

**What we're deciding.** What every IdentityPython project must, should or may do to stay healthy: how quickly it responds, how it handles security and dependencies, how it releases, and how it shows users its status. For each item the group decides:

1. **How strongly** IdPy asks for it.
2. **Who decides the details:** IdPy as a whole, or each project.
3. **How we'd know** whether a project is doing it.

**Who is responsible.** Each project's **two named maintainers** make sure their project meets the policy. The **maintainer group** sets the shared rules, provides the shared tools, and checks how projects are doing.

To use the analogy from 25 Nov: the maintainer group looks after the house and the rules every room follows. Each project is a room, and its maintainers decide how the room is run, within the house rules.

**What we'll produce.** A one-page *project maintenance policy*. It goes to the maintainer group for consent, and to the Board if it needs to become a formal regulation. The Board meets on 14 Dec, but there is no need to rush: it meets about every three months.

**How this fits with the other drafts.** This policy says *what each project commits to*. It points to the other drafts for *how*, rather than repeating them:

| Draft | Covers |
|---|---|
| [Roles and Maintainer Model](2026-11%20DRAFT%20IdPy%20Roles%20and%20Maintainer%20Model.md) | Who holds which role; project status labels |
| [Release Process](2026-11%20DRAFT%20IdPy%20Release%20Process.md) | How to cut a release |
| [Contribution Guidelines](2026-11%20DRAFT%20IdPy%20Contribution%20Guidelines.md) | What contributors do |
| [Fork Integration Approach](2026-11%20DRAFT%20IdPy%20Fork%20Integration%20Approach.md) | Bringing fork work back upstream |
| [Documentation Policy](2026-11%20DRAFT%20IdPy%20Documentation%20Policy%20-%20Discussion%20Guide.md) | What documentation each project keeps |
| [Security Incident Response Plan](https://github.com/IdentityPython/Governance/blob/master/idpy-incidentresponse.md), and the draft incident handling process | How security reports are handled |

---

## 1. Shared vocabulary

This is the same vocabulary the Documentation workstream agreed on 4 Nov. The 25 Nov meeting agreed to reuse it here.

**A. How strongly**

| Level | Meaning in practice |
|---|---|
| **Must** | Required for a project to be listed as **Active**. A project that doesn't meet it, after a reasonable notice period, is listed as Inactive (see section 4) |
| **Should** | The default. A project can do otherwise with a stated reason |
| **May** | A known good practice; the project chooses |

**B. Who decides the details**

| Level | Meaning | Example |
|---|---|---|
| **IdPy-wide** | One answer for all projects, kept in one place | One `SECURITY.md` in the org `.github` repository |
| **Baseline** | IdPy sets the requirement; each project decides how to meet it | "Acknowledge new issues within 7 days." Each project picks its own triage routine |
| **Per project** | Each project decides | How often a project releases, beyond any minimum |

**C. Applies to:**
- **all Active projects**
- **libraries** (pysaml2, idpy-oidc, CryptoJWT, pyop, …)
- **services** (SATOSA, pyFF, satosa-docker)
- **Inactive projects** (the minimum they still get)

**D. Checked by:**
- automated check (CI, GitHub settings, the health dashboard)
- the maintainer group's periodic health check
- release checklist
- trust (no check)

**Rule of thumb, carried over from the Documentation Policy:** nothing is a **Must** unless it can be checked, and unless two volunteer maintainers can keep it up within the time they have committed.

---

## 2. Principles to agree first (about 10 minutes)

Proposed starting points. Ask: *can everyone live with these?*

1. **Rebuild trust through action.** What users noticed was silence: PRs left without review, stalled fixes, no releases. Visible responsiveness counts for more than any document. _(Fork Review, 15 Sep: "Do this through action, not promises"; Rahmah, 25 Nov.)_
2. **No single key-holder.** Every Active project has at least two people who can review, merge and release, and project assets belong to IdPy, not to individuals. _(Board account-custody motion, Sep; Recovery Team Model §7.)_
3. **House rules, own rooms.** Things users depend on everywhere are set IdPy-wide: security, status labels, release basics. Everything else is left to the project. _(25 Nov.)_
4. **Fit committed time.** Targets must be achievable with the time maintainers and their organizations have actually committed. When capacity falls short, a project becomes Inactive rather than over-promising. _(Governance, 30 Sep: "projects without a designated maintainer are treated as out of scope until someone steps up".)_
5. **Shared roles help projects; they don't absorb them.** Shared roles, such as security and release tooling, give every project the same support and backstop. They don't make one person responsible for all the work. _(Laura's concern on 25 Nov about centralizing roles.)_
6. **Automate what we require, and decide in the open.** Checks run in CI or on a dashboard where possible. Decisions are recorded on GitHub; Slack is for real-time conversation. _(Fork Review, 15 Sep.)_
7. **Revisit in six months.** This is a starting policy for the transition period.

---

## 3. The policy questions (sorting exercise)

**How to run it:** a quick pass first, 1–2 minutes per row. Accept the starting position, adjust it, or mark it "discuss". Then spend the remaining time on the "discuss" rows. Starting positions are deliberately concrete so there's something to react to; they are not decisions.

The **From** column shows where each starting position came from:
- **RTM:** Recovery Team Model (section number)
- **Gap:** Alessandro's Gap Analysis (section number)
- **Roles:** Roles and Maintainer Model
- **Rel:** Release Process
- **Contrib:** Contribution Guidelines
- **IR:** the draft incident handling process
- **Doc:** Documentation Policy
- **Comms:** Communications Strategy
- **Gov README:** Governance & Fork Review workstream README (goals)
- Dates are workstream meetings.

### A. Maintainers and accountability

| # | Question | Starting position | How strongly | Who decides | Applies to | Checked by | From |
|---|---|---|---|---|---|---|---|
| A1 | How many named maintainers does a project need? | At least **two named people** who can review, merge and release | Must | IdPy-wide | All Active | Health check | Roles; RTM §5, §7 |
| A2 | Are maintainers listed publicly? | Yes: in the README and on idpy.org | Must | IdPy-wide | All Active | Health check | Roles; Gap §3, §9 |
| A3 | Can one person maintain several projects? | Yes, but every project still needs two people, and nobody should be one of the two everywhere | Should | IdPy-wide | All | Health check | 25 Nov |
| A4 | Should each project include someone who runs it in production? | Yes, where possible, so priorities follow real deployments | Should | Baseline | All Active | Trust | RTM §7 rule 3 |
| A5 | Should maintainers' time be a named commitment from their organization? | Yes: the Board asks member organizations for written, named time | Should | IdPy-wide (Board) | All Active | Board review | RTM §11; Alessandro 25 Nov |
| A6 | What happens when a maintainer steps back or stops responding? | They tell the maintainer group. If someone hasn't responded for ✍️ _[period]_, the group checks in; with no reply, they're no longer counted | Must | IdPy-wide | All | Health check | Roles |
| A7 | Who adds new maintainers? | The project's maintainers propose; the maintainer group approves and reports to the Board | Must | IdPy-wide | All | — | Board, Sep; Roles |

### B. Responsiveness and triage

| # | Question | Starting position | How strongly | Who decides | Applies to | Checked by | From |
|---|---|---|---|---|---|---|---|
| B1 | How quickly are new issues and PRs acknowledged? | Within **7 days** (a first response, not a full review) | Must | Baseline | All Active | Dashboard | RTM §9; Roles |
| B2 | How quickly is every PR decided (merged, declined with a reason, or sent back)? | Within **90 days** | Should | Baseline | All Active | Dashboard | RTM §9 |
| B3 | How do projects make sure someone is always watching? | A named triage rota between the maintainers (for example, weekly) | Should | Per project | All Active | Trust | RTM §7 rule 5; Gap §5 |
| B4 | How are old, stale PRs handled? | Decide on every PR older than 2 years during the recovery period, crediting the author | Must (once) | Baseline | pysaml2, SATOSA first | Dashboard | RTM §4; Gap §5 |
| B5 | How are support questions separated from bugs? | Route questions to the channel set by the Communications Strategy; use labels for bugs vs questions | Should | IdPy-wide channels, project labels | All Active | Trust | Gap §5; Comms |
| B6 | Do projects report on their health? | A short report to the maintainer group, generated from GitHub where possible | Should | IdPy-wide format | All Active | Dashboard | RTM §5, §9 |

### C. Security and dependencies

| # | Question | Starting position | How strongly | Who decides | Applies to | Checked by | From |
|---|---|---|---|---|---|---|---|
| C1 | How are vulnerabilities reported? | Through the IdPy-wide process: `incident-response@idpy.org` and GitHub private vulnerability reporting, with one `SECURITY.md` inherited from the org `.github` repository | Must | IdPy-wide | All, including Inactive | GitHub settings | IR; Gap §7; Doc |
| C2 | How quickly are security reports acknowledged? | Within **3 business days** | Must | IdPy-wide | All, including Inactive | Triage tracker | IR (3 business days); RTM §9 (72 hours) |
| C3 | How quickly are dependency vulnerabilities fixed? | A release with the fix within **30 days** of a known CVE in a dependency | Should → Must after the recovery period ✍️ | Baseline | All Active | Dashboard | RTM §4, §9; root cause RC3 |
| C4 | Are automated dependency updates switched on? | Yes: Dependabot or Renovate | Must | IdPy-wide tool, project settings | All Active | GitHub settings | RTM §4 exit criteria; 14 Oct |
| C5 | Who makes sure every project applies a security fix? | A **security and dependency lead** (IdPy-wide, may rotate). They make sure it happens; they don't have to write the fix | Must | IdPy-wide | All | Triage tracker | 25 Nov; RTM §6 |
| C6 | Does a project state which versions get security fixes? | Yes, in its security and versions page | Must | Baseline | All Active | Release checklist | Gap §7; Rel; Doc A1 |
| C7 | What do Inactive projects still get? | Security reports are still acknowledged and triaged by the maintainer group; fixes are best effort | Must | IdPy-wide | Inactive | Triage tracker | Roles (open question) |

### D. Releases and packaging

| # | Question | Starting position | How strongly | Who decides | Applies to | Checked by | From |
|---|---|---|---|---|---|---|---|
| D1 | How many people can release? | At least **two** maintainers per project | Must | IdPy-wide | All Active | Health check | RTM §7 rule 2; Rel |
| D2 | Who owns the PyPI packages? | The **IdPy PyPI organization**, not individuals; publishing via trusted publishing from GitHub Actions | Must | IdPy-wide | All Active | Health check | Rel; Board Sep; 14 Oct |
| D3 | How often does a project release? | At least once a quarter when there are unreleased changes; security fixes as soon as ready | Should | Per project, with an IdPy-wide minimum | All Active | Dashboard | RTM §5; Rel; 13 Oct |
| D4 | Which versioning scheme? | Semantic versioning; no breaking changes in a patch release | Should | IdPy-wide | Libraries | Review | Rel; RTM B3 (djangosaml2#412) |
| D5 | Which Python versions are supported? | Follow CPython's end-of-life dates; say so in the README | Should | IdPy-wide | All Active | Review | RTM B3 |
| D6 | Does every release follow the shared checklist? | Yes: the release checklist in the Release Process | Must | IdPy-wide | All Active | Release checklist | Rel |
| D7 | What happens to packages that are retired? | Deprecate, don't delete: a final release with a deprecation warning pointing to alternatives | Must | IdPy-wide | Superseded / Archived | Health check | 14 Oct |

### E. Code health and tooling

| # | Question | Starting position | How strongly | Who decides | Applies to | Checked by | From |
|---|---|---|---|---|---|---|---|
| E1 | Do tests run on every pull request? | Yes, in CI (GitHub Actions) | Must | Baseline | All Active | CI | Gov README goals; RTM A3 |
| E2 | Does every merge need a review? | Yes: one maintainer approval; risky changes (crypto, XML signatures, protocol) also reviewed by the project architect or a second maintainer | Must | Baseline | All Active | Branch protection | RTM §6; Contrib |
| E3 | A common tooling baseline? | Adopt the shared baseline (for example `pyproject.toml`, pytest, a linter) gradually; no whole-codebase reformatting | Should | IdPy-wide | All Active | CI | 30 Sep; 13 Oct; RTM §12 |
| E4 | Branch protection on the main branch? | Yes: no direct pushes; changes go through pull requests | Should | IdPy-wide | All Active | GitHub settings | Gap §2 |
| E5 | Security scorecards (for example OpenSSF Scorecard)? | Optional, and free for open-source projects | May | Per project | All Active | Automated | RTM §6 |

### F. Contributions and community

| # | Question | Starting position | How strongly | Who decides | Applies to | Checked by | From |
|---|---|---|---|---|---|---|---|
| F1 | Does a project follow the shared Contribution Guidelines? | Yes, with project-specific additions where needed | Must | IdPy-wide | All Active | Health check | Contrib; Gap §2 |
| F2 | Where are decisions recorded? | On GitHub (issues, PRs, discussions); Slack for real time only | Must | IdPy-wide | All | Trust | 15 Sep, 29 Sep |
| F3 | How is fork work handled? | Following the Fork Integration Approach, crediting the original authors | Should | IdPy-wide | All Active | Trust | Fork Integration; RTM B1 |
| F4 | Do projects help newcomers find a way in? | Label newcomer-friendly issues; follow the contributor ladder | Should | Baseline | All Active | Trust | Gap §4; RTM §10 |
| F5 | Are contributors credited? | Yes, in release notes | Should | Baseline | All Active | Release checklist | RTM §10 |

### G. Documentation

| # | Question | Starting position | How strongly | Who decides | Applies to | Checked by | From |
|---|---|---|---|---|---|---|---|
| G1 | What documentation does a project keep up? | Whatever the Documentation Policy requires (front matter, changelog, docs updated with changes). This policy just points to it | Must | IdPy-wide (Documentation Policy) | All Active | As in that policy | Doc; Gap §8 |

### H. Project status and lifecycle

| # | Question | Starting position | How strongly | Who decides | Applies to | Checked by | From |
|---|---|---|---|---|---|---|---|
| H1 | Does every project show its status? | Yes: Active, Inactive, Superseded or Archived, in the README and on idpy.org | Must | IdPy-wide | All | Health check | Roles; Gap §1, §10 |
| H2 | What makes a project Active? | It meets every **Must** in this policy | Must | IdPy-wide | All | Health check | 25 Nov |
| H3 | Do superseded projects point to their replacement? | Yes, with migration guidance | Must | Baseline | Superseded | Health check | Gap §1, §10 |
| H4 | Who decides to archive a project, or bring one back? | The maintainer group recommends; the Board decides under the statutes | Must | IdPy-wide | All | — | RTM §8 (DRACC 0025) |

### I. Assets and access

| # | Question | Starting position | How strongly | Who decides | Applies to | Checked by | From |
|---|---|---|---|---|---|---|---|
| I1 | Who holds admin and publishing rights (GitHub, PyPI, Read the Docs, Docker Hub)? | At least two current maintainers per project, plus the IdPy-wide admins; no departed individuals | Must | IdPy-wide | All | Health check | Asset Custody Plan; Board Motion D; Alessandro 25 Nov |
| I2 | Is that recorded somewhere? | Yes: one inventory of who holds what, kept by the maintainer group | Must | IdPy-wide | All | Health check | Gap §6; Alessandro 25 Nov |

---

## 4. How the policy is checked, and what happens when a project falls short

Starting positions to discuss:

- **A health check by the maintainer group** every six months, against the Musts. It uses the dashboard and a short checklist, and its results are published on idpy.org.
- **Falling short is a signal, not a penalty.**
  - A project that misses a Must gets a **notice period** (✍️ _for example, 3 months_) to fix it, or to find help.
  - If it can't, it's listed as **Inactive** until it can. Inactive projects still get the security minimum (C1, C2, C7).
- **During the recovery period**, the clock for the Musts starts when the policy is adopted, not before. Projects that already fall short aren't Inactive on day one.

## 5. Questions to test contested items

- **Capacity:** can two volunteer maintainers keep this up within their committed time?
- **Trust:** would a user notice if we didn't do it?
- **Checking:** how would we know whether a project is doing it? If we can't tell, it isn't a Must.
- **Fairness:** does it ask the same of large and small projects? Should it apply only to libraries or only to services?
- **Concentration:** does it quietly make one person responsible for every project?
- **Fallback:** would "Should now, Must after the recovery period" settle it?

## 6. Suggested session plan

| Session | Date | Goal | Output |
|---|---|---|---|
| 1 | 9 Dec | Agree the vocabulary and principles (sections 1–2); quick pass through A, C and H, the rows that decide what "Active" means | Rows marked agreed / adjusted / discuss |
| — | 14 Dec Board | Optional: share the principles and direction for information. No approval needed yet | — |
| 2 | January (date ✍️) | Quick pass through B, D, E, F, I; deep dive on "discuss" rows; section 4 | Full grid filled in |
| 3 | January / February | Consent round on the draft policy ("can you live with it?") | Recommendation to the maintainer group, then the Board |

**Decision method:** consent, not unanimity, as in the Documentation workstream.

## 7. What the final policy looks like

A one-page document, *IdentityPython Project Maintenance Policy*, with:
- **Every IdentityPython project must…**
- **IdentityPython projects should…**
- **Projects may…**
- **What IdentityPython provides every project:** shared roles and tools
- **How it's checked**

A starting version is in *2026-11 DRAFT IdPy Project Maintenance Policy - Initial Draft*.

_Drafted with help from Claude from the workstream artifacts and meeting notes listed in the From column. Starting positions and targets are proposals for the group to react to; the timings in particular come from the Recovery Team Model and the draft incident process, and are for the maintainers to confirm against the time they can commit._
