# IdentityPython Project Maintenance Policy

_Initial draft for the Governance & Fork Review workstream · coordinated by Laura Paglione · 25 Nov 2026_

**Status:** Draft recommendation. Once the workstream agrees on it, it goes to the maintainer group for consent, and to the Board if it needs to become a formal regulation.

**What this is.** What every IdentityPython project must, should or may do to stay healthy and earn users' trust: who looks after it, how quickly it responds, how it handles security and dependencies, how it releases, and how it shows users its status.

**Who is responsible**
- **Each project's two named maintainers** make sure their project meets this policy.
- **The maintainer group** sets the shared rules, provides the shared tools and roles, and checks how projects are doing.

In the terms used on 25 Nov: the maintainer group looks after the house and its rules; each project is a room, run by its maintainers within those rules.

**How to read the markers**
* ✅ Already agreed: by the Board, or at a workstream meeting (date given)
* 💬 Starting position from the [discussion guide](2026-11%20DRAFT%20IdPy%20Project%20Maintenance%20Policy%20-%20Discussion%20Guide.md), not yet discussed
* ✍️ Open question to settle

---

## How this policy works

**Applies to:** every public, non-archived IdentityPython project. Some items apply only to libraries or only to services, which is noted where it applies. 💬

**How strongly** (the same vocabulary as the Documentation Policy; reuse agreed 25 Nov ✅)
* **Must:** required for a project to be listed as **Active**.
* **Should:** the default. A project can do otherwise if it gives a reason.
* **May:** a good practice; the project chooses.

**Who decides the details** ✅ _(25 Nov)_
* **IdPy-wide:** one answer for all projects, kept in one place.
* **Baseline:** IdPy sets the requirement; each project decides how to meet it.
* **Per project:** each project decides.

**Principles** 💬
1. **Rebuild trust through action.** Visible responsiveness counts for more than any document.
2. **No single key-holder.** At least two people can review, merge and release each project, and project assets belong to IdPy.
3. **House rules, own rooms.** What users depend on everywhere is set IdPy-wide; everything else is left to the project.
4. **Fit committed time.** When capacity falls short, a project is listed as Inactive rather than over-promising.
5. **Shared roles help projects; they don't absorb them.** No one person becomes responsible for all the work.
6. **Automate what we require, and decide in the open, on GitHub.**
7. **Revisit in six months.**

---

## Every IdentityPython project must…

| # | Requirement | Who decides | Checked by | |
|---|---|---|---|---|
| A1 | Have at least **two named maintainers** who can review, merge and release | IdPy-wide | Health check | 💬 |
| A2 | **List its maintainers** in its README and on idpy.org | IdPy-wide | Health check | 💬 |
| A6 | Tell the maintainer group when a maintainer **steps back**. A maintainer who doesn't respond for ✍️ _[period]_ is checked in on, then no longer counted | IdPy-wide | Health check | 💬 ✍️ |
| A7 | Add maintainers through the **maintainer group**, which reports changes to the Board | IdPy-wide | — | ✅ _(Board, Sep)_ |
| B1 | **Acknowledge new issues and pull requests within 7 days** (a first response, not a full review) | Baseline | Dashboard | 💬 ✍️ |
| C1 | Take vulnerability reports through the **IdPy-wide process** (`incident-response@idpy.org`, GitHub private vulnerability reporting, a shared `SECURITY.md`) | IdPy-wide | GitHub settings | ✅ _(2021 plan)_ 💬 _(GitHub reporting, shared file)_ |
| C2 | **Acknowledge security reports within 3 business days** | IdPy-wide | Triage tracker | 💬 |
| C4 | Switch on **automated dependency updates** (Dependabot or Renovate) | IdPy-wide tool | GitHub settings | 💬 |
| C6 | State **which versions get security fixes** | Baseline | Release checklist | 💬 |
| D1 | Have at least **two people able to release** | IdPy-wide | Health check | 💬 |
| D2 | Publish under the **IdPy PyPI organization**, using trusted publishing from GitHub Actions | IdPy-wide | Health check | ✅ _(account custody, Board Sep, in principle)_ 💬 _(trusted publishing)_ |
| D6 | Follow the shared **release checklist** in the [Release Process](2026-11%20DRAFT%20IdPy%20Release%20Process.md) | IdPy-wide | Release checklist | 💬 |
| D7 | **Deprecate, don't delete:** retiring a package means a final release with a deprecation warning pointing to alternatives | IdPy-wide | Health check | ✅ _(14 Oct)_ |
| E1 | **Run tests on every pull request** in CI | Baseline | CI | 💬 |
| E2 | **Review every merge:** one maintainer approval; risky changes (crypto, XML signatures, protocol) also reviewed by the project architect or a second maintainer | Baseline | Branch protection | 💬 ✍️ |
| F1 | Follow the shared [Contribution Guidelines](2026-11%20DRAFT%20IdPy%20Contribution%20Guidelines.md) | IdPy-wide | Health check | 💬 |
| F2 | **Record decisions on GitHub**; Slack is for real-time conversation | IdPy-wide | — | ✅ _(15 Sep)_ |
| G1 | Meet the [Documentation Policy](2026-11%20DRAFT%20IdPy%20Documentation%20Policy%20-%20Discussion%20Guide.md) | IdPy-wide | As in that policy | 💬 |
| H1 | **Show its status** (Active, Inactive, Superseded or Archived) in the README and on idpy.org | IdPy-wide | Health check | 💬 |
| I1 | Make sure **admin and publishing rights** (GitHub, PyPI, Read the Docs, Docker Hub) are held by at least two current maintainers, plus the IdPy-wide admins, and by no one who has left | IdPy-wide | Health check | ✅ _(Board Motion D, in principle)_ 💬 _(the details)_ |

