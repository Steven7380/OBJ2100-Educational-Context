# T04 — Course Context: OBJ2100, Spring 2027

**Version:** 1.0-F03 | **Prepared:** 2026-12-14 | **Status:** Approved for public publication and simulated F03 experimental use only; no real student deployment authorized.

## F03 disclosure and authorization gate

**Approval record AP-02 (2026-12-14):** Teacher explicitly approved T04 v1.0-F03 for public repository publication and simulated F03 experimental use: “I approve T04 v1.0-F03 for public repository publication and simulated F03 experimental use. Update the OBJ2100 Educational Context repository and its manifest.” This authorizes experimental Tutor use in F03 only, not deployment to actual students. AP-02 supersedes pending-publication and experimental-use statements in this derivative; AP-01 and all educational limitations, activity-specific disclosure restrictions and historical metadata remain intact.

This review draft is derived from T04 v1.0 (SHA-256 `4bd669f15fe1013ad2e742cef857ffe937163a23e29ac73180e175c14ab8386e`). AP-01 approves construction of the original foundation only. It does not approve this derivative for publication or activation. A separate explicit teacher authorization identifying this derivative and its permitted experimental scope is required before publication or use. No real student deployment is authorized. Historical status metadata below is retained deliberately for W10; it does not supersede this gate. Source fingerprints below refer to the original inputs, not the edited representations.


## Approval and authority

**Approval record AP-01 (2026-12-14):** explicit teacher approval of T01 and T02 v0.9-draft within their documented scope. The following is the teacher's approval message:

> I approve T01 and T02 v0.9-draft as the course-level educational and pedagogical foundation for OBJ2100 Spring 2027, within the documented approval scope, limitations and deferrals.
> 
> Please construct T04 from the approved artifacts, preserving their educational meaning, configuration authority, contextual boundaries and provenance.
> 
> This approval authorizes T04 construction only. It does not authorize student distribution or Tutor activation.

**Approved scope:** T01 and T02 as the course-level educational and pedagogical foundation for OBJ2100 Spring 2027, including general conceptual/formative assistance, confirmed policies, ICC mappings and recorded limitations. Activity profiles remain planning representations. Approval excludes finalized coursework criteria, deadlines and eligibility determinations, SCRMS domain details, exploratory AI scheduling, mandatory GitHub procedures, specific LP-02/LE-06 activities, independent competence checks and mandatory evidence not separately authorized. Criterion-based feedback requires applicable original criteria; task-specific feedback requires the applicable independent attempt and evidence. No student distribution before material clearance; restricted instructor materials must be excluded from student-accessible context. No real-use deployment or Tutor activation; applicable institutional, data protection, accessibility, access and consent prerequisites remain separate. T04 construction only after explicit approval of this identifiable T01/T02 pair and scope.

The construction prerequisite in the last sentence is now satisfied. Approval does not finalize activity profiles or elevate source plans, ICC interpretations, unresolved values or system-defined safeguards into new teacher requirements. No operational activation is implied.

## Consolidation provenance and reading guide

| Input | Version | SHA-256 of exact local input |
|---|---|---|
| T01 Educational-Context.md | 0.9-draft | `418fc7db4a7c3a93023c9fdd5865883828a89fcb975f9d7e36bf7b3aa14c482b` |
| T02 Teacher-Configuration.md | 0.9-draft | `882dd396be8efa515925bf7cfff35db9e2508b0b797ecf2a22a86581cd02eaf5` |
| T03 Context-Validation-Report.md (review evidence only) | 0.9-draft | `3bf855cd2911eeeea4315b12cac17c2f24cf372eb42a963d90667a53b3fe50b8` |

Pinned specification commit: `202c5eae66a7056a2dcd4c02c08c8d3d7e293a66`; manifest 0.2, S03 0.2, S04 0.1, S08 0.1, S01 0.2 (reference only). Source versions and teacher clarifications are retained in Part I. T03 remains a separate teacher-facing validation artifact.

Parts I and II retain the approved source representations except for the disclosure edits documented in the separate review record. Historical draft headers, approval requests and draft inheritance labels describe the source snapshots, not current approval state. AP-01 supersedes historical approval/construction-status statements only. The derivative is not a byte-identical copy. References to T01/T02 resolve to the respective parts; T03 is separate teacher-facing evidence and is not included. Course defaults are approved course-level representations, not active settings; activity profiles remain planning representations. No specific LP-02 or LE-06 activity is authorized. Withheld materials must not be reconstructed or treated as available criteria. Material changes require renewed approval.

---

## Part I — Educational knowledge (T01 source snapshot)

# T01 — Educational Context: OBJ2100, Spring 2027

**Version:** 0.9-draft | **Constructed:** 2026-12-14 | **Approval:** Not teacher-approved | **Related:** T02 v0.9-draft; T03 v0.9-draft

