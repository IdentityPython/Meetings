IdPy Worksteam: DOCUMENTATION
====================================
_2026 December 02_

# Agenda
* Review updates from Board meeting & other workstreams
* Review Actions from past meeting
    - [X] **Laura** - reach out to Matthew about his documentation tooling proposal
    - [ ] **All** - look for any theming/branding documentation that may exist
    - [X] **Laura** - clean up the Documentation Policy and share it with the broader community (Slack general channel) for feedback
    - [ ] **Laura** - bring the Documentation Policy to the Board (December 14)
    - [X] **Laura** - prepare the [Templates document](../Artifacts/2026-11%20DRAFT%20IdPy%20Documentation%20Templates.md) for collaboration and our next review
* [IdPy Documentation Policy](https://docs.google.com/document/d/1AgS15-xktdid1GWwDlCmMzbjMmJsenLG40RHX4CBdAs/edit?tab=t.74mzcwef7yj8): remaining items
    - Feedback from the broader community
    - C1 - Documentation tooling _(Matthew's tooling proposal)_
    - C3 - Theme and branding
    - Shared resources not yet discussed: glossary, shared theme, CI workflow, docs portal
* Review the [Documentation Templates](https://docs.google.com/document/d/1ELdoa-lBxhRR3pt2cEVwUrWHpKYj6ddQ2xtW-a0ltxw/edit?usp=sharing), starting with the front-matter pages every project must have (overview, getting started, security & versions, release notes)
* Determine the tasks we'll accomplish for the next meeting.

# Attendees

**IN ATTENDANCE**: Matthew, Ramah, Elliott, Hannah, Derrick, Laura

**REGRETS**:

**ASYNC ACTIVITY**:

**INVITED**: _Laura Paglione, Shayna Atkinson, Hannah Sebuliba, Nanyonga Rahmah, Ivan Kanakarakis, Derrick Ssemanda, Matthew Economou, Elliott Elrod, Vlad Mencl, Shannon Roddy_

---

# Notes

**[IdPy Documentation Policy](https://docs.google.com/document/d/1AgS15-xktdid1GWwDlCmMzbjMmJsenLG40RHX4CBdAs/edit?tab=t.74mzcwef7yj8)**

* The group reviewed items that were note closed out at the last meeting
* **C1 - Documentation tooling**
  * Matthew argued that the shared toolchain (Sphinx with autodoc2) should be an IdPy-wide **must**, not a recommendation:
      * **Brand identity:** a consistent look across projects builds recognition, the way Shibboleth is recognized in the SAML world.
      * **Less time on technical trivia:** projects don't each have to solve the same build and publishing problems.
      * **Less dependence on individuals:** if every project builds its docs the same way, anyone in the community can help maintain them.
      * Pair the requirement with drop-in templates that make the toolchain easy to adopt.
  * Laura noted that a **must** leaves no room for exceptions, and asked whether a strong recommendation, made easy to adopt, would be enough.
  * Laura also asked how the toolchain relates to **C3 - theme and branding**. Matthew sees the theme and toolchain as working together, as one way of packaging and publishing docs. Branding may extend beyond documentation produced by tooling, for example, presentations.
  * **Not decided.** Tooling will come back to a future meeting, with Matthew's proposal written up in more detail.

**[Documentation Templates](https://docs.google.com/document/d/1ELdoa-lBxhRR3pt2cEVwUrWHpKYj6ddQ2xtW-a0ltxw/edit?usp=sharing)**

* Templates are guidance on how to meet the policy; the policy itself says what is required.
* Open questions from the document:
    * **Front matter (T1–T4):** Rahmah felt these are a reasonable minimum, similar to the pytest documentation.
    * **Who writes the design and architecture pages (T7)?** Rahmah suggested the maintainers, since they know the most.
    * **Security documentation:** Derrick suggested that projects inherit it from the organization.
* Contribution guidance is covered by the IdPy-wide [Contribution Guidelines](https://docs.google.com/document/d/1UKQUJxGpt5t_zRlI1GZb_A2c2hZ9NdecJc0B-7NsJlA/edit?usp=drive_link) from the Governance & Fork Review workstream, rather than by each project.
* The group briefly reviewed templates T1-T3. The overall sense was that the templates aren't yet hitting the mark, so rather than going through them item by item, members will comment on their own. General notes include:
  * There may be different preferred formats for this information (to be detailed for a future meeting)
  * instructions and formats described in the template document produced inferior results when tried with SATOSA and an LLM prompt. Hannah will share her experiment to allow for iteration.
  * How-to guides can change often, and are useful for small or advanced extensions to a setup.

**Workstream schedule**

* The workstreams were set up to run until December. Since substantial work remains, the group agreed to **continue for another three months** (about six more meetings), then review.
* **30 Dec meeting cancelled** for the holidays. The next meeting is **16 Dec**.
* A community town hall is planned for January. The IdPy Board meets on 14 Dec, including elections.

# Key Actions 
_(complete inventory, including past assignments)_

**PRIORITY for next meeting**

- [ ] **Matthew** - write up a documentation tooling proposal _(first raised 21 Oct)_
- [ ] **All** - comment on the [Documentation Templates](https://docs.google.com/document/d/1ELdoa-lBxhRR3pt2cEVwUrWHpKYj6ddQ2xtW-a0ltxw/edit?usp=sharing)
- [ ] **All** - add documentation examples you find useful to the [Documentation Examples](../Artifacts/2026-11%20DRAFT%20IdPy%20Documentation%20Examples.md)

**OTHER ACTIONS**

- [ ] **All** - add any remaining comments to the [Documentation Policy](https://docs.google.com/document/d/1AgS15-xktdid1GWwDlCmMzbjMmJsenLG40RHX4CBdAs/edit?tab=t.74mzcwef7yj8)
- [ ] **Hannah** - add her SATOSA getting started example (generated from the template) to the Artifacts folder
- [ ] **Laura** - schedule the workstream meetings for the next three months

**Carried forward from earlier meetings**

_Reviewed 16 Dec: the theming/branding item was reassigned to Laura; the rest were closed. They had no progress, and the workstream is focusing on the policies, practices and guidelines for IdentityPython._

- [ ] **Laura** - look for any IdentityPython theming/branding documentation that may exist _(from 18 Nov; reassigned from All on 16 Dec)_

**Closed**

- [X] **Hannah** - try the Markdown approach on pysaml2 `client.py` _(from 23 Sep; done, [GitHub Pages experiment](https://sebulibah.github.io/pysaml2/))_
- [X] **Laura** - try the reStructuredText / Sphinx approach on the same file _(from 23 Sep; done, [Read the Docs experiment](https://rtd-docs-example.readthedocs.io/en/latest/))_
- [X] **Laura** - share example documentation templates _(from 21 Oct; done, [Documentation Templates](https://docs.google.com/document/d/1ELdoa-lBxhRR3pt2cEVwUrWHpKYj6ddQ2xtW-a0ltxw/edit?usp=sharing))_
- [X] **Laura** - share examples of projects with high-quality documentation _(from 21 Oct; done, [Documentation Examples](../Artifacts/2026-11%20DRAFT%20IdPy%20Documentation%20Examples.md))_
- [X] **All** - look at PR and issue templates and summarize how projects handle documentation; **Laura** to create a place to capture this _(from 4 Nov; covered by the [GitHub Repository Review](../Artifacts/2026-11%20IdPy%20GitHub%20Repository%20Review.md))_
- [X] **Anyone not on the call** - review the discussion guide _(from 4 Nov; superseded by the [Documentation Policy](https://docs.google.com/document/d/1AgS15-xktdid1GWwDlCmMzbjMmJsenLG40RHX4CBdAs/edit?tab=t.74mzcwef7yj8))_
- [X] **Laura** - send the discussion guide to Matthew for his input _(from 4 Nov; done, Matthew gave input on 2 Dec)_
- [X] **Laura** - bring the Documentation Policy to the Board (14 Dec) _(from 18 Nov)_ (On board agenda with other policy review.)
- [X] **All** - check the [Documentation Inventory](../Artifacts/2026-11%20DRAFT%20IdPy%20Documentation%20Inventory.md) for the projects you know: how existing documentation fits the guidelines, including markup format. The first pass (AI-assisted) is done; it still needs checking by people who know each project _(from 4 Nov)_ _(closed 16 Dec)_
- [X] **Shannon** - try a revised prompt that incorporates the Diátaxis structure and the agreed requirements _(from 21 Oct)_ _(closed 16 Dec)_
- [X] **Matthew** - test open-weight models against proprietary models for generating technical documentation _(from 21 Oct)_ _(closed 16 Dec)_
- [X] **All** - start an improved SATOSA getting-started guide as the first documentation example _(from 7 Oct; Hannah's 2 Dec experiment is a starting point)_ _(closed 16 Dec)_
- [X] **All** - consider which projects to prioritize for documentation _(from 7 Oct)_ -- **SUGGESTION**: leave these decisions to the project maintainers as they are identified per proejct. _(closed 16 Dec)_
