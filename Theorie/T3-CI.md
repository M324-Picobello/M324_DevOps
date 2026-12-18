# Continous Integration

## 1. Was ist Continuous Integration (CI) und wie wird es umgesetzt?

Bei CI integrieren alle Entwickler ihre Änderungen möglichst oft, idealerweise täglich, in einen gemeinsamen Hauptzweig (`main`). Jede Integration wird durch einen automatischen Build mit Tests geprüft, damit Fehler sofort auffallen [1][2]. Kleine, häufige Integrationen geben schnelles Feedback und vermeiden grosse Merge-Konflikte am Sprintende [2].

**Wie wird es umgesetzt?** Die wichtigsten Praktiken laut Fowler und DORA:

- Alles (Code, Tests, Build-Skripte) liegt in der Versionsverwaltung.
- Der Build ist automatisiert und testet sich selbst: Ein roter Test lässt den Build fehlschlagen.
- Ein CI-Server baut jeden Push, und der Status ist für alle sichtbar.
- Ein kaputter Build wird sofort repariert oder zurückgesetzt.
- Der Build ist schnell, Richtwert ca. 10 Minuten.

**Werkzeuge:** Git als Versionsverwaltung, GitHub/GitLab als Hosting, ein CI-Server wie GitHub Actions oder Jenkins und ein Build-Tool wie Maven. In GitHub Actions startet ein Workflow z. B. bei einem Push, läuft auf einem Runner und zeigt die Testresultate direkt im Pull Request .

**Rolle im Team:** CI automatisiert das Bauen und Prüfen und macht den Zustand der Software für alle transparent. Wichtig: Ein Build-Server allein ist noch kein CI. Wer wochenlang auf Feature-Branches arbeitet, integriert nicht kontinuierlich, auch wenn dort ein CI-Server läuft.

**Transfer P3:** Unsere Pipeline läuft bei jedem Push und Pull Request, und Branches sollen nur 1–2 Tage leben.

**Quellen**

1. Fowler, M.: _Continuous Integration_. https://martinfowler.com/articles/continuousIntegration.html
2. DORA: _Continuous integration_. https://dora.dev/capabilities/continuous-integration/
3. GitHub Docs: _Continuous integration_. https://docs.github.com/en/actions/get-started/continuous-integration
4. Atlassian: _Continuous Integration_. https://www.atlassian.com/continuous-delivery/continuous-integration

## 2. Was sind die Vor- und Nachteile von CI?

### Welche Vorteile bringt die Einführung von CI für die Softwareentwicklung?

#### Skalierung

Continuous Integration hilft, verschiedene Bereiche im Projekt effizient zu skalieren. So können zum Beispiel Entwicklungsteams, Codebasen und Infrastruktur flexibel skaliert werden. Abhängigkeiten zwischen einzelnen Funktionen beseitigt CI nicht, es kann aber dazu beitragen, die Auswirkungen solcher Abhängigkeiten besser zu kontrollieren.

#### Feedback-Loops

CI erlaubt für schnelleres Feedback, da Teams mit einer optimierten CI-Integration Ideen schneller testen und Designs vortlaufend verbessern können. Änderungen können schnell implementiert werden und Fehler behoben werden.

#### Kommunikation

Dank CI kann technische Kommunikation und Verantwortlichkeit verbsessert werden. Es ermöglicht eine engere Zusammenarbeite innerhalb des Teams zwischen Entwicklung und Betrieb. Mithilfe von Pull-Requests profitieren Entwickler von Wissensaustausch und den Code anderen Entwicklern einzusehen und zu kommentieren.

### Welche Herausforderungen können bei der Implementierung und im Betrieb von CI auftreten?

CI hilft nur, wenn das Team selbst engangiert ist und aktiv am Projekt arbeitet. Soll dies nicht der Fall sein, kann es schwierig sein, eine gute CI-Pipeline zu implementieren. Es ist auch notwendig, dass alle Entwickler miteinander kommunizieren.

### Wie beeinflusst CI langfristig die Produktqualität und den Workflow in einem Team?

CI beinflusst den Workflow vor allem, in dem es den Prozess verschnellert. Da ein wichtiger Bestandteil von CI das geben von Feedback ist, werden so Fehler minimiert und die Produktqualität weiter erhöht.

### Quellen:

