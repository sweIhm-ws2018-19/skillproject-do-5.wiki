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