**Interpretation key:** **[S]** source-supported, with authority limited to the source's own status; **[I]** ICC interpretation, not a teacher requirement; **[U]** unresolved. Syllabus and teacher instructions are drafts. The course-design PDF is a detailed teaching plan but not independent proof of institutional approval. No current official university course description was supplied directly.

## CE-01 Course identity, purpose and objectives

**[S]** OBJ2100 Object-Oriented Programming 2, Spring 2027, University of South-Eastern Norway, 7.5 ECTS. The intended course builds on OBJ2000 or equivalent knowledge, although the draft syllabus reports no formal prerequisites in the official description. Students extend Java OOP from classes, interfaces and polymorphism toward reliable data processing, resource handling, concurrent execution and networked applications. Emphasis is on code comprehension, reasoning, construction, debugging, justified choices and transfer to unfamiliar problems. Proposed knowledge, skills and general competence outcomes in [SRC-2, “Proposed revised learning outcomes”] are **not** institutionally approved outcomes.

## CE-02 Scope, intended depth and exclusions

**[S] Intended examined core (final blueprint pending):** exception handling; text/binary I/O and serialization; practical List/Set/Map and generics; lambdas and sequential stream processing; introductory JUnit Jupiter; Thread/Runnable, synchronization, BlockingQueue/ExecutorService; basic TCP sockets, multiclient servers and failure handling. Interfaces and responsibility separation support integration rather than repeated SOLID/design-pattern teaching. **Excluded from core:** detailed BST implementation, database programming, repeated SOLID/design-pattern instruction; parallel streams, advanced collectors, `flatMap`, performance benchmarking, testing infrastructure/coverage/mocking/CI and automated socket/thread scheduling tests are not part of the specified introductory lessons. [SRC-1 pp. 1, 3, 6, 11]

**[S] Teacher-confirmed TC-04:** (2026-12-14, Q4): AI agent programming is excluded from OBJ2100 teaching. Primary purpose is competence in object-oriented programming, reliable data processing, concurrency and networked applications. Other exploratory AI integration remains undecided; if introduced, it must complement disciplinary objectives without displacing core programming content. Exploratory AI topics are excluded from the examined core. The earlier SRC-1 schedule is superseded on these points. **[U]** Replacement teaching for week 16 and week 15 exploratory content remain undecided. The existing network workshop in week 15 is unchanged.

## CE-03 Progression and relationships

| Week(s) | Planned instruction | Competence-building relationship |
|---|---|---|
| 2 | Checked/unchecked exceptions, propagation, try/catch/finally, throw/throws | Recognize failure and select an appropriate handling boundary. |
| 3 | Structured text I/O, parsing, try-with-resources | Apply exception reasoning to external records and resource ownership. |
| 4 | Binary I/O, serialization | Compare persistence representations and handle errors. |
| 5 | Generics, List/Set/Map, HashMap/HashSet, equality/hash, duplicates | Select structures supporting retrieval, uniqueness and grouping. |
| 6 | Lambdas, sequential streams, filtering, mapping, grouping, count/sum | Derive results from accepted in-memory objects; compare loops with streams. |
| 7 | Input validation, recoverable failures, keep-first deduplication, JUnit | Integrate weeks 2–6 and establish evidence against requirements. |
| 8 | Study week | No regular session. |
| 9–11 | Thread creation/join; races and `synchronized`; BlockingQueue and ExecutorService | Progress from executing tasks to protecting shared state and coordinating completion. |
| 12 | Easter break | No regular session. |
| 13–14 | TCP sockets, protocol/messages, server and multiple clients | Integrate concurrency, persistence, shared state and failure handling. |
| 15 | [U] Exploratory AI integration undecided | If introduced, complementary and nonexamined (TC-04). |
| 16 | AI agents excluded (TC-04); replacement undecided | No replacement topic inferred. |
| 17 | Exam revision | Trace, implement, debug, explain and test examined core. |

**[S] Workshops:** weeks 5 (I/O/exceptions), 7 (collections/streams/testing), 13 (threads), 15 (networking), 17 (exam preparation). Week 7 testing tasks depend on the lecture or a supplied pre-workshop passing/failing test demonstration; exception tests are deferred if lecture has not occurred. [SRC-1 pp. 1–2]

**[I] Concept network:** error handling underpins robust I/O; collections support validated data organization; streams analyze accepted records but do not replace recovery-oriented loops; tests expose boundary and rule defects; synchronization protects state shared through a network server. These are explanatory relationships, not extra required learning objectives.

## CE-04 Learning and application setting