1. Atlassian: _What is continuous integration?_. https://www.atlassian.com/continuous-delivery/continuous-integration
2. Fowler, M.: _Continuous Integration_. https://martinfowler.com/articles/continuousIntegration.html

## 3. Was ist Continuous Testing, und wie wird es umgesetzt?

Früher wurde in einer eigenen Testphase am Ende getestet, oft manuell. Das war langsam, und Entwickler bekamen erst nach Wochen Feedback [3]. Beim Continuous Testing laufen automatisierte Tests bei **jeder Änderung** in der Pipeline. Qualität wird von Anfang an eingebaut.

**Rolle im Entwicklungszyklus:** Zuerst laufen schnelle Unit-Tests bei jedem Commit, danach Akzeptanz- und Performance-Tests. Manuelle explorative Tests kommen erst am Schluss.

**Typische Testarten – die Testpyramide**:

![Testpyramide](image-6.png)

Unten stehen viele schnelle Unit-Tests, oben wenige langsame End-to-End-Tests. Tiefe Tests sind schnell und zeigen genau, wo ein Fehler liegt. Hohe Tests sind langsam und brüchig. Trotzdem braucht es End-to-End-Tests: Nur sie prüfen, ob das ganze System aus Sicht des Nutzers zusammen funktioniert, was Unit-Tests allein nicht zeigen. Darum schreibt man wenige davon, nur für die wichtigsten Abläufe [2].

**Effektivität sicherstellen:**

- **Code Coverage** (z. B. JaCoCo) zeigt, welcher Code bei den Tests ausgeführt wurde.
- **Mutation Testing** (z. B. PIT) baut absichtlich Fehler in den Code ein und prüft, ob die Tests sie bemerken. Hohe Coverage allein reicht nicht, denn ein Test ohne Assert erreicht Coverage, findet aber keinen Fehler.
- Flaky Tests werden nicht toleriert. Ein grüner Test soll wirklich „funktioniert“ bedeuten.

**Transfer P3:** JUnit-Tests laufen in GitHub Actions. Den Aufruf vom Ticket-Service zum Employee-Service prüfen wir mit einem Integrationstest, bei dem der Employee-Service z. B. durch WireMock ersetzt wird [2].

**Quellen**

1. DORA: _Test automation_. https://dora.dev/capabilities/test-automation/
2. Vocke, H.: _The Practical Test Pyramid_. https://martinfowler.com/articles/practical-test-pyramid.html
3. Humble, J.: _Test Automation_. https://continuousdelivery.com/foundations/test-automation/
4. Atlassian: _Types of software testing_. https://www.atlassian.com/continuous-delivery/software-testing/types-of-software-testing
5. JaCoCo: _Coverage Counters_. https://www.jacoco.org/jacoco/trunk/doc/counters.html
6. PIT: _Mutation Testing_. https://pitest.org/

## 4. Was ist eine Branching-Strategie, und welches sind die bekanntesten Ansätze?

Eine Branchingstrategie ist die Art und Weise, wie man Git-Branches organisiert und zusammenführt. Das wählen der richtigen Branching-Strategie ist wichtig, da nicht jede Strategie die gleichen Ziele verfolgt. 

### Warum sind Branching-Strategien für die Versionskontrolle wichtig?

Branching-Strategien sind wichtig, um eine klare Struktur zu haben. Branching Strategien reduzieren Konflikte beim Mergen und ermöglicht CI. Das Verfolgen einer guten Branching-Strategie verbessert ausserdem die Zusammenarbeit und stellt zuverlässige und qualitativ hochwertige Code Releases sicher.

### Wie beeinflussen unterschiedliche Strategien die Code-Organisation und den Arbeitsfluss in Teams?

Branching ermöglicht Entwicklerteams die einfache Zusammenarbeit innerhalb einer zentralen Codebasis. Entwickler können einfache Änderungen von anderen Entwicklern einarbeiten, an Features zusammenarbeiten und sicherstellen, dass ihr eigener Branch nicht zu weit vom Haupt-Branch abweicht.

### Welche Branching-Strategien werden häufig verwendet, und worin unterscheiden sie sich?

#### GitFlow

![GitFlow](image-3.png)

GitFlow ist einer der bekanntesten Branching Strategien.

