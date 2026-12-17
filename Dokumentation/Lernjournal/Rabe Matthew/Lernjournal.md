# Lernjournal

## 13.11.2026

### Positiv

Ich habe schnell eine Gruppe gefunden und mit ihr sofort begonnen, das initiale Setup zu planen.

Wir haben bereits das Haupt-Repository erstellt und Platzhalter für Dokumentation, Code und Theorie hinzugefügt. Ich selbst habe dazu beigetragen, indem ich eine Claude-Markdown-Datei und einen Claude-Ordner hinzugefügt habe, der Informationen enthalten wird, die weiteren Kontext zum Projekt liefern. Die CLAUDE.MD-Datei basiert auf einem anderen Projekt, an dem ich gearbeitet habe, und legt klar fest, was der Agent in diesem Projekt tun darf und was nicht. Unterstützt wird dies durch Dokumentation der Lehrperson, insbesondere [Promptbibliothek M324](../../../.claude/Promptbibliothek_M324.md) und [KI-Nutzungsrahmen M324](../../../.claude/KI-Nutzungsrahmen_M324.md), die ich ebenfalls eingebunden habe, um sicherzustellen, dass Claude uns nur unterstützt und Hilfe bietet, anstatt die Arbeit für uns zu erledigen.

Es war recht interessant zu erfahren, was sonst noch zum Umfang von DevOps gehört, insbesondere die Themen Kultur und Teamarbeit. Allerdings habe ich keine neuen Erkenntnisse gewonnen, die ich nicht bereits aus meiner Arbeit und dem bisherigen Unterricht kannte.

### Negativ

Ich habe die Projektbeschreibung ([Projekt 4: Ticketsystem](../../../.claude/Projekt4_Ticketsystem.md)) erst gegen Ende der Lektion gelesen und dabei gemerkt, dass in diesem Projekt eine Microservice-Architektur verwendet wird. Das ist zwar nicht grundsätzlich schlecht, da wir uns noch in der initialen Setup-Phase befinden und beim nächsten Mal Anpassungen vornehmen können. Trotzdem hätte ich das früher ansprechen sollen, damit wir das Repository und weitere Repos entsprechend hätten vorbereiten können.

## 27.11.2026

### Positiv

Am zweiten Tag habe ich mehr über andere Aspekte von DevOps erfahren, insbesondere über die Kultur und das Team. Die Einweisung in die CALMS- und „Three Ways“-Prinzipien war sehr aufschlussreich, da sie mir die Bedeutung von Transparenz und Zusammenarbeit zwischen Teams und Teammitgliedern viel deutlicher vor Augen geführt hat.

Das Team hat sich mittlerweile besser an den GitHub-Flow (Issues, Branches, Pull Requests) gewöhnt, und wir verfügen über ein einfaches, übersichtliches System, wie Issues zu bearbeiten sind und wer die aus diesen Issues resultierenden Pull Requests prüfen soll.

Ich persönlich habe die Vorgehensweise und den Ort, an dem wir alle im Projekt verwendeten KI-Prompts dokumentieren, überarbeitet und eine Vorlage für das Team erstellt. Anschließend haben Tristan und ich das Lösungsdokument für T1 verfasst und es vor 20:00 Uhr zusammengeführt.

### Negativ

Leider gingen wir davon aus, dass jedes Teammitglied seine eigene Kopie der Dokumente T1 und T2 erstellen müsse, wodurch wir während des Unterrichts viel Zeit damit verloren haben, das Material durchzuarbeiten. Erst später konnten wir dies mit dem Lehrer klären; daraufhin teilten wir die Arbeit untereinander auf, um sie zu erledigen. Da wir nicht genug Zeit hatten, um sie während des Unterrichts fertigzustellen, mussten wir um zusätzliche Zeit bitten, um sie noch vor Ende des Tages abzuschliessen.

### Fazit

