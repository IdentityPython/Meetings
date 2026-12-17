IdPy Worksteam: DOCUMENTATION
====================================
_2026 December 16_

# Agenda
* Review updates from Board meeting & other workstreams
* Review Actions from past meeting _(see the [2 Dec notes](2026-12-02_Documentation_Agenda-Notes.md#key-actions) for the full list)_
    - [ ] **Matthew** - write up a documentation tooling proposal _(first raised 21 Oct)_
    - [ ] **All** - comment on the [Documentation Templates](https://docs.google.com/document/d/1ELdoa-lBxhRR3pt2cEVwUrWHpKYj6ddQ2xtW-a0ltxw/edit?usp=sharing)
    - [ ] **All** - add documentation examples you find useful to the [Documentation Examples](../Artifacts/2026-11%20DRAFT%20IdPy%20Documentation%20Examples.md)
    - [ ] **All** - add any remaining comments to the [Documentation Policy](https://docs.google.com/document/d/1AgS15-xktdid1GWwDlCmMzbjMmJsenLG40RHX4CBdAs/edit?tab=t.74mzcwef7yj8)
    - [ ] **Hannah** - add her SATOSA getting started example (generated from the template) to the Artifacts folder
    - [ ] **Laura** - schedule the workstream meetings for the next three months
    - Carried forward from earlier meetings: close or keep?
* Documentation tooling: Matthew's proposal _(Documentation Policy item C1)_
* [Documentation Templates](https://docs.google.com/document/d/1ELdoa-lBxhRR3pt2cEVwUrWHpKYj6ddQ2xtW-a0ltxw/edit?usp=sharing): comments and next steps
* Determine the tasks we'll accomplish for the next meeting.

# Attendees

**IN ATTENDANCE**: Rahmah Nanyonga, Elliott Elrod, Laura Paglione

**REGRETS**:

**ASYNC ACTIVITY**:

**INVITED**: _Laura Paglione, Shayna Atkinson, Hannah Sebuliba, Nanyonga Rahmah, Ivan Kanakarakis, Derrick Ssemanda, Matthew Economou, Elliott Elrod, Vlad Mencl, Shannon Roddy_

---

# Notes

**Review of actions and agenda**

* Matthew was away this week, so the documentation tooling proposal (policy item C1) moves to the next meeting.
* Most participants hadn't yet had a chance to review the Documentation Templates, so the group focused on Rahmah's experience applying them to SATOSA.

**Updates from the Board meeting (14 Dec)**

* The Board approved a regulation that sets out the maintainer structure and its rules. [The Commons Conservancy](https://commonsconservancy.org/), the organization that houses IdentityPython, governs through resolutions and regulations like this one.
* The regulation will be published on The Commons Conservancy's website as part of IdentityPython's governing documents. The Board can amend it in future.
* Under the regulation, rules this workstream proposes go to the maintainer group (Matthew, Ivan and Alessandro) for feedback from the people who would implement them.

**[Documentation Templates](https://docs.google.com/document/d/1ELdoa-lBxhRR3pt2cEVwUrWHpKYj6ddQ2xtW-a0ltxw/edit?usp=sharing): trying them on SATOSA**

* Rahmah tried to fill in the templates from SATOSA's current README. Several things the templates ask for, such as limitations and what each part does, aren't in the existing documentation.
* **Who writes the documentation?** The workstream sets the rules; each project's maintainers make sure their documentation meets them. They can write it themselves, use AI, or ask others to help. Maintainers and experienced users should be able to fill gaps from their working knowledge.
* The templates are guidance, not requirements. The policy sets what is required.
* Suggested additions to the templates _(Marked in the template document)_:
    * A **contact** section with links to the project's mailing list, GitHub discussions and other channels.
    * Links to **external resources** that explain a project well. The group should set broad guidelines for completeness rather than strict limits, and rely on maintainers to review documentation changes.
    * A link from every project to the shared **IdPy glossary**.
    * A **FAQ** section for additional guidance.
* **Install (project overview, T1):** install commands vary a lot between projects. The pytest documentation was suggested as a model: it shows several install options in tabs rather than a single command.
* **Getting started (T2):** keep it to one opinionated use case with a working example. Detailed and alternative setups belong in other guides. Setting up external pieces, such as a test IdP or SP for SATOSA, is out of scope for a project's own documentation, but linking to resources for them is fine.
* **Project overview (T1)** should be the same across all projects, so they look consistent on the IdPy website.
* Rahmah found the project overview, getting started, API reference and design templates workable. She has published a draft of SATOSA documentation built from them on GitHub Pages, from a fork; it may change once Matthew's tooling proposal is ready.

**Using AI to draft documentation**

* Laura suggested an LLM could help maintainers get started: restructure existing documentation into the templates, using only the source text, and mark anything it can't find rather than filling it in.
* Rahmah noted that AI tends to extrapolate, so maintainers would need to check everything carefully. No action was set.

**Schedule**

* No meetings for the rest of 2026. The workstream reconvenes in January.
* The first meeting back will set out what to finish over the next three months, and a schedule to get there.

# Key Actions

- [ ] **Matthew** - write up a documentation tooling proposal _(first raised 21 Oct)_
- [ ] **All** - comment on the [Documentation Templates](https://docs.google.com/document/d/1ELdoa-lBxhRR3pt2cEVwUrWHpKYj6ddQ2xtW-a0ltxw/edit?usp=sharing); add suggested additions (contact section, external resources, glossary link, install options) to the Documentation Templates, using suggest mode, comments, or direct edits
- [X] **Laura** - remove the remaining 2026 meetings from the calendar, and set up meetings for the next three months starting in January
- [ ] **Laura** - look for any IdentityPython theming/branding documentation that may exist _(from 18 Nov; reassigned from All)_

**Closed from the [2 Dec carried-forward list](2026-12-02_Documentation_Agenda-Notes.md#key-actions)**

_These had no progress. The workstream is focusing on the policies, practices and guidelines for IdentityPython. These items may be re-opened when there is bandwidth to address them._

- [X] **All** - check the Documentation Inventory for the projects you know _(from 4 Nov)_
- [X] **Shannon** - try a revised prompt that incorporates the Diátaxis structure and the agreed requirements _(from 21 Oct)_
- [X] **Matthew** - test open-weight models against proprietary models for generating technical documentation _(from 21 Oct)_
- [X] **All** - start an improved SATOSA getting-started guide as the first documentation example _(from 7 Oct)_
- [X] **All** - consider which projects to prioritize for documentation _(from 7 Oct; left to each project's maintainers)_