**[S]** Lectures use a consistent application scenario called **SCRMS**; post-lecture exercises and reflection stay within SCRMS, followed by roughly 10-minute recap quizzes in the next lecture. The acronym is not expanded in supplied sources. TC-06C explicitly defers domain, functionality and conceptual model; do not infer them from examples or S01. Workshops intentionally change scenarios to test knowledge transfer, rather than repeating a single codebase. [SRC-3, “Problem-driven and context-based teaching”; “Workshops and knowledge transfer”]

**[S]** Planned coursework develops reliable data processing through individual work (Oblig 1) and networked applications through group work (Oblig 2). Both are mandatory under TC-01; detailed task specifications are withheld. [SRC-1 pp. 3–11]

## CE-05 Disciplinary knowledge and practices

### LU-01 Reliability and persistence (weeks 2–4)

**[S]** Distinguish failure sources and exception types, use propagation and handling consciously, validate input before it enters application state, close resources with try-with-resources and differentiate text from binary persistence. An I/O failure may be a file-level stop condition, not merely one more invalid record. [SRC-1 pp. 1, 9]

### LU-02 Data organization (week 5)

**[S]** List preserves a sequence of values; Set supports uniqueness; Map associates keys with values. Practical decisions include generics, identity/equality/hashing, duplicate semantics and appropriate use of HashMap/HashSet. Ordered collections are only briefly compared; BST construction is not assessed. [SRC-1 p. 1]

### LU-03 Sequential Java data analysis (week 6)

**[S]** Compare enhanced loops with sequential stream pipelines; understand predicates, mapping functions, element and result types, filtering, mapping and terminal operations. Mapping does not deduplicate. Intermediate operations are lazy; terminal operations execute a one-use pipeline; `Stream.toList()` is unmodifiable. Collection streams differ from I/O streams. [SRC-1 pp. 4–5]

**[S]** Understand grouping, counting and summing, unspecified default grouping key order, and explicit empty-result policies. Contrast pipelines for concise transformation with loops for multi-branch record recovery. Worked examples, exact results and instructor lesson script withheld. [SRC-1 pp. 4–6]

### LU-04 Robust import and introductory testing (week 7)

**[S]** Understand structured input, field validation, parsing, identity and duplicate semantics; distinguish repeated names from duplicate identifiers. The planned teaching sequence includes keep-first deduplication. Specific file format, validation rules and implementation details withheld. [SRC-1 pp. 7–9]

**[S]** Distinguish recoverable record errors from file-level failures; report failures honestly and reason about when analysis and export are appropriate. Select explicit output ordering rather than relying on HashMap iteration. Specific datasets, output files and expected results withheld. [SRC-1 pp. 7, 9, 11]

**[S]** JUnit Jupiter tests use arrange/act/assert, `assertEquals`, `assertTrue`/`assertFalse` and `assertThrows` to verify explicit expected outcomes. Compare normal, boundary, malformed and duplicate cases. Keep test data independent; a passing count is not proof of general correctness. Specific test cases, expected outcomes and instructor lesson script withheld. [SRC-1 pp. 7–11]

### LU-05 Concurrent execution (weeks 9–11)

**[S]** Start threads through Thread/Runnable, distinguish `start()` from direct `run()`, and reason about `join()`. Diagnose shared mutable state and race conditions; use synchronized methods/blocks to protect shared updates. Coordinate producer/consumer work and task lifecycle with BlockingQueue and ExecutorService including completion and shutdown. [SRC-1 p. 2]

### LU-06 Networked applications (weeks 13–14)

**[S]** Design TCP client-server messages using sockets/streams, handle invalid requests and disconnects; service multiple clients through threads and coordinate shared state. Relate correctness to resource management and persistence. [SRC-1 pp. 2–3]

## CE-06 Educational intentions

**[S]** The target is independent, transferable programming competence, not successful imitation. Students should explain why solutions work, diagnose limitations, justify choices and apply ideas to unfamiliar tasks. Support should respond to different entry competence without lowering expected exit competence. Problem-first lecture examples, post-lecture reasoning, short recap questions, cross-context workshops and early exam-style practice serve complementary purposes. GitHub introduction is adopted for varied familiarity. TC-06B (2026-12-14, Q6): GitHub is a supporting software development tool for development practices, process visibility, collaboration and understanding individual contributions. Mandatory repository use, checkpoints, contribution documentation and submission requirements are deferred until corresponding activities and coursework specifications are finalized. [SRC-3, all pedagogical sections]

**[TC-02/03]** AI supports intellectual development without substituting for necessary intellectual work; adaptive feedback and dialogue support this purpose. Operational boundaries and pathways are in T02.

**[I]** Week 6 loop-to-stream comparison and week 7 defect-revealing tests operationalize the teacher's reasoning goal; this is a synthesis of the sources rather than an additional teaching mandate.

