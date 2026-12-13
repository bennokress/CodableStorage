# Committen und pushen

Code-Änderungen werden über den Skill `commit-workflow` committet. Nicht von Hand, damit Bauen, Testen,
Linten und die Form des Titels bei jedem Commit gleich ablaufen. Die Regel für Branches steht
maschinenlesbar in `.claude/commit.json` unter `branching`. `commit.sh` und `finish.py` aus
`commit-workflow` setzen sie durch.

**Gearbeitet wird auf Feature-Branches, nie direkt auf `main`.** Ein Branch heißt
`feature/<kurzer-name>` und zweigt vom letzten Merge-Commit seiner Basis ab, solange es
keinen gibt vom Initial Commit. Vor dem Merge wird er auf den aktuellen Stand seiner Basis
rebased und danach noch einmal gebaut und getestet. Er kommt mit Merge-Commit zurück, ohne Squash
und ohne Rebase-Merge. So bleibt die Historie eine Fischgräte.

**Ein Issue endet mit einem offenen Pull Request.** Die Session pusht ihren Branch und öffnet den
Pull Request. Gemergt wird von Hand, und dabei wird auch das Versions-Tag gesetzt; das Issue bleibt bis dahin
offen.
Ein Pull Request entsteht nur für ein Issue im Tracker, das diese Arbeit löst, oder auf
ausdrückliche Anweisung. Ohne beides endet die Arbeit mit dem Commit auf dem Feature-Branch.

**Nie ohne ausdrückliche Genehmigung auf einen geschützten Branch.** Geschützt sind `main`,
`master`, `develop` und `release/*`. Weder ein Push noch ein `--force-with-lease` geht dorthin ohne
Genehmigung, und die gilt nur für diesen einen Fall. Eine Basis wechselt ein Branch nur mit Ja
des Betreuers, auch wenn die Erkennung sicher wirkt. Ausgenommen ist sein Ziel, wohin der Pull
Request am Ende geht: Ist die Basis dort gemergt, zieht `finish.py follow` ihn ohne Rückfrage
dorthin nach. Für das Wiki gilt das nicht, dort wird am
selben Tag direkt gepusht.
