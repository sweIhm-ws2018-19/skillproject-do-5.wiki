**Aufgabe 4:** <br>
Hier der Javacode
```java
public class Konto {
    private String bezeichnung;
    private List<Kunde> ziehungsberechtigte;

    public GeldBetrag saldo(){};
    public void einzahlen(GeldBetrag eingezahlterBetrag){};
}

public abstract class Kunde {
    private List<Konto> kontos;
}

public class Geschaeftskunde extends Kunde {
    private String firmenname;
    private Adresse domizilAdresse;
}

public class Privatkunde extends Kunde {
    private String vorname;
    private String nachname;
    private Adresse postAdresse;
}

public class Adresse {
    private String strasse;
    private int hausnummer;
    private String plz;
    private String ort;
    private List<Geschaeftskunde> geschaeftskunden;
    private List<Privatkunde> privatkunden;
}
```
Dazugehörige [Issue](https://github.com/sweIhm-ws2018-19/skillproject-do-5/issues/1)
___
**Aufgabe 5:** <br>
<br>
![](https://github.com/sweIhm-ws2018-19/skillproject-do-5/blob/master/UML/Uebungsblatt%201/Objektdiagramm_Aufgabe5.jpg) <br>
Dazugehörige [Issue](https://github.com/sweIhm-ws2018-19/skillproject-do-5/issues/2)