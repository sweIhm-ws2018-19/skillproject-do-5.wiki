| Name| Profil erstellen|
| --- | --- |
| Kurzbeschreibung|Der Nutzer teilt dem Skill seinen Namen mit, welcher der Profilname wird, außerdem die Werte die zur Berechnung des Promillewerts wichtig sind (z.B. Gewicht, Alter, Geschlecht). Der Nutzer sagt z.B  'Mein Name ist Ben'. Alexa antwortet 'Wie alt bist du?' Der Nutzer sagt '22'. Der Ausstausch geht bis der Skill alle nötigen Informationen hat. |
|Akteure |User|
|Auslöser |Der Nutzer sagt dem Skill, dass er ein Profil anlegen möchte. Der Nutzer sagt z.B 'Ich möchte ein Profil anlegen'. |
|Vorbedingungen |Der Skill wurde gestartet.  |
|Eingehende Informationen |Eindeutiger Name, Alter, Gewicht, Geschlecht |
|Ergebnis(se) |Das Profil wird in der Datenbank gespeichert. Der Skill sagt, dass das Profil gespeichert wurde. Zum Beispiel 'Das Profil Ben wurde gespeichert'. |
|Nachbedingungen |Das Profil wurde erfolgreich in der Datenbank gespeichert.|
|Ablauf |1. Überprüfen ob es ein gleichnamiges Profil bereits gibt|
||2. Alexa frägt, wie der Nutzer heißt|
||3. Alexa bestätigt die Eingabe|
||4. Alexa frägt, wie alt der Nutzer ist|
||5. Alexa bestätigt die Eingabe|
||6. Alexa frägt den Nutzer nach dem Gewicht|
||7. Alexa bestätigt die Eingabe|
||8. Alexa sagt, dass das Profil angelegt wurde|
|Alternativen |2a Es gibt den Profilnamen bereits. Auffordern den Namen eindeutig zu spezifizieren 
||2aa Zurück zu 2.|
||2b,4a,6a Alexa hat die Eingabe nicht verstanden. Aufforderung der erneuten Eingabe|
||2c,4b,6b Zurück zu 3,5,7|

|Offene Punkte |alles offen |
|Änderungshistorie(Wann? Wer? Neuer Status. Was?) |13.11.18 erstellt - Sean |
|Sonstiges, Anmerkungen |Eventuell einen Warnwert für jedes Profil individuell speichern|
