# Telegram-Temperatursensor

***

## Erste Schritte
### WLAN einrichten
Verbinde dich (Smartphone/PC) mit dem WLAN des Moduls "Telegram Sensor". (Passwort s. Hardware)  
Es öffnet sich die Startseite des Sensor-Moduls http://192.168.4.1  
Über Configure WiFi die Daten deines WLAN eingeben.  

![](https://github.com/umbm/Telegram-Temperatursensor/blob/main/img/wifis.png)


Das 3. Feld bei der Ersteinrichtung unverändert lassen, damit der vorkonfigurierte Bot erhalten bleibt!

### Bot verbinden
Nun in die Telegram-App wechseln und nach dem Namen des Bot (s. Hardware) suchen.   
Der Name des Sensors ist vorprogrammiert, kann aber später angepasst werden.   
  
Mit /start wird der Chat gestartet, folge dann den weiteren Schritten zur Festlegung des 1. Nutzers.   
(Werks-PW s. Hardware)
  
![]( https://github.com/umbm/Telegram-Temperatursensor/blob/main/img/starts.png)   

***

     
## Benutzer-Befehle 
#### /start
Anmeldung beim Sensor.  
Ein noch nicht registrierter Nutzer muss mit der nächsten Nachricht das Werks-Passwort senden und wird damit in die Liste der berechtigten Benutzer aufgenommen. Für den 1. Nutzer (= Admin) wird anschließend die Änderung des Werks-Passworts angestoßen. Dieser Vorgang kann nicht übersprungen werden.  
Es ist empfohlen, dass sich nur der 1. Nutzer auf diese Weise anmeldet, damit das Passwort nicht an andere Nutzer weitergegeben werden muss.  
Stattdessen sollte der 1. Nutzer (= Admin) die weiteren Nutzer-IDs hinzufügen. (s. die Admin-Befehle)  
Für das Werks-Passwort s. Hardware.

#### /temp
Aktuelle Temperatur, kann jederzeit unabhängig vom Intervall abgerufen werden.

#### /status
Übersicht der Sensor-Einstellungen.

#### /alarm
Anzeige und Änderung der Alarmtemperatur.      
Fällt oder steigt die gemessene Temperatur auf diesen Wert, erfolgt eine Alarmmeldung.  
Der Alarm wird erst aufgehoben, wenn die aktuelle Temperatur wieder um 2°C von der Alarmtemperatur abweicht. Dies verhindert häufige Alarmmeldungen bei kleinen Schwankungen.   
Die Eingabe erfolgt mit vorangestellter Kennung **s** für **s**teigend, oder **f** für **f**allend.    
Beispiele:   
**s30** bedeutet, Alarm wenn die Temperatur auf 30°C oder höher steigt.     
**f10** bedeutet, Alarm wenn die Temperatur auf 10°C oder weniger fällt.   
Zur Überwachung einer Gefriertruhe, die nicht wärmer als -18°C werden soll, ist die richtige Einstellung **s-17**.   
Zur Überwachung eines Winter-Gewächshauses, das nicht kälter als 10°C werden sollte, ist die richtige Einstellung **f9**.    
   
Werte zwischen -25 und 80 sind möglich, Standardwert ist f10 (fallend bei 10°C).  
Alarmmeldungen werden gleichzeitig an alle registrierten Nutzer verschickt.   
Der Admin hat die Möglichkeit, den Alarm mit [/resetalarm](https://github.com/umbm/Telegram-Temperatursensor/wiki/Home/wiki#resetalarm) vorzeitig zu deaktivieren (bevor die 2°C Abweichung erreicht wurden).


#### /interval
Änderung des Intervalls für die regelmäßige Benachrichtigung.   

Es ist die Eingabe als Stunden oder Minuten möglich. 
Bei Stunden sind Werte zwischen 0 und 24 h möglich, bei Minuten 0 und 1440.    
Die Eingabe erfolgt mit vorangestellter Kennung **h** für **Stunden** oder **m** für **Minuten**.   
Beispiele:    
**h6** entspricht 6 Stunden.    
**m90** entspricht 90 Minuten.   
**h0** oder **m0** bedeutet aus.   
Voreinstellung ist 6 Stunden (h6).  

Intervallmeldungen werden gleichzeitig an alle registrierten Nutzer verschickt.
Die Einstellung des Intervalls hat keinen Einfluss auf die Überwachung der Alarmtemperatur.         


#### /neustart
Neustart und WiFi-Neuverbindung des Sensors. Gespeicherte Einstellungen bleiben erhalten.


#### /killid
Eigene ID vom Bot abmelden.


***

## Erweiterte Admin-Befehle
#### /listid
Listet die IDs aller registrierten Nutzer auf.

#### /addid:xxxxxxx
Fügt einen Nutzer über seine ID hinzu. Syntax: /addid:xxxxxxxx  
Jeder Nutzer kann sich über https://telegram.me/myidbot mit dem Befehl /getid seine ID anzeigen lassen.  
Die Eingabe der ID wird nicht auf Plausibilität geprüft!  
Sei sorgsam beim Hinzufügen neuer User-IDs, sonst bekommen evtl. fremde Nutzer Zugriff auf deinen Sensor oder die Nachrichten verschwinden im Daten-Nirvana!

#### /killid:xxxxxxxx
Löscht einen gespeicherten Nutzer aus der Liste der angemeldeten Nutzer:    
Syntax: /killid:xxxxxxxx"   
Die Admin-ID kann nur über zurücksetzen auf die Werkseinstellungen entfernt werden.

#### /resetpw:aktuellesPasswort
Anstoßen der Änderung des momentanen Admin-Passworts.

#### /setpw:neuesPasswort
Festlegen des neuen Passworts.  
Dieser Befehl ist nur nach der 1. Registrierung des Admin oder nach /resetpw zugänglich

#### /resetalarm
Setzt einen aktiven Alarm zurück, auch wenn die normale Temperatur dafür (Abweichung von 2°C zur Alarmtemperatur) noch nicht erreicht ist.

#### /bottoken  
Zeigt den aktuell genutzten Bot-Token an.  
Bitte speichere dir diesen Schlüssel, veröffentliche diesen aber nicht für andere Personen.

#### /factory:Passwort
Zurücksetzen auf Werkseinstellungen. 
Befehl wird nur mit dem Admin-Passwort ausgeführt: /factory:Passwort  
Danach erfolgt eine Sicherheitsabfrage.  
Alle gespeicherten Nutzer (auch Admin) werden gelöscht, die Standardwerte für Intervall (6 h) und Alarmtemperatur (10 °C) werden wiederhergestellt. Die Einstellungen des WLAN werden gelöscht. 
Werksreset sollte nur ausgeführt werden, wenn man sich in unmittelbarer Nähe des Sensors befindet, sonst bekommt man keine Verbindung für die anschließende [Neueinrichtung](https://github.com/umbm/Telegram-Temperatursensor/wiki#wlan-einrichten):  

Wenn der Sensor keine Verbindung zu einem bekannten WLAN herstellen kann, öffnet er ein eigenes WLAN mit 
SSID: "Telegram Sensor" 
Netzwerk-Schlüssel: s. Hardware.  
Mit diesem provisorischen WLAN verbinden, der Browser öffnet sich mit dem Menü zur Verbindung mit dem neuen WLAN. 
Sollte die Seite sich nicht öffnen: http://192.168.4.1

### Notfall-Reset
Ein Notfall-Reset auf Werkseinstellungen kann notwendig werden, wenn z.B. der Telegram-Account des Admin nicht mehr zur Verfügung steht (z.B. unvorhergesehener Wechsel der zugeordneten Telefonnummer).  
Dazu als unbekannter Nutzer den Chat mit /start beginnen und anstatt Werks-Passwort das Notfall-Passwort (s. Hardware) eingeben.   
Dadurch wird dann auch der ehemalige Admin-Account entfernt, ohne dass man Zugriff als Admin haben muss.