<!-- AI-readable derivative of OBJ2100_Course_Design_Spring_2027.pdf; SHA-256: 641d9544f6e690397f2747a810408f13f4fed72baf0407ec90987e2f340e52c7. Original PDF retains authority. Page markers added; typography and line wrapping normalized. -->

<!-- Original PDF page 1 of 11 -->

# OBJ2100 OOP 2 Course Design Spring 2027

Teaching plan assignments and detailed guides for weeks 6 and 7

## 1 Course design

OOP-2 extends OOP-1 by applying object-oriented programming to reliable data processing, concurrent execution, and networked applications. Students use classes and interfaces to separate responsibilities, validate data, manage resources, and verify the behavior of their processing methods.

The examined core comprises exception handling, text and binary I/O, practical collections and generics, lambdas and streams, basic JUnit testing, thread programming, and network programming. Detailed BST implementation, database programming, and repeated coverage of SOLID and design patterns are outside the core.

The two mandatory assignments and the three-hour written examination assess the core taught through week 14. AI integration and agent programming in weeks 15 and 16 are voluntary exploratory topics and are excluded from both assignments and the examination. Week 17 revises the examined core.

Testing competency: students can select normal, boundary, and invalid cases, and write and interpret basic JUnit tests for Java processing methods. The instructor supplies the configured test project and relevant API reference.

## 2 Weekly teaching plan

| Week | Topic | Description |
| --- | --- | --- |
| 2 | Exception handling | Checked and unchecked exceptions, propagation, try-catch-finally, throw/throws, and robust failure handling. |
| 3 | Text I/O | Read and write structured text files; parse and validate records; manage resources using try-with-resources. |
| 4 | Binary I/O and serialization | Read and write binary values; save and restore simple object data; handle I/O errors and resource ownership. |
| 5 | Practical data structures in Java | Use List, Set, and Map with generics; focus on HashMap/HashSet, keys, equality, hashing, duplicates, and collection choice. Briefly compare ordered collections without BST implementation. |
| 6 | Data processing with Java | Use simple lambdas and sequential stream pipelines to filter, transform, group, count, and sum collection data. Compare results and readability with loops. Detailed teaching guide in Section 5. |
| 7 | Robust data processing and unit testing | Import, validate, deduplicate, analyze, and export file-based records. Recover from invalid records and report failures. Use basic JUnit tests for processing methods. Detailed teaching guide in Section 6. |
| 8 | Study week | No regular teaching session. |


<!-- Original PDF page 2 of 11 -->

## 2 Weekly teaching plan continued

| Week | Topic | Description |
| --- | --- | --- |
| 9 | Thread programming 1 | Create and run threads with Thread and Runnable; use start(), run(), and join(); trace execution. |
| 10 | Thread programming 2 | Understand race conditions and shared mutable state; use synchronized methods/blocks for safe updates. |
| 11 | Thread programming 3 | Coordinate work using BlockingQueue and ExecutorService; manage task completion and shutdown. |
| 12 | Easter break | No regular teaching session. |
| 13 | Network programming 1 | Build TCP client-server communication using sockets and streams; define message formats and handle failures. |
| 14 | Network programming 2 | Support multiple clients with threads; coordinate shared server state; handle invalid requests and disconnections. |
| 15 | AI integration in Java (not examined) | Demonstrate interaction with an AI service, request/response handling, and model-service abstraction; hands-on optional exercise. |
| 16 | Introduction to AI agents (not examined) | Explore tool selection, controlled tool execution, and simple agent workflows using Java; hands-on optional exercise. |
| 17 | Revision and exam preparation | Review the examined core through code tracing, short implementations, debugging, basic test interpretation, and design justification. |

## 3 Workshop schedule

| Week | Workshop | Preparation and focus |
| --- | --- | --- |
| 5 | I/O and exceptions | Apply weeks 2 to 4: read records, handle exceptions, and save data. |
| 7 | Collections streams and unit testing | Use week 5 collections and week 6 streams. Practice the JUnit basics after their introduction in week 7. |
| 13 | Thread programming | Apply weeks 9 to 11: shared state, coordination, and shutdown. |
| 15 | Network programming | Apply weeks 13 and 14: multiple clients, failures, and shared server state. |
| 17 | Exam preparation | Timed individual practice with tracing, short code, debugging, and test interpretation. |

Workshop 2 sequencing: release the starter and a passing/failing-test demonstration beforehand. If the workshop precedes the week 7 lecture, practice basic assertions from that demonstration and defer exception tests. Tasks must use material already introduced.


