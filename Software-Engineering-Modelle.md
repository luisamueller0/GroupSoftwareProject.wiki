Auf dieser Seite sollten zum Ende von Sprint 3 (Sonntag 02.07.2023) relevante Software Engineering Modelle hinterlegt werden. Die Modelle sollten sowohl den derzeitigen Stand des Projektes aufzeigen als auch den geplanten, verbesserten Stand der in Sprint 4 als Teil des Refactoring durchgeführt wird.

# **Klassendiagramme**

## Backend-Klassendigramme

### "Ist-Zustand" (Snapshot ca. 23.06.23)

(zum Vergrößern klicken) ![klassendiagramm_current](uploads/298ca20e31089d598cc1f2287ed03b69/klassendiagramm_current.png)

Das hier gezeigte Diagramm modelliert das Klassengefüge im Backend, welches sich größtenteils mit dem Verwalten von Daten und dem Managen von Bezahlvorgängen befasst. Auf einzelne Attribute/Methoden (diese sind direkt dem Programmstand entnommen) soll hier nicht eingegangen werden, sondern eher auf das Zusammenspiel der einzelnen Klassen:

Grob gesagt lassen sich die Klassen, die sich mit dem Verwalten der Daten beschäftigen, in drei Gruppen unterteilen: Die zugrunde liegende Database-Klasse, die Manager-Klassen und die Controller-Klassen.

Die Klasse "Database" ist lediglich dazu da, eine Verbindung mit der tatsächlichen Datenbank und ihren Modellen einzurichten. Weil es nur eine solche Verbindung geben soll, wird sie als ein Singleton implementiert.

Die verschiedenen "Manager-Klassen" (UserManager, TicketManager, LocationManager, EventManager) verwenden alle jeweils eine Instanz dieser Datenbank-Klasse, um auf ihre Models zuzugreifen und diese ggf. zu verändern. Sie alle erhalten diese Instanz als ein Attribut, welches sie mit ihren Methoden entsprechend modifizieren können. Ihr Ziel besteht darin, die semantisch zugehörigen Daten zu lesen oder zu verändern (so kümmert sich z.B. der UserManager darum Benutzer in der Datenbank anzulegen, zu verändern oder herauszulesen)

Die "Controller-Klassen" wiederum (AuthController, TicketController, AttractionController, EventController) verwenden immer entsprechende "Manager-Klassen", um damit auf entsprechende Daten zuzugreifen. Sinn dieser "Controller-Klassen" ist es eigentlich, API-Routen zu definieren, über die eben User, Tickets, Attraktionen und Events abgerufen oder verändert werden. So tut z.B. die "getEvents" Methode des EventControllers über den EventManager alle Events aus der Datenbank abrufen und diese dann an das Frontend weiterleiten. Wichtig hervorzuheben sei hier noch die "TicketController"-Klasse, die zusätzlich zum "TicketManager" auch einen "UserManager" verwenden muss, da sie intern auch auf die User zugreifen muss.

Losgelöst von diesen drei Gruppen ist die "PaymentController"-Klasse, welche sich einzig mit den API-Requests des Bezahlvorgangs auseinandersetzt. Sie enthält je drei Methoden für die drei möglichen Zahlungsanbieter, um das Land und die geg. Daten zu verifizieren und die tatsächliche Zahlung durchzuführen.

Um die Veränderungen im Vergleich zu den beiden "Soll-Zustand"-Diagrammen merkbarer zu machen, sollen hier noch die momentanen Probleme/Anlaufstellen im jetzigen Klassengefüge hervorgehoben werden:

