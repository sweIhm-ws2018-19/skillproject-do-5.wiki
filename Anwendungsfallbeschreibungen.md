| Name|Einführung |
| --- | --- |
| Kurzbeschreibung|Alexa begrüßt den Nutzer zu dem Skill und fragt was der Nutzer machen möchte. Alexa sagt z.B. 'Willkomenen beim Promillerechner. Was möchtest du machen?'|
|Akteure |Nutzer|
|Auslöser |Der Nutzer startet den Skill.|
|Vorbedingungen |keine|
|Eingehende Informationen |keine|
|Ergebnis(se) |Alexa fragt, was der Nutzer machen möchte.|
|Nachbedingungen |keine|
|Ablauf |1. Willkommen beim Promillerechner|
||2. Alexa fragt, was der Nutzer machen möchte.|
|Alternativen ||
|Offene Punkte ||
|Änderungshistorie(Wann? Wer? Neuer Status. Was?) |14.11.18 erstellt, editiert 28.11 - Sean|
|Sonstiges, Anmerkungen ||
---
| Name|Getränkefakt abfragen|
| --- | --- |
| Kurzbeschreibung|Der Nutzer möchte einen Fakt über ein alkoholisches Getränk wissen. Er fragt z.B. "Alexa, erzähle mir einen Getränkefakt."|
|Akteure |Nutzer|
|Auslöser |Der Nutzer sagt, dass er einen Fakt über ein alkoholisches Getränk wissen will|
|Vorbedingungen |keine|
|Eingehende Informationen |Name des alkoholischen Getränks|
|Ergebnis(se) |Alexa gibt einen zufällig ausgewählten Fakt über das eingegebene alkoholische Getränk aus.|
|Nachbedingungen |keine|
|Ablauf |1. Der Nutzer fragt Alexa nach einem Getränkefakt|
||2. Alexa fragt den Nutzer, über welches Getränk er einen Fakt wissen will|
||3. Der Nutzer gibt an, über welches Getränk er einen Fakt wissen will|
||4. Alexa gibt einen zufälligen Getränkefakt über das vom Benutzer angegebene Getränk aus.|
|Alternativen |4a. Alexa gibt an, dass kein Getränkefakt über das vom Nutzer angegebene Getränk gefunden wurde|
||4aa. Alexa fragt, ob der Nutzer einen anderen Getränkefakt wissen will|
||4aaa. Der Benutzer sagt ja|
||4aaaa. Weiter mit 2.|
||4aab. Der Benutzer sagt nein|
||4aaba. Alexa beendet den Skill|
|Offene Punkte ||
|Änderungshistorie(Wann? Wer? Neuer Status. Was?) |14.11.2018; Jens Fabry; neu erstellt|
|Sonstiges, Anmerkungen ||
---
| Name|Leaderboard abfragen|
| --- | --- |
|Kurzbeschreibung|Der User kann Alexa fragen, welche(r) registrierte(n) Benutzer den höchsten Promillegehalt zu einer von Alexa aufgezeichneten Sitzung hatte(n).|
|Akteure |Nutzer|
|Auslöser |Der Nutzer sagt, dass er das Leaderboard einsehen möchte|
|Vorbedingungen |Mindestens ein Benutzer ist angelegt|
|Eingehende Informationen |keine|
|Ergebnis(se) |Die Top 3 der Benutzer mit dem höchsten Promillegehalt von allen Sitzungen|
|Nachbedingungen |keine|
|Ablauf |1. Der Benutzer fragt Alexa nach nach dem Leaderboard der aufgezeichneten Sitzungen|
||2. Alexa gibt eine Bestätigung, dass sie die Frage verstanden hat.|
||3. Alexa gibt dem Benutzer die Top 3, falls mindestens ein registrierter Benutzer vorhanden ist, aller von Alexa registrierten Benutzer zurück.|
|Alternativen |3a. Falls kein Benutzer vorhanden ist, sagt Alexa, dass es noch keinen Benutzer registriert hat und beendet das Programm.|
|Offene Punkte ||
|Änderungshistorie(Wann? Wer? Neuer Status. Was?) |14.11.2018; Jens Fabry; neu erstellt|
|Sonstiges, Anmerkungen ||
---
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
||3. Alexa frägt, wie alt der Nutzer ist|
||4. Alexa frägt den Nutzer nach dem Gewicht|
||5. Alexa sagt, dass das Profil angelegt wurde|
|Alternativen |2a Es gibt den Profilnamen bereits. Auffordern den Namen eindeutig zu spezifizieren| 
||2aa Zurück zu 2.|
||2b,3a,4a Alexa hat die Eingabe nicht verstanden. Aufforderung der erneuten Eingabe|
||2c,3b,4b Zurück zu 3,5,7|
|Offene Punkte ||
|Änderungshistorie(Wann? Wer? Neuer Status. Was?) |13.11.18 erstellt - Sean |
|Sonstiges, Anmerkungen |Eventuell einen Warnwert für jedes Profil individuell speichern|
---
| Name|Profil auswählen |
| --- | --- |
| Kurzbeschreibung|Alexa möchte wissen auf welches Profil zugegriffen werden soll, um eine andere Aktion zu bearbeiten für die ein Profilzugriff erforderlich ist z.B. für "Getränke hinzufügen" oder "Promillewert abfragen". Alexa frägt 'Wie heißt du?'. Der Nutzer sagt z.B. 'Ich heiße Ben'.|
|Akteure |Nutzer|
|Auslöser |Eine Aktion mit Profilzugriff|
|Vorbedingungen |Es gibt mindestens ein Profil|
|Eingehende Informationen |Profilname|
|Ergebnis(se) |Die Profildaten|
|Nachbedingungen ||
|Ablauf |1. Alexa frägt nach dem Namen|
||2. Zugriff auf die Datenbank|
||3. Die Daten werden zwischengespeichert|
|Alternativen |3a Alexa sagt, dass das genannte Profil nicht existiert|
||3aa Alexa sagt, dass sie nicht auf die Datenbank zugreifen konnte|
|Offene Punkte ||
|Änderungshistorie(Wann? Wer? Neuer Status. Was?) |14.11.18 erstellt - Sean|
|Sonstiges, Anmerkungen |Wenn es nur ein Profil gibt wäre es eigentlich überflüssig und könnte übersprungen werden|
---
| Name|Profil löschen |
| --- | --- |
| Kurzbeschreibung|Der Nutzer möchte ein Profil löschen. Er sagt z.B. 'Ich möchte das Profil 'Ben' löschen.' Das Profil wird aus der Datenbank entfernt.
|Akteure |Nutzer|
|Auslöser |Der Nutzer sagt dem Skill, dass er ein Profil löschen möchte.|
|Vorbedingungen |Es gibt ein angelegtes Profil.|
|Eingehende Informationen |Profilname|
|Ergebnis(se) |Alexa sagt, dass das Profil gelöscht wurde|
|Nachbedingungen ||
|Ablauf |1. Der Nutzer sagt, dass er ein Profil löschen möchte|
||2. Das Profil wird aus der Datenbank entfernt.|
||3. Alexa sagt, dass das Profil gelöscht wurde.|
|Alternativen |2a Das Profil wurde nicht gefunden|
||2aa Alexa sagt, dass das Profil nicht gefunden wurde|
||2aaa Alexa fragt, was der Nutzer machen möchte|
||2b Das Profil konnte nicht gelöscht werden. Weiter mit 2aaa|
|Offene Punkte ||
||Soll Alexa bei 2aaa so reagieren?|
|Änderungshistorie(Wann? Wer? Neuer Status. Was?) |14.11.18 erstellt, 18.11 editiert - Sean|
||15.11.18 Eine Anmerkung hinzugefügt - Jens|
|Sonstiges, Anmerkungen |Eventuell Aufruf "Profil löschen" und mit Rückfrage von Alexa, welches Profil gelöscht werden soll.|
---
| Name|Getränk hinzufügen |
| --- | --- |
| Kurzbeschreibung|Der Nutzer möchte Alexa mitteilen, dass er ein alkoholisches Getränk getrunken hat. Er sagt z.B. 'Ich möchte ein Bier hinzufügen' oder 'Ich habe ein Glas Wein getrunken'. Alexa sagt, wenn sie das Getränk nicht erkannt hat. Sie sagt z.B. 'Zu deinem Getränk sind leider keine Werte gespeichert.' Ansonsten verwendet Alexa den Anwendungsfall 'Profil auswählen'. Nachdem ein Profil erfolgreich ausgewählt wurde bestätigt Alexa das gespeicherte Getränk. Sie sagt z.B. 'Ein Bier wurde zu Bens Sitzung hinzugefügt'.|
|Akteure |Nutzer|
|Auslöser|Der Nutzer gibt an, dass er ein Getränk hinzufügen möchte|
|Vorbedingungen |Es gibt mindestens ein Profil|
|Eingehende Informationen |Das Getränk|
|Ergebnis(se) |Alexa sagt, dass das Getränk hinzugefügt wurde.|
|Nachbedingungen |Das Getränk wird der Sitzung hinzugefügt|
|Ablauf |1. Der Nutzer sagt, dass er ein Getränk getrunken hat|
||2. Alexa frägt mit dem Anwendungsfall 'Profil auswählen' nach dem Namen.|
||3. Das Getränk wird der Sitzung des Profils hinzugefügt|
||4. Alexa sagt, dass das Getränk zu der Sitzung hinzugefügt wurde|
|Alternativen |2a Alexa sagt, das erst ein Profil angelegt werden muss|
||3a Alexa sagt,dass das Getränk nicht zugeordnet werden konnte|
||3c Abbruch weil 'Profil auswählen' nicht geklappt hat|
|Offene Punkte |Im Team besprechen. Reihenfolge klären|
||Sollen mehrere Getränke hinzufügen möglich sein. Vermutlich eher in einer extra Anwendung?|
|Änderungshistorie(Wann? Wer? Neuer Status. Was?) |14.11.18 erstellt, 28.11 editiert - Sean|
||15.11.18 Review: Anmerkung und Auslöser ergänzt - Jens|
|Sonstiges, Anmerkungen |Eventuell Promillewert gleich ausgeben?|
||Eventuell Skillaufruf und Eingabe des Getränks in 2 getrennten Schritten erledigen.|
---
| Name|Alkoholpegelwarnung|
| --- | --- |
|Kurzbeschreibung|Nachdem einer Sitzung eines Nutzers ein Getränk hinzugefügt wurde, warnt Alexa den Nutzer, falls ein bestimmter Promillewert erreicht wurde. Alexa sagt z.B. 'Du hast den Promillewert von 1,5 Promille überschritten.'|
|Akteure ||
|Auslöser |Promillewarnwert errreicht|
|Vorbedingungen |Anwedungsfall 'Getränk hinzufügen' erfolgreich abgeschlossen|
|Eingehende Informationen |Profilname, Sitzung, Promillewarnwert|
|Ergebnis(se) |Alexa warnt den Nutzer oder nicht|
|Nachbedingungen ||
|Ablauf |1. Prüfen des Promillewert des Nutzers|
||2. Vergleichen des Promillewerts mit dem Promillewarnwert|
||3. Der Promillewert ist gleich oder größer als der Promillewarnwert|
||4. Alexa warnt den Nutzer, dass der Promillewert von (eingegebener Promillewarnwert) überschritten wurde|
|Alternativen |4a Der Promillewarnwert wurde nicht überschritten.|
|Offene Punkte ||
|Änderungshistorie(Wann? Wer? Neuer Status. Was?) |15.11.18 erstellt - Sean|
|Sonstiges, Anmerkungen |Soll der Promillewert, ab dem die Warnung ausgegeben wird, im Profil gespeichert werden?|
---
| Name|Promillewert abfragen|
| --- | --- |
|Kurzbeschreibung|Der Nutzer möchte wissen, wie viel Promille er bei der derzeitigen Sitzung intus hat.|
|Akteure |Nutzer|
|Auslöser |Der Nutzer sagt zu Alexa, dass er seinen Promillewert wissen will.|
|Vorbedingungen |Mindestens ein Benutzerprofil ist angelegt.|
|Eingehende Informationen |User|
|Ergebnis(se) |Der Promillegehalt des Users|
|Nachbedingungen |keine|
|Ablauf |1. Der Benutzer sagt Alexa, dass er seinen Promillewert wissen möchte.|
||2. Alexa fragt, wer der Benutzer ist.|
||3. Der Benutzer gibt seinen Namen an.|
||4. Alexa gibt dem Benutzer anhand der eingegebenen alkoholischen Getränke und der vergangenen Zeit, wie viel Promille er noch im Blut hat.|
|Alternativen|2a. Alexa sagt, dass noch kein Benutzer angelegt wurde und bittet den Benutzer, zuerst ein Profil anzulegen.|
||4a. Alexa sagt, dass der Benutzer in der Datenbank nicht gefunden wurde und bittet den Benutzer den Namen zu wiederholen oder "Abbrechen" zu sagen, um das Programm zu beenden.|
|Offene Punkte ||
|Änderungshistorie(Wann? Wer? Neuer Status. Was?) |15.11.2018; Jens Fabry; neu erstellt|
|Sonstiges, Anmerkungen ||
---
| Name|Promilleabbau abfragen|
| --- | --- |
|Kurzbeschreibung|Der Nutzer möchte wissen, wann sein Promillewert im Blut komplett abgebaut ist. Dazu berechnet Alexa anhand des Profils, der gespeicherten Getränke und der vergangenen Zeit, wie viel Promille Alkohol im Blut ist und wann dieser voraussichtlich abgebaut sein wird.|
|Akteure |Nutzer|
|Auslöser |Der Nutzer sagt Alexa, dass er wissen will, wann sein Promillegehalt im Blut abgebaut wurde.|
|Vorbedingungen |Mindestens ein Profil ist angelegt.|
|Eingehende Informationen |Der Name des Benutzers|
|Ergebnis(se) | Die Zeitspanne, die benötigt wird, um nüchtern zu werden.|
|Nachbedingungen ||
|Ablauf |1. Der Nutzer sagt, dass er die Zeitspanne wissen will, wann er wieder nüchtern ist|
||2. Alexa fragt, wer der Nutzer ist.|
||3. Der Nutzer gibt seinen Profilnamen an.|
||4. Alexa berechnet anhand der eingegebenen Daten des Profils, der gespeicherten Getränke und der vergangenen Zeit, bis wann der Promillegehalt im Blut voraussichtlich abgebaut ist.|
|Alternativen |4a. Alexa sagt, dass sie den Profilnamen nicht verstanden hat oder es kein gespeichertes Profil zum Namen gibt, und bittet um eine Wiederholung der Eingabe (weiter mit 3.).|
||4b. Alexa sagt, dass das angegebene Profil nüchtern ist, da aktuell keine alkoholischen Getränke vom ausgewählten Profil getrunken wurden oder dieses schon abgebaut sind.|
|Offene Punkte ||
|Änderungshistorie(Wann? Wer? Neuer Status. Was?) |15.11.2018; Jens Fabry; neu erstellt|
|Sonstiges, Anmerkungen ||

