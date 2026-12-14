---
id: T01
title: Educational Context — OBJ2100
version: 0.1-draft
date: 2026-12-14
course: OBJ2100 — Object-Oriented Programming 2
instance: Spring 2027
status: Draft for teacher review; not approved for operational use
related: T02 v0.1-draft; T03 v0.1-draft
---

# T01 — Educational Context

## 1. Course identity and objectives (CE-01)

OBJ2100 is a 7.5 ECTS course at the University of South-Eastern Norway (USN), Spring 2027. It builds on OBJ2000 Object-Oriented Programming 1 or equivalent knowledge. The supplied syllabus says there are no formal prerequisite requirements in the existing official syllabus.

The course extends object-oriented Java programming toward larger applications, emphasizing reliable program behavior, data management, concurrent execution and network communication.

The intended educational purpose is not merely successful completion or reproduction of familiar code. Students should understand why solutions work, reason about behavior and limitations, justify design choices, and transfer knowledge to unfamiliar problems.

**Status distinction:** The course identity and institutional baseline are source-supported by the supplied syllabus. The broader emphasis on independent, transferable competence is teacher-stated in the Teacher Instructions. Proposed revised learning outcomes in the syllabus are explicitly proposals for review, not approved institutional outcomes.

### Proposed revised learning outcomes (not institutionally approved)

Knowledge: students should develop knowledge of object-oriented design and Java mechanisms for larger applications; exceptional execution and reliable behavior; file persistence and I/O; collections and data processing; basic unit testing; concurrency and synchronization; and network communication.

Skills: students should be able to design, implement, read and extend object-oriented Java applications; validate data and handle failures; store, retrieve and process data; apply and explain processing techniques; write and interpret basic JUnit tests; reason about concurrency; develop basic networked components; and justify implementation and design decisions.

General competence: integrate programming knowledge into larger applications, understand program structure and design, apply knowledge in new contexts, and reflect on and improve professional practice under guidance.

## 2. Scope and boundaries (CE-02)

### Examined core through week 14

- Exception handling.
- Text and binary I/O, including serialization.
- Practical collections and generics.
- Lambdas and sequential streams.
- Basic JUnit testing.
- Thread programming, shared state and synchronization.
- Network programming using TCP sockets, streams and multiclient handling.

The two coursework designs and the three-hour written examination assess the core taught through week 14. Week 17 revises this examined core.

### Explicitly outside the examined core / scope limits

- Detailed binary search tree implementation.
- Database programming.
- Repeated coverage of SOLID and design patterns.
- Parallel streams, custom collectors, advanced `reduce()`, `flatMap()` and performance benchmarking in the Week 6 examined lesson.
- JUnit installation, IDE menus, mocking, coverage targets and CI/CD in the Week 7 testing introduction.
- Automated testing of thread scheduling or socket communication is not required in Oblig 2.
- AI integration and agent programming in weeks 15–16 are voluntary exploratory topics, excluded from both assignments and the examination. AI agents are also excluded from the intended weekly teaching core in the syllabus.

These are course-design boundaries, not claims that the omitted topics are generally unimportant or prohibited in all contexts.

### Prerequisite knowledge evidenced by the teaching plan

For Week 6, students are expected to know classes, getters, loops, generics, `List`, `Set` and `Map`. The Week 6 guide supplies the `Student` class; no new class syntax is intended. The broader course builds on OOP-1 or equivalent knowledge. Do not infer additional formal prerequisites beyond what the sources establish.

## 3. Learning progression (CE-03)

The weekly schedule is the actual supplied teaching sequence. Conceptual dependencies below are described as relationships, not additional formal prerequisites.