* Einige Methoden der "Manager-Klassen" (beispielsweise "getEventsWithLoc() : void|string") sind nicht typsicher und könnten auch semantisch passendere Typen erhalten
* "TicketManager" enthält einige Methoden, die semantisch eher in andere Klassen gehören (z.B. die Methode "getEventByTicket", die eher zum "EventManager" gehört)
* Die Tatsache, dass "TicketController" auch noch auf den "UserManager" zugreift ist etwas unelegant
* Die Klasse "AuthController" enthält viele Funktionen, von denen nicht alle semantisch unbedingt zur Rolle eines Authentifizierungs-Controllers passen (z.B. "getUserInfo"), was die Cohesion innerhalb der Klasse eher verringert
* Die Klasse "PaymentController" enthält drei Reihen aus semantisch gleichwertigen Funktionen, die sich in ihrer Bedeutung nur vom Payment-Provider unterscheiden. Das ist eher unelegant und nicht besonders skalierbar

### "Soll-Zustand" - Vorschlag 1

(zum Vergrößern klicken) ![klassendiagramm_future](uploads/60ce8469d7bee705b8b43d33454732f6/klassendiagramm_future.png)

Die erste Version des "Soll-Zustands" befasst sich vor allem mit den ersten vier Kritikpunkten des ursprünglichen Klassendiagramms. Die Veränderungen lauten wie folgt:

* Die Methoden der "Manager-Klassen" haben nun alle semantisch sinnvolle und sicherere Typen
* Die semantisch unpassenden Methoden der "TicketManager"-Klasse wurden nun entsprechend auf den "UserManager" und den "EventManager" ausgelagert.
* Der "TicketController" greift nun nur auf den "TicketManager" zu. Dieser verwendet jetzt zusätzlich zu der "Database"-Klasse auch noch die "UserManager" und "EventManager" Klassen, um die Funktionalität weiterhin umzusetzen.
* Die unpassenderen Methoden im "AuthController" wurden nun auf zwei neue Klassen ausgelagert: Der "UserInfoController" befasst sich mit dem Lesen/Setzen von Profildaten, der "RegisterController" mit dem Registrieren und der "AuthController" mit dem Autorisieren. Wichtig hervorzuheben ist, dass der "RegisterController" selbst den "AuthController" verwendet (da der User in der Anwendung nach dem Registrieren eingeloggt wird)

Der Rest des Diagramms entspricht der "Ist-Version".

### "Soll-Zustand" - Vorschlag 2

(zum Vergrößern klicken) ![klassendiagramm_future_v2](uploads/d5a7f9f1e30308b105f7d25eb3dc9516/klassendiagramm_future_v2.png)

Der zweite Vorschlag setzt die Änderungen des ersten Vorschlags genauso um, befasst sich aber allerdings zusätzlich noch damit, die Kritik am "PaymentController" umzusetzen.

Anstelle von einer Klasse, die sich um alle Provider kümmert, wurde aus dem "PaymentController" nun eine abstrakte Klasse, die Methoden bietet, mit denen der Bezahlvorgang umgesetzt wird. Wichtig ist, dass die "paymentApiCall" und "translateError" Methoden bereits default-Implementierungen aufweisen (da sich diese beiden Funktionen unter verschiedenen Providern nicht voneinander unterscheiden). Jeder Provider erhält dann eine eigene Klasse, die von der abstrakten "PaymentController" Klasse erbt und entsprechend die drei unimplementierten Funktionen umsetzt. Entsprechend benötigte Parsing-Funktionen gibt es nun auch, um die Redundanz im Code zu verringern. Dadurch ist die "PaymentController" Klasse deutlich knapper und die Umsetzung der PaymentProvider wesentlich flexibler.

# **Sequenzdiagramme**

## Registrieren

![registerfinished (2).png](uploads/b35755dbf66c2c159d4274f9b79143eb/registerfinished__2_.png)

Dieses Diagramm beschreibt den Ablauf des Registrierens eines Benutzers.

Wenn ein Benutzer versucht, auf den Pfad /register zuzugreifen, wird zunächst im System überprüft, ob der Benutzer bereits angemeldet ist. Ist der Benutzer bereits angemeldet, wird er auf die Karte zurückgeleitet und ihm der Zugriff auf die Registrierungsseite verweigert. Ist der Benutzer jedoch nicht angemeldet, erhält er Zugriff auf die Registrierungsseite.

