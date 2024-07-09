Wilkommen zum M426 Biztrips wiki von Nino, Gino und Ewan.

# Projekt Biztrips

## Projektübersicht

Das Team hat agile Methoden nach dem Scrum-Framework verwendet. Es gibt einen Projektleiter(Ewan) und zwei Hauptprogrammierer: einen für das Frontend(Gino) und einen für das Backend(Nino). Das Branching-System basiert auf Git Flow.

## Der Auftrag

Unser Team hat die Aufgabe erhalten, ein Projekt zu übernehmen und es mit einer eigenen Idee weiterzuentwickeln. Die Umsetzung dieser Idee erfolgt nach agilen Methoden. Die gesamte Dokumentation unseres Vorgehens soll auf GitHub sein.

## Team

- **Projektleiter**: Verantwortlich für die Koordination des Teams, die Organisation der Sprints und die Sicherstellung, dass das Projekt im Zeitplan bleibt.
- **Frontend-Hauptprogrammierer**: Zuständig für die Entwicklung der Benutzeroberfläche und die Interaktion des Nutzers mit der Anwendung.
- **Backend-Hauptprogrammierer**: Verantwortlich für die serverseitige Logik, Datenbankanbindungen und die Implementierung der API.

## Entwicklungsprozess

### Scrum Framework

Das Team arbeitet in Sprints, typischerweise eine Woche lang, mit Stand-up-Meeting, Sprint-Planung, Sprint-Review und Retrospektiven. Die tasks für das board wurden im team anhand von den Use Cases erstellt. 
Die Use Cases sind unter dem Abschnitt use cases in diesem Wiki zu sehen.
Das board ist unter Github Projects zu sehen.

1. **Sprint Planning**: Planung der Aufgaben für den nächsten Sprint.
2. **Sprint Review**: Präsentation der Ergebnisse des Sprints.
3. **Sprint Retrospective**: Reflexion über den vergangenen Sprint und Verbesserungsvorschläge.

### Sprint Restrospective Beispiele

#### Use Cases
**Auf diese Use Cases haben wir uns als Team bei der Ideesuchung geeiningt.**

### Use Case 1: Geschäftsreisen speichern und anzeigen

#### Akteure
- **Benutzer**: Der Hauptakteur, der seine Geschäftsreisen speichern möchte.
- **Webseite**: Das System, das den Benutzer bei der Speicherung und Anzeige der Reisen unterstützt.

#### Vorbedingungen
- Der Benutzer hat ein Konto erstellt und ist eingeloggt.

#### Nachbedingungen
- Die Geschäftsreisen des Benutzers sind gespeichert und beim nächsten Einloggen sichtbar.

#### Haupterfolgsszenario

1. **Reise speichern**
    - Der Benutzer navigiert zur Liste der Destinationen.
    - Der Benutzer wählt eine Destination aus und klickt auf "Geschäftsreise speichern".
    - Die Webseite speichert die ausgewählte Destination in der Liste der Geschäftsreisen des Benutzers.

2. **Reisen anzeigen**
    - Der Benutzer loggt sich das nächste Mal ein.
    - Die Webseite zeigt die Liste der gespeicherten Geschäftsreisen auf der Startseite oder einem speziellen Dashboard an.

#### Alternativen und Ausnahmen

- **Speicherfehler**
    - Falls das Speichern der Geschäftsreise fehlschlägt, zeigt die Webseite eine Fehlermeldung an und ermöglicht dem Benutzer, es erneut zu versuchen.

---

###Use Case 2: Neue Destinationen hinzufügen

#### Akteure
- **Benutzer**: Der Hauptakteur, der neue Destinationen hinzufügen möchte.
- **Webseite**: Das System, das den Benutzer bei der Eingabe und Speicherung der neuen Destinationen unterstützt.

#### Vorbedingungen
- Der Benutzer hat ein Konto erstellt und ist eingeloggt.

#### Nachbedingungen
- Die neue Destination ist in der Liste der Destinationen gespeichert und für den Benutzer sichtbar.

#### Haupterfolgsszenario

1. **Neue Destination hinzufügen**
    - Der Benutzer navigiert zur Seite mit der Liste der Destinationen.
    - Der Benutzer klickt auf "Neue Destination hinzufügen".
    - Die Webseite fordert den Benutzer auf, Informationen zur neuen Destination einzugeben (z.B. Name, Land, Beschreibung).
    - Der Benutzer gibt die Informationen ein und klickt auf "Speichern".
    - Die Webseite speichert die neue Destination in der Datenbank und zeigt sie in der Liste der Destinationen an.

#### Alternativen und Ausnahmen

- **Eingabefehler**
    - Falls die eingegebenen Informationen unvollständig oder ungültig sind, zeigt die Webseite eine Fehlermeldung an und ermöglicht dem Benutzer, die Informationen zu korrigieren.

---

### Use Case 3: Fluginformationen herausfinden

#### Akteure
- **Benutzer**: Der Hauptakteur, der Fluginformationen zu einer Destination herausfinden möchte.
- **Webseite**: Das System, das dem Benutzer die gewünschten Informationen zur Verfügung stellt.

#### Vorbedingungen
- Der Benutzer hat ein Konto erstellt und ist eingeloggt.

#### Nachbedingungen
- Der Benutzer hat die gewünschten Fluginformationen erhalten.

#### Haupterfolgsszenario

1. **Fluginformationen suchen**
    - Der Benutzer navigiert zur Seite mit der Liste der Destinationen.
    - Der Benutzer wählt eine Destination aus und klickt auf "Fluginformationen anzeigen".
    - Die Webseite zeigt verfügbare Flüge, Fluggesellschaften, Flugzeiten und Preise an.
    - Der Benutzer kann die Informationen durchsuchen und Details zu den Flügen einsehen.

#### Alternativen und Ausnahmen

- **Keine Fluginformationen verfügbar**
    - Falls keine Fluginformationen für die ausgewählte Destination verfügbar sind, zeigt die Webseite eine entsprechende Meldung an und bietet alternative Möglichkeiten an, Informationen zu erhalten.


ölkölkhöhögöiguöizgöizfö

### Branching-Strategie

Das Branching-System basiert auf Git Flow, einem weit verbreiteten Workflow, der das Arbeiten an größeren Projekten erleichtert.


## Richtlinien

### Code Reviews

Jeder Code muss durch Code Reviews gehen, bevor er in den develop- oder main-Zweig gemerged wird. Dies stellt sicher, dass der Code von hoher Qualität ist und den Projektstandards entspricht. Code Review wird vom Project Leader durchgeführt.

### Testen

Automatisierte Tests sind ein wichtiger Bestandteil des Entwicklungsprozesses. Alle neuen Features und Fixes müssen durch geeignete Tests abgesichert werden.

1. **Unit Tests**: Tests für einzelne Funktionen oder Klassen.
2. **Integration Tests**: Tests für das Zusammenspiel mehrerer Komponenten.
3. **End-to-End Tests**: Tests der gesamten Anwendung aus Sicht des Endnutzers.

## Tools und Technologien

- **Version Control**: Git
- **Repository Hosting**: GitHub
- **CI/CD**: AZURE
- **Frontend**: React
- **Backend**: Java
- **Datenbank**: MariaDB

## Kontakt

Für weitere Informationen oder Fragen könnt ihr euch an den Projektleiter wenden.
ewan.hally@lernende.bbw.ch


