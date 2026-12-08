IdPy Worksteam: GOVERNANCE & FORK REVIEW
====================================
_2026 November 25_

# Agenda
* Welcome to the combined Governance & Fork Review workstream
* Review updates from Board meeting & other workstreams
* Review Actions from past meetings
    * From the [14 Oct Governance meeting](../Workstream-Governance/2026-10-14_Governance_Agenda-Notes.md)
        - [ ] **Matthew** - write up his CI and release automation approach as a proposal for the group to consider (GitHub Actions for tests, linting and releases; trusted publishing to PyPI)
        - [ ] **Ivan** - transfer IdPy packages that aren't yet in the IdPy PyPI organization (e.g., cookie-samesite-compat, md-sign), and update their metadata
        - [ ] **Maintainers** - for inactive or archived packages, publish a release with a deprecation warning pointing to alternatives, rather than deleting them from PyPI
        - [ ] **Elliott** - share more about the CISA threat intelligence tool with Matthew when the API is available
        - [ ] **Laura** - sort out and share Elliott's statute notes with the appropriate group
        - [ ] **Laura** - (carried over) simplify the processes as they are currently stated and bring back to this group
        - [ ] **Laura** - website cleanup (e.g., identify archived/obsolete repositories)
    * From the [13 Oct Fork Review meeting](../Workstream-Fork%20Review/2026-10-13_ForkReview_Agenda-Notes.md)
        - [ ] **Matthew** - review Alessandro's map and make suggestions on additional information to include (e.g., sketch a revised layered diagram for the website)
        - [ ] **Matthew** - propose a baseline for tooling (for discussion at the next call)
        - [ ] **Matthew** - catalog what tooling and versions the existing repos are using
        - [ ] **Matthew** - publish review materials on a public GitHub Pages site and link to it from the relevant repository
        - [X] **Alessandro** - share his analysis results and drafts in the Meetings repo _(now in [Artifacts](../Artifacts))_
        - [ ] **Laura** - propose what to do for TIIME conference (BoF - add to event?)
        - [ ] **Laura** - create a new team in the IdentityPython org for workstream members and give them access to the Meetings repo
        - [ ] **Matthew / Alessandro** - (carried over) reach out to past contributors and known contacts about their pending work and interest in participating
        - [ ] **Matthew / Laura** - (carried over) prototype a GitHub Project board on the IdentityPython organization
        - [ ] **Laura** - (carried over) pull together a list of people who have been involved in past commits and engage them
* Alessandro's analyses: clarifying questions
    * [Gap Analysis Against Open Source Best Practices](../Artifacts/IdentityPython_Gap_Analysis_Against_Open_Source_Best_Practices.md)
    * [Project Map by Protocol and Type](../Artifacts/IdentityPython_Project_Map_By_Protocol_and_Type.md)
    * [Organizational TOWS Analysis](../Artifacts/IdentityPython_Organizational_TOWS_Analysis%20-%20GPT-5.4.md)
