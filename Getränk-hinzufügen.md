| Name|Getränk hinzufügen |
| --- | --- |
| Kurzbeschreibung|Der Nutzer möchte Alexa mitteilen, dass er ein alkoholisches Getränk getrunken hat. Er sagt z.B. 'Ich möchte ein Bier hinzufügen' oder 'Ich habe ein Glaswein getrunken'. Alexa sagt, wenn sie das Getränk nicht erkannt hat.Sie sagt z.B. 'Zu deinem Getränk sind leider keine Werte gespeichert.' Ansonsten verwendet Alexa den Anwendungsfall 'Profil auswählen'. Nachdem ein Profil erfolgreich ausgewählt wurde bestätigt Alexa das gespeicherte Getränk. Sie sagt z.B. 'Ein Bier wurde zu Bens Sitzung hinzugefügt'.|
|Akteure |Nutzer|
|Auslöser ||
|Vorbedingungen |Es gibt mindestens ein Profil|
|Eingehende Informationen |Das Getränk|
|Ergebnis(se) |Das Getränk wurde gespeichert oder nicht.|
|Nachbedingungen |Das Getränk wird der Sitzung hinzugefügt|
|Ablauf |1. Der Nutzer sagt, dass er ein Getränk getrunken hat|
||2. Alexa frägt mit dem Anwendungsfall 'Profil auswählen' nach dem Namen.|
||3. Das Getränk wird der Sitzung des Profils hinzugefügt|
||4. Alexa sagt, dass das Getränk zu der Sitzung hinzugefügt wurde|
|Alternativen |1a Alexa sagt, das erst ein Profil angelegt werden muss|
||2a Alexa sagt,dass das Getränk konnte nicht zugeordnet werden konnte|
||2aa  
|||
|Offene Punkte |Im Team besprechen, ob die Skillbeschreibung treffend und vollständig ist|
||Sollen mehrere Getränke hinzufügen möglich sein. Vermutlich eher in einer extra Anwendung?|
|Änderungshistorie(Wann? Wer? Neuer Status. Was?) ||
|Sonstiges, Anmerkungen |Eventuell Promillewert gleich ausgeben?|
