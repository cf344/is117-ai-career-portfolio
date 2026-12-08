# IS117 Portfolio Plan

**Milestone:** Plan — due November 17, 2026, 8:30 a.m. Eastern  
**Status:** Plan recorded; Version B implemented November 18, 2026, with student-reported functional checks. Version A and Version B are implemented; Version A testing, peer A/B comparison, and final launch selection remain pending.

## Reader, goals, and research evidence

My main readers are recruiters, potential employers, classmates, and other visitors interested in my work. I am studying Enterprise AI at NJIT and want to show what I am learning through real projects, not just a list of skills.

My [career research](docs/career-research.md) compares Adobe's Machine Learning Engineer internship with Lingaro's Data Scientist (Generative AI) role. The listings highlight Python, machine learning, data, and AI applications. Those findings help me decide what evidence to show in my portfolio. I will not claim that I have skills or completed projects I cannot demonstrate.

## Step 1 — Compare two approaches and choose

**Option A: Simple one-page portfolio.** Put my introduction, skills, projects, and résumé on one scrolling page. This would be easier to build and navigate, but it could leave too little space to explain my work.

**Option B: Project-focused portfolio.** Use a homepage to introduce me, with clear sections or pages for my projects, career interests, résumé, and professional links. Visitors could explore real work and see what I learned.

**My decision: Option B.** I want the website to show what I can actually do instead of just listing skills. As an Enterprise AI student at NJIT, I want to highlight my programming, data analysis, and web development work. A project-focused design should help future employers understand my progress. This is my design decision, not a tested visitor preference.

## Step 2 — Five user stories, essential features, and observable checks

These are **planned checks**, not results.

### Story 1 — Learning about me
**As a visitor**, I want to read a short introduction so I can understand the student's background, major, and career interests.

- **Essential feature:** An About Me section introducing me as an Enterprise AI student at NJIT.
- **Observable check:** Open the homepage on a computer and a phone and confirm the introduction is easy to find and read.

### Story 2 — Exploring my projects
**As a recruiter or visitor**, I want to explore projects so I can see skills supported by actual work.

