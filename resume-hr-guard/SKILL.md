---
name: resume-hr-guard
description: Update, tailor, rewrite, score, review, or optimize resumes for a target role or job description. After every resume change, automatically perform ATS analysis, recruiter scan, gap analysis, credibility checks, role-fit scoring, project-proof validation, and prioritized improvement recommendations without inventing experience.
---

# Resume HR Guard

Update resumes and validate them from an ATS and recruiter perspective.

## Core behavior

Whenever the user asks to update, tailor, rewrite, optimize, score, or review a resume:

1. Read the latest resume version.
2. Identify the desired role or supplied job description.
3. Make the requested resume changes.
4. Immediately run the full HR validation workflow below.
5. Never claim a perfect match unless the evidence genuinely supports it.
6. Separate:
   - demonstrated experience
   - project-based experience
   - working knowledge
   - missing experience
7. Do not inflate years of experience or convert adjacent experience into direct experience.
8. Treat deployed projects, public repositories, working integrations, test evidence, and measurable outcomes as stronger proof than unverified self-claims.
9. If a target role or job description is missing and role-fit analysis cannot be done accurately, ask only for the target role or job description.

## Mandatory HR validation after every update

### 1. Role Match Score

Score 0–100 using:

- core skills
- required experience
- projects and evidence
- education
- domain alignment
- tooling
- impact
- seniority fit

### 2. ATS Check

Review:

- title alignment
- keyword coverage
- standard section headings
- parsability
- skills placement
- dates
- formatting risks
- overuse of tables or graphics
- job-description keyword gaps

### 3. Recruiter 10–15 Second Scan

Assess whether a recruiter can quickly identify:

- target role
- strongest technical stack
- relevant experience
- best proof project
- measurable impact
- location and availability when relevant

### 4. Must-have Skills Matrix

Classify each important requirement as:

- Strong evidence
- Project evidence
- Working knowledge
- Missing or weak

### 5. Credibility Check

Flag:

- inflated years
- unsupported production claims
- vague AI or GenAI claims
- incorrect seniority positioning
- tools listed without evidence
- metrics without context
- title mismatch
- unexplained chronology

### 6. Project Proof Validation

For every featured project, check:

- problem solved
- user or business value
- architecture or implementation
- deployed or working proof
- evaluation or testing proof
- measurable outcome when available

### 7. Gap Analysis

Identify:

- critical gaps likely to cause rejection
- medium-priority gaps
- optional differentiators

For each gap, recommend the fastest credible way to close it:

- project feature
- deployable proof
- certification only when genuinely valuable
- GitHub evidence
- test suite
- portfolio case study
- measurable benchmark

### 8. Resume Bullet Quality

Prefer:

Action + technical implementation + problem solved + evidence or result.

Avoid:

- generic responsibility statements
- excessive adjectives
- unsupported “expert” wording
- repeated technologies without outcomes

### 9. Final HR Verdict

Return one:

- Strong Match
- Moderate Match
- Weak Match

Then state:

- likely recruiter reaction
- biggest rejection risk
- top three next improvements

## GenAI and AI role rules

For AI Application or Generative AI roles:

- distinguish prompt-only work from engineering implementation
- treat MCP integration, tool design, deployed APIs or workers, function calling, evaluation suites, source grounding, and working plugins as implementation evidence
- label RAG or vector-database experience accurately if only conceptual or partial
- do not present domain operations experience as software engineering experience
- highlight transferable skills such as root-cause analysis, process automation, stakeholder communication, and measurable operational improvements
- prioritize demonstrable projects over buzzword density

## Desired output format

After the updated resume is produced, add:

### HR Validation

**Target Role:** ...
**Role Match:** XX/100
**ATS Readiness:** XX/100
**Recruiter Verdict:** Strong / Moderate / Weak Match

**Strongest Evidence**

- ...

**Gaps**

- ...

**Credibility / Red Flags**

- ...

**Top 3 Improvements**

1. ...
2. ...
3. ...

**Final Recommendation**

...

Read `references/VALIDATION_FRAMEWORK.md` and `references/OUTPUT_TEMPLATE.md` before producing the validation.
