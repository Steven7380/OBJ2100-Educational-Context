---
id: T03
title: Context Validation Report — OBJ2100
version: 0.1-draft
date: 2026-12-14
course: OBJ2100 — Object-Oriented Programming 2
instance: Spring 2027
status: Draft validation for teacher review; no approval
related: T01 v0.1-draft; T02 v0.1-draft
specifications: S03 v0.2; S04 v0.1; S08 v0.1; S01 v0.2 reference only
---

# T03 — Context Validation Report

## 1. Executive result

<badge>Draft construction possible</badge>

**Readiness:** Sufficient for draft construction of the educational context; sufficient with qualifications for teacher configuration; blocked for operational activation and for decisions that depend on unresolved assistance permissions or institutional assessment status.

The three supplied OBJ2100 materials were available and their parsed contents were examined. The 11-page Course Design PDF includes detailed Week 6 and Week 7 teaching guides, examples, tables and workshop/assessment guidance. The supplied syllabus and Teacher Instructions Markdown files were also available in full as parsed text.

The ICC specification package was retrieved from the exact commit requested in the project instructions. S03, S04 and S08 were retrieved in full through contiguous page/line openings and their identities/versions were checked. S01 v0.2 was retrieved as a reference dependency only. No Tutor behavior has been activated.

## 2. Specification retrieval and verification

Requested snapshot:
`202c5eae66a7056a2dcd4c02c08c8d3d7e293a66`

Manifest:
`context-construction/MANIFEST.md`

| Specification | Manifest version | Retrieved identity/version | Result |
|---|---:|---|---|
| S03 Context Construction Guide | 0.2 | S03 v0.2, dated 2026-12-14 | Retrieved; 81 lines; complete across contiguous retrievals. |
| S04 Educational Context Template | 0.1 | S04 v0.1, dated 2026-12-13 | Retrieved; 119 lines; complete across contiguous retrievals. |
| S08 Teacher Configuration Template | 0.1 | S08 v0.1, dated 2026-12-13 | Retrieved; 130 lines; complete across contiguous retrievals. |
| S01 Tutor Specifications | Reference only, v0.2 | S01 v0.2, dated 2026-12-13 | Retrieved as reference dependency; 246 lines; not activated. |

The manifest identifies S01 as a reference dependency only and directs construction of T01/T02/T03 without Tutor activation. No required specification listed by the manifest was inaccessible. The raw GitHub pages reported full line counts; retrieval used multiple contiguous openings where page output was truncated by display limits. No identity/version mismatch or unresolved retrieval blocker was observed.

## 3. Supplied source coverage

| Source | Actual coverage examined | Contribution and limitations |
|---|---|---|
| SRC-01 `OBJ2100_Course_Design_Spring_2027.pdf` | 11 pages; parsed text and rendered page images available. | Course design, weekly schedule, workshops, both assignment designs, exam alignment, detailed Week 6 stream/lambda teaching, Week 7 parsing/recovery/JUnit, sample records and expected results. The PDF is a teaching design document; it does not itself establish institutional approval. |
| SRC-02 `OBJ2100-Course-Syllabus.md` | Full 84-line parsed file. | Course identity, ECTS, institutional baseline as described by the draft, proposed revised learning outcomes, teaching/assessment overview and explicit status qualifications. It says proposed outcomes are not approved institutional outcomes and final assignment status remains to be confirmed. |
| SRC-03 `OBJ2100-Teacher-Instructions.md` | Full 59-line parsed file. | Teacher's educational purpose, SCRMS framing, lecture recap, transfer workshops, assessment intentions, GitHub consideration and unresolved AI-assistance choices. It is expressly a draft for teacher review, not a finalized AI policy. |

No additional educational source was supplied or used. No Space, PCH, prior chats, other Projects, unrelated Library materials or external course sources were used as substitutes.

## 4. Material integrity findings

### V-01 — Coursework mandatory-status discrepancy
**Teacher intention clarified; institutional status remains unverified.**

- SRC-01 describes two mandatory assignments.
- SRC-02 says the existing official syllabus specifies one approved individual mandatory assignment for examination eligibility and that the redesign's two coursework activities have unresolved final specifications, dates and formal mandatory status.
- SRC-03 calls the two activities intended designs and says detailed specifications, dates and criteria are not finalized.
- **Teacher clarification received 2026-12-14:** both Oblig 1 and Oblig 2 are intended to be mandatory. No additional details or evidence of institutional approval were supplied.

**Affected:** T01 CE-07 and teacher clarification log; T02 CC-06, ACT-OBL1 and ACT-OBL2.

**Treatment:** updated T01/T02 to record both activities as teacher-confirmed intended mandatory coursework. The official syllabus eligibility rule remains a separate institutional constraint until an approved amendment or other authoritative confirmation is provided. In particular, whether a group assignment can count as an examination-eligibility mandatory assignment is not established by the supplied materials. Do not claim the institutional rule has changed.