<!-- Original PDF page 3 of 11 -->

## 4 Mandatory assignment design

### Oblig 1 Reliable data processing individual

Develop a small file-based data-management application, such as an inventory manager. Read and validate records, organize and retrieve data using collections, perform basic analysis, and save results. Emphasis is on exception handling, text and binary persistence, collections, data processing, and basic unit testing.

Release in week 4; final submission in week 9. Students implement persistence first, add collections in week 5, apply data processing in week 6, and add validation and JUnit tests in week 7.

Testing requirement: include at least five focused JUnit test methods covering valid input, a boundary value, invalid input, and duplicate-ID handling. Assertions must check outcomes derived from the requirements. Explain briefly what each test verifies. A passing test count alone is insufficient evidence of useful verification.

Keep file access separate from the processing methods being tested. Supply the project configuration and one sample test. No coverage percentage, mocking framework, CI pipeline, or test-driven development process is required.

### Oblig 2 Networked inventory system group

Extend the inventory domain into a multiclient application. A Java TCP server processes shared inventory operations concurrently and persists confirmed changes to files. Use a console client or an instructor-provided minimal JavaFX interface; students may extend the GUI voluntarily. Interface appearance is not an assessment criterion.

Emphasize threads, synchronization, network communication, resource handling, persistence, and reliability. Reuse of the domain and file format is encouraged. Provide a common starter dataset so groups are not dependent on the correctness of Oblig 1 code.

Release in week 7 for requirements analysis and early design; suggested design checkpoint in week 9. Main implementation follows thread programming in weeks 9 to 11 and networking in weeks 13 and 14. Submit no later than week 17, preferably early in that week.

Reuse or extend basic tests for business rules and processing logic where useful. Automated testing of thread scheduling or socket communication is not required. AI integration is not required in either assignment.

### Written examination alignment

Assess short implementations, state tracing, exception behavior, collection choice, stream interpretation, and concurrency/network reasoning. For JUnit, ask students to complete an assertion, explain a failure, or identify a missing boundary case. Supply relevant imports, assertion signatures, and a test skeleton. Do not assess dependency setup or IDE menus.


<!-- Original PDF page 4 of 11 -->

## 5 Week 6 Data processing with Java

Teaching purpose: transform familiar loops over Student objects into readable collection-processing pipelines. Work with valid objects already in memory so students can concentrate on the processing logic.

### Prerequisites and shared example

Students know classes, getters, loops, generics, List, Set, and Map. Supply a Student class with private fields id, name, program, and credits; a four-argument constructor; and getters. Use int credits and String for the other fields. No new class syntax is needed.

| ID | Name | Program | Credits |
| --- | --- | --- | --- |
| S101 | Emma | IT | 120 |
| S102 | Noah | IS | 60 |
| S103 | Emma | IT | 90 |

### Learning outcomes

- Read and write a simple lambda that checks a condition or extracts a value.
- Explain source, intermediate operations, and terminal operation in a sequential stream pipeline.
- Filter and transform Student objects; group by program; calculate counts and totals.
- Predict result types and values, and translate a short processing task between loops and streams.

### Teaching sequence for 90 minutes

| Topic | Teaching action | Minutes |
| --- | --- | --- |
| Familiar loop | Select students and extract names with an enhanced for loop. | 10 |
| Lambdas | Explain parameter, arrow, return value, and functional-interface role. | 15 |
| Filter and transform | Build stream(), filter(), map(), and toList() incrementally. | 20 |
| Group records | Produce Map&lt;String, List&lt;Student&gt;&gt; by program. | 15 |
| Summarize | Count and sum; demonstrate grouped counting. | 10 |
| Practice | Predict results and translate between loop and stream versions. | 20 |

Preparation: provide the Student class, three sample objects, imports, and incomplete query methods. Use ordinary sequential streams throughout. A break is additional to these 90 teaching minutes.


<!-- Original PDF page 5 of 11 -->

## 5 Week 6 From loops to pipelines

### Start with a familiar question

Question: return the names of students who have completed at least 90 credits. Ask students to identify the source, selection condition, and required output before showing the stream version.

```java
List<String> names = new ArrayList<>();
for (Student student : students) {
    if (student.getCredits() >= 90) {
        names.add(student.getName());
    }
}
```

### Introduce the two lambdas

```java
s -> s.getCredits() >= 90   // Student -> boolean
s -> s.getName()           // Student -> String
```