* Main: Der Haupt-Branch. Enthält den offiziellen Release und die Release-History.
* Feature Branches: Dienen der Entwicklung neuer Features, die dann in Develop-Branches gemerged werden.
* Develop Branch: Alle Features für einen Release werden hier gesammelt und beim Entwicklungsende in einen Release Branch gemerged.
* Release Branch: Alle Features werden nochmal getestet und das Produkt wird für den Release vorbereitet. Wenn alles funktioniert, wird der branch released und auf Main gemerged.

#### GitHub Flow

![GitHub Flow](image-4.png)

GitHub Flow wird vor allem beim Entwickeln auf GitHub verwendet und ist sehr ähnlich zum GitFlow, jedoch gibt es manche Unterschiede.

1. Die Grundstruktur ist viel simpler.
2. Features werden ohne Release branch direkt auf den Master gemerged.
3. Ebenfalls gibt es keinen Develop Branch.
4. Zusätzlich gibt es einen Bugfix-Branch der unabhängig vom Feature Branch genutzt wird.

#### GitLab Flow

![GitLab Flow](image-5.png)

GitLab Flow wird vor allem auf GitLab verwendet und besteht aus 5 bzw 6 Branchen:

* Feature Branch: Gleich wie bei den anderen Flows, dient as Workspace für neue Funktionalitäten. Wenn ein Feature fertig ist, wird dieses in den Master gemerged.
* Master Branch: In diesem Flow nicht der root-branch. Features werden zuerst in den Master gemerged, jedoch noch nicht den Usern zugespielt.
* Staging: Dient als Testumgebung, die sehr ähnlich zur Produktionsumgebung ist. Wird ständig vom Main updated.
* Production: Root-Branch im Flow. Der einzige Branch, der direkt auf die Produktionsumgebung deployed.
* Hotfix: Normalerweise zwei Hotfix-Branches, zwischen Production und Staging und zwischen Staging und dem Master. Hier werden wichtige und evtl. Produktions-brechende Fehler behoben.

### Quellen

1. Patel, K.: _Git Branching Strategies: A Comprehensive Guide_. https://dev.to/karmpatel/git-branching-strategies-a-comprehensive-guide-24kh
2. GitHub Docs: _Branching strategies_. https://docs.gitlab.com/user/project/repository/branches/strategies/
3. About GitLab: _What is GitLab Flow?_ https://about.gitlab.com/topics/version-control/what-is-gitlab-flow/
4. git-flow next: _The "GitLab Flow" Workflow_. https://git-flow.sh/workflows/gitlab-flow/

## 5. Wie kann man Commits und Branches mit User Stories verknüpfen?

**Warum?** Ein Diff zeigt nur, _was_ sich geändert hat. Die verknüpfte User Story erklärt, _warum_ [5]. Das hilft beim Review, bei der Fehlersuche Monate später und bei Audits. Zudem werden Issues beim Merge automatisch geschlossen [1].

**Praktiken und Namenskonventionen:**

- **Branch-Name mit Issue-Nummer**, z. B. `53-theorieaufgabe-t3`. GitHub kann den Branch direkt aus dem Issue erstellen und verknüpft den späteren PR automatisch [2].
- **Issue in der Commit-Message referenzieren:** `#12` wird auf GitHub automatisch zum Link [3].
- **Closing Keywords** wie `Closes #12` oder `Fixes #12` im PR schliessen das Issue beim Merge in den Default-Branch [1].
- **Conventional Commits:** Format `typ(scope): beschreibung`, z. B. `feat(ticket): add validation` [4]. Laut Chris Beams soll der Betreff kurz und im Imperativ sein, der Body erklärt das Warum [5].

**Tool-Unterstützung:** GitHub und GitLab erkennen Issue-Nummern in Branches, Commits und PRs [1][6]. Jira arbeitet mit Keys wie `PROJ-123` im Branch-Namen oder in der Commit-Message [7].