| Week | Topic and intended progression |
|---|---|
| 2 | Exception handling: checked/unchecked exceptions, propagation, try-catch-finally, throw/throws and robust failure handling. |
| 3 | Text I/O: structured text files, parsing and validation, try-with-resources. |
| 4 | Binary I/O and serialization: binary values, simple object persistence, I/O errors and resource ownership. |
| 5 | Practical Java data structures: generics, List/Set/Map, HashMap/HashSet, keys, equality, hashing, duplicates and collection choice; brief comparison of ordered collections without BST implementation. |
| 6 | Data processing with Java: simple lambdas and sequential stream pipelines for filtering, transformation, grouping, counting and summing; compare with loops. |
| 7 | Robust data processing and unit testing: import, validate, deduplicate, analyze and export file-based records; recover from invalid records; basic JUnit tests. |
| 8 | Study week; no regular teaching session. |
| 9 | Thread programming 1: Thread/Runnable, start(), run(), join() and execution tracing. |
| 10 | Thread programming 2: race conditions, shared mutable state and synchronized methods/blocks. |
| 11 | Thread programming 3: BlockingQueue, ExecutorService, task completion and shutdown. |
| 12 | Easter break; no regular teaching session. |
| 13 | Network programming 1: TCP client-server communication using sockets and streams, message formats and failures. |
| 14 | Network programming 2: multiple clients using threads, shared server state, invalid requests and disconnections. |
| 15 | AI integration in Java; not examined, optional exploratory exercise. |
| 16 | Introduction to AI agents; not examined, optional exploratory exercise. |
| 17 | Revision and exam preparation for the examined core. |

### Workshops

- Week 5: I/O and exceptions, applying weeks 2–4.
- Week 7: collections, streams and unit testing, using week 5 collections and week 6 streams; workshop sequencing must respect whether the week 7 lecture has already occurred.
- Week 13: thread programming, applying weeks 9–11.
- Week 15: network programming, applying weeks 13–14.
- Week 17: timed individual exam preparation with tracing, short code, debugging and test interpretation.

Workshop 2 must use only material already introduced. If it precedes the week 7 lecture, students practice basic assertions from a supplied passing/failing demonstration and defer exception tests.

## 4. Learning and application context (CE-04)

The teacher intends to organize lectures around meaningful problems in a consistent application scenario called **SCRMS**. Post-lecture practice and reflection remain in SCRMS. Workshops use different application scenarios to develop contextual transfer.

The supplied Course Design gives two assignment contexts:
- **Oblig 1:** an individual file-based data-management application, such as an inventory manager.
- **Oblig 2:** a group multiclient networked inventory system that extends the inventory domain.

The assignment documents do not establish that SCRMS and the inventory scenario are the same application. Preserve them as distinct contexts unless the teacher confirms their relationship.

### Learning activities and teaching approach

The teacher intends problem-driven lectures, practical programming exercises, post-lecture practice, short recap quizzes and integrated workshops replacing regular weekly labs. Each lecture should begin with an approximately ten-minute problem-driven recap quiz, primarily based on preceding practice with a small extension.

## 5. Disciplinary knowledge and practices (CE-05)

### Reliability and exception handling

Students reason about exceptional execution, checked and unchecked exceptions, propagation, handling, and robust failure behavior. The Week 7 guide distinguishes record-level recoverable validation failures from file-level failures: an invalid record may be rejected with a reason while processing continues; missing files, unreadable data, invalid headers or read-time `IOException` stop the import. Incomplete data must not flow into normal analysis/export.

### Persistence and resource management

Students read and write structured text and binary data, save and restore simple object data, handle I/O errors and manage resources. Week 7 reuses the Week 3 I/O shell and supplied writer functions.

### Collections and data integrity

Students choose and use `List`, `Set` and `Map` with generics, particularly `HashMap` and `HashSet`. They reason about keys, equality, hashing and duplicates. In the Week 7 registry, the first valid accepted record for an ID is retained; later valid records with that ID are rejected. Parsing and validation occur before registry insertion, so invalid rows cannot reserve IDs.

### Lambdas and sequential streams (Week 6 unit)

Purpose: transform familiar loops over `Student` objects into readable collection-processing pipelines, using valid in-memory objects so students focus on processing logic.

The supplied `Student` example has private `id`, `name`, `program`, and `credits` fields; a four-argument constructor and getters; `int` credits and `String` for other fields. Sample students are S101 Emma IT 120, S102 Noah IS 60, and S103 Emma IT 90.