The parameter s represents one Student. The first expression decides whether to keep it; the second supplies a replacement value. A functional interface has one abstract method and provides the expected input and output types. Mention Predicate and Function as the roles behind these examples; do not require students to implement custom functional interfaces.

### Build the equivalent stream

```java
List<String> names = students.stream()
    .filter(s -> s.getCredits() >= 90)
    .map(s -> s.getName())
    .toList();
```

| Stage | Element or result type | Effect |
| --- | --- | --- |
| stream() | Stream&lt;Student&gt; | Read the students as a processing sequence. |
| filter(...) | Stream&lt;Student&gt; | Retain qualifying students. |
| map(...) | Stream&lt;String&gt; | Extract each retained name. |
| toList() | List&lt;String&gt; | Finish and collect the names. |

Expected result: [Emma, Emma]. Names repeat because two different students qualify. map() transforms elements; it does not create a Map collection or remove duplicates. Ask students how to return IDs instead of names.

### Essential behavior to explain

Intermediate operations are lazy; processing starts when a terminal operation is requested. A stream is used for one pipeline, so start a fresh students.stream() for another analysis. Do not modify the source list inside the pipeline. Stream.toList() returns an unmodifiable list; demonstrate reading it, not adding new elements to it. Streams over collections are different from the byte/character I/O streams introduced earlier.


<!-- Original PDF page 6 of 11 -->

## 5 Week 6 Grouping summaries and practice

### Group students by program

```java
Map<String, List<Student>> byProgram = students.stream()
    .collect(Collectors.groupingBy(s -> s.getProgram()));
```

Explain the nested type before the syntax: IT maps to a list containing S101 and S103; IS maps to a list containing S102. A group contains Student objects, not only their names. The default grouping collector does not promise a particular map implementation or key iteration order.

### Calculate counts and totals

```java
long count = students.stream()
    .filter(s -> s.getCredits() >= 90)
    .count();                         // 2

int total = students.stream()
    .mapToInt(s -> s.getCredits())
    .sum();                           // 270
```

mapToInt() creates a sequence of primitive int values for numerical processing. Keep the assessed summaries to count and sum. Both produce zero for an empty input in these examples. Average and maximum are optional extensions because they require an explicit empty-result policy.

### Count students in each group

```java
Map<String, Long> counts = students.stream()
    .collect(Collectors.groupingBy(
        s -> s.getProgram(), Collectors.counting()));
```

Expected associations: IT -&gt; 2 and IS -&gt; 1. Explain that the outer collector forms groups and the downstream collector counts each group. Supply this pattern as a reference; students should be able to adapt the grouping field and interpret the result.

### Short exercises and expected answers

- Filter credits >= 100 and return IDs. Answer: [S101].
- Filter program IS and count. Answer: 1.
- Explain why the earlier names result contains Emma twice. Answer: different students can have the same name.
- Rewrite the total-credit stream as a loop. Answer: initialize total to 0 and add each student's credits.
- Choose an approach for record-by-record validation with several recovery decisions. A loop is often clearer; a stream is not inherently faster or always preferable.

Scope boundary: method references such as Student::getName may be shown after lambdas, but are optional. Exclude parallel streams, custom collectors, advanced reduce(), flatMap(), and performance benchmarking from the examined lesson.


<!-- Original PDF page 7 of 11 -->

## 6 Week 7 Robust data processing and unit testing

Teaching purpose: process an imperfect input file according to explicit rules, then verify selected methods with JUnit. Reuse week 3 I/O and week 6 analyses. The new emphasis is on validation decisions, recovery, and evidence that methods meet their requirements.

### Learning outcomes

- Distinguish parsing failures, rule violations, duplicate records, and file-level failures.
- Keep valid records, record rejection reasons, and continue only after recoverable record errors.
- Select normal, boundary, and invalid test cases; write and interpret basic JUnit assertions.
- Analyze accepted data and report import and export outcomes accurately.

### Teaching sequence for 90 minutes

| Topic | Teaching action | Minutes |
| --- | --- | --- |
| Requirements and flow | Establish input contract, output files, and success criteria. | 10 |
| Parsing and recovery | Reuse I/O shell; demonstrate valid and invalid records. | 20 |
| Duplicate IDs | Apply an explicit keep-first rule using a registry. | 10 |
| JUnit introduction | Run passing/failing tests; check normal, boundary, and invalid input. | 30 |
| Analysis and export | Reuse week 6 code and provided writer functions. | 10 |
| Consolidation | Trace the sample file and explain results and failures. | 10 |