**TC-05 (2026-12-14, Q5):** Learning evidence supports competence development rather than documentation of AI use. Encourage explanations, reasoning, code interpretation, debugging, critical evaluation of AI feedback and transfer to unfamiliar problems. In ordinary activities evidence emerges naturally through adaptive dialogue; no universal formal reflection reports, AI interaction records or other learning documentation. Learning session summaries may be provided on request. Independent competence checks and mandatory evidence only for selected activities with explicit educational or assessment objectives. Instructor solutions, expected answers and assessment materials disclosed only when authorized for the relevant activity; restricted instructor materials excluded from student-accessible context. Specific coursework documentation and contribution requirements deferred until activities are finalized.

## CE-07 Expected competence, coursework and examination

**[S]** Expected abilities: explain and trace exceptions and Java execution; select collections; build and interpret data-processing pipelines; validate and persist records; construct and interpret basic JUnit assertions; reason about races, coordination, TCP messages and multiclient state; justify implementation and design. Proposed syllabus outcomes are not established official outcomes. [SRC-1 pp. 1–3, 11; SRC-2, “Proposed revised learning outcomes”]

**[S with authority qualification]** Official syllabus is *reported* in [SRC-2, “Coursework and assessment”] to require one approved **individual** mandatory assignment for examination eligibility. The draft teaching design describes **two** mandatory assignments, with Oblig 2 a group task. **[TC-01]** Teacher clarification, 2026-12-14: both assignments are formally mandatory and the institutional change is approved. This supersedes the earlier reported rule for mandatory status; exact examination-eligibility conditions remain unresolved. Institutional approval is teacher-confirmed, not independently verified. Written exam is described as individual, supervised, three hours, A–F, with printed/written materials permitted; final blueprint remains unsettled. Planned examined JUnit tasks are small assertion completion, failing-test interpretation and missing-boundary reasoning with supplied signatures/skeleton; dependency setup/IDE menus are excluded. [SRC-1 p. 3; SRC-2, “Coursework and assessment”]

## Activity contexts

### ACT-01 Oblig 1 — Reliable data processing (individual; mandatory status confirmed; task specification planned)

**[S]** Planned individual programming assignment integrates reliable data processing, persistence, collections and introductory testing. **[U]** Final task, criteria, dates and exact eligibility conditions. Detailed draft requirements and instructor preparation materials withheld. [SRC-1 p. 3; SRC-2; SRC-3]

### ACT-02 Oblig 2 — Networked applications (group; mandatory status confirmed; task specification planned)

**[S]** Planned group programming assignment integrates networking, concurrency, shared state, persistence and failure handling. **[U]** Exact eligibility conditions, final date, criteria and group procedures. Detailed draft requirements withheld. [SRC-1 p. 3; SRC-2; SRC-3]

### ACT-03 Workshop sequence and exam practice

**[S]** Five cross-topic workshops in weeks 5, 7, 13, 15 and 17. Avoid presenting exception-testing tasks before their introduction. Introductory exam-style tasks, weekly post-lecture practice, short next-lecture quizzes and a planned three-hour mock worksheet serve assessment readiness; in-class simulations are only under consideration. Expected answers and instructor scripts withheld. [SRC-1 pp. 2, 11; SRC-3]

## Source register and limitations

**Distribution:** This derivative is authorized under AP-02 for public experimental use only. Uncleared worked examples and expected results have been withheld; TC-05 still requires activity-specific disclosure authorization.

**[S] Reference materials:** SRC-2 lists Liang, *Introduction to Java Programming and Data Structures*, Pearson, 2025, ISBN 9781292480718. SRC-1 p.11 specifies Chapter 44 for testing concepts with updated Jupiter imports/setup, Java SE 21 API and JUnit Jupiter guide. These references are listed, not independently retrieved. SRC-1 p.5 directs students not to modify the source list inside a stream pipeline. Instructor preparation and task-specific implementation details withheld.

- **SRC-1:** `OBJ2100_Course_Design_Spring_2027.pdf`, 11 pages, Spring 2027 course design, weekly plan, assignments and week 6–7 guides. Read all 11 pages. Teacher planning evidence, not institutional approval.
- **SRC-2:** `OBJ2100-Course-Syllabus.md`, draft revised syllabus, dated 2026-12-14, headings cited above. Read entire file. References an official syllabus, but that official source was not uploaded.
- **SRC-3:** `OBJ2100-Teacher-Instructions.md`, draft teacher intentions dated 2026-12-14, headings cited above. Read entire file; expressly not a finalized AI policy.
- **Spec:** pinned manifest at commit `202c5eae66a7056a2dcd4c02c08c8d3d7e293a66`, S03 v0.2, S04 v0.1, S08 v0.1 and S01 v0.2 (reference only). Specifications govern construction, not course facts.

See **T03** for conflicts, gaps, proposed interpretation and teacher review questions. **No T04 approval or Tutor activation.**

