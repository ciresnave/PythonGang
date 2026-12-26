# README claims and the command that checks each (2026-12-24, origin/master b0b0e63)

PythonGang has no code and no tests, so each claim is checked by a command, not a test.

| README sentence | Command and result |
|---|---|
| "There is no code here." | `git ls-files \| grep -ci '\.py$'` gives 0; the same grep on pypilib (`git ls-files` there) gives 11, so the query can see code |
| "There are no tests." | `git ls-files \| grep -ci test` gives 0 (pypilib: 11) |
| `requirements.rst` is the requirements for version 1.0 | file exists at the top level; its title reads "PythonGang Chat Server and Client v1.0 Requirements Document" |
| `ChatServer/ProjectManagementPlan/README.rst` is the project plan | file exists |
| `ChatServer_1.0` and `Future Chat System.xml` are draw.io diagrams | both exist at the top level; both begin `<mxfile ... editor="www.dra...` (draw.io) |
| "CI checks only that the two `.rst` documents render." | `.github/workflows/ci.yml` has one job, `documents`, whose only run step renders `requirements.rst` and `ChatServer/ProjectManagementPlan/README.rst` with `rst2html --halt=warning` |
| both documents render | `uvx --from docutils==0.23.2 rst2html --halt=warning <file> out.html` exits 0 for both; a file with an unknown directive exits 1 (positive control) |
| MIT, see LICENSE | `LICENSE` exists and its first line is `MIT License` |
| "Planning notes from 2017 for a chat server and client" | not testable by a command: a statement about authorship and date. a commit date is not the writing date, so it is left as the author's statement |
| "Storage for ideas for an educational Python programmers' group"; "notes, not a maintained project" | not testable: statements of purpose and status |

Not testable (named reasons above): 2 rows. Untested by command: that the diagrams are current relative to `requirements.rst` (not claimed).