* Initial thoughts on the draft policies and processes
    * Policies: [Contribution Guidelines](https://docs.google.com/document/d/1UKQUJxGpt5t_zRlI1GZb_A2c2hZ9NdecJc0B-7NsJlA/edit?usp=drive_link) and [Roles and Maintainer Model](https://docs.google.com/document/d/1Yqsrzqa-1PRybCcFxHbx6FlnxLeAGHen_ddQBWMyW5s/edit?usp=drive_link)
    * Processes: [Release Process](https://docs.google.com/document/d/1Luv89uvxAWHjvNjapOc-dSE2ki3ZczviG7HK5nLmO6Y/edit?usp=drive_link) and [Fork Integration Approach](https://docs.google.com/document/d/1mD6xxdcYQkzWYpEGqLvucxoW3MtKv8JVQM0hZj5kHK0/edit?usp=drive_link)
* Commitments: who will contribute to each draft?
* Determine the tasks we'll accomplish for the next meeting.

# Attendees

**IN ATTENDANCE**:

**REGRETS**:

**ASYNC ACTIVITY**:

**INVITED**: _Alessandro Distaso, Elliott Elrod, Hannah Sebuliba, Ivan Kanakarakis, Rahmah Nanyonga, Derrick Ssemanda, Matthew Economou, Robin Blair, Vlad Mencl, Federico Bond, Michael Jones, Johan Lundberg, Laura Paglione_

---

# Notes
**Updates**

* This was the first meeting of the combined Governance & Fork Review workstream.
* **Board meeting on 14 Dec:** an opportunity for the Board to approve policies the workstreams have ready. That's not a reason to rush; there will be other opportunities, as the Board meets about every three months.
* **Community town hall:** planned for January rather than December, to avoid the holidays. That's about six months after the June town hall. Laura is preparing a community update with the Board Chair, Christopher Whalen, who was appointed at the September Board meeting. The website doesn't list the Board Chair yet.
* **Artifacts page:** Laura walked through the [Artifacts](../Artifacts) page, which catalogs everything the workstreams have produced, with a status for each item and the current asks for each workstream.
    * Rahmah has submitted a contribution through a pull request, which Laura will merge.
    * Alessandro has updated one of his documents, replacing suggestions about specific people and organizations with general profiles of who could take on each role. He will submit it through a pull request.

The group chose to work on the [Roles and Maintainer Model](https://docs.google.com/document/d/1Yqsrzqa-1PRybCcFxHbx6FlnxLeAGHen_ddQBWMyW5s/edit?usp=drive_link) draft during this meeting, since it is the most likely to be ready for the Board. Derrick suggested the [Contribution Guidelines](https://docs.google.com/document/d/1UKQUJxGpt5t_zRlI1GZb_A2c2hZ9NdecJc0B-7NsJlA/edit?usp=drive_link) as an alternative.

**Roles and Maintainer Model: the roles**

* The "project maintainer" definition says "technical lead for one project," but one person may lead several projects. The wording should change.
* Derrick asked whether a DevOps role is needed. For most projects, the project maintainers would cover this, so no new role was added.
* Rahmah asked whether project maintainers are responsible for documentation. Laura offered an analogy:
    * the **maintainer group** looks after the house: its upkeep, and the rules every room must follow
    * each **project** is a room, and its **project maintainers** decide how the room is run, within the house rules
* Alessandro shared a proposal based on common open source practice. It isn't meant to rename existing roles, but to describe what each role covers:
    * **Roles:**
        * technical lead (overall direction)
        * core maintainers
        * security and dependency lead
        * release and infrastructure engineer (CI/CD pipelines, packaging, supply chain security)
        * community and communications coordinator
        * documentation and onboarding
    * **A responsibility matrix** showing, for each activity (for example, issue triage, merging risky changes, security fixes), who does the work, who is accountable, who is consulted, and who is informed.
    * Some roles, such as tech lead, security lead, release engineering and coordination, could be shared across IdentityPython. Maintainers would be per project.
* Reactions:
    * The roles are useful, but resources are limited. Lead maintainers will probably cover several roles, and one person will often wear several hats.
    * Laura was concerned about centralizing many roles in one person across all projects. That would become a full-time job needing funding, and many people are interested in only one project.

**Can we use the same structure as the Documentation Policy?**

* Laura suggested structuring roles like the [Documentation Policy](https://docs.google.com/document/d/1AgS15-xktdid1GWwDlCmMzbjMmJsenLG40RHX4CBdAs/edit?tab=t.74mzcwef7yj8):
    * **Must, Should, May:** how strongly each item is required
    * **Who decides:** IdPy-wide, baseline (IdPy sets the requirement and each project decides how to meet it), or per project
    * a project that doesn't meet the requirements wouldn't be considered an active IdentityPython project
* Context: none of the 18 active repositories has formally named maintainers today. Without clear roles, the expectation falls on the few people already doing the work.
* Alessandro agreed, and suggested making clear which items apply to all of IdentityPython and which each project can decide for itself.
* Security was raised as a likely candidate for central accountability. For example, one person makes sure every active project applies a security fix, even if they don't make the fix themselves.

**What next?**

Each person shared their thoughts on next steps:

* **Derrick:** contributors are volunteers, not employees, so assigning roles is tricky. Roles can be proposed now and filled over time; only the main roles (Board, maintainers) need filling right away. Documentation is also on his list.
* **Rahmah:** the point of this work is to rebuild users' trust. How will we tell users that IdentityPython is back on track and what's in the pipeline? And how will people's work in forks get into the main branches so others can use it?
* **Elliott:** finish defining the roles as discussed, and get the document ready for the Board.
* **Alessandro:**
    * An inventory of the organization is needed: who holds each role, who maintains each project, and who controls assets such as PyPI package registrations. This is hard to work out from GitHub today.
    * Communication channels are spread across Google, SUNET mailing lists and Slack, and should be simplified.
    * Most important: ask the Board to get member organizations to commit time to the project.

**Next meeting:** 9 Dec.
  

# Key Actions
- [ ] **Laura** - revise the Roles and Maintainer Model using the Must / Should / May and "who decides" structure, incorporating Alessandro's roles and responsibility matrix, with a view to the 14 Dec Board meeting
- [ ] **All** - add comments and suggestions directly in the [Roles and Maintainer Model](https://docs.google.com/document/d/1Yqsrzqa-1PRybCcFxHbx6FlnxLeAGHen_ddQBWMyW5s/edit?usp=drive_link)
- [ ] **Alessandro** - share his role descriptions and responsibility matrix, and submit his updated document through a pull request
- [ ] **Laura** - merge Rahmah's pull request into the Meetings repo
- [ ] **Laura** - finalize the community update (including the January town hall) with the Board Chair
- [ ] **Derrick** - review and comment on the [Documentation Policy](https://docs.google.com/document/d/1AgS15-xktdid1GWwDlCmMzbjMmJsenLG40RHX4CBdAs/edit?tab=t.74mzcwef7yj8)