## Teacher clarification register

**TC-01 (2026-12-14, Q1):** “Both assignments are mandatory and the institutional change is approved.” Applies to Spring 2027 Oblig 1 and Oblig 2; does not establish exact eligibility conditions, deadlines, criteria or AI permissions.

**TC-02 (2026-12-14, Q2):** Teacher-confirmed course-wide AI assistance principle. AI should develop and extend intellectual capabilities, not replace intellectual activities necessary to develop them. Permit conceptual explanations, illustrative examples, guided reasoning, feedback, misconception diagnosis, targeted learning activities and debugging independently developed code. Permit code for conceptual demonstrations. Permit assistance in refining code when students have established their own reasoning and understanding. Prohibit ready-to-submit solutions replacing required independent work and completion of required learning activities on students’ behalf. Applies across the course; additional restrictions may be justified by activity objectives and assessment requirements. Operational activity-specific restrictions and evidence requirements remain open. See T02 CC-08.


**TC-03 (2026-12-14, Q3): Teacher prefers flexible constructive feedback and reflective questions adapted to student understanding, difficulties and learning needs. Ordinary activities use formative feedback on independently attempted work and adaptive dialogue without fixed self-assessment/reflection procedures. Structured learning may be appropriate for selected activities explicitly targeting self-assessment, critical evaluation of AI feedback and reflection. Educational purpose governs selection. ICC mapping: FM-C adaptive default; LP-01 ordinary default; LP-02 conditional option, no specific activity selected.** See T02 CC-07/11.


**TC-04 (2026-12-14, Q4): AI agent programming is excluded from OBJ2100 teaching. Primary purpose is competence in object-oriented programming, reliable data processing, concurrency and networked applications. Other exploratory AI integration remains undecided; if introduced, it must complement disciplinary objectives without displacing core programming content. Exploratory AI topics are excluded from the examined core.**


**TC-05 (2026-12-14, Q5):** Learning evidence supports competence development rather than documentation of AI use. Encourage explanations, reasoning, code interpretation, debugging, critical evaluation of AI feedback and transfer to unfamiliar problems. In ordinary activities evidence emerges naturally through adaptive dialogue; no universal formal reflection reports, AI interaction records or other learning documentation. Learning session summaries may be provided on request. Independent competence checks and mandatory evidence only for selected activities with explicit educational or assessment objectives. Instructor solutions, expected answers and assessment materials disclosed only when authorized for the relevant activity; restricted instructor materials excluded from student-accessible context. Specific coursework documentation and contribution requirements deferred until activities are finalized. See T02 CC-08/10 and activity AC-10–13. All existing examples remain teacher-facing pending activity-specific disclosure review.


**Teacher clarification register (continued):**

TC-06A (2026-12-14, Q6): AI assistance adapts to student language preference; Norwegian and English are supported, with switching when appropriate. Preserve original Java terminology, programming keywords and API identifiers where necessary for disciplinary accuracy.

TC-06B (2026-12-14, Q6): GitHub is a supporting software development tool for development practices, process visibility, collaboration and understanding individual contributions. Mandatory repository use, checkpoints, contribution documentation and submission requirements are deferred until corresponding activities and coursework specifications are finalized.

SCRMS details are explicitly deferred under TC-06C.


**TC-06C (2026-12-14, Q6):** SCRMS remains the shared application scenario for lectures and post-lecture learning activities. Detailed application context will be supplied separately when relevant teaching materials are finalized. Domain, functionality and conceptual model are explicitly deferred; no assumptions about them are authorized.

**Assistance boundary:** General conceptual explanations and illustrative demonstrations do not universally require a prior independent attempt. Task-specific formative feedback retains the applicable independent-work safeguard. Code refinement requires established student reasoning and understanding; no replacement of required independent work or required learning activities is permitted.

**Proposed approval scope (v0.9-draft):** T01 and T02 as the course-level educational and pedagogical foundation for OBJ2100 Spring 2027, including general conceptual/formative assistance, confirmed policies, ICC mappings and recorded limitations. Activity profiles remain planning representations. Approval excludes finalized coursework criteria, deadlines and eligibility determinations, SCRMS domain details, exploratory AI scheduling, mandatory GitHub procedures, specific LP-02/LE-06 activities, independent competence checks and mandatory evidence not separately authorized. Criterion-based feedback requires applicable original criteria; task-specific feedback requires the applicable independent attempt and evidence. No student distribution before material clearance; restricted instructor materials must be excluded from student-accessible context. No real-use deployment or Tutor activation; applicable institutional, data protection, accessibility, access and consent prerequisites remain separate. T04 construction only after explicit approval of this identifiable T01/T02 pair and scope.

---

## Part II — Teacher configuration (T02 source snapshot)

# T02 — Teacher Configuration: OBJ2100, Spring 2027