> ✍️ **Response times.** The 7-day, 3-business-day and 30-day figures come from the [Recovery Team Model](IdentityPython_Recovery_Team_Model_2026-11-12_final.md) (§9) and the draft incident handling process. The maintainers need to confirm they can meet them with the time they have committed.

## IdentityPython projects should…

| # | Recommendation | Who decides | |
|---|---|---|---|
| A3 | Make sure no one is one of the two maintainers on **every** project | IdPy-wide | 💬 |
| A4 | Include **someone who runs the project in production** | Baseline | 💬 |
| A5 | Back maintainers with **named time commitments** from their organizations, requested by the Board | IdPy-wide (Board) | 💬 |
| B2 | **Decide every pull request within 90 days:** merged, declined with a reason, or sent back | Baseline | 💬 |
| B3 | Keep a **triage rota** between the maintainers, so someone is always watching | Per project | 💬 |
| B5 | Send **support questions** to the channel set by the [Communications Strategy](2026-11%20DRAFT%20IdPy%20Communications%20Strategy.md); label bugs and questions | IdPy-wide channels, project labels | 💬 |
| B6 | Send a short **health report** to the maintainer group, generated from GitHub where possible | IdPy-wide format | 💬 |
| C3 | **Release a fix for a known dependency vulnerability within 30 days** _(proposed to become a Must after the recovery period)_ | Baseline | 💬 ✍️ |
| D3 | **Release at least once a quarter** when there are unreleased changes; security fixes as soon as ready | Per project, with an IdPy-wide minimum | 💬 |
| D4 | Use **semantic versioning**: no breaking changes in a patch release | IdPy-wide | 💬 |
| D5 | Support Python versions in line with **CPython's end-of-life dates**, and say so | IdPy-wide | 💬 |
| E3 | Move gradually to the **common tooling baseline**, with no whole-codebase reformatting | IdPy-wide | 💬 ✍️ |
| E4 | **Protect the main branch:** changes go through pull requests | IdPy-wide | 💬 |
| F3 | Bring **fork work** upstream following the [Fork Integration Approach](2026-11%20DRAFT%20IdPy%20Fork%20Integration%20Approach.md), crediting the authors | IdPy-wide | 💬 |
| F4 | **Label newcomer-friendly issues** and follow the contributor ladder | Baseline | 💬 |
| F5 | **Credit contributors** in release notes | Baseline | 💬 |

> ✍️ **E3:** depends on Matthew's tooling baseline proposal (action from 13 Oct).

## Projects may…

