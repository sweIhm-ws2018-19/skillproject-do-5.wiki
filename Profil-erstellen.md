| Name| Profil erstellen|
| --- | --- |
| Kurzbeschreibung|Der Nutzer teilt dem Skill seinen Namen mit, welcher der Profilname wird, außerdem die Werte die zur Berechnung des Promillewerts wichtig sind (z.B. Gewicht, Alter, Geschlecht). Der Nutzer sagt z.B  'Mein Name ist Ben'. Alexa antwortet 'Wie alt bist du?' Der Nutzer sagt '22'. Der Ausstausch geht bis der Skill alle nötigen Informationen hat. |
|Akteure |User|
|Auslöser |Der Nutzer sagt dem Skill, dass er ein Profil anlegen möchte. Der Nutzer sagt z.B 'Ich möchte ein Profil anlegen'. |
|Vorbedingungen |Der Skill wurde gestartet.  |
|Eingehende Informationen |Eindeutiger Name, Alter, Gewicht, Geschlecht |
|Ergebnis(se) |Das Profil wird in der Datenbank gespeichert. Der Skill sagt, dass das Profil gespeichert wurde. Zum Beispiel 'Das Profil Ben wurde gespeichert'. |
|Nachbedingungen |Das Profil wurde erfolgreich in der Datenbank gespeichert.|
|Ablauf |1. Äußerung analysieren|
||2. Überprüfen ob es ein gleichnamiges Profil bereits gibt 
||3. |
|Alternativen |3a Es gibt den Profilnamen bereits. Auffordern den Namen eindeutig zu spezifizieren 
||3aa Zurück zu 2.|
|Offene Punkte |alles offen |
|Änderungshistorie(Wann? Wer? Neuer Status. Was?) |13.11.18 erstellt - Sean |
|Sonstiges, Anmerkungen |Eventuell einen Warnwert für jedes Profil individuell speichern|
