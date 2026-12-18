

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




## Branching Strategien 04.12.2026

### Heutiges Thema
- Branching Strategien erstellen
- Plenum (Papier Schiff Experiment)

### Aktivitäten
- Erstellung D2 (Branching Konzept erstellen im Projekt)
- Erstellung T3 (Branching Strategien)
- Plenum (Papier Schiff Experiment)

### Gelerntes

Wir haben uns Branching strategien angeschaut. Genauer angeschaut habe ich den GitHub Flow, denn ich habe festgestellt das wir unser Projekt schon auf anhand diesen Konzept unsere Branches haben. 
![alt text](pictures/githubflow.png)
https://dev.to/karmpatel/git-branching-strategies-a-comprehensive-guide-24kh#gitflow



### Parallelen
Dank der SemVer weiss ich auch, im **Betrieb**, wie gross ein Update ist und ob ich danach genauer prüfen muss. Auch bei **Games** sehe ich an der Versionsnummer, ob ein Update nur ein kleiner Patch, ein neues Feature oder ein grosses Update ist.




### Verbesserungen / Ideen für die Firma
- Ich habe Meetings mit meinen PM gehalten, um alle Punkte die ich am Tag 1 und Tag 2 vom Modul als verbessungen aufgeschrieben habe für verbesserungen. 

Daraus hat sich heraus gestellt, dass uns die DevOps Culture fehlt. (Wir kommentieren Unit Tests aus um Piplines (automatisieren unsere Fehler/keine Kommunikaition) Wir ermutigen nicht leute um sich zu verbessern. Es gibt keine Fingerpointing Culture, aber es hat eine gewisse Silo Kultur zumindest unter den arbeitern, aber nicht bei den Chefs)

- Work-In-Progress-Limite (W.I.P) in der Firma Implementieren. Da es Bottelnecks gibt und nur 1 Person testing macht.

- Ich habe als Scrum Master nun auch ein Board erstellt wo wir sehen wie viele Story points sehen für einen sprint pro technologie, da nur 1 person testing macht damit sehen wir wo es hilf bedarf hat.



### Kritische Reflexion
#### Experiment Papierflieger
Wir haben mehrere Durchläufe gemacht einmal mit **Pull** und einmal mit **Pull und wait** bei beiden hatten wir trotzdem das gleiche Problem unzwar der Bottleneck. Beim ersten durchlauf wo wir genau nur einen bauten gab es noch kein Problem doch als wir viele erledigten mussten hatten wir extremst probleme bei einer Person, da der schritt bei der Person komplexer war und zudem noch viel war. Die letzte Person hat quasi nichts gemacht und die Person in der mitte war ausgelastet. Ich würde nächstes mal den Probe durchlauf nutzen um die Zeit bei den EINZELNEN Stationen zu messen und anhand dessen die Arbeit aufteilen.

#### Betrieb
Wir haben einige Punkte angeschaut und haben festgestellt das an unserem Projekt noch einiges zu verbessern gibt Vorallem in der Kultur und voransgehensweise. Ich habe in diesem Modul das erste mal gelernt das Lernjournal auch in meinem Betrieb anzuwenden. Theorie ist gut aber wenn man diese Im Betrieb anwenden kann ist es extremst hilfreich die Probleme und Kultur zu verstehen. Denn um die Kultur zu verstehen muss man die Probleme der Gründer der Kultur verstehen und sich in die Lage versetzten, denn die Gründer hatten genau die gleichen Probleme wie ich Momentan im Betrieb.


### Begriffe gelernt:
SemVer = ist ein Standard für Versionsnummern im Format MAJOR.MINOR.PATCH, an dem man direkt erkennt, ob ein Update inkompatible Änderungen, neue Funktionen oder nur Bugfixes verbessert worden ist.



## Korrektur der Theoriearbeit 04.12.2026

### Heutiges Thema
- Anfang des Projektes
- Verbesserung der Dokumente


### Aktivitäten
- Verbesserung des T2 Dokumentes.
- Team Meeting mit Lehrer

### Gelerntes
Heute habe ich mir vorgenommen T2 zu verbessern. Dafür habe ich Ai verwendet, Ich habe Claude gefragt wie anhand des Feedbacks vom Lehrer, an welchen Punkten ich noch Präzisieren muss und welche Stellen an meiner Dokumentation ungenau sind. 

Das Team gespräch mit Herr Pangri hat mich persönlich bereichert. Die momentane Situation in meinem Betrieb ist nicht so ideal, vorallem nachdem ich die einen Einblick in die Konzepte und Philosophie von DevOps hatte. Die Kernfrage die Pangri zu meiner Situation gestellt hat ist will mein Team die Komunikation verbessern? Meine Situation ist wie folgt: Es gibt zwei Silos innerhalb eines Teams. Wir kommunizieren nicht, beispiel es werden Unit Test auskommentiert ohne das die Person, welche diese tests schreibt informiert wird. Diese zwei Silos entstehen, weil ein Team Extern ist und remote von Indien aus arbeitet. Das Interne ist vor ort. Herr Pangri hat vorgeschlagen ein Teamwork Workshop zu machen, jedoch meinte er es macht nur sinn wenn das Team vor Ort ist.  


### Verbesserungen / Ideen für die Firma
Ich bin mir sehr unsicher, ob es sinn macht die DevOps Kultur bezüglich dem Teamwork in meiner Firma weiterführen. 


### Kritische Reflexion
#### Betrieb
Ich muss mich nun entscheiden wie und ob es sinn macht die DevOps ***Kultur*** probiere zu pushen. Ich halte es aber nicht sinnvoll, werde jedoch nochmals mit meinem PM sprechen bezüglich des Themas. 





## 18.12.2926

### Heutiges Thema
- Anfang des Projektes
- Erstmal Richtig das Projekt zu lesen


### Aktivitäten
- Verbesserung des T2 Dokumentes
- Team Meeting mit Lehrer


Test driven Development ist gut, da eine gruppe abhängigkeiten hat aber da durch das wir api contracts bestimmen und somit wissen wie die contracts aussehen haben wir keine abhängigkeiten.




Shift Left = Fehlerkultur den so früh wie möglich am anfang zu tests zu machen Unit tests den je später der die fehler erkannt werden desto teurer werden exponentiel

SHIFT left weil die entwicklung von links (dev) nach rechts (endkunden gehen) 

