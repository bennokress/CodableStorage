# Committen und pushen

Committet wird über den Skill `commit-workflow`. Er gilt ab der ersten Änderung, nicht erst beim
Commit: Steht in `.claude/commit.json` unter `branching` `"work": "feature"`, legt die Session
ihren Branch an, bevor sie die erste Datei ändert. Wie ein Branch heißt, wie er zurückkommt und wie
ein Issue endet, steht dort unter `branching` und im Skill `commit-workflow`.

**Zum Merge gehört das Versions-Tag.** Nach dem Merge wird auf `main` das Versions-Tag gesetzt.
Erst danach ist ein Issue erledigt.
