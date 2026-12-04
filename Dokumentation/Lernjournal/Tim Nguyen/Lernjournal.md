

## Start Modul 324 13.11.2026
### Heutiges Thema
Heute Haben wir eine einführung in das Modul M324. Es wurde erklärt was DevOps ist.

### Aktivitäten 
Unsere Gruppen wurden bestummen und wir haben das GitHub Repository Initalisiert und uns für die Technologien entschieden. Zudem haben wir naming convention für die Branches erstellt den Zeitplan und Zeitlogging.

### Gelerntes
Development Operations (DevOps) ist nicht nur CI/CD Pipelines und Testing sondern, man hat so 3 Kategorien es gibt Kultur (Zusamenarbeit), Automatisierung und Stabilität (CI/CD 
, Testing, Infrastructur) und dann gibt es noch Speed und agilität (Monitoring/Zyklen/bugfixes udn feedback) Man kann bei GitHub die Branches direkt bei den Issues erstellen und hat bei den Branches auch die ID der PBI oder Userstorys in Namen drin. 

### Parralelle
Was ich komisch finde oder woran ich nie gedacht habe ist das ich bei meinem Kundenprojekt nie Branches mit ID habe für die einzelnen Userstorys was Komisch ist.

### Verbesserung / Ideen für Firma
Ich werde mal Fragen was die Naming Convention von unseren Branches sind da die den Feature namen haben aber wir nicht wissen welche Userstorys da drin sind und warum wir nicht PBI dort drin haben, da man auch Testing direkt dortdrin machen kann.



## DevOps-Kultur 27.11.2026

### Heutiges Thema
DevOps-Kultur
- CALMS
- The Three Ways

### Aktivitäten
- Lesen von T1 ()
- Bearbeitung vom T2

### Gelerntes
Für schnelle Deployments muss man Fehler akzeptieren. Es sollte erlaubt sein, Fehler zu machen. Das hat mich überrascht, weil in der Businesswelt sonst alles perfekt sein soll.

Ausserdem sollte man die Grösse der Deployments anpassen. Besser sind viele Releases mit kleineren Änderungen als ein grosses Deployment, das über einen längeren Zeitraum entstanden ist. Bei grossen Deployments treten eher unvorhergesehene Probleme auf.

### Parallelen
In meinem Betrieb haben einige Personen die Unit-Tests bei Deployments auskommentiert weil es sonst nicht die changes akzeptiert. Die Kommunikation hat gefehlt.

### Verbesserungen / Ideen für die Firma
- Wege finden, wie man Mitarbeitende ermutigt, laufend Verbesserungen anzustossen.
- Zeiten messen: wie lange es bis zum Deployment auf Prod dauert und wie lange es vom Kundenfeedback bis zum Deployment dauert. So sieht man, ob unser Prozess effektiv ist und wo es Probleme gibt.
- Deployments kleiner halten.

### Reflexion zur Gruppenarbeit
Bei T1 und T2 waren wir ineffizient. Wir haben den Auftrag falsch verstanden und die Arbeit zu spät aufgeteilt. Deshalb mussten wir den Rest am Abend noch fertig machen. Ausserdem haben wir mehr an den Verbesserungen vom letzten Mal gearbeitet als am eigentlichen Auftrag. Wir haben auch nicht miteinander gesprochen, und alle haben das ganze T1 gelesen.

Nächstes Mal würde ich den Auftrag zuerst im Team anschauen und die Arbeit von Anfang an aufteilen. Alle Aufträge sind in der Unterrichtszeit gut machbar, aber wir müssen anders aufteilen und anders vorgehen. Es zeigt sich, dass man auch im vierten Lehrjahr eine einfache Aufgabe nicht schafft, wenn das nicht weiss wie man vorgeht.



### Begriffe gelernt:
Lead Time = Die Zeit von der Anforderung des Kunden, bis die Änderung live ist und der Kunde sie nutzen kann. Je kürzer, desto besser.

DORA-Metriken = Kennzahlen, mit denen man misst, wie gut ein Team Software ausliefert. Die vier klassischen sind: wie oft deployt wird (Deployment Frequency), wie lange es vom Commit bis zur Produktion dauert (Lead Time for Changes), wie viele Deployments Fehler verursachen (Change Failure Rate) und wie schnell man nach einem Ausfall wieder läuft (Time to Restore).

WIP-Limite (Work In Progress-Limite) = Eine Obergrenze dafür, wie viele Aufgaben gleichzeitig in Bearbeitung sein dürfen. So fängt man nicht zu viel auf einmal an, sondern erledigt die Aufgaben zuerst fertig.

Integrationstests = Tests, die prüfen, ob mehrere Teile der Software richtig zusammenarbeiten, zum Beispiel ob die App korrekt mit der Datenbank kommuniziert.

Systemtests = Tests, die die ganze Software als Gesamtsystem prüfen, so wie sie später läuft. Sie sind langsamer als Unit- und Integrationstests.

Akzeptanztests = Tests, die prüfen, ob die Software das macht, was der Kunde verlangt hat. Die Frage ist also nicht nur „funktioniert es?“, sondern „ist es das Richtige?“.

Silo = Teams, die nur in ihrem eigenen Bereich arbeiten, nicht wissen, was die anderen Teams machen, und nicht mit ihnen kommunizieren.