Students learn to:
- Read and write simple lambdas for conditions and value extraction.
- Explain source, intermediate operations and terminal operation in a sequential stream pipeline.
- Use `stream()`, `filter()`, `map()` and `toList()`; group with `Collectors.groupingBy`; count and sum; and translate short tasks between loops and streams.
- Predict result types and values.

Key distinctions and limitations:
- `filter` retains qualifying elements; `map` transforms each element and does not create a `Map` or remove duplicates.
- The qualifying-name example returns `[Emma, Emma]`; names repeat because two different students qualify.
- Intermediate operations are lazy; processing begins at a terminal operation.
- A stream is used for one pipeline; create a fresh stream for another analysis.
- Do not modify the source list inside the pipeline.
- `Stream.toList()` returns an unmodifiable list.
- `mapToInt()` creates primitive `int` values for numerical processing.
- Count and sum are core; average and maximum are optional extensions requiring an explicit empty-result policy.
- Default grouping does not promise a particular map implementation or key iteration order.
- Loops may be clearer for record-by-record validation with several recovery decisions; streams are not inherently faster or always preferable.
- Use ordinary sequential streams; advanced stream topics listed in the scope boundaries are excluded from the examined lesson.

### Robust import, validation and recovery (Week 7 unit)

The teaching format is UTF-8 semicolon-delimited, with exactly four fields and an exact header `id;name;program;credits`. Fields cannot contain semicolons or embedded line breaks. This is a restricted teaching format, not a general CSV parser.

Rules:
- Preserve empty fields when splitting; exactly four fields.
- Trim surrounding whitespace; ID and name must be nonblank.
- Program must be exactly IT or IS after trimming.
- Credits must parse as an `int` and be greater than or equal to zero.
- Keep the first valid accepted record for a duplicate ID; reject later valid records with that ID.
- Compare the trimmed ID exactly and case-sensitively.
- Names need not be unique.
- Skip blank lines and count them separately; exclude the header from record counts.

The guide distinguishes parsing failure (`abc` credits), business-rule violation (negative credits), and a valid boundary value (zero credits). Preserve trailing empty fields when splitting so a missing final field is not lost. The example parser assumes a non-null line supplied by the reader.

For the supplied sample file: 8 nonblank data records, 3 accepted records and 5 rejections. S102 remains Noah with 60 credits because the first valid occurrence is retained. Expected analysis is 270 total credits, IT → 2 and IS → 1.

The import process records physical source line numbers and rejection reasons. Do not silently repair missing names or convert invalid credits to zero. A read-time I/O failure must prevent analysis/export of an incomplete dataset. If all records are rejected, report zero accepted students and an explicit empty-result message. A failed export must be reported as failed.

Outputs specified by the guide:
- `accepted-students.txt`: header and accepted unique records in a defined order.
- `summary.txt`: accepted/rejected counts, skipped blanks, program counts and total credits.
- `rejections.txt`: physical source line number and rejection reason.

### Basic unit testing (Week 7 unit)

Testing competency: select normal, boundary and invalid cases; write and interpret basic JUnit tests for Java processing methods. The instructor supplies the configured test project and relevant API reference.

The guide introduces JUnit Jupiter, arrange–act–assert, independent test data, `assertEquals` and `assertThrows`. Students should understand that a passing test checks only the cases expressed by its assertions; it does not prove all inputs correct. The course requires at least five focused test methods in Oblig 1, covering valid input, a boundary value, invalid input and duplicate-ID handling, with a brief explanation of each test. A passing test count alone is insufficient evidence of useful verification.

## 6. Educational intentions (CE-06)

The teacher's central intention is genuine, independently transferable programming competence. Students should understand why a solution works, reason about behavior and limitations, justify decisions and apply knowledge in unfamiliar contexts.