Wir müssen die Aufgaben klar verteilen und früh bestimmen, wer ist für welche Aufgabe verantwortlich, da es gibt viel zu tun and viel zu lernen. Das würde uns ganz klar am Schluss der Tag mit unserer Meeting.

## 04.12.2026

### Positiv

Ich habe die ersten Repos für die Microservices hinzugefügt und die Struktur sowie den Inhalt unserer Dokumentation weiter verbessert; ausserdem habe ich dazu beigetragen, in der Diskussion Klarheit darüber zu schaffen, wer welche Aufgaben übernimmt.

Ich muss noch prüfen, ob sich Änderungen an den Microservice-Repos nicht auf das Meta-Repo auswirken. Ich habe dies lokal so eingerichtet und ein spezielles Skript zum Abrufen von Updates hinzugefügt, kann dies jedoch nicht für meine Teammitglieder garantieren. Dies muss ich noch überprüfen und verifizieren.

### Negativ

Ich hatte Schwierigkeiten, die Submodule richtig einzurichten, damit die Microservice-Repos zum Haupt-Meta-Repo hinzugefügt werden konnten. Der Hauptgrund dafür lag in meiner lokalen Umgebung, da ich sowohl Windows als auch WSL nutze, die beide über eigene Umgebungseinstellungen und SSH-Schlüssel verfügen. Das hat mich Zeit gekostet, die ich sonst für die weitere Verbesserung der Dokumentation und die Einrichtung der Microservice-Repos hätte nutzen können.

### Fazit

Was das Experiment „Push“ vs. „Pull/Wait“ mit Papierbooten angeht: Wären das Experiment und die Zeitmessungen noch einige Male über einen längeren Zeitraum hinweg durchgeführt worden, hätten die Ergebnisse eher den Erwartungen entsprochen als dies tatsächlich der Fall war. Zudem gab es einige zusätzliche Faktoren, wie zum Beispiel ein Missverständnis an der letzten Station darüber, wie das Papierboot entfaltet werden sollte, was zu weiteren Verzögerungen während der „Pull/Wait“-Runde führte. Für mich ähnelte die Erfahrung eher „Push/Wait“ als „Pull/Wait“. Ansonsten habe ich meinen Teil ohne Probleme erledigt.

## 11.12.2026

### Positiv

Die Projekte für beide Microservices wurden ordnungsgemäß initialisiert und können nun bearbeitet werden. Wir haben besprochen, welche Aufgaben als Nächstes anstehen, und uns auf die folgenden zwei entschieden:
- Erstellung des Datenmodells für beide Services (Benutzermodell und Ticketmodell)
- Der API-Vertrag, der zwischen beiden Services zum Einsatz kommen wird.

Neben der fortlaufenden Dokumentation sind unsere Ziele für die absehbare Zukunft klar definiert.

Ausserdem haben wir einige zusätzliche Technologien geklärt, die im Projekt zum Einsatz kommen werden (Message Broker und Logging/Tracing).

### Negativ

Wir mussten die Wahl des Datenbankmanagementsystems überdenken, da das ursprünglich vorgesehene System nicht zum Profil und zu den Anforderungen des Projekts passte. Da noch keine Codeänderungen vorgenommen und noch keine Datenmodellierung durchgeführt worden waren, hatte diese Änderung nur einen geringen Einfluss auf den Zeitplan und die Projektressourcen.

### Fazit

Insgesamt haben wir weitere Fortschritte erzielt, und ich nutze bereits die bereitgestellten Tools zum Erstellen und Verwalten von Issues, Branches und Pull Requests. Mit der Kanban-Methodik bin ich von meinem Arbeitsplatz her gut vertraut, und sie erleichtert es mir erheblich, dieses Projekt zu verfolgen und zu verwalten.

Ich freue mich darauf, mit der eigentlichen Programmierung der Microservices zu beginnen, und nehme mir vor, dafür zu sorgen, dass sich unsere Dokumentation im Laufe des Projekts weiter verbessert.
