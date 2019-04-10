# Plan4BA-Kalender in andere Kalender Services einbinden
## Allgemeines
CALDAV ist das Netzwerkprotkoll, basierend auf HTTP und WEBDAV, um Kalendereinträge zu verwalten.
Plan4BA bietet eine einfache Schnittstelle, um die Campus-Dual Vorlesungen als individuellen 
Plan anzuzeigen. Dies geschieht über einen eindeutigen Link mit einem Token als GET-Parameter, der dann
eine Antwort im iCAL-Format zurückliefert

**Achtung**

Jeder, der den Link, oder den CALDAV-Token kennt, kann diesen individuellen Kalender abrufen.
Der Link ist **1 Jahr** lang gültig

## CALDAV-Link kopieren
Gehe auf [https://plan4ba.ba-leipzig.de](https://plan4ba.ba-leipzig.de) und navigiere in den "Links"-Bereich

![Dashboard](https://github.com/Plan4BA/Wiki/raw/master/Selection_376.png)

Kopiere dann den eingeblendeten CALDAV-Link

![CALDAV link](https://github.com/Plan4BA/Wiki/raw/master/Selection_378.png)

## In Google Kalender einbinden

Gehe auf [Google Calendar](https://google.com/calendar)

und wähle den Punkt "Per URL"

![Google Calendar](https://github.com/Plan4BA/Wiki/raw/master/Selection_379.png)

dann füge den kopierten CALDAV-Link in das Textfeld ein

![URL](https://github.com/Plan4BA/Wiki/raw/master/Selection_380.png)

Wenn du jetzt auf "Kalender hinzufügen" klickst, dann sollte dein Stundenplan im Google Kalender angezeigt werden

**Hinweis**
Der Webserver hinter Plan4BA leitet automatisch von HTTP auf HTTPS weiter, du brauchst
also nicht "http://" durch "https://" ersetzen