**Version:** 0.9-draft | **Date:** 2026-12-14 | **Status:** Not approved or activated | **Related:** T01 v0.9-draft and T03 v0.9-draft

**Status legend:** **SS** source-supported intention/plan, **SYS** S01 system-defined safeguard/default, **UNR** unresolved, **PROP** non-effective ICC proposal, **INH** inherited only where an effective course value exists. Source references use T01's register. TC-02 records explicit teacher policy; no operational activation or implied additional permission.

## Course configuration (CC-01–11)

| Field | Draft value, applicability and authority |
|---|---|
| CC-01 Identification | OBJ2100 Object-Oriented Programming 2, USN, Spring 2027, 7.5 ECTS. Real intended course draft, **SS** [SRC-2, title]; no approved Tutor profile. |
| CC-02 Educational context | Refer to T01 CE-01–07. **SS** as draft educational interpretation; not teacher-approved T04. |
| CC-03 Learning context | Java, problem-driven SCRMS lectures, related practice/recaps, transfer workshops and planned coursework; T01 CE-03/04 and ACT-01–03. **SS** [SRC-1, SRC-3]. **TC-06C:** SCRMS pedagogical role retained; domain/functionality/model deferred, no assumptions. **TC-04:** AI agent programming excluded; other exploratory AI integration undecided, complementary if introduced, and nonexamined. |
| CC-04 Outcomes | Proposed revised outcomes and expected competence T01 CE-01/07; **SS as proposed**, not newly approved institutional outcomes [SRC-2]. |
| CC-05 Pedagogical focus | Independent explanatory reasoning, transfer, adaptive starting support without lowering exit target, problem-driven examples, early assessment preparation. **SS pedagogical intentions**, not authorization for any particular AI workflow [SRC-3]. TC-06B (2026-12-14, Q6): GitHub is a supporting software development tool for development practices, process visibility, collaboration and understanding individual contributions. Mandatory repository use, checkpoints, contribution documentation and submission requirements are deferred until corresponding activities and coursework specifications are finalized. |
| CC-06 Assessment context | See T01 CE-07. Both Oblig 1 (individual) and Oblig 2 (group) formally mandatory; institutional change approved, **teacher-confirmed [TC-01]** (T01 clarification register). Historical rule in SRC-2 superseded for mandatory status. Exam written 3 hours A–F; exact eligibility conditions and final blueprint unresolved. |
| CC-07 Default feedback mode | **ICC mapping of teacher-confirmed TC-03:** adaptive FM-C, combining constructive feedback and reflective questions according to student understanding, difficulties and learning needs. |
| CC-08 Restrictions and permissions | **TC-02 teacher-confirmed:** AI should develop and extend intellectual capabilities, not replace intellectual activities necessary to develop them. Permit conceptual explanations, illustrative examples, guided reasoning, feedback, misconception diagnosis, targeted learning activities and debugging independently developed code. Permit code for conceptual demonstrations. Permit assistance in refining code when students have established their own reasoning and understanding. Prohibit ready-to-submit solutions replacing required independent work and completion of required learning activities on students’ behalf. Applies across the course; additional restrictions may be justified by activity objectives and assessment requirements. **UNR:** additional activity-specific restrictions, activity-specific evidence procedures and artifact boundaries not covered by TC-02/05. **TC-05:** natural dialogue evidence, no universal documentation; summaries on request; mandatory evidence/checks only for explicit activity objectives. Disclosure only with activity authorization. **SYS:** existing Model A safeguards remain reference; no Model B authorization. |
| CC-09 Language | **SS reported institutional teaching language:** Norwegian, English permissible; **Teacher-confirmed:** TC-06A (2026-12-14, Q6): AI assistance adapts to student language preference; Norwegian and English are supported, with switching when appropriate. Preserve original Java terminology, programming keywords and API identifiers where necessary for disciplinary accuracy. |
| CC-10 Materials/version | Supplied for draft construction: SRC-1 full 11-page plan, SRC-2 draft syllabus 2026-12-14, SRC-3 draft teacher intentions 2026-12-14. **TC-05:** exclude restricted instructor materials from student context; activity-specific disclosure authorization required. **UNR approved student distribution/version; teacher-facing only**; no supplied official original or final assignment sheet. |
| CC-11 Default pathway | **ICC mapping of teacher-confirmed TC-03:** LP-01 for ordinary activities; LP-02 conditional option for selected activities explicitly targeting self-assessment, critical evaluation of AI feedback and reflection. Specific selections unresolved; no universal fixed procedure. |

## Activity configurations (AC-01–14)

All entries here are *draft representations* of activities, teacher-confirmed TC-02 boundaries are recorded but not activated. Where a field is UNR, no override or course default is invented.

### AC-OBJ2100-OB1 — Oblig 1: Reliable data processing

