# **Picobello Branching Strategy**
Für das Picobello-Projekt verwenden wir GitHub Flow als Branching-Strategie. Dabei arbeiten alle Entwickler auf eigenen Feature- oder Bugfix-Branches, die über Pull Requests in den geschützten main-Branch integriert werden.

Dieser Workflow ermöglicht eine einfache und nachvollziehbare Zusammenarbeit, bei der jede Änderung vor der Integration von mindestens einer weiteren Person überprüft wird.

## Main Branch
Der main-Branch ist unser zentraler Branch und enthält den aktuellen Stand des Projekts.

- Der main-Branch ist durch GitHub Branch Protection geschützt.
- Direkte Commits auf main sind nicht erlaubt.
- Änderungen dürfen ausschliesslich über Pull Requests integriert werden.
- Jeder Pull Request muss von mindestens einer weiteren Person reviewed und approved werden, bevor er gemergt werden darf.

## Issue Branch
Für jede neue Funktion, Verbesserung oder Fehlerbehebung wird zuerst ein Issue in GitHub erstellt.

Der Entwickler, der die Aufgabe übernimmt, weist sich das Issue selbst zu und erstellt direkt über die GitHub-GUI einen dazugehörigen Branch.

GitHub generiert dabei automatisch einen Branch-Namen und stellt die entsprechenden Git-Commands zur Verfügung.

Beispiel:
Issue: *#41 Update Lernjournal*
Branch: *41-update-lernjournal-david-burger-2711*
Um den Branch lokal auszuchecken, werden folgende Commands in der IDE bzw. im Terminal ausgeführt:
```bash
git fetch origin
git checkout 41-update-lernjournal-david-burger-2711
```
Anschliessend wird die Entwicklung ausschliesslich auf diesem Branch durchgeführt.

## Commit Messages
Commit Messages sollen möglichst aussagekräftig und nachvollziehbar sein.

Wenn ein Commit zu einem bestehenden Issue gehört, soll die Issue-Nummer in der Commit Message referenziert werden.

Beispiel:
> #41: Update Lernjournal layout
> #41: Fix validation of learning entries
> #41: Add missing error handling

Allgemeine Commit Messages können beispielsweise folgendermassen aussehen:
> fix: Remove bad code
> docs: Update documentation
> refactor: Simplify validation logic

Weitere Infos zu commit messages: https://cbea.ms/git-commit/

## Naming Conventions
Die Branches werden direkt über die GitHub-GUI anhand des jeweiligen Issues erstellt.

GitHub generiert automatisch einen Branch-Namen, der sich aus der Issue-Nummer und der Beschreibung der Aufgabe zusammensetzt.

Beispiel:
`41-update-lernjournal-david-burger-2711`

Der Branch wird anschliessend unverändert lokal ausgecheckt.

## Pull Requests
Sobald die Entwicklung abgeschlossen ist, wird ein Pull Request (PR) auf GitHub erstellt.

Der Pull Request wird immer vom entsprechenden Issue-Branch in den main-Branch erstellt.

Beispiel:
> Source: 41-update-lernjournal-david-burger-2711
> Target: main

**Review und Approval**
Jeder Pull Request muss von mindestens einer anderen Person reviewed werden.

Der Reviewer überprüft insbesondere:
- Ist die Implementierung korrekt?
- Ist der Code verständlich und nachvollziehbar?
- Wurden mögliche Fehler oder Seiteneffekte berücksichtigt?
- Entspricht die Änderung den Projektstandards?

Falls Anpassungen notwendig sind, werden diese auf demselben Branch vorgenommen und anschliessend automatisch im Pull Request aktualisiert.

Sobald der Pull Request approved wurde, kann er als Squash commit in main gemergt werden.

![Squash commit option](squash-commit-option.png)

## CI/CD
Unsere CI/CD-Pipeline unterstützt den Entwicklungs- und Integrationsprozess.

- Pull Requests: Änderungen können vor dem Merge automatisch getestet werden.
- Main: Nach dem Merge werden die definierten Deployment-Prozesse ausgeführt.

Der main-Branch bildet damit die Grundlage für den aktuellen Projektstand und gegebenenfalls für das Production Deployment.

## Using the branching strategy
Der Entwicklungsprozess läuft folgendermassen ab:

- **Issue erstellen:** Der Entwickler erstellt ein neues Issue in GitHub, welches die zu erledigende Aufgabe beschreibt.
- **Issue zuweisen:** Der Entwickler weist sich das Issue selbst zu.
- **Branch erstellen:** Über die GitHub-GUI wird direkt ein neuer Branch für das Issue erstellt.
- **Branch auschecken:** Der Entwickler lädt den Branch lokal herunter und wechselt darauf.
- **Entwicklung:** Die Änderungen werden auf dem eigenen Branch implementiert und committed.
- **Pull Request erstellen:** Sobald die Arbeit abgeschlossen ist, wird ein Pull Request vom eigenen Branch nach main erstellt.
- **Code Review:** Mindestens eine weitere Person überprüft die Änderungen und approved den Pull Request.
- **Merge:** Nach erfolgreichem Review wird der Pull Request in main gemergt.

Sollte eine Aufgabe nicht rechtzeitig abgeschlossen werden, bleibt das Issue offen und die Entwicklung kann zu einem späteren Zeitpunkt auf demselben Branch fortgesetzt werden.

![](github_branching_strategy.drawio.svg){width=70%}

# **Versionierung**
Für das Picobello-Projekt verwenden wir Semantic Versioning (SemVer) zur Versionierung unserer Software. Dadurch sind Änderungen zwischen verschiedenen Versionen nachvollziehbar und es ist klar ersichtlich, ob ein Release neue Funktionen, Fehlerbehebungen oder inkompatible Änderungen enthält.

## Versionsschema

Wir verwenden das folgende Schema:
`MAJOR.MINOR.PATCH (z. B. 1.23.4)`

Die drei Bestandteile haben folgende Bedeutung:
- **MAJOR:** Wird erhöht, wenn inkompatible Änderungen vorgenommen werden, welche bestehende Funktionalitäten oder Schnittstellen verändern.
- **MINOR:** Wird erhöht, wenn neue Funktionalitäten hinzugefügt werden, die abwärtskompatibel sind.
- **PATCH:** Wird erhöht, wenn Fehler behoben oder kleinere Verbesserungen vorgenommen werden, ohne neue Funktionalitäten einzuführen.

Beispiele:
- **1.0.0** Erste stabile Version.
- **1.1.0** Neue Funktionalität wurde hinzugefügt.
- **1.1.1** Ein Fehler wurde behoben.
- **2.0.0** Eine grössere Änderung mit möglichen Inkompatibilitäten wurde veröffentlicht.