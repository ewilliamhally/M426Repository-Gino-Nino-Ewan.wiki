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

### User Stories
**Auf diese User Stories haben wir uns als Team bei der Ideesuchung geeiningt.**

#### User Story 1: Geschäftsreisen speichern und anzeigen

##### Akteure
- **Benutzer**: Der Hauptakteur, der seine Geschäftsreisen speichern möchte.
- **Webseite**: Das System, das den Benutzer bei der Speicherung und Anzeige der Reisen unterstützt.

##### Ziel
- Die Geschäftsreisen des Benutzers sind gespeichert und beim nächsten Einloggen sichtbar.

##### Szenario

1. **Reise speichern**
    - Der Benutzer navigiert zur Liste der Destinationen.
    - Der Benutzer wählt eine Destination aus und klickt auf "Geschäftsreise speichern".
    - Die Webseite speichert die ausgewählte Destination in der Liste der Geschäftsreisen des Benutzers.

2. **Reisen anzeigen**
    - Der Benutzer loggt sich das nächste Mal ein.
    - Die Webseite zeigt die Liste der gespeicherten Geschäftsreisen auf der Startseite oder einem speziellen Dashboard an.
---

#### User Story 2: Neue Destinationen hinzufügen

##### Akteure
- **Benutzer**: Der Hauptakteur, der neue Destinationen hinzufügen möchte.
- **Webseite**: Das System, das den Benutzer bei der Eingabe und Speicherung der neuen Destinationen unterstützt.


##### Ziel
- Die neue Destination ist in der Liste der Destinationen gespeichert und für den Benutzer sichtbar.

##### Szenario

1. **Neue Destination hinzufügen**
    - Der Benutzer navigiert zur Seite mit der Liste der Destinationen.
    - Der Benutzer klickt auf "Neue Destination hinzufügen".
    - Die Webseite fordert den Benutzer auf, Informationen zur neuen Destination einzugeben (z.B. Name, Land, Beschreibung).
    - Der Benutzer gibt die Informationen ein und klickt auf "Speichern".
    - Die Webseite speichert die neue Destination in der Datenbank und zeigt sie in der Liste der Destinationen an.

---

#### User Story 3: Fluginformationen herausfinden

##### Akteure
- **Benutzer**: Der Hauptakteur, der Fluginformationen zu einer Destination herausfinden möchte.
- **Webseite**: Das System, das dem Benutzer die gewünschten Informationen zur Verfügung stellt.

##### Ziel
- Der Benutzer hat die gewünschten Fluginformationen erhalten.

##### Szenario

1. **Fluginformationen suchen**
    - Der Benutzer navigiert zur Seite mit der Liste der Destinationen.
    - Der Benutzer wählt eine Destination aus und klickt auf "Fluginformationen anzeigen".
    - Die Webseite zeigt verfügbare Flüge, Fluggesellschaften, Flugzeiten und Preise an.
    - Der Benutzer kann die Informationen durchsuchen und Details zu den Flügen einsehen.
---

### Sprint Respektive
![image](https://github.com/ewilliamhally/M426Repository-Gino-Nino-Ewan/assets/143173726/0412f943-3250-434f-8ef1-69b775f4c781)

![image](https://github.com/ewilliamhally/M426Repository-Gino-Nino-Ewan/assets/143173726/3114d223-448f-48d0-8929-a44d14a9cca2)

![image](https://github.com/ewilliamhally/M426Repository-Gino-Nino-Ewan/assets/143173726/df752b09-d5c7-4d3b-92f7-54a3d016296f)

![image](https://github.com/ewilliamhally/M426Repository-Gino-Nino-Ewan/assets/143173726/5d9054ec-26dd-4715-a287-de4cebe47a93)

![image](https://github.com/ewilliamhally/M426Repository-Gino-Nino-Ewan/assets/143173726/4ee7facd-b2a5-4e21-a521-200e2f880f4a)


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