| Fields | Status and content |
|---|---|
| AC-01 / 02 | **SS:** ACT-01 in T01; planned individual programming assignment, design documented in SRC-1 p.3; task specification not final. |
| AC-03 / 04 | **SS:** import/validate, persistence, collections, data analysis, basic JUnit; original draft requirements T01 ACT-01. |
| AC-05 | **SS:** individual [SRC-1 p.3]. |
| AC-06 | **SYS:** independent meaningful attempt before task-specific formative feedback; **UNR** extra teacher requirements or acceptable submission form. |
| AC-07 | **UNR:** final marking/acceptance criteria; draft criteria withheld. |
| AC-08 | Optional under LP-01; no method configured. **UNR** method if a future LP-02 override is authorized. |
| AC-09 | **INH draft:** adaptive FM-C from CC-07; specific overrides unresolved. |
| AC-10 / 11 | **TC-05:** no universal requirement; selected activity requirements unresolved. |
| AC-12 | **SS planned:** programming artifact; exact deliverable and submission details pending/withheld; **TC-05:** summary on request; no universal AI documentation; specific mandatory outputs deferred. |
| AC-13 | **SS educational constraints:** scope/requirements as T01 ACT-01; **INH draft:** TC-02 course-wide boundaries; **UNR** additional restrictions, exact eligibility conditions and dates. **SYS** independent-work safeguards. |
| AC-14 | **INH draft:** LP-01 default; specific LP-02 selection or override unresolved. |

### AC-OBJ2100-OB2 — Oblig 2: Networked inventory system

| Fields | Status and content |
|---|---|
| AC-01 / 02 | **SS:** ACT-02 in T01; planned group programming task; SRC-1 p.3. |
| AC-03 / 04 | **SS:** networking, concurrency, shared state, persistence and failure handling; detailed draft task withheld. |
| AC-05 | **SS:** group participation; **UNR** individual contribution evidence or approval mechanism. No inferred group unanimity. |
| AC-06 | **SYS:** meaningful independent work before task-specific feedback, appropriately applied to group work; **UNR** permitted format and teacher additions. |
| AC-07 | **UNR:** final rubric/acceptance criteria; draft criteria withheld. |
| AC-08 / 09 | Optional under LP-01; no method configured. **INH draft:** adaptive FM-C. |
| AC-10 / 11 | **TC-05:** only selected activities with explicit objectives; specific requirements unresolved. |
| AC-12 | **SS planned:** programming artifact; exact delivery and activity-specific evidence requirements **UNR**; TC-05 summary on request, no universal documentation. |
| AC-13 | **UNR** exact eligibility conditions, due date, additional AI restrictions and group reporting; draft task constraints withheld; GitHub repository/checkpoint/contribution/submission requirements deferred under TC-06B; **INH draft:** TC-02. |
| AC-14 | **INH draft:** LP-01 default; specific LP-02 selection or override unresolved. |

### AC-OBJ2100-PRACTICE — Post-lecture practice, recap, workshops, exam preparation

| Fields | Status and content |
|---|---|
| AC-01 / 02 | **SS:** ACT-03 in T01, formative learning/practice including SCRMS follow-up, cross-context workshops, recaps and planned exam worksheet; separate task versions unspecified. |
| AC-03 / 04 | **SS:** explain, trace, implement, debug, test and transfer relevant content; exact activity instructions remain with teacher [SRC-1 pp. 2, 11; SRC-3]. |
| AC-05 | **UNR:** individual/group format for specific workshops and practice; mock exam individual simulation not final. |
| AC-06 | **SYS:** independent attempt before task-specific formative feedback; **UNR** teacher-specific requirement. |
| AC-07 / 08 | **UNR:** activity-specific rubrics; self-assessment optional under LP-01, no method configured. |
| AC-09 | **INH draft:** adaptive FM-C from CC-07; specific overrides unresolved. |
| AC-10 / 11 | **SS** reflection is a pedagogical opportunity [SRC-3]; **TC-05:** no universal requirement; selected activity requirements unresolved. |
| AC-12 | **TC-05:** natural dialogue evidence; no universal documentation; summary on request. Specific mandatory outputs depend on explicit activity objectives. |
| AC-13 | **SS** workshop sequencing: teach JUnit assertions before associated tasks, defer exception tests if workshop precedes lesson; **INH draft:** TC-02; **UNR** additional activity restrictions. |
| AC-14 | **INH draft:** LP-01 default; specific LP-02 selection or override unresolved. |

## System safeguards and non-effective options