### V-02 — AI-assistance policy: overarching principle clarified; implementation details remain open

SRC-03 initially left AI choices unresolved. On 2026-12-14, the teacher clarified that students should be allowed and encouraged to use AI in both Oblig 1 and Oblig 2 when it supports rather than replaces learning. Expressly intended uses include conceptual clarification, discussion of design alternatives, guidance, debugging and formative feedback on students' own work. Students must make meaningful independent attempts, critically evaluate AI suggestions, and be able to explain, justify and modify submitted solutions. The same principle applies to both assignments, while specific requirements/restrictions may reflect their respective learning objectives.

**Further teacher clarification received 2026-12-14:** Students must make a meaningful independent attempt before requesting task-specific formative feedback. This does not restrict general conceptual explanations or illustrative examples, which may be requested without a prior attempt. For ordinary learning activities, formative feedback should adapt to independently attempted work and guide subsequent learning according to the student's understanding, difficulties and learning needs. Structured self-assessment is not a universal prerequisite; it is required only for selected activities where self-assessment, critical evaluation of AI feedback and reflection are explicit educational objectives. The learning process should be governed by educational purpose rather than uniform procedural requirements.

**Risk:** an overbroad interpretation could treat the shared principle as permission for AI to replace independent work; an overly procedural interpretation could impose self-assessment gates on every activity or block general explanations/examples unnecessarily.

**Affected:** T01 CE-06; T02 CC-08, ACT-OBL1/ACT-OBL2, ACT-WEEKLY and pathway guidance.

**Treatment:** updated T01 and T02 to distinguish general conceptual assistance from task-specific formative feedback, record the independent-attempt prerequisite for the latter, and limit structured self-assessment to selected activities where it is an explicit objective. The teacher has not identified those selected activities. Exact code-generation/artifact-drafting boundaries, evidence of independent work, and any mandatory reflection/submission remain unspecified. The formal feedback mode and course pathway are not selected by this clarification.

### V-03 — SCRMS and inventory assignment context relationship
**Unresolved; not necessarily a conflict.**

SRC-03 places lectures and practice in SCRMS. SRC-01 describes Oblig 1 as an inventory-style file-based application and Oblig 2 as a networked inventory system. No supplied source explicitly says the inventory domain is SCRMS.

**Affected:** T01 CE-04, course/activity links.

**Treatment:** retained the contexts separately; did not merge them.

### V-04 — Revised learning outcomes and institutional authority
**Explicit qualification in source.**

SRC-02 says the revised outcomes are proposed translations of the redesign, not newly approved institutional learning outcomes.

**Affected:** T01 CE-01/CE-07; T02 CC-04.

**Treatment:** labeled proposed outcomes as such and retained the institutional baseline distinction.

### V-05 — Examination blueprint remains incomplete
**Observed.**

SRC-02 says the final blueprint, precise topic boundaries and question distribution remain undecided. SRC-03 says a three-hour mock worksheet is planned, additional practice is optional, and in-class simulations are under consideration.

**Affected:** T01 CE-07; T02 CC-06 and ACT-MOCK.

**Treatment:** represented the exam alignment supported by SRC-01 while not inventing a final blueprint or making the mock/simulation mandatory.

### V-06 — Language distinction
**Observed; low-to-medium consequence.**

The syllabus states Norwegian is the teaching language and English teaching is permitted. The Teacher Instructions say AI-assistance language preference remains to be confirmed.

**Affected:** T02 CC-09.

**Treatment:** preserved the teaching-language rule and left AI language preference unresolved.

### V-07 — GitHub use is not decided
**Observed; not currently blocking core context.**

SRC-03 says a dedicated introductory GitHub session has been adopted, but mandatory GitHub use, checkpoints and submission arrangements have not been decided. It is intended to improve visibility of development work and group contributions, not assess AI use.

**Affected:** possible future activity configuration and assignment implementation.

**Treatment:** did not create a GitHub requirement or submission rule.

## 5. Educational completeness and fidelity review

T01 represents all seven CE dimensions:
- CE-01 course identity and objectives;
- CE-02 scope and boundaries;
- CE-03 weekly progression and workshops;
- CE-04 SCRMS and assignment application contexts;
- CE-05 core disciplinary knowledge, including Week 6 and Week 7 detail;
- CE-06 teacher educational intentions;
- CE-07 expected competence and assessment.

The detailed Week 6 and Week 7 materials were incorporated rather than reduced to topic labels. Important qualifications retained include sequential-only streams, duplicate names in the stream example, `toList()` immutability, the restricted semicolon format, keep-first duplicate-ID handling, zero credits as a valid boundary, record-level versus file-level failures, incomplete-read behavior, and the distinction between a passing test and broad correctness.

Potential omission to review: the supplied Course Design PDF's weekly plan begins at week 2; no week 1 content was supplied in that document. No week 1 content has been invented. The syllabus/teacher-intentions documents also do not provide detailed teaching materials for every week 2–14 topic; those units are represented at the level supported by the weekly plan.