### Input format and sample file

Use a UTF-8 semicolon-delimited teaching format. Fields cannot contain semicolons or embedded line breaks. The first line must match the header exactly. This is a restricted format, not a general CSV parser.

```text
id;name;program;credits
S101;Emma;IT;120
S102;Noah;IS;60
S103;Emma;IT;90
S102;Oliver;IS;90
S104;Olivia;IT;abc
S105;Liam;IS;-30
S106;;IT;60
malformed record
```

Exclude the header from record counts. Skip blank lines and count them separately. For this example, expect 8 nonblank data records, 3 accepted records, and 5 rejections. Names need not be unique.


<!-- Original PDF page 8 of 11 -->

## 6 Week 7 Validation rules and parser

| Concern | Rule |
| --- | --- |
| Shape | Exactly four fields; preserve empty fields when splitting. |
| Text fields | Trim surrounding whitespace; ID and name must be nonblank. |
| Program | Accept IT or IS exactly after trimming. |
| Credits | An int value greater than or equal to zero. |
| Duplicate ID | Keep the first valid accepted record; reject later valid records with that ID. |
| Identity comparison | Use the trimmed ID exactly; comparison is case-sensitive. |

### A parser students can understand and test

Place this static method inside StudentParser. It returns a valid Student or throws IllegalArgumentException with a useful reason. The Student constructor and getters are supplied. Check duplicates separately because they depend on previously accepted records.

```java
public static Student parse(String line) {
    String[] f = line.split(";", -1);
    if (f.length != 4) {
        throw new IllegalArgumentException("Expected four fields");
    }
    String id = f[0].trim();
    String name = f[1].trim();
    String program = f[2].trim();
    if (id.isBlank() || name.isBlank()) {
        throw new IllegalArgumentException("ID and name required");
    }
    if (!program.equals("IT") && !program.equals("IS")) {
        throw new IllegalArgumentException("Unknown program");
    }
    int credits;
    try {
        credits = Integer.parseInt(f[3].trim());
    } catch (NumberFormatException ex) {
        throw new IllegalArgumentException(
            "Credits must be an integer", ex);
    }
    if (credits < 0) {
        throw new IllegalArgumentException("Negative credits");
    }
    return new Student(id, name, program, credits);
}
```

Teaching distinction: abc fails numeric conversion; -30 is a valid integer but violates a business rule; zero is an accepted boundary. Preserving trailing empty fields prevents a missing final value from disappearing during split(). The method assumes a non-null input line from the reader.


<!-- Original PDF page 9 of 11 -->

## 6 Week 7 Duplicate handling and recovery

### A small registry with an explicit duplicate rule

StudentRegistry owns a private Map&lt;String, Student&gt; named students, initialized with new HashMap&lt;&gt;(). Its add() method rejects an existing ID. find(id) returns students.get(id). Keep the registry small; no repository framework or design pattern is needed.

```java
public boolean add(Student student) {
    if (students.containsKey(student.getId())) {
        return false;
    }
    students.put(student.getId(), student);
    return true;
}
```

This is application behavior: plain Map.put() would replace the value. Parse and validate before calling add(), so an invalid row cannot reserve an ID. In this single-threaded importer, containsKey() followed by put() expresses the policy clearly.

### Handle each invalid record inside the reading loop

The following excerpt sits after header validation, inside a try-with-resources reader. registry and rejections are local to the import. lineNumber starts at 1 for the header; increment it for every subsequent physical line, including blanks.

```java
while ((line = reader.readLine()) != null) {
    lineNumber++;
    if (line.isBlank()) {
        blankLines++;
        continue;
    }
    try {
        Student student = StudentParser.parse(line);
        if (!registry.add(student)) {
            rejections.add("Line " + lineNumber + ": duplicate ID");
        }
    } catch (IllegalArgumentException ex) {
        rejections.add("Line " + lineNumber + ": " + ex.getMessage());
    }
}
```

### Separate record errors from file failures

Recover from invalid records by retaining the reason and moving to the next record. Do not silently supply missing names or turn invalid credits into zero. Missing files, unreadable data, and invalid headers stop the import. An IOException during reading must prevent the normal analysis/export path from using an incomplete dataset. Keep I/O handling outside the inner record-validation catch.

Only after a complete read should the application analyze accepted records. If all records are rejected, show zero accepted students and an explicit empty-result message. A failed export must be reported as failed; do not print a blanket success message or claim that all output files were written.