Teaching should:
- Connect mechanisms to meaningful application problems rather than isolated syntax/API study.
- Adapt support to different starting points without automatically lowering intended exit competence.
- Make learning gaps visible before assessment.
- Use post-lecture practice and reflection for application and examination reasoning.
- Use workshops to integrate two or three lessons and transfer knowledge to different scenarios.
- Introduce representative written-examination task styles early and revisit them throughout the semester.
- Include reading, explaining, correcting, extending and constructing code.
- Keep practice meaningful and manageable, with distinct purposes for different activities.

The teacher's clarified AI principle is that students should be allowed and encouraged to use AI in both Oblig 1 and Oblig 2 when it supports rather than replaces learning. AI may clarify concepts, discuss design alternatives, guide, debug and provide formative feedback on student work. Students must make meaningful independent attempts before requesting task-specific formative feedback, critically evaluate suggestions, and be able to explain, justify and modify submitted solutions. This prerequisite does not restrict access to general conceptual explanations or illustrative examples. For ordinary learning activities, formative feedback should adapt to the student's independently attempted work and guide subsequent learning in light of the student's understanding, difficulties and learning needs. Structured self-assessment is not a universal prerequisite; require it only in selected activities where self-assessment, critical evaluation of AI feedback and reflection are explicit educational objectives. The learning process should be governed by educational purpose rather than uniform procedural requirements. Activity-specific requirements and restrictions may still reflect each assignment's learning objectives. Operational configuration is recorded in T02.

## 7. Expected competence and assessment (CE-07)

### Expected competence

Students are expected to explain and apply the examined core, read and trace code, predict behavior, select suitable approaches, debug, justify design choices, and write/interpret basic tests. Testing competence specifically includes selecting normal, boundary and invalid cases and interpreting basic JUnit tests for Java processing methods.

### Coursework design in the Course Design document

**Oblig 1 — Reliable data processing (individual).**
Develop a small file-based data-management application. Read and validate records, organize/retrieve data using collections, perform basic analysis and save results. Emphasis: exception handling, text/binary persistence, collections, data processing and basic unit testing. Release week 4; final submission week 9. The guide specifies at least five focused JUnit test methods, with the coverage described above. File access should be separate from processing methods being tested. Supply project configuration and one sample test. No coverage percentage, mocking framework, CI pipeline or TDD process is required.

**Oblig 2 — Networked inventory system (group).**
Extend the inventory domain into a multiclient application. A Java TCP server processes shared inventory operations concurrently and persists confirmed changes to files. Use a console client or instructor-provided minimal JavaFX interface; GUI extension is voluntary and appearance is not an assessment criterion. Emphasize threads, synchronization, network communication, resource handling, persistence and reliability. A common starter dataset is supplied so groups do not depend on the correctness of Oblig 1. Release in week 7 for requirements analysis/early design; suggested design checkpoint week 9; submit no later than week 17, preferably early that week. Reuse/extend basic business-rule and processing tests where useful; automated testing of thread scheduling or socket communication is not required. AI integration is not required.

**Status qualification (updated after teacher clarification, 2026-12-14):** The teacher has clarified that both Oblig 1 and Oblig 2 are intended to be mandatory coursework activities. The supplied syllabus still says the existing official syllabus specifies one approved individual mandatory assignment as a condition for examination eligibility, and the redesign document says the final specifications, dates and formal mandatory status require confirmation. The teacher clarification resolves the intended course-design choice, but does not itself evidence institutional approval or amendment of the official eligibility rule. Accordingly, both are recorded as teacher-confirmed intended mandatory activities; the formal institutional status and eligibility consequences remain subject to confirmation through the appropriate university process.

### Examination

The supplied syllabus states an individual, three-hour supervised written examination, graded A–F; the existing official syllabus permits all printed and written materials. The Course Design aligns the exam to the core through week 14. Expected question styles include short implementations, state tracing, exception behavior, collection choice, stream interpretation, concurrency/network reasoning, debugging and basic test interpretation. For JUnit, students may complete an assertion, explain a failure or identify a missing boundary case. Supply relevant imports, assertion signatures and test scaffolding; do not assess dependency setup or IDE menus.

