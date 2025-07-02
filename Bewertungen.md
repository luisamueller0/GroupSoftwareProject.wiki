Gruppe 9
# Zwischenpräsentation
_Hinweis: Bewertet wurden Produkteindruck und Vortrag auf einer Skala von 1-5_

- Produkteindruck: 5 / 5
- Vortrag: 5 / 5

Bemerkungen:
- Alles super

# Feedback Software Engineering Modelle / Refactoring

_Hinweis: Das Feedback beruht auf den eingereichten Software Engineering Modellen und einem groben Überblick in die Projektstruktur, ist daher nicht umfassend. Bitte geht für das Refactoring nochmal durch euren kompletten Code bzw. Projektstruktur durch._

- Die vorgeschlagene Struktur und Diskussion der derzeitigen Probleme sind **sehr gut**.
- Das Singleton Pattern für die Datenbank ist OK, beachtet dass es für das Unittesting ausgetauscht werden kann (oder anders "gemocked" wird), bspw. via https://sequelize-mock.readthedocs.io/en/stable/
- Für bessere Skalierbarkeit könnt ihr euch noch überlegen, ob man die Modelle der Datenbank noch auslagern kann, da es etwas unelegant ist dass die Datenbank Klasse `database.ts` von allen Modellen Bescheid weiß
- Der Vorschlag zu den Payment Provider ist auch sehr gut. Anstelle von generischen (?) Options solltet ihr euch überlegen, den Constructor jeder Payment Methode entsprechend anzupassen, sodass ihr hier ein Design Pattern verwenden könnt (bzw. es eigentlich nur noch benennen müsst).
- Teilweise habt ihr etwas zu viele Komponenten; z.B. sind `single-event` und `single-past-event` wirklich so unterschiedlich dass sich die Code duplizierung lohnt?
- (Für die zukünftige Programmierung) Es ist nicht generell empfehlenswert, Variablen / CSS klassen / usw (`nichtHilfreichGold`) konsistent auf englisch zu halten.
- Leaflet muss auf verschiedenen Seiten mehrmals instanziiert werden. Ist hier Code Reuse möglich?


# Finale Präsentation
_Hinweis: Bewertet wurden Produkteindruck und Vortrag auf einer Skala von 1-5_

- Produkteindruck: 5 / 5
- Vortrag: 5 / 5