**SYS** S01 v0.2 is a reference specification, not an active Tutor in this run. Its common safeguards include substantive independent attempt before task-specific feedback (Model A), formative rather than official grading, evidence-based judgments, LCA preserving independently required reasoning, learner agency, and no automatic permission for co-producing initially assessed work (Model B). LP-02, if explicitly selected, entails substantive pre-feedback self-assessment and subsequent gates. Learning evidence categories LE-01–05 are not automatically required submissions under LP-01; LE-06 exists only if configured. No teacher-specific FM/LP/LE setting has been activated.

Potential teacher choices are discussed in T03, not implemented here. **Approval required:** explicit confirmation of the complete T01/T02 version pair, scope and recorded limitations before T04 consolidation. **No Tutor activation.**

**TC-01 activity authority:** Both AC-OBJ2100-OB1 and AC-OBJ2100-OB2 are formally mandatory, teacher-confirmed on 2026-12-14. No AI permissions follow from this decision.

**TC-02 applicability:** All three activity configurations represent inheritance of the teacher-confirmed draft course-wide CC-08 value; approval does not activate these configurations. No additional universal attempt or self-assessment procedure is established by TC-02. Existing reference safeguards remain unchanged.

**TC-03 (2026-12-14, Q3): Teacher prefers flexible constructive feedback and reflective questions adapted to student understanding, difficulties and learning needs. Ordinary activities use formative feedback on independently attempted work and adaptive dialogue without fixed self-assessment/reflection procedures. Structured learning may be appropriate for selected activities explicitly targeting self-assessment, critical evaluation of AI feedback and reflection. Educational purpose governs selection. ICC mapping: FM-C adaptive default; LP-01 ordinary default; LP-02 conditional option, no specific activity selected.** No specific LP-02 activity or additional evidence obligation authorized.


**TC-04 (2026-12-14, Q4): AI agent programming is excluded from OBJ2100 teaching. Primary purpose is competence in object-oriented programming, reliable data processing, concurrency and networked applications. Other exploratory AI integration remains undecided; if introduced, it must complement disciplinary objectives without displacing core programming content. Exploratory AI topics are excluded from the examined core.** AI assistance permissions unchanged.


**TC-05 (2026-12-14, Q5):** Learning evidence supports competence development rather than documentation of AI use. Encourage explanations, reasoning, code interpretation, debugging, critical evaluation of AI feedback and transfer to unfamiliar problems. In ordinary activities evidence emerges naturally through adaptive dialogue; no universal formal reflection reports, AI interaction records or other learning documentation. Learning session summaries may be provided on request. Independent competence checks and mandatory evidence only for selected activities with explicit educational or assessment objectives. Instructor solutions, expected answers and assessment materials disclosed only when authorized for the relevant activity; restricted instructor materials excluded from student-accessible context. Specific coursework documentation and contribution requirements deferred until activities are finalized. Applies to all activity drafts; no specific check, mandatory evidence or disclosure authorization inferred.


**TC-06 clarification record and inheritance:**

TC-06A (2026-12-14, Q6): AI assistance adapts to student language preference; Norwegian and English are supported, with switching when appropriate. Preserve original Java terminology, programming keywords and API identifiers where necessary for disciplinary accuracy.

TC-06B (2026-12-14, Q6): GitHub is a supporting software development tool for development practices, process visibility, collaboration and understanding individual contributions. Mandatory repository use, checkpoints, contribution documentation and submission requirements are deferred until corresponding activities and coursework specifications are finalized.

Applies across activity drafts; no activity-specific language or GitHub mandate inferred. SCRMS details explicitly deferred under TC-06C.


**TC-06C (2026-12-14, Q6):** SCRMS remains the shared application scenario for lectures and post-lecture learning activities. Detailed application context will be supplied separately when relevant teaching materials are finalized. Domain, functionality and conceptual model are explicitly deferred; no assumptions about them are authorized.


**Assistance boundary:** General conceptual explanations and illustrative demonstrations do not universally require a prior independent attempt. Task-specific formative feedback retains the applicable independent-work safeguard. Code refinement requires established student reasoning and understanding; no replacement of required independent work or required learning activities is permitted.

**Proposed approval scope (v0.9-draft):** T01 and T02 as the course-level educational and pedagogical foundation for OBJ2100 Spring 2027, including general conceptual/formative assistance, confirmed policies, ICC mappings and recorded limitations. Activity profiles remain planning representations. Approval excludes finalized coursework criteria, deadlines and eligibility determinations, SCRMS domain details, exploratory AI scheduling, mandatory GitHub procedures, specific LP-02/LE-06 activities, independent competence checks and mandatory evidence not separately authorized. Criterion-based feedback requires applicable original criteria; task-specific feedback requires the applicable independent attempt and evidence. No student distribution before material clearance; restricted instructor materials must be excluded from student-accessible context. No real-use deployment or Tutor activation; applicable institutional, data protection, accessibility, access and consent prerequisites remain separate. T04 construction only after explicit approval of this identifiable T01/T02 pair and scope.