**Transfer:** Unser Repo macht das schon (Branch `53-…`, PR #50). Wir schreiben zusätzlich konsequent `Closes #Nr` in die PRs.

**Quellen**

1. GitHub Docs: _Linking a pull request to an issue_. https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue
2. GitHub Docs: _Creating a branch for an issue_. https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-a-branch-for-an-issue
3. GitHub Docs: _Autolinked references_. https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/autolinked-references-and-urls
4. Conventional Commits 1.0.0. https://www.conventionalcommits.org/de/v1.0.0/
5. Beams, C.: _How to Write a Git Commit Message_. https://cbea.ms/git-commit/
6. GitLab Docs: _Crosslinking issues_. https://docs.gitlab.com/user/project/issues/crosslinking_issues/
7. Atlassian: _Reference issues in your development work_. https://support.atlassian.com/jira-software-cloud/docs/reference-issues-in-your-development-work/

## 6. Welche Merge-Strategien gibt es, und wann werden sie verwendet?

Welche Ansätze gibt es, um Änderungen aus einem Branch in einen anderen zu integrieren?

Wie beeinflussen unterschiedliche Merge-Strategien die Historie und die Nachvollziehbarkeit von Änderungen?
Unter welchen Umständen wird welche Strategie bevorzugt?

Es gibt verschiedene Methoden wie man zwei Branches kombinieren kann (Mergen). Dabei probiert git einen gemeinsamen Basis-Commit zu erstellen und und einen normalen Commit zu machen und die zwei Vorgänger-Commits gibt. Dabei gibt es verschiedene Arten wie man die mergen kann. 
### Fast Forward Merge
Dieser Merge ist möglich, wenn der Main Branch seit dem Abzweigen vom Feature-Branch keine neuen commits hat. Git verschiebt dann nur den Zeiger (HEAD) des Main Branches auf den Feature-Branch. Ein Merge-Commit entsteht nicht, und der Verlauf bleibt linear. 

***Wann sollte man diesen Merge anwenden.*** Wenn auf dem Main Branch keine neuen Commits dazugekommen sind, seit der Feature-Branch erstellt wurde. Ist auch Ideal für Kollaborative arbeit.

![Fast-Forward Merge](https://media.geeksforgeeks.org/wp-content/uploads/20260227120228931463/fast_forward_merge.webp)


### Three Way Merge
Wenn auf beiden Seiten neue Commits gemacht worden sind, sucht Git den gemeinsamen alten gemeinsamen Commit und legt einen neuen Merge-Commit dazu. Dabei bleibt in der Commit History beider Zweige auf Main. 

***Wann sollte man diesen Merge anwenden.*** Für Hotfixes und um eine detailierte History auf zu erhalten.
![Three-Way Merge](https://media.geeksforgeeks.org/wp-content/uploads/20260227120248962780/recursive_merge.webp)

###  Squash Merge
Alle Commits des Feature-Branch werden als ein einziger Commit im Main dargestellt, also die einzelnen commits vom Feature-Branch verschwinden.

***Wann sollte man diesen Merge anwenden.*** Ist es Ideal für Projekte die Länger gehen und grösser sind.Auch wenn man in der Unordnung viele kleine Commits hat. Er hilft, die Commit History sauber zu halten.

### Rebase
Hier werden die Commits vom Feature-Branch auf den Main Branchgesetzt. Das Resultat ist, dass es ein linearen Verlauf gibt ohne Merge-Commits, dabei wird die Historie aber umgeschrieben.

***Wann sollte man diesen Merge anwenden.*** Wenn man einen linearen Verlauf ohne Merge-Commits möchte.

![Rebase](https://www.akros.ch/wp-content/uploads/2025/07/3.-after-rebase2.png)

Quellen
https://dev.to/aws-builders/merging-strategies-handling-conflicts-like-a-pro-4d0h
https://www.akros.ch/git-merge-strategien-sauberer-code-beginnt-im-repository/
https://www.datacamp.com/de/tutorial/git-merge?dc_referrer=https%3A%2F%2Fwww.google.com%2F
https://medium.com/agileactors/branching-and-merging-strategies-371ff36b5a55
https://www.geeksforgeeks.org/git/merge-strategies-in-git/

Bilder
https://media.geeksforgeeks.org/wp-content/uploads/20260227120228931463/fast_forward_merge.webp
https://media.geeksforgeeks.org/wp-content/uploads/20260227120248962780/recursive_merge.webp
https://www.akros.ch/wp-content/uploads/2025/07/3.-after-rebase2.pn


## 7. Was ist Semantic Versioning, und wie wird es eingesetzt?

**Wie hilft SemVer?** Die Versionsnummer zeigt, welche Art von Änderung ein Release enthält. Nutzer können so gezielt sagen, welche Versionen sie akzeptieren, z. B. „ab 3.1.0, aber unter 4.0.0“. Das verhindert die „Dependency Hell“ [1].

**Konventionen** – Format `MAJOR.MINOR.PATCH` [1]:

|Teil|Erhöhen bei|Beispiel ab 1.4.2|
|---|---|---|
|MAJOR|inkompatibler API-Änderung|2.0.0|
|MINOR|neuer, kompatibler Funktion|1.5.0|
|PATCH|kompatiblem Bugfix|1.4.3|

- `0.y.z` bedeutet Entwicklungsphase: Die API ist noch nicht stabil. `1.0.0` ist die erste stabile API [1].
- Pre-Releases wie `1.0.0-rc.1` stehen vor der normalen Version [1].
- Ein veröffentlichter Release wird nie verändert [1]. Bei Maven ist `-SNAPSHOT` der veränderliche Entwicklungsstand, z. B. `1.0-SNAPSHOT` [3].
- In npm erlaubt `^1.0.0` Minor-Updates, `~1.0.0` nur Patch-Updates [2].

**Warum wichtig?** SemVer ist ein Versprechen an die Nutzer der API: Minor- und Patch-Versionen machen nichts kaputt, eine neue Major-Version warnt vor nötigen Anpassungen [1]. Mit Conventional Commits lässt sich die Version sogar automatisch bestimmen: `fix` ergibt PATCH, `feat` ergibt MINOR, `BREAKING CHANGE` ergibt MAJOR [4].

**Transfer:** Der Employee-Service ist bei `1.2.3`. Benennen wir das JSON-Feld `skilllevel` in `skillLevel` um, bricht das den Ticket-Service. Die nächste Version ist daher `2.0.0`.

**Quellen**

1. Semantic Versioning 2.0.0. https://semver.org/lang/de/
2. npm Docs: _About semantic versioning_. https://docs.npmjs.com/about-semantic-versioning
3. Maven: _Getting Started Guide_. https://maven.apache.org/guides/getting-started/index.html
4. Conventional Commits 1.0.0. https://www.conventionalcommits.org/de/v1.0.0/

## 8. Welchen Unterschied haben Mono- und Multirepo-Ansätze im Kontext von Microservices?

![Mono- vs Multirepo](Untitled.png)

**Unterscheide Organisation von Code:** 

Im Monorepo-Ansatz werden alle Microservices in einem einzigen Repository abgelegt. Beim Multirepo-Ansatz wird wiederum für jeden Microservice ein eigenes Repository erstellt. 

**Vor-/Nachteile Entwicklung und Wartung Microservices:**

- **Vorteile Mono:**

Ein Monorepo erlaubt für zentralisiertes Abhängigkeitsmanagement und Kontrolle über Versioning. 

Man braucht ausserdem nur eine CI/CD Pipeline für alle Microservices, was einfacher zu bauen und managen ist. 

Es ist auch einfacher, Änderungen gleichzeitig über mehrere Services zu machen.

Genutzte Libraries können von mehreren Services gleich benutzt werden, ohne dass Code oder Abhängigkeiten dubliziert und mehrmals erstellt werden muss.

- **Nachteile Mono:**

Monorepos erschweren Skalierbarkeit, da grosse Repositories langsam und umständlich zu managen sind. 

Alle Services in einem Repo zu haben erhöht ausserdem Komplexität und man riskiert, auf Merge Konflikte zu stossen.

- **Vorteile Multi:**

Jedes Team kann unabhängig an den jeweiligen Services arbeiten, ohne einander in die Quere zu kommen.

Skalierbarkeit wird durch Multirepos möglich und es wird einfacher, die grösse der Repositories zu managen.

Die Services werden voneinander getrennt und arbeiten unabhängig, was das Risiko von Problemen und Systemweiten Ausfälle minimiert.

- **Nachteile Multi:**

Abhängigkeiten werden schwieriger zu verwalten, da diese jetzt für jeden Service sepperat aufgesetzt werden müssen.

Man riskiert ausserdem, dass Code zwischen den Repos dubliziert existert und Inkonsistenzen werden schwieriger einzuschränken.

Während man in einem Mono-Repo einfach alle Microservices miteinander testen kann, arbeiten Microservices in Multirepos mit APIs und anderen Schnittstellen, was testen von Interaktionen zwischen den Services massiv erschwert.

**Einfluss auf Skalierbarkeit, Zusammenarbeit und Abhängigkeiten zwischen Teams:**

Multirepos ermöglichen einfachere Skalierbarkeit über Monorepo. Man könnte denken, dass Zusammenarbeit in Monorepos simpler ist, da Teams direkt in der gleichen Umgebung arbeiten. Jedoch kann es passieren, dass sich diese gegenseitig "Auf die Füsse treten" und Merge-Konflikte können deswegen häufiger werden. Wie schon bei den Vergleichen gesagt sind Abhängigkeiten bei Monorepos einfacher zu nutzen, da diese nur ein einziges mal aufgesetzt werden müssen.

**Quellen**

1. abp: _Microservice Solution: Mono-repo vs Multiple Repository Approaches_. https://abp.io/docs/latest/solution-templates/microservice/mono-repo-vs-multiple-repository-approaches

## 9. Was ist ein Artifact-Repository, und welche Aufgaben erfüllt es?

**Rolle:** Ein Artifact-Repository speichert die Ergebnisse von Builds versioniert an einem zentralen Ort und verteilt sie [1][2]. Maven unterscheidet das **lokale** Repository (`~/.m2`) auf dem eigenen Rechner und **Remote-Repositories** wie Maven Central oder ein firmeninternes Repository [1]. Tools wie Nexus kennen drei Typen [4]:

- **Hosted:** eigene Artefakte
- **Proxy:** Cache für externe Repositories
- **Group:** mehrere Repositories unter einer URL

**Typische Artefakte:** JAR/WAR-Dateien, Docker-Images, npm- oder PyPI-Pakete und Helm Charts [2][4][5].

**Warum wichtig für CI/CD?**

- **Build once, deploy many:** CI baut und testet das Artefakt einmal. Genau dieses Artefakt geht in alle Umgebungen. Ein Neubau für die Produktion wäre nicht derselbe getestete Stand.
- **Unveränderlichkeit:** Releases werden nicht überschrieben, im Gegensatz zu SNAPSHOTs.
- **Geschwindigkeit und Sicherheit:** Ein Proxy-Cache beschleunigt Builds, und Zugriffsrechte regeln, wer veröffentlichen darf [1][2].

**Abgrenzung:** Ein _Actions-Artefakt_ in GitHub dient dazu, Dateien zwischen Jobs eines Workflows weiterzugeben, und wird nur begrenzt aufbewahrt. Eine Package-Registry wie GitHub Packages speichert Pakete dauerhaft für andere Projekte [3][2].

**Transfer P3b:** Wir veröffentlichen das JAR mit `mvn deploy` auf GitHub Packages (`https://maven.pkg.github.com/OWNER/REPO`). Die Pipeline authentifiziert sich dabei mit dem `GITHUB_TOKEN` [2].

**Quellen**

1. Maven: _Introduction to Repositories_. https://maven.apache.org/guides/introduction/introduction-to-repositories.html
2. GitHub Docs: _Introduction to GitHub Packages_ / _Apache Maven registry_. https://docs.github.com/en/packages/learn-github-packages/introduction-to-github-packages
3. GitHub Docs: _Store and share data_. https://docs.github.com/en/actions/tutorials/store-and-share-data
4. Sonatype: _Repository Types_. https://help.sonatype.com/en/repository-types.html
5. Docker Docs: _Docker Hub_. https://docs.docker.com/docker-hub/

## KI-Nachweis
KI-Tool: Claude (Anthropic), Modell Claude Opus 5.5

Zweck der Nutzung: Quellen zu den Themen 1, 3, 5, 7 und 9 finden und abfragen, nach Tutor Modell Instruktionen in diesem Projekt.

Promptauszug oder Kurzfassung: In dem file unter KI-Prompte Directory

Wichtigste KI-Antwort: Alle Antworten und abfragen zum lernen.

Übernommene Vorschläge: Struktur pro Thema (Erklärung, Quellen, Transfer zum Projekt), Testpyramide als Diagramm, SemVer-Beispiel skilllevel → skillLevel = 2.0.0.

Angepasste oder verworfene Vorschläge: Eigentlich keine, die AI hat es gut nach den Guidelines die wir ihr gegeben haben von der TBZ KI Guidelines gehalten.