Nachdem der Benutzer seine Informationen eingegeben und auf den "Registrieren" Button geklickt hat, werden die eingegebenen Daten im System auf ihre Richtigkeit überprüft. Falls fehlerhafte Eingaben vorliegen, wird der Benutzer durch eine Fehlermeldung aufgefordert, seine Eingaben zu korrigieren. Dieser Vorgang wird wiederholt, bis die Eingaben im System validiert sind.

Erst wenn die Eingaben validiert sind, werden die Benutzerdaten an das Backend gesendet. Dort wird zunächst überprüft, ob die E-Mail-Adresse bereits einem Benutzer zugeordnet ist. Falls dies der Fall ist, sendet das Backend eine entsprechende Fehlermeldung und das System zeigt dem Benutzer an, dass die E-Mail-Adresse bereits verwendet wird. Der Benutzer wird aufgefordert, entweder eine andere E-Mail-Adresse zu verwenden oder sich einzuloggen. Durch den Klick auf den Button "Oder melden Sie sich an" wird der Benutzer vom System zur Login-Seite weitergeleitet, wo er sich anmelden kann. Diese Anmeldedaten werden dann an das Backend übermittelt. Falls die E-Mail-Adresse noch nicht verwendet wird, wird der Benutzer in der Datenbank gespeichert und automatisch eingeloggt. Anschließend wird er auf die Karten-Seite weitergeleitet.

## Bezahlvorgang

![sequenzdiagram_payment_current](uploads/f0b8f77e29c2160b51b9c920d4f75fdd/sequenzdiagram_payment_current.png)

Dieses Diagramm beschreibt den Ablauf des Bezahlvorgangs beim Kauf eines Tickets, wobei "PaymentAPI" die Schnittstelle zum entsprechenden Zahlungsprovider (Bachelorcard, HCIPal, SWPSafe) bezeichnet.

Zuerst drückt der User auf den entsprechenden "1 Ticket buchen" Knopf. Nach Weiterleitung und der Auswahl des Providers landet der User auf der Page des Providers, auf welcher die jeweiligen Bezahldetails eingegeben werden können.

Ab diesem Zeitpunkt läuft die Anwendung sukzessiv durch drei geschachtelte Validierungs-Schritte. Während der User auf die Antwort wartet, schickt die Anwendung nacheinander drei Backend-Requests, die alle jeweils zum Payment-Provider weitergeleitet werden.

Im Detail sieht das so aus: Das Backend schickt eine Request an die PaymentAPI, um das Herkunftsland zu validieren. Sollte entweder ein Fehler passieren oder ein Land zurückkommen, das nicht Deutschland ist, bricht der Bezahlvorgang ab. Der User erhält eine Error Message und kann dementsprechend seine eingegebenen Daten anpassen und den Prozess erneut starten. Sollte die Validierung des Landes klappen, findet ein ähnlicher Vorgang statt, um die Details des Bezahlen zu validieren. Sollte dies fehlschlagen, wird auch hier dem User eine Fehlermeldung dargeboten. Falls das Validieren erfolreich war, wird das eigentliche Bezahlen auf genau dieselbe Weise umgesetzt.

Erst, wenn alle drei Etappen erfolgreich von der PaymentAPI und dem Backend abgehandelt wurden ohne frühzeitig abzubrechen, schickt das Backend eine Nachricht an das System zurück, in welcher der Erfolg des Bezahlvorgangs bestätigt wird. Der User erhält selbst eine sichtbare Bestätigung, dass der Bezahlvorgang erfolgreich war. Zuletzt werden ihm vom System zwei Optionen angeboten ("Andere Events" oder "Tickets ansehen"), welche zu weiteren System-Interaktionen führen.