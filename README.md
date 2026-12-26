# PythonGang

Storage for ideas for an educational Python programmers' group. These are planning notes
from 2017 for a chat server and client. There is no code here.

- [requirements.rst](requirements.rst): requirements for version 1.0
- [ChatServer/ProjectManagementPlan](ChatServer/ProjectManagementPlan/README.rst): project plan
- `ChatServer_1.0` (no file extension) and `Future Chat System.xml`, both at the top level: draw.io diagram files (XML)

CI (GitHub Actions) checks only that the two `.rst` documents listed above (`requirements.rst` and the project plan) render, with docutils; to run that yourself, run `uvx --from docutils==0.23.2 rst2html --halt=warning <file> out.html` once for each of the two files. There are no unit or integration tests. These are notes, not a maintained project.

MIT, see [LICENSE](LICENSE).