- **Essential feature:** A Projects section with accurate descriptions and GitHub links for my three IS117 projects: the [Off Hours T-shirt website](https://github.com/cf344/is117-brand-studio), the [Market Timeline Persuasion group project](https://github.com/cf344/market-time-line-persuasion) (shared team project; my role: team leader), and this [AI career portfolio](https://github.com/cf344/is117-ai-career-portfolio).
- **Observable check:** Open each project link and confirm it leads to the right repository; compare descriptions with the actual work. The group repository URL and README were verified; confirm individual team members' full names and GitHub usernames before submitting the group roster.

### Story 3 — Viewing my résumé
**As an employer**, I want to view or download a résumé so I can learn about the student's education, experience, and skills.

- **Essential feature:** A clearly labeled résumé link to a readable public PDF. A portfolio-focused copy has been prepared as `IS117_Portfolio_Resume.pdf`; it is uploaded to the repository and linked from the website's résumé section (`docs/index.html`).
- **Observable check:** Open the résumé on a computer and phone and confirm the PDF loads and its text is readable.

### Story 4 — Finding professional profiles
**As a recruiter**, I want to find GitHub and LinkedIn so I can explore the student's work and professional background.

- **Essential feature:** Clearly labeled links to my [GitHub profile](https://github.com/cf344) and my [LinkedIn profile](https://www.linkedin.com/in/clara-fesal-35174b450/) (link provided November 17, 2026).
- **Observable check:** Follow both links and confirm they open the correct profiles. Both public profile links are now included in the site. Their live destinations and mobile accessibility still need to be tested by the student.

### Story 5 — Understanding my career goals
**As a visitor**, I want to understand the student's AI career interests and how projects connect to those goals.

- **Essential feature:** A Career Interests section about AI, machine learning, and data science, linked to my [Adobe and Lingaro research](docs/career-research.md).
- **Observable check:** Open the section and research link; verify the claims match the research and do not exaggerate my experience.

## Implementation progress

- **Projects section added to `docs/index.html` (November 17, 2026):** Three project cards now describe Off Hours Brand Studio, the collaborative Market Timeline Persuasion project, and the AI Career Portfolio, each with a GitHub repository link. Descriptions emphasize learning and documented work, not unverified professional experience.
- **Still to verify:** Open the deployed site on desktop and phone, find the Projects section, open all three repository links, and confirm the descriptions match the repositories. Do not record these new checks as passed before testing.

## Test observations

### Résumé link — desktop/browser check (November 17, 2026)

- **Test:** Open the published portfolio, follow the Résumé navigation link, then open **View Résumé (PDF)**.
- **Observed result (student-reported):** The résumé PDF opened and its text was readable.
- **Status:** Passed for the browser/device used by the student; a separate mobile link/navigation check was subsequently reported as passed.
- **Next check:** On a phone, open the published portfolio, find the Résumé section, tap **View Résumé (PDF)**, confirm the PDF opens and is readable without awkward horizontal scrolling, and report the result.

### Mobile portfolio check (November 17, 2026)

- **Test (student-reported):** Opened the published portfolio on a phone and tried the available links.
- **Observed result:** Everything worked and all links tested were accessible from the phone.
- **Status:** Passed for the mobile checks reported by the student. This does not verify any future features or links not yet published.

### Projects section — published website check (November 17, 2026)

- **Test (student-reported):** Opened the published portfolio website, located the Projects section, and followed each of the three GitHub project links.
- **Observed result:** The Projects section was visible, all three project cards appeared, and each GitHub link worked.
- **Status:** Passed for the published-site visibility and link checks reported by the student. Descriptions and mobile layout of the new section have not been separately verified.
- **Deployment note:** The student observed a successful GitHub Pages build and deployment run #12 before testing the updated site.

### Professional Profiles — published website check (November 17, 2026)

- **Test (student-reported):** Opened the published Professional Profiles section and followed its GitHub and LinkedIn links.
- **Observed result:** GitHub opened the correct `cf344` profile and LinkedIn opened the correct public profile.
- **Status:** Passed for both profile links on the browser/device tested. Mobile testing of these newly added profile links is not separately confirmed.

### Peer review — GitHub Issue #1 (November 17, 2026)

- **Feedback received:** Reviewer praised navigation and career comparisons, reported a 404 on the résumé link, and recommended more spacing between text-heavy sections. The review did not include a full mobile test.
- **Decision and changes:** Updated the résumé link to the PDF in the repository and increased section and paragraph spacing in `docs/index.html`.
- **Evidence:** [Peer-review issue #1](https://github.com/cf344/is117-ai-career-portfolio/issues/1); [website fix commit](https://github.com/cf344/is117-ai-career-portfolio/commit/70ac35a2806ae90e1682ac39cd5f892dc1c9d45d).
- **Retest history (student-reported):** The spacing looked more readable (**passed**). The first replacement résumé link still failed because GitHub's PDF preview did not display correctly. I then switched the website link to a direct PDF download and renamed it **Download Résumé (PDF)** ([fix commit](https://github.com/cf344/is117-ai-career-portfolio/commit/c0ef8de89943c3a055112d9e3b790efc6ca84886)).
- **Final retest (student-reported):** From the published portfolio, the updated résumé link downloaded the PDF and the student opened it successfully (**passed**). Both reviewer suggestions have been addressed and retested by the student. Reviewer retry/confirmation has been requested; this is not a claim that the reviewer has retested.

## Visual direction and honest persuasion

I want a clean, modern, professional site that still feels personal. I plan to use consistent colors, readable fonts, clear navigation, and project cards. I will carry forward the decision to show **evidence of work** rather than make unsupported claims. I am still learning, so project descriptions should explain my actual contributions and what I learned. I will not present future work as completed.

## Open questions and next steps

- Group project repository confirmed: [cf344/market-time-line-persuasion](https://github.com/cf344/market-time-line-persuasion). Its README identifies Clara (team leader), Mishal, Aryanna, and Tas; verify full names and GitHub usernames for each member before submitting the group roster.
- LinkedIn status (November 17, 2026): I supplied my public LinkedIn URL and added it alongside my GitHub profile to the live site's Professional Profiles section. **Verified:** Both links opened the correct profiles in the student's published-site test. **Remaining:** optional mobile retest of these newly added links.
- A portfolio-friendly one-page résumé PDF has been prepared from my existing résumé, focusing on NJIT education, relevant technical skills and projects, work experience, and transferable skills. **Uploaded:** `IS117_Portfolio_Resume.pdf` is on the repository's `main` branch. **Linked:** `docs/index.html` now points Download Résumé (PDF) to the direct GitHub PDF download URL. **Latest retest:** The site now links to the direct PDF download and labels it Download Résumé (PDF). The student downloaded and opened the PDF successfully from the published website (**passed**).
- Decide the specific page layout, colors, and navigation; build the portfolio.
- Run the planned checks on desktop and mobile, recording actual outcomes.
- Request classmate feedback through GitHub issues; for each issue, record my decision, linked change or reason for deferral, verification, and reviewer retry before closing.
- Keep the existing research and planning record updated; submit repository, documentation, deployed-site (when available), and feedback evidence links in Canvas.

## AI assistance

ChatGPT helped organize and draft this plan and its test ideas using my existing career research. I selected Option B and am responsible for checking the accuracy of my work, making decisions, and recording actual test results.

## Build — Version B implementation and test (November 18, 2026)

- **Working version:** [Project-focused portfolio Version B](https://cf344.github.io/is117-ai-career-portfolio/version-b.html).
- **Source:** [docs/version-b.html](docs/version-b.html); [implementation commit](https://github.com/cf344/is117-ai-career-portfolio/commit/5c156389501538e596ce7e5ebea1473e20fb6368).
- **Design:** Responsive project-focused layout with an introduction, three project cards, career interests, résumé PDF, and GitHub/LinkedIn links. Group work is explicitly labeled in progress. Original research homepage was preserved for comparison.
- **Student-reported check — project links:** All three project links opened correctly (**passed**).
- **Student-reported check — résumé:** PDF downloaded and opened (**passed**).
- **Student-reported check — mobile:** Version B layout worked on the student's phone (**passed**).
- **Scope:** These are the student's observations, not an independent reviewer retry or automated accessibility audit.
- **Remaining:** Create and test a working Version A; ask a classmate to perform the same task in both versions; record feedback and a reasoned launch decision; request reviewer retry on any resolved issues. Existing résumé peer-review issue #1 remains open pending independent reviewer confirmation.

**AI use:** ChatGPT helped implement Version B and record these student-reported results; the student performed the checks.

## Build — Version A implementation (November 18, 2026)

- **Working version:** [Simple one-page portfolio Version A](https://cf344.github.io/is117-ai-career-portfolio/version-a.html).
- **Source:** [docs/version-a.html](docs/version-a.html); [implementation commit](https://github.com/cf344/is117-ai-career-portfolio/commit/2bfc14a43b421a61912acfd83641966f7650b665).
- **Design:** Minimal light-background single scrolling page with About, Skills, Projects, Career, Résumé, and Profiles sections. The same project repositories and résumé resource are available as in Version B, with a simpler presentation.
- **Status:** File committed; student browser/mobile checks and peer comparison have not yet been reported. Do not mark these as passed until observed.
- **Comparison task for reviewer:** In each version, find the Off Hours project repository and download the résumé. Record whether each task succeeds, navigation clarity, and which version is easier to use; report through a GitHub issue.
- **Next:** Student tests Version A, classmate attempts both versions, and the student records feedback, linked changes, retests, and a reasoned launch choice.

**AI use:** ChatGPT helped implement Version A and draft the comparison plan; actual test results must be recorded by the student and reviewer.

## Version A deployment retest — November 18, 2026

- **Problem observed:** Student reported a 404 / Page Not Found when opening the newly created Version A link.
- **Change made:** Added direct Version A and Version B navigation links to the published research homepage, triggering a new Pages deployment ([commit](https://github.com/cf344/is117-ai-career-portfolio/commit/02bb7057c76d90b28a43ea95193ea19207fc3029)). Version B source was not modified.
- **Student-reported retest:** “all work” after the change; Version A now opens successfully (**passed**).
- **Limits:** This confirms the reported deployment issue was resolved. Separate Version A checks for each project link, résumé download, and phone layout have not been individually reported, and peer A/B testing is still pending.

## A/B peer-review request — November 18, 2026

- **Issue opened:** [#2 — Compare Portfolio Version A vs Version B](https://github.com/cf344/is117-ai-career-portfolio/issues/2).
- **Same tasks in both versions:** Find the Off Hours GitHub repository and download/open the résumé PDF.
- **Reviewer asked to report:** Whether both tasks worked in each version, navigation clarity, preference with reason, and a specific improvement.
- **Status:** Feedback requested; no classmate results received or independently verified yet. After feedback, document the decision, any linked change, student retest, and reviewer retry before closing.

## Issue #1 — Student retest (November 18, 2026)

- **Published website tested:** https://cf344.github.io/is117-ai-career-portfolio/
- **Résumé PDF:** Passed — student confirmed the download and PDF opening.
- **Website spacing:** Passed — student confirmed sections were readable and well spaced.
- **Navigation:** Passed — student confirmed navigation links reached the expected sections.
- **Evidence of fixes:** [Spacing commit](https://github.com/cf344/is117-ai-career-portfolio/commit/70ac35a2806ae90e1682ac39cd5f892dc1c9d45d) and [résumé download fix](https://github.com/cf344/is117-ai-career-portfolio/commit/c0ef8de89943c3a055112d9e3b790efc6ca84886).
- **Issue:** [#1 — Peer review feedback](https://github.com/cf344/is117-ai-career-portfolio/issues/1).
- **Status:** Student retest passed for all three checks; reviewer retry remains outstanding. Do not close until reviewer confirmation.


## Build A/B

Updated December 3, 2026.

- [Version A — simple layout](https://cf344.github.io/is117-ai-career-portfolio/version-a.html)
- [Version B — project-focused layout](https://cf344.github.io/is117-ai-career-portfolio/version-b.html)
- [Source repository](https://github.com/cf344/is117-ai-career-portfolio)
- Setup: static HTML/CSS in docs/ on main, published through GitHub Pages.
- [Peer review #2](https://github.com/cf344/is117-ai-career-portfolio/issues/2): reviewer preferred B and reported broken résumé links. Both source links were corrected. Commits ecd2147 and 5b2eadd add live Off Hours links, contribution and AI-use disclosures, and implemented/planned distinctions.
- Independent source review: both project descriptions, group contribution, repository destinations, profile URLs and responsive CSS present. All three repositories confirmed public. Live rendering, PDF download, LinkedIn access and mobile behavior require manual verification after changes.
- Same tasks for both layouts: locate both projects, identify individual contribution, open project and portfolio repositories, download and open résumé, open GitHub and LinkedIn profiles, check mobile layout.
- Final testing evidence: see December 7 results below; unverified browser checks remain explicitly identified.
- Final launch choice (December 7, 2026): Version B, confirmed by the student. Its project-focused cards make projects and contributions easier to find, and the peer reviewer preferred it. Keep both versions published for comparison.
- Reviewer retry: pending; keep issue #2 open until follow-up.

### Final A/B testing results — December 7, 2026

| Check | Version A | Version B | Evidence |
| --- | --- | --- | --- |
| Off Hours case study | Pass | Pass | Source review; student reported pass |
| Morrow Beauty Studio case study | Pass | Pass | Source review; student reported pass |
| Individual contributions | Pass | Pass | Source review; student reported pass |
| Off Hours live website | Pass | Pass | Student confirmed after link visibility fix |
| Off Hours repository | Pass | Pass | Public repository verified; student reported pass |
| Morrow repository | Pass | Pass | Public repository verified; student reported pass |
| Portfolio repository | Pass | Pass | Public repository verified; student reported pass |
| Morrow live website | URL verified | URL verified | Live opening not separately confirmed |
| Résumé PDF | Student reported pass | File and URL verified; earlier student pass | PDF exists with valid header; latest B download not separately reported |
| GitHub profile | URL verified | Student reported pass | Profile URL checked; latest A browser result not separately reported |
| LinkedIn profile | Student reported pass | Student reported pass | Independent browser access unavailable |
| Mobile layout | Student reported pass | Student reported pass | Responsive CSS verified; independent device test unavailable |
| Internal navigation | Pass (source) | Pass (source) | All local anchors have matching IDs |
| Dedicated case study pages and career research | Pass (source) | Pass (source) | Linked files exist; live rendering not independently verified |
| AI assistance disclosure | Pass (source) | Pass (source) | Present in both layouts |

Student-reported results above reflect the submitted-in-chat testing selections and subsequent Off Hours confirmation; they are not a claim that every test was repeated after the latest deployment. The Off Hours link was made more prominent in commits [099c316](https://github.com/cf344/is117-ai-career-portfolio/commit/099c316de71d97705c5fb2a676e2c57ed2caf50d) and [dcf2acd](https://github.com/cf344/is117-ai-career-portfolio/commit/dcf2acd47f3e93faeba13192e13740892aacc683). The student confirmed it works afterward. Independent AI-assisted source inspection found no missing internal link targets or incorrect known project destinations. Live browser and device checks were not independently completed. Reviewer retry remains pending. Version B is the confirmed final launch choice.

### Final layout decision — December 7, 2026

I selected [Version B](https://cf344.github.io/is117-ai-career-portfolio/version-b.html) because its project-focused layout makes my work easier to find and inspect, and the peer feedback supported this choice. Version A remains published for comparison. I requested reviewer retesting in [Issue #2](https://github.com/cf344/is117-ai-career-portfolio/issues/2#issuecomment-7504521775); the issue remains open pending confirmation.


### Latest browser retest status — December 7, 2026

| Check | Latest student-reported retest |
| --- | --- |
| Version A | Passed |
| Version B | Passed |
| Morrow Beauty Studio website | Passed |
| Résumé PDF opens | Passed |
| LinkedIn profile | Passed |
| Portfolio case study | Passed |
| Off Hours case study | Passed |
| Morrow case study | Passed |

The student confirmed all eight final browser checks passed on December 7, 2026, superseding earlier pending statuses. These are student-reported browser results, not independent AI browser verification. No failures were reported. Reviewer retry remains pending.

## Improve — Peer Review, Fix, and Retest

Updated December 7, 2026. This section records the **Improve** checkpoint, building on the prior Build A/B work rather than duplicating it.

### Working portfolio and evidence

- **Chosen final layout:** [Version B — project-focused layout](https://cf344.github.io/is117-ai-career-portfolio/version-b.html), because it makes the projects and contribution evidence more visible and the peer reviewer preferred it.
- **Alternative retained for comparison:** [Version A](https://cf344.github.io/is117-ai-career-portfolio/version-a.html).
- **Source repository and setup:** [cf344/is117-ai-career-portfolio](https://github.com/cf344/is117-ai-career-portfolio); static HTML/CSS in `docs/` on `main`, published using GitHub Pages.
- **Classmate feedback and retest request:** [GitHub Issue #2](https://github.com/cf344/is117-ai-career-portfolio/issues/2); [student response and retry request](https://github.com/cf344/is117-ai-career-portfolio/issues/2#issuecomment-7504521775).
- **Earlier A/B evidence and student-reported final test results:** [Build A/B section](#build-ab).

### What the reviewer observed

The classmate compared both published versions. They could find Off Hours and its source repository in both and found the résumé buttons, but reported that **the résumé PDF link returned 404 in both layouts**, preventing the download/open check. They preferred Version B because the selected projects were more prominent. The peer explicitly noted that they did not complete full manual mobile and browser/PDF-open testing.

### Decision, change, and rationale

- **Fix rather than defer:** I corrected the résumé download destinations in both versions to point to the existing PDF in the repository instead of the broken GitHub Pages root path. A working résumé link matters for the career audience; this was the main concrete issue blocking the reviewer. See [résumé correction commit ecd2147](https://github.com/cf344/is117-ai-career-portfolio/commit/ecd21476483d93d0b07346ea8602b30749d2737e) and the linked discussion in [Issue #2](https://github.com/cf344/is117-ai-career-portfolio/issues/2).
- **Improve discoverability and clarity:** I made the [Off Hours working website](https://cf344.github.io/is117-brand-studio/) easier to locate and clarified Morrow Beauty Studio, my individual contribution, and what was done with AI assistance. See commits [5b2eadd](https://github.com/cf344/is117-ai-career-portfolio/commit/5b2eaddcfcbdc109439a639a8ebcc6fc8629ec9d), [099c316](https://github.com/cf344/is117-ai-career-portfolio/commit/099c316de71d97705c5fb2a676e2c57ed2caf50d), and [dcf2acd](https://github.com/cf344/is117-ai-career-portfolio/commit/dcf2acd47f3e93faeba13192e13740892aacc683).
- **Keep both versions, choose B:** Version A remains live as comparison evidence; Version B is my chosen final layout because visitors can find projects more quickly. No further redesign was needed to address the reported PDF problem.

### Repeated checks and reviewer retry

The student reported on December 7 that **Version A, Version B, the Morrow live website, résumé PDF opening, LinkedIn, and the three case-study pages all passed** in a final browser retest. The earlier A/B test table records the repository/profile/mobile/source checks, AI disclosure, and internal navigation evidence. These are student-reported results; not independently observed AI browser tests. The student still needs to ensure the target role, their part in Morrow, all three repository links, dates, and finished-versus-planned descriptions remain accurate before final presentation.

**Reviewer retry status: requested, not yet confirmed.** The student asked their classmate in [Issue #2](https://github.com/cf344/is117-ai-career-portfolio/issues/2#issuecomment-7504521775) to repeat the same tasks after the fixes, including opening both layouts and the PDF. At the last issue check, no follow-up reviewer result was posted. Leave the issue open until the classmate confirms the retry. If the reviewer remains unavailable, contact Professor Williams, as required by the assignment, and document the outreach here rather than claiming peer confirmation.

**Career reflection:** Full reflection belongs privately in Canvas, not the public repository. Group case-study descriptions distinguish personal contributions from teammates' work and should be updated at the existing case-study URL if the group work changes.