The teacher plans a three-hour mock-examination worksheet. Additional near-exam practice is optional; realistic in-class simulations are under consideration, not a finalized requirement. The final examination blueprint, exact topic boundaries and question distribution remain undecided.

## 8. Learning-unit and activity links

- **LU-06 Data processing with Java:** builds on collections/generics and loops; supports analysis in Oblig 1 and the Week 7 import/export workflow.
- **LU-07 Robust data processing and unit testing:** integrates I/O, exceptions, collections and Week 6 analysis; supports Oblig 1 and basic testing competence.
- **LU-09–11 Thread programming:** supports concurrent shared inventory operations in Oblig 2.
- **LU-13–14 Network programming:** supports multiclient TCP inventory operations in Oblig 2.
- **ACT-OBL1:** individual file-based processing application; teacher-confirmed intended mandatory activity; links LU-03–07. Formal institutional eligibility status remains subject to confirmation.
- **ACT-OBL2:** group multiclient inventory application; teacher-confirmed intended mandatory activity; links LU-09–14. Formal institutional eligibility status remains subject to confirmation.
- **ACT-WS2:** collections, streams and testing workshop; sequencing depends on whether the Week 7 lecture has occurred.
- **ACT-EXAM:** three-hour individual written examination; covers examined core through week 14.
- **ACT-RECAP:** approximately ten-minute problem-driven quiz at the start of each lecture, based mainly on previous practice plus a small extension (teacher-stated intention).

## 9. Teacher clarification log

- **2026-12-14 — Coursework status:** Teacher clarified that both Oblig 1 and Oblig 2 are intended to be mandatory. No additional details or evidence of institutional approval were supplied. This updates the teacher-intention status but does not supersede the official syllabus statement about examination eligibility.

## 10. Source register and knowledge status

| ID | Supplied source | Use and authority/status |
|---|---|---|
| SRC-01 | `OBJ2100_Course_Design_Spring_2027.pdf`, 11 pages | Detailed teaching plan, assignment designs, Week 6 and Week 7 guides. Source-supported teaching design. |
| SRC-02 | `OBJ2100-Course-Syllabus.md`, Spring 2027 draft, 84 lines | Institutional baseline as described in the supplied draft; proposed redesign outcomes and assessment changes explicitly not institutionally approved. |
| SRC-03 | `OBJ2100-Teacher-Instructions.md`, 59 lines | Teacher's stated educational intentions and unresolved AI-assistance choices; draft for review. |

### Consequential status notes

- **Source-supported:** weekly schedule, workshops, detailed Week 6/7 content, assignment designs and examination alignment in SRC-01.
- **Source-supported with institutional qualification:** existing official assessment statement and proposed syllabus redesign status in SRC-02.
- **Teacher-stated intention:** SCRMS-centered problem-driven teaching, recap quizzes, transfer workshops, independent reasoning and accessible examination presentation in SRC-03.
- **AI-inferred synthesis:** the links between LU-06/LU-07 and Oblig 1, and LU-09–LU-14 and Oblig 2, are supported by the stated content but are structural relationships constructed for this context.
- **Unresolved:** formal status of both assignments; final learning outcomes and examination blueprint; relationship between SCRMS and the inventory assignment scenario; remaining operational AI boundaries, selected self-assessment activities and AI language preferences.
- No student records are included. The Week 6/7 student examples are synthetic teaching data in the supplied course design, not real student records.


**Teacher clarification log — 2026-12-14 (AI and coursework):** The teacher confirmed that AI use should be allowed and encouraged in both Oblig 1 and Oblig 2 when it supports rather than replaces learning. Students are expected to make meaningful independent attempts before task-specific formative feedback, critically evaluate AI suggestions, and explain, justify and modify submitted solutions. General conceptual explanations and illustrative examples do not require a prior attempt. Formative feedback in ordinary learning activities should adapt to independently attempted work and guide subsequent learning according to the student's understanding, difficulties and needs. Structured self-assessment is required only in selected activities where it is an explicit educational objective; it is not a universal prerequisite.