<!-- Original PDF page 10 of 11 -->

## 6 Week 7 Introducing JUnit

Demonstrate one passing test, introduce a deliberate defect, inspect the failure, fix the method, and rerun. Explain arrange (input), act (method call), and assert (expected outcome). Create independent data in each test; tests must not depend on execution order.

### Parser tests using JUnit Jupiter

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class StudentParserTest {
    @Test
    void parsesValidRecord() {
        Student s = StudentParser.parse("S101;Emma;IT;120");
        assertEquals("S101", s.getId());
        assertEquals("Emma", s.getName());
        assertEquals("IT", s.getProgram());
        assertEquals(120, s.getCredits());
    }

    @Test
    void acceptsZeroCredits() {
        Student s = StudentParser.parse("S107;Ava;IT;0");
        assertEquals(0, s.getCredits());
    }

    @Test
    void rejectsNegativeCredits() {
        assertThrows(IllegalArgumentException.class,
            () -> StudentParser.parse("S105;Liam;IS;-30"));
    }
}
```

assertEquals(expected, actual) checks a required result. assertThrows() receives a lambda so it can execute the operation and check the exception. Do not wrap that call in a catch that hides an unexpected outcome. This connects directly to the lambdas introduced in week 6.

### Test the duplicate policy in a separate registry test class

```java
@Test
void rejectsDuplicateIdAndKeepsFirstStudent() {
    StudentRegistry registry = new StudentRegistry();
    assertTrue(registry.add(new Student("S102", "Noah", "IS", 60)));
    assertFalse(registry.add(new Student("S102", "Oliver", "IS", 90)));
    assertEquals("Noah", registry.find("S102").getName());
}
```

Core vocabulary: test method, assertion, expected value, actual value, pass, fail, and test runner. A passing test checks the cases expressed by its assertions; it does not prove that every possible input is correct. No lifecycle annotation is needed for these small independent tests.


<!-- Original PDF page 11 of 11 -->

## 6 Week 7 Analysis export and workshop

### Reuse the accepted data for analysis

Make a list from the registry's accepted values and reuse the week 6 stream methods. For the sample input, the expected total is 270 credits, with IT -&gt; 2 and IS -&gt; 1. S102 remains Noah with 60 credits. Select an explicit export order, such as student ID, using a supplied sorting step if needed; do not rely on HashMap iteration order.

| Output | Required content |
| --- | --- |
| accepted-students.txt | Header and accepted unique records in the defined output order. |
| summary.txt | Accepted/rejected counts, skipped blanks, program counts, and total credits. |
| rejections.txt | Physical source line number and rejection reason for each rejected record. |

### Workshop 2 tasks

Provide the configured project and brief instructions before class. Reserve 30 to 45 minutes of this workshop for testing; the remaining workshop time practices collections and week 6 analyses.

- Run the supplied passing test, then intentionally change an expected value and interpret the failure.
- Write tests for missing name and nonnumeric credits. Both should throw IllegalArgumentException.
- Change the credits rule accidentally to credits <= 0; identify which boundary test detects the defect.
- Run the file importer; verify 3 accepted records and 5 rejections. Check the line numbers and reasons.
- Complete a stream query over accepted students and explain why rejected records must not enter the summary.

### Exam preparation and scope

Assess the behavior students can explain: trace which records are accepted; select the right place for a catch; complete an assertion; explain a duplicate rejection; or identify a missing boundary test. An example question is: the rule allows zero credits, but the implementation rejects credits &lt;= 0. Write a test that exposes the error. Expected check: parsing a zero-credit record returns a Student with zero credits, without throwing.

Provide assertion signatures and scaffolding in the written exam. Exclude JUnit installation, IDE menus, mocking, coverage targets, CI/CD, custom collectors, parallel streams, and automated network/concurrency testing from this introduction.

### Instructor preparation and reference material

Prepare one project with the classes, I/O shell, datasets, and sample tests. Keep a solution and an exercise copy. Pin a compatible JUnit Jupiter dependency; check it with the course JDK and student IDE.

Use Chapter 44 for the testing concept; replace its JUnit 4 imports and older setup instructions. Derive expected results independently instead of copying the production calculation into the test.

References: Java SE 21 API (Stream, Collectors, IntStream, Files): docs.oracle.com/en/java/javase/21/docs/api/. JUnit Jupiter guide: docs.junit.org/current/user-guide/.
