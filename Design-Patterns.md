
# Singleton
Pattern:  
<img width="630" height="411" alt="image" src="https://github.com/user-attachments/assets/3e8c8b85-eb7c-4a6e-bf5f-50b8f7e8caa5" />
Unsere Implementation:   
<img width="340" height="310" alt="image" src="https://github.com/user-attachments/assets/3b24738f-466a-4425-a69a-c03e593231ae" />
Verwendet in: 'backend/src/database.ts'  
  
Zweck: Die "Database" Klasse hat vor allem den Zweck, über Sequelize eine Verbindung zu der tatsächlichen Datenbank herzustellen und die entsprechenden Modelle und FK-Beziehungen zu definieren. Von dieser Verbindung soll es über die ganze Applikation nur eine geben (ansonsten würde ein größerer Overhead entstehen). Um dahingehend also Overhead zu sparen, wird die Datenbank als ein Singleton implementiert.

# Template Method  
Template Method:  
<img width="560" height="480" alt="image" src="https://github.com/user-attachments/assets/c1b4edbf-01cd-403b-b11a-3a830c792033" />
Unsere Implementation (ohne Parameter/Rückgabetypen)¹:  
<img width="820" height="540" alt="image" src="https://github.com/user-attachments/assets/f02fd8c0-cd68-4a63-8965-e7bd1005cd63" />
Verwendet in: 'backend/src/payment.ts' und entsprechend in allen Klassen des Verzeichnisses 'backend/src/payment-services'  
  
Zweck: Für die verschiedenen Payment-Services gibt es grundlegend immer dieselbe Vorgehensweise. Es müssen immer zuerst das Land und die Bezahldaten geprüft werden bevor das eigentliche Bezahlen stattfindet. Dieser Ablauf ist über alle drei Bezahlservices gleich, doch die konkrete Umsetzung der einzelnen Schritte unterscheidet sich maßgeblich (wegen anderen API Schnittstellen, anderen Dateiformaten,...). Damit man allerdings nicht mehrmals die gleichen Methoden schreiben muss und damit man ggf. auch nachträglich zusätzliche Payment-Provider hinzufügen kann, wird hier das Template Method Pattern verwendet.   
  
Das funktioniert so, dass man über die abstrakte PaymentController Klasse den Ablauf des Bezahlvorgangs bereits definiert, die einzelnen Schritte allerdings abstrakt lässt. Die konkreten Klassen, die davon erben, müssen sich dann eben darum kümmern, die einzelnen Schritte umzusetzen. Den grundlegenden Ablauf des Bezahlvorgangs verändern die konkreten Klassen allerdings nicht.  

--------------
¹Anmerkung: Die Funktion synchedApiCall() ist mittlerweile veraltet und taucht im Projekt dementsprechend nicht auf.