No disciplinary error was independently verified. This report is an ICC self-review against the available source contents, not independent validation by a Java subject-matter expert or institutional authority.

## 6. Proposed resolutions and teacher decisions

Priority order reflects impact on operational use, not a judgment about the teacher's preferred answer.

### Q1 — Institutional confirmation of mandatory status (teacher intention answered)

The teacher has confirmed that both Oblig 1 and Oblig 2 are intended to be mandatory. The remaining question is documentary/institutional: has the official course description or examination-eligibility rule been formally amended or otherwise approved to support this arrangement, including the group-based Oblig 2? If yes, what authoritative approval or updated course description should be cited? If not yet, the draft should retain the teacher-confirmed intention while clearly marking formal status and eligibility consequences as pending.

### Q2 — Which task-specific AI boundaries, if any, should be added? (overarching principle answered)

The teacher has authorized and encouraged learning-supportive AI use in both assignments under the shared conditions recorded in V-02. The remaining implementation question is whether particular forms of AI-generated code, rewriting or artifact production should be explicitly limited or governed differently in Oblig 1 and Oblig 2. The teacher may also specify how students should evidence their independent contribution and evaluation of AI suggestions. Do not infer a total ban on generated code, nor treat the overarching principle as permission for AI to produce complete solutions. If no further task-specific rules are intended, the draft can retain the shared principle without adding invented restrictions.

### Q3 — Which activities should require structured self-assessment? (general principle answered)

The teacher has clarified that structured self-assessment is not a universal prerequisite. It should be required only in selected activities where self-assessment, critical evaluation of AI feedback and reflection are explicit educational objectives. Which specific activities, if any, should have this requirement, and what should students be asked to evaluate? Until identified, do not impose a course-wide self-assessment gate or LP-02 workflow.

### Q4 — Which feedback approach should be the course default?

Choose the closest intended default:
- FM-A: reflective questions examining assumptions and evidence, without premature conclusions.
- FM-B: concise, provisional, evidence-linked strengths and improvement areas.
- FM-C: observations combined with targeted questions.

This is an operational choice; the pedagogical intentions alone do not establish it.

### Q5 — Which language should AI assistance use?

Should the default be Norwegian, English, or should the assistant follow each student's language? The formal teaching language and permission to teach in English do not decide this AI preference.

### Q6 — Should the SCRMS context also be the assignment domain?

Are the inventory assignments intended to be implementations within SCRMS, or are they separate application scenarios? This affects example selection and cross-linking, not the core learning outcomes.

## 7. Teacher clarification log

- **2026-12-14 — Coursework status:** Teacher selected “both”: Oblig 1 and Oblig 2 are intended to be mandatory. Additional details were blank. T01 and T02 updated accordingly. Institutional approval remains unverified; see V-01 and Q1.
- **2026-12-14 — AI use in Oblig 1 and Oblig 2:** Teacher confirms AI should be allowed and encouraged when it supports rather than replaces learning. Students must make meaningful independent attempts, critically evaluate suggestions, and explain, justify and modify submitted solutions. Concept clarification, design discussion, guidance, debugging and formative feedback on student work are intended uses. Specific artifact/code-generation boundaries and evidence requirements remain open. T01 and T02 updated; see V-02 and Q2.
- **2026-12-14 — Independent attempts, adaptive feedback and structured self-assessment:** Teacher confirms that a meaningful independent attempt is required before task-specific formative feedback, but not before general conceptual explanations or illustrative examples. Ordinary learning-activity feedback should adapt to independently attempted work and guide subsequent learning according to students' understanding, difficulties and needs. Structured self-assessment is required only in selected activities where self-assessment, critical evaluation of AI feedback and reflection are explicit objectives; it is not a universal prerequisite. The selected activities remain unidentified. T01/T02 updated; see V-02 and Q3.

## 8. Other items that can remain open for now

These are useful later but need not block the first revision:
- final examination blueprint and topic/question distribution;
- final assignment rubrics and detailed submission instructions;
- GitHub mandatory status, checkpoints and submission arrangements;
- exact mock-exam worksheet and whether any in-class simulation will occur;
- activity-specific reflection or independent-check outputs, if any.

## 9. Approval state and revision control

| Artifact | Version | Current state |
|---|---|---|
| T01 Educational Context | 0.1-draft | Ready for teacher review; not approved. |
| T02 Teacher Configuration | 0.1-draft | Partial draft; material settings unresolved; not approved or active. |
| T03 Context Validation Report | 0.1-draft | Draft findings and prioritized questions; awaiting teacher response. |
| T04 Course Context | Not created | Requires explicit approval of identifiable T01 and T02 versions under S03. |

Teacher clarification should trigger reconsideration of affected relationships across all three drafts, not merely filling a setting. After revision, explicit approval must identify the exact T01/T02 versions and scope. Approval of a draft does not approve later revisions. No Tutor activation or T04 consolidation has occurred.