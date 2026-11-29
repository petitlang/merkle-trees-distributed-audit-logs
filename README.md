# Merkle Trees for Distributed Audit Logs

II.3502 Distributed Architecture and Programming lab (2026/27). Developed by
**Mouzheng LI** and **Yuefan LIU**. See the [lab specification](lab_merkle.pdf).

This Java 17 project stores an append-only audit log in a UTF-8 text file,
with one event per line. See the [sample ledger](examples/ledger.txt).

- `MerkleTree` builds a SHA-256 tree and computes its root hash.
- `LogServer` appends single events or batches and generates proofs.
- `Auditor` checks event membership and verifies that a new log extends an older checkpoint.

This version runs locally. Network deployment is optional for the lab.

## Build and test

Requires **JDK 17** and **Maven 3**. Set `JAVA_HOME` to JDK 17 and run from the
repository root:

```powershell
mvn clean verify
```

This runs the Cucumber and JUnit suites and builds the JAR in `target/`.
The Cucumber report is at `target/cucumber/report.html`.

## Run the video demos

The five demo classes are in the `scenariotests` package under `src/main/java`.
In IntelliJ IDEA, use JDK 17, set the run configuration's **Working directory**
to `$PROJECT_DIR$` (the repository root), and run the chosen class's `main` method.
The sample logs are in the root-level `ledgers/` directory.

| Class | Demonstrates |
| --- | --- |
| `Scenario1TreeConstruction` | Build the eight-event tree and check the two-event root. |
| `Scenario2ValidMembership` | Verify the first, middle, and last events. |
| `Scenario3NonPowerOfTwo` | Build and verify logs of 5, 6, and 7 events. |
| `Scenario4AppendAndConsistency` | Append one event and then a batch, verifying both extensions. |
| `Scenario5TamperDetection` | Verify an event, edit it, and show that verification fails. |

After a Maven build, you can also run a demo by its fully qualified class name:

```powershell
java --class-path target/classes scenariotests.Scenario1TreeConstruction
```

Each scenario prints `SCENARIO N PASSED` when all its checks pass. Scenarios 4
and 5 edit temporary copies of the ledgers, so the samples can be reused for recording.

## Further reading

- [LogServer API and proof format](docs/log-server.md)
- [Focused tests for scenarios 1–3](docs/testing-first-three.md)
- [BDD workflow and test results](docs/development.md)
