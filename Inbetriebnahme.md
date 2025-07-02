Die folgende Seite gibt Auskunft darüber, wie man das Projekt in Betrieb nehmen kann

# Aufsetzen der Datenbank
## Grundlegend
Um die Verbindung zur Datenbank zu gewährleisten, muss ein Docker Container gestartet werden. Dabei sollte die beigelegte "docker-compose.yml"-Datei diese Initialisierung im Grunde erledigen (Hervorzuheben ist evtl. noch, dass wir anstelle des Standardports, port 50000 verwenden). Zur Ergänzung sind hier allerdings noch Informationen zum Container aufgezeigt:
* Verwendeter Port: 50000:5432
* Verwendetes Image: postgres:15.2-alpine
* Postgres Username: 'admin'
* Postgres Passwort: 'CHOOSE_A_PASSWORD'

## Ohne Testdaten (Standard)
Durch das Ausführen der docker-compose.yml Datei in ihrem Originalzustand wird nur die beigelegte 'init.sql' Datei ausgeführt, welche die Tabellen der Datenbank initialisieren und füllen sollte. Bis auf die gegebenen Daten der Insel Mainau (Events und Attraktionen), ist die Datenbank zunächst leer. Das ist die Standardsituation des Projektes (und auch die empfohlene)

## Mit Testdaten laufen lassen 
Im "scripts" Ordner des database/ Verzeichnisses ist zusätzlich zu der "init.sql" noch eine "data.sql" Datei enthalten. Diese enthält Skripte, welche zur Bequemlichkeit noch zustätzliche Testdaten in die Datenbank füllen. Dabei handelt es sich um: 
* Den User "ben@schneider.de" mit Passwort '12345678'
* Zwei Tickets zu vergangenen (sprich bewertbaren) Events für den user 'ben@schneider'
* 6 weitere User (Passwort immer: '12345678')
* Zahlreiche Tickets/Bestellungen für diese User
* 6 Bewertungen für das Event 'Orchideen-Dinner 2023' 
* Zahlreiche Hilfreich/Nicht-Hilfreich Ratings zu den Bewertungen 
  
Um diese data.sql auch tatsächlich auszuführen, muss die 'docker-compose.yml' Datei folgendermaßen angepasst werden: 
Die Zeile `#- ./scripts/data.sql:/docker-entrypoint-initdb.d/2data.sql` sollte einkommentiert werden. Setzt man danach die Datenbank neu auf (zuerst docker-compose down, danach docker-compose up), sollten die zusätzlichen Testdaten ebenfalls in der Applikation enthalten sein.  
  
Eine Anmerkung zu den Testdaten: Das Starten des Programms mit Testdaten repräsentiert nicht die tatsächlich Anwendung, denn die IDs verschiedener Objekte sind hartcodiert und nicht durch "DEFAULT" erzeugt. Das führt unter Umständen zu Problemen, wenn man beispielsweise mehr als 1000 User und mehr als 10000 Bestellungen erzeugt. So tauchen dort ggf. Probleme auf, die es in der eigentlichen Applikation nicht gibt. Daher sind die Testdaten lediglich dazu gedacht, einige Features bequemer testen zu können. Die Applikation ist allerdings so entworfen, dass sie anfangs mit einer leeren Datenbank aufgesetzt wird. 

# Ausführen des Projektes
Um das Projekt zu starten, müssen backend und frontend nacheinander über "npm start" gestartet werden. GGf. sollte vorher auch "npm install" auf beiden Verzeichnissen ausgeführt werden, um die verwendeten Libraries zu beziehen.  
Tests im backend sind über npm test auszuführen.  
 

Gemäß Absprache ist die Applikation darauf ausgelegt, auf einem Chrome Browser in der mobilen Ansicht ausgeführt zu werden. Bei der Benutzung wird das Modell "iPhone XR" empfohlen. 