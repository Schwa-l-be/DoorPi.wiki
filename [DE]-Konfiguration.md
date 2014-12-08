# Konfiguration


***
## Konfigurationsdatei

DoorPi wird über eine Konfigurationsdatei nach dem Schema einer INI-Datei konfigurtiert und beim Start als Parameter --configfile mitgegeben. Es muss immer der absolute Pfad der Datei angegeben werden.

Die Konfigurationsdatei besteht aus den folgenden Abschnitten
### [SIP-Phone]
Einstellung die den SIP-Server beschreiben. Das kann entweder ein lokaler (z.B. Asterisk) oder ein entfernter (z.B. FritzBox) sein. Wie eine Fritzbox dafür genutzt werden kann findet man hier:
http://avm.de/nc/service/fritzbox/fritzbox-7490/wissensdatenbank/publication/show/42_IP-Telefon-an-FRITZ-Box-anmelden-und-einrichten/

Es können folgende Sektionen und Parameter vorhanden sein (kursiv = optional):
#### sipphonetyp
Aktuell baut DoorPi nur auf dem Modul pjsua auf und somit ist "pjsua" auch der einzige mögliche Parameter. Zukünftig können hier weitere Auswahlmöglichkeiten kommen.
Mehr Infos zu pjsua gibt es hier:
http://www.pjsip.org/pjsua.htm
#### server
Der SIP-Server (idealerweise die IP-Adresse)
#### username
Der Benutzername um sich am SIP-Server anzumelden.
#### password
Das Passwort für die Anmeldung am SIP-Server.
#### realm
Der Domänenname des SIP-Servers.
### _[DTMF]_
Mit Hilfe von DTMF (Mehrfrequenzwahlverfahren) ist es möglich, während eines Gespräches Aktionen auszulösen. Beispiel:
An der Türsprechanlage drückt jemand den Klingelknopf. Darauf hin klingelt das Telefon und beim Abheben wird eine Gesprächsverbindung zwischen Türsprechanlage und Telefon hergestellt. Wenn jetzt am Telefon die Taste # gedrückt wird, soll der automatische Türöffner betätigt werden. Das Drücken der Taste # wird mittels DTMF realisiert und von DoorPi ausgewertet.

Ein Parameter sollte nicht in anderen Parametern vorkommen. Wenn z.B. # zum Öffnen der Tür genutzt wird, sollten die anderen Parameter keine # enthalten (z.B. *#01# wird dann zweimal den Türöffner betätigen)

Es gibt folgende Konfigurationsmöglichkeiten:
#### _restart_
Starte den Dienst DoorPi neu ('sudo /etc/init.d/doorpi restart').
#### _reboot_
Starte den Server neu ('sudo reboot')
#### _out:[output_key],[start_value],[end_value],[timeout]_
Die letzte Konfigurationsmöglichkeit ist z.B. für den Türöffner geeignet. Mit der Zeile:
"#" = out:6,1,0,3
wird folgendes erreicht: Warte auf DTMF # und steuere Output-Pin 6 von Wert 1 auf Wert 0 und warte dazwischen 3 Sekunden. Es wird also der elektrische Türöffner für 3 Sekunden betätigt.
### [InputPins]
Welche Tasten gibt es und welche Funktion haben diese. Die Inputpins werden beim Start von DoorPi geprüft. Wenn eine Abfrage des Status nicht möglich ist (z.B. Fehlkonfiguration von GPIO oder außerhalb des Bereiches bei PiFace) wird DoorPi mit einer Fehlermeldung beendet. 
Es gibt als Parameter:
#### break
Stoppt DoorPi (egal ob als Anwendung oder als Dienst)
#### call:[PhoneNumber]
Rufe die angegebene Nummer an. Dabei muss es sich um eine Nummer handeln, die der SIP-Server erreichen kann. Somit können unter Umständen auch die internen Telefonnummern angerufen werden (z.B. **610 bei FritzBox).
### [OutputPins]
Welche Ausgänge gibt es und welche Funktion haben diese. Die Outputpins werden beim Start von DoorPi geprüft. Wenn eine Abfrage des Status nicht möglich ist (z.B. Fehlkonfiguration von GPIO oder außerhalb des Bereiches bei PiFace) wird DoorPi mit einer Fehlermeldung beendet. 

