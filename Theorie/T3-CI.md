# Continous Integration

Themen¶
1. Was ist Continuous Integration (CI) und wie wird es umgesetzt?¶
Welche Bedeutung hat Continuous Integration im Softwareentwicklungsprozess?
Welche technischen Prozesse und Werkzeuge ermöglichen eine erfolgreiche Implementierung von CI?
Welche Rolle spielt CI in der Automatisierung und Zusammenarbeit in Teams?
2. Was sind die Vor- und Nachteile von CI?¶
Welche Vorteile bringt die Einführung von CI für die Softwareentwicklung?
Welche Herausforderungen können bei der Implementierung und im Betrieb von CI auftreten?
Wie beeinflusst CI langfristig die Produktqualität und den Workflow in einem Team?
3. Was ist Continuous Testing, und wie wird es umgesetzt?¶
Wie unterscheidet sich Continuous Testing von traditionellen Testmethoden?
Welche Rolle spielt Continuous Testing im Entwicklungszyklus?
Welche Arten von Tests werden dabei typischerweise automatisiert, und wie wird ihre Effektivität sichergestellt?
4. Was ist eine Branching-Strategie, und welches sind die bekanntesten Ansätze?¶
Nehmen Sie spziell den trunk based Ansatz in den Vergleich auf.
Warum sind Branching-Strategien für die Versionskontrolle wichtig?
Wie beeinflussen unterschiedliche Strategien die Code-Organisation und den Arbeitsfluss in Teams?
Welche Branching-Strategien werden häufig verwendet, und worin unterscheiden sie sich?
5. Wie kann man Commits und Branches mit User Stories verknüpfen?¶
Warum ist es sinnvoll, Codeänderungen mit User Stories zu verknüpfen?
Welche Praktiken und Namenskonventionen können helfen, diese Verknüpfung effektiv umzusetzen?
Wie unterstützen Tools die Verbindung zwischen Aufgabenmanagement und Code-Repositories?
6. Welche Merge-Strategien gibt es, und wann werden sie verwendet?¶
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

7. Was ist Semantic Versioning, und wie wird es eingesetzt?¶
Wie hilft Semantic Versioning bei der Verwaltung von Software-Versionen?
Welche Konventionen werden bei Semantic Versioning angewendet?
Warum ist Semantic Versioning wichtig für die Kompatibilität und Kommunikation von Änderungen?
8. Welchen Unterschied haben Mono- und Multirepo-Ansätze im Kontext von Microservices?¶
Wie unterscheiden sich Mono- und Multirepo-Ansätze in der Organisation von Code?
Welche Vor- und Nachteile haben beide Ansätze speziell für die Entwicklung und Wartung von Microservices?
Wie beeinflussen die Ansätze die Skalierbarkeit, Zusammenarbeit und Abhängigkeiten zwischen Teams?
9. Was ist ein Artifact-Repository, und welche Aufgaben erfüllt es?¶
Welche Rolle spielt ein Artifact-Repository in der Softwareentwicklung und im Bereitstellungsprozess?
Welche Arten von Artefakten werden typischerweise in einem Repository verwaltet?
Warum ist ein Artifact-Repository wichtig für CI/CD-Pipelines?