| # | Option | Who decides | |
|---|---|---|---|
| E5 | Run **security scorecards** (for example OpenSSF Scorecard; free for open-source projects) | Per project | 💬 |

## During the recovery period (one-off)

| # | Action | Applies to | |
|---|---|---|---|
| B4 | **Decide every pull request older than 2 years**, crediting the authors | pysaml2 and SATOSA first | 💬 |

---

## Project status

| Status | Meaning | |
|---|---|---|
| **Active** (H2) | Meets every **Must** in this policy | 💬 |
| **Inactive** | Doesn't meet every Must, for example fewer than two maintainers. Still gets the security minimum (C1, C2, C7). Volunteers welcome | 💬 |
| **Superseded** | Replaced by another project; the README links to it, with migration guidance (H3) | 💬 |
| **Archived** | Read-only. Deprecated, not deleted (D7) | ✅ _(14 Oct)_ |

**C7, the security minimum for Inactive projects:** security reports are still acknowledged and triaged by the maintainer group, and fixes are best effort. 💬 ✍️

**H4:** the maintainer group recommends archiving a project, or bringing one back; the Board decides under the statutes. 💬

---

## What IdentityPython provides every project

The maintainer group keeps these in one place, so every project benefits. 💬

**Shared roles** (IdPy-wide; can be shared between people, and one person may hold more than one, which was a concern raised on 25 Nov):

| Role | What it does for projects | Today |
|---|---|---|
| **Project architect** | Advises on changes that affect other projects; reviews risky changes | Ivan Kanakarakis _(transitional)_ ✅ _(Board, Sep)_ |
| **Incident manager / security and dependency lead** (C5) | Makes sure every project acknowledges and applies security fixes. Doesn't have to write them | Maintainer group _(transitional)_ ✅ _(Board, Sep)_ |
| **Release and infrastructure** | Shared CI and release workflows, the PyPI organization, trusted publishing | ✍️ |
| **Coordinator** | Status page, health check follow-up, communication | Laura Paglione ✅ _(Board, Sep)_ |

**Shared tools and files:**
* `SECURITY.md`, contribution guidelines, and PR and issue templates in an org-level `.github` repository, so every repo inherits one copy
* A shared CI and release workflow (GitHub Actions, trusted publishing to the IdPy PyPI organization)
* The security triage tracker, and GitHub private vulnerability reporting
* A health dashboard generated from GitHub
* The status page and maintainer list on idpy.org
* An inventory of who holds which admin and publishing rights (I2), kept by the maintainer group

---

## How it's checked

* **Every six months**, the maintainer group runs a health check against the Musts and publishes the results on idpy.org. 💬
* A project that misses a Must gets a **notice period** (✍️ _for example, 3 months_) to fix it or find help. If it can't, it's listed as **Inactive** until it can. 💬
* **During the recovery period**, the clock starts when this policy is adopted. Projects that fall short today aren't Inactive on day one. 💬

---

## Still to settle

- [ ] All 💬 rows (planned: A, C and H on 9 Dec; the rest in January)
- [ ] Response times (B1, B2, C2, C3) against the time maintainers have committed
- [ ] The inactivity period for maintainers (A6) and the notice period for projects
- [ ] What Inactive projects still get (C7)
- [ ] Who takes the release and infrastructure role
- [ ] How this relates to the Roles and Maintainer Model: this policy could become its "what maintainers commit to" section, or stay separate
- [ ] When the policy takes effect, and when it is first reviewed

**Next steps:** discuss on 9 Dec → optionally share the principles with the Board on 14 Dec, for information → complete the grid in January → consent round → recommendation to the maintainer group, then the Board.

_Based on the [discussion guide](2026-11%20DRAFT%20IdPy%20Project%20Maintenance%20Policy%20-%20Discussion%20Guide.md), the [25 Nov meeting notes](../Workstream-Governance%20and%20Fork%20Review/2026-11-25_GovernanceForkReview_Agenda-Notes.md), the [Recovery Team Model](IdentityPython_Recovery_Team_Model_2026-11-12_final.md), Alessandro's [Gap Analysis](IdentityPython_Gap_Analysis_Against_Open_Source_Best_Practices.md), and the draft Roles, Release, Contribution and Fork Integration documents. Drafted with help from Claude._