Die Vergabe eines Namens ist optional und kann frei gestaltet werden. Der Name dies Outputpins wird in der Logdatei ausgegeben, wenn der Ausgang angesteuert wird und kann so zur Nachverfolgung im Fehlerfall oder zur Auswertung genutzt werden.
### [DoorPi]
DoorPi ist (noch) eine Sammlung von Konfigurationsparametern, die ich keinem anderen Bereich zuordnen konnte. Parameter sind:
#### _is_alive_led_
Bestimmt einen Ausgang (der auch bei Outputpins definiert sein muss) der im Sekundentakt blinkt und somit anzeigt, dass DoorPi noch aktiv ist.
#### _dialtone_
Ein optionaler Wählton, der an der Türstation gespielt wird, nachdem ein Klingelknopf gedrückt wurde und während das Telefon noch klingelt. Das Abspielen Wird sofort beendet, wenn ein Gespräch zu Stande kommt.

Leer lassen damit kein Ton abgespielt wird.
Beliebigen gültigen Pfad zu einer Datei eintragen, die als Wählton genutzt wird. Wenn diese Datei nicht existiert, wird eine Wählton-Datei erzeugt und genutzt.
#### _records_
Ein optionaler Parameter zu einem gültigen Dateinamen, unter dem die Gespräche aufgezeichnet werden.
Ist der Parameter leer, werden keine Gespräche aufgezeichnet.
Der Parameter wird zur Erstellung der Record-Datei mit strftime geparst und kann somit z.B. folgende Platzhalter enthalten:
- %Y - Jahr vierstellig
- %m - Monat zweistellig
- %d - Tag zweistellig
- %H - Stunde im 24-Stundenformat
- %M - Minute zweistellig
- %S - Sekunde zweistellig

Mehr Platzhalter unter:
https://docs.python.org/2/library/datetime.html#strftime-strptime-behavior
#### _record_while_dialing_
Ein optionaler Parameter der True oder False annehmen kann. Bei True wird die Aufnahme von records bereits mit dem Drücken der Klingeltaste gestartet. Bei False wird erst begonnen, wenn das Gespräch hergestellt wurde.
### [AdminNumbers]
Unter AdminNumbers sind Telefonnummern ausgeführt, die den DoorPi anrufen können. DoorPi kann im SIP-Server eine Telefonnummer zugewiesen werden, die entweder von intern oder von extern angerufen werden kann.
Nur Telefonnummern, die hier aufgelistet sind und den Wert "activ" haben, werden auch wirklich durchgestellt. Alle anderen Nummern werden abgewiesen.
Somit kann ich z.B. vom Handy aus die Türsprechanlage anrufen und "hören" was da los ist. An der Türsprechanlage wird keine separate Benachrichtigung ausgegeben, die anzeigt, dass eine Verbindung hergestellt wurde. Es ist also eine Art Bybyphone-Modus.

## Beispieldatei

    [SIP-Phone]
    sipphonetyp = pjsua
    server = 192.168.178.1
    username = 621
    password = raspberry
    realm = fritz.box
    
    [DTMF]
    "#" = out:0,1,0,3
    "**7378278*" = restart
    ; 7378278 is restart at Dialpad in T9-Style
    "**732668*" = reboot
    ; 732668 is reboot at Dialpad in T9-Style
    
    [InputPins]
    0 = call:**612
    1 = call:**613
    2 = call:**611
    3 = break
    
    [OutputPins]
    0 = open_door 0
    7 = is_alive_led
    
    [DoorPi]
    is_alive_led = 7
    dialtone = /home/pi/DoorPi/doorpi/media/ShortDialTone.wav
    records = /home/pi/DoorPi/records/%Y-%m-%d_%H-%M-%S.wav
    record_while_dialing = false
    
    [AdminNumbers]
    **612 = active
    **613 = active