# Tests for the first three scenarios

The five demos run in IntelliJ. See the [demo instructions](../README.md#run-the-video-demos)
for setup. This guide covers the matching Cucumber tests for scenarios 1–3.

## Run the Cucumber tests

From the project root, use JDK 17 and Maven:

```powershell
mvn "-Dtest=RunCucumberTest" "-Dcucumber.filter.tags=@first-three" test
```

This runs 25 examples. To run one scenario group at a time, use:

```powershell
mvn "-Dtest=RunCucumberTest" "-Dcucumber.filter.tags=@scenario-1" test
mvn "-Dtest=RunCucumberTest" "-Dcucumber.filter.tags=@scenario-2" test
mvn "-Dtest=RunCucumberTest" "-Dcucumber.filter.tags=@scenario-3" test
```

The console and `target/cucumber/report.html` show the hashes and verification
results. Each run replaces the report.

## Scenario 1: Build the tree

The tests build trees directly and load ledgers with two, four, and eight
events. The expected root for the eight-event log is:

```text
7dc0f08884fa7f18ba933c2d46d41f0de6246cdaff7d4808e675beea75e52cd8
```

One example checks the two-event tree with a direct calculation:

```text
h1   = SHA256(0x00 | UTF8("e1"))
h2   = SHA256(0x00 | UTF8("e2"))
root = SHA256(0x01 | h1 | h2)
     = 1ae210a506da2f0264c59f2041fe70fe9bfceda1cbb394471e9587e44b430216
```

`MerkleTreeSteps.checkTwoEventRoot` uses `MessageDigest` for those three hashes
and compares the result with the root from the tree builder. Each tag is one
byte, and the parent calculation joins the raw bytes of the two child hashes.

## Scenario 2: Verify an event

The three examples verify the first, middle, and last events in the eight-event
log:

```text
genPath(1) -> isMember("e1", 1, path) = true
genPath(4) -> isMember("e4", 4, path) = true
genPath(8) -> isMember("e8", 8, path) = true
```

`LogServer` provides sibling hashes. `Auditor` uses the event, its one-based
index, and the path to rebuild the root and compare it with the trusted root.

## Scenario 3: Use five, six, and seven events

Each size is tested both from an event list and from a ledger file. The root
must match the expected hash, and every event must have one leaf.

| Events | Root split | Indices checked for membership |
| --- | --- | --- |
| 5 | 4 + 1 | 1, 3, 5 |
| 6 | 4 + 2 | 1, 3, 6 |
| 7 | 4 + 3 | 1, 4, 7 |

These make up 15 examples. Three build a tree, three load a ledger, and nine
verify membership.
