# Runtime verification — 7 December 2026

The previous `Application.java` declared `CustomerView`, producing duplicate-class
and source-file-name errors. The HTTP server was restored from the existing
pre-layout-change revision. The layout now resides in `CustomerView.java`.
The original commit history is retained.

Verified with OpenJDK 21.0.13.1 on Linux:

```sh
javac -encoding UTF-8 -d out *.java
python3 test_crud.py
```

Result:

```text
PASS: create, list, update, search, delete, validation, HTML escaping and persistence.
```

The test uses an isolated temporary CSV file and a real HTTP server on port
8088. It checks creation, case-insensitive search, updates, deletion, invalid
inputs, missing records, rejection of cross-origin submissions, HTML escaping,
and persistence after a complete server restart. It leaves the normal data
file unchanged.

The initial-name assertion reads rendered text so that separate first-name and
last-name table columns are accepted. The escaping assertions still inspect the
raw response. The test does not stand in for the pending pair of reviewed and
merged Pull Requests, nor does it claim that the lecturer has graded the work.
