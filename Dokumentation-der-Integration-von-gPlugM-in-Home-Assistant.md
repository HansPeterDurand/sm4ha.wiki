# Versionskontrolle

| Version  | Änderung           | Datum      | Autor             |
| :------: |:-------------------| :----------| -----------------:|
| 2.0      | Wiki Version       | 29.07.2026 | Hans Peter Durand |
| 2.1      | Übernahme fertig   | 04.08.2026 | Hans Peter Durand |
| 2.2      | Versionen          | 12.10.2026 | Hans Peter Durand |
| 2.3      | Utility Meter      | 20.10.2026 | Hans Peter Durand |
| 2.4      | Exception Handling | 21.10.2026 | Hans Peter Durand |

# Ausgangslage
Seit dem Jahr 2021 ist in unserem Haus ein Smart Meter vom Typ E450 (Firma Landis & Gyr) installiert und im operationellen Betrieb. Aus diversen Gründen bin ich daran interessiert, wann und wieviel elektrische Energie (Hoch- und Niedertarif) ich beziehe. Der Energiedienstleister ist die [Energie Thun AG](https://energiethun.ch/). 

Seit nahezu zwei Jahren betreibe ich zwei Instanzen (eine Test- und Produktions-Plattform) von Home Assistant. [Home Assistant](https://www.home-assistant.io/) ist eine kostenlose, quelloffene Software zum Thema Hausautomation. Mittels dieser Software will ich den elektrischen Energieverbrauch visualisieren/auswerten und mir ein Abbild des aktuellen Energieverbrauchs zu machen.
Per Zufall bin ich auf [Produkte der Firma Gantrisch Energie AG](https://gplug.ch/) gestossen, welche unter anderem auch in Home Assistant integriert werden können. Es besteht bereits eine Beschreibung für das Produkt gPlugD ([Integration gPlug in Home Assistant](https://gplug.ch/blog/integration-gplug-in-home-assistent/)).  

Diese Dokumentation beschreibt die Integration auf der Test Plattform von Home Assistant. Sie ist eine Ergänzung zu den bestehenden Dokumentationen der Firma Gantrisch Energie AG und soll weiteren zukünftigen Benutzern die Integration erleichtern. Die Dokumentation widerspiegelt meinen Stand des Wissens vom Juli 2026.

<img width="1887" height="500" alt="E450-gPlugM" src="https://github.com/user-attachments/assets/0296bdc0-0e97-41cd-9108-8a2ea75d7420" />



# Ist Zustand
Als IoT-Adapter für den Landis + Gyr (L+G) Smart Meter E450 eignet sich das [Produkt gPlugM](https://gplug.ch/produkte/gplugm/).
Folgende Komponenten und Software Versionen werden eingesetzt

## Software
### Smart Meter:
* Landis & Gyr E450

### Home Assistant
* 2026.10 Bestehend aus:
  * Core 2026.10.1
  * Supervisor 2026.09.3
  * Operating System 18.3
  * Frontend 20260930.3
* Folgende Integration ist aus meiner Sicht notwendig ja unabdingbar
  * Tasmota - Mit dieser Integration kann die Tasmota basierte Autodiscovery von MQTT Topics genutzt werden.
* Folgende Apps werden benötigt:
  * Mosquito MQTT Broker 7.1.1
  * MQTT Explorer 1.0.3 (Hilfreich für Fehlersuche). Es gibt seit einiger Zeit auch ein MQTT-Client der unter Windows oder Linux betrieben werden kann ([Link](https://mqtt-explorer.com/)). Ebenfalls sehr empfehlenswert.

### gPlugM IoT-Adapter
* Modell: gPlugM (Tasmota Version: 15.3.0 [tasmota32])

## IP-/WLAN-Netzwerk
Die Kommunikation mit Home Assistant bzw. der Management Schnittstelle des gPlugM IoT-Adapters erfolgt mittels einer WLAN-Verbindung. 
* In meinem Fall wird dabei ein dediziertes WLAN (mit eigener SSID "Telemetrie" ) genutzt.
* Die WLAN-Verbindung zwischen dem gPlugM IoT Adapter und dem WLAN Access Point ist verschlüsselt.
* Es wird ein IPv4 Subnetz gemäss [RFC 1918](https://www.rfc-editor.org/rfc/rfc1918.html) verwendet. 
* Der Zugriff auf dieses Subnetz vom Internet aus ist nicht möglich.

# Vorgehen
Folgende Arbeitsschritte wurde ausgeführt
1. Kontaktaufnahme mit dem Energiedienstleister mit dem Ziel:
   1. Eine Ansprechperson zu erhalten
   2. Um zu erfahren welche Informationen der Stromlieferant bzw. der Smart Meter liefert bzw. zu Verfügung stellt.
   3. Um Technische Fragen/Probleme bei der Betriebsaufnahme abzuklären
2. Anschluss des gPlugM IoT-Adapters an das WLAN bzw. Die Integration in das IP-Netzwerk.
3. Anschluss des gPlugM IoT-Adapters an den Smart Meter und anschliessend der Verbindungstest zwischen dem Smart Meter und dem gPlugM IoT Adapter.
4. Konfiguration der Verbindung zwischen dem gPlugM IoT Adapter und der Home Assistant Instanz via MQTT.
5. Test der Verbindung zwischen dem gPlugM IoT Adapter und der Home Assistant Instanz auf Stufe Netzwerk als auch Stufe MQTT mittels dem MQTT Explorer.
6. Anpassungen/Konfiguration der Home Assistant Umgebung
7. Konfiguration / Anpassung des Energie Dashboards.
# 1. Kontaktaufnahme mit dem Energiedienstleister
Der Energielieferant (Energie Thun AG) stellt 1/4 jährlich Rechnung für den Bezug von Strom, Wasser und Gas. Ab Q2/2026 stehen den Kunden Informationen über den Energieverbrauch zu Verfügung. Mein Anliegen für die Nutzung der Schnittstelle des Smart Meters formulierte ich mittels einer Supportanfrage via E-Mail an die Energie Thun AG.

Der Smart Meter Landis & Gyr E450 ist in der Lage diverse Informationen zum Thema Energieverbrauch bzw. Energielieferung über die Endkundenschnittstelle zu Verfügung zu stellen. Bei der für den gPlugM IoT Adapter genutzten Kundenschnittstelle handelt es sich um die M-Bus Schnittstelle (Feldbus). Informationen dazu sind über folgende Links verfügbar:

Informationen zum Thema M-Bus
https://de.wikipedia.org/wiki/M-Bus_(Feldbus)
https://m-bus.com/

Informationen der Firma Landis & Gyr
https://www.landisgyr.ch/webfoo/wp-content/uploads/2025/03/LandisGyr_Standard-CIP-Liste.pdf

Sehr interessant: Branchenempfehlung Strommarkt Schweiz - Standards Kundenschnittstelle für intelligente Messsysteme
https://www.strom.ch/de/media/15467/download

Messwerte wie Energiemengen (Zählerstände) oder Leistungswerte werden über so genannte OBIS-Kennziffern/Codes gekennzeichnet.

Informationen zum Thema OBIS-Kennziffern/Codes

[IEC 62056-6-1:2023 - IEC 62056-6-1:2023](https://cdn.standards.iteh.ai/samples/104764/8356233bf80942e9ba6d5ac9cbdf3af0/IEC-62056-6-1-2023.pdf)

Erklärvideo auf YouTube: [OBIS-Kennziffer einfach erklärt](https://youtu.be/3MBf2GEXTHQ?si=Ti963HoSTKP2gsR0)

# 2. Anschluss des gPlugM IoT-Adapters an das IP-Netzwerk (WLAN-Verbindung)
Das dedizierte Telemetrie WLAN (mit der SSID: "Telemetrie") wurde auf dem gPlugM IoT Adapter konfiguriert.

<img width="200" height="400" alt="wlan" src="https://github.com/user-attachments/assets/0bf8ac4b-6312-4dab-9f43-9a3e4e59cf34" />

# 3. Anschluss des gPlugM IoT-Adapters an den Smart Meter 
Sobald die Schnittstelle durch den Stromlieferanten freigeschaltet wurde, kann der gPlugM IoT Adapter an das Smart Meter angeschlossen werden. Die ersten Resultate war nicht gerade viel versprechend. Das Web Interface des gPlugM IoT Adapters zeigten keine Informationen an:

<img width="600" height="500" alt="noinfo" src="https://github.com/user-attachments/assets/81973ba8-dd6e-427d-8ea2-fb8d2fd460e2" />

Auf Anraten des Supports von Gantrisch Energie AG wurde überprüft, ob überhaupt ein Datentransfer zwischen
dem Smart Meter und dem gPlugM IoT Adapter stattfindet. Die entsprechenden Informationen zum Vorgehen sind hier zu finden: [Smart Meter Daten prüfen](https://gplug.ch/blog/smart-meter-daten-pruefen/).

Dank dem Support von Gantrisch Energie AG konnte festgestellt werden, dass die Daten verschlüsselt übertragen werden. In einem ersten Schritt konnte das Problem dadurch behoben werden, dass die Verschlüsselung durch den Energielieferanten ausgeschaltet wurde (Smart Meter und gPlugM IoT Adapter sind nur wenige cm voneinander entfernt installiert. Der physische Zugriff auf beide Geräte ist abgesichert). Nachdem die Verschlüsselung ausgeschaltet wurde, sind nun auf der Konsole des gPlugM IoT Adapters die durch den Smart Meter gelieferten Daten ersichtlich.

<img width="390" height="900" alt="mitinfo" src="https://github.com/user-attachments/assets/b0f0d3f1-eaff-439e-8af1-d504bf8bd68f" />

Das mit dem gPlugM Adapter mitgelieferte Script ist generisch geschrieben. Ich habe das Script so angepasst (kurz gesagt auskommentiert), dass nur noch die für mich relvanten Werte angezeigt und via MQTT weitergeleitet werden.

<img width="377" height="501" alt="hpt" src="https://github.com/user-attachments/assets/1d398dbb-8e9f-42f5-840b-e2ba49cb2b03" />

Die optimierte Version

## Die Integration Tasmota
Spätestens jetzt wird die Integration "Tasmota" interessant. Damit können Tasmota-Geräte vie MQTT gesteuert/überwacht werden (Home Assistant detektiert seit einiger Zeit, dass Tasmota basierte Geräte im Einsatz sind). Die Integration ist recht einfach:

<img width="506" height="374" alt="tas1" src="https://github.com/user-attachments/assets/8d783098-d056-47fc-8226-b706688a0c09" />

<img width="474" height="209" alt="Tas2" src="https://github.com/user-attachments/assets/225faeb3-22ac-4e64-b3eb-1d603c07342f" />

# 4. Konfiguration der Verbindung zwischen dem gPlugM IoT Adapter und der Home Assistant Instanz via MQTT

Für die Integration des gPlugM IoT Adapter wird ein MQTT-Broker benötigt. Der Mosquito MQTT-Broker ist bereits seit einiger Zeit auf beiden Home Assistant Instanzen (Test und Produktion) installiert und in Betrieb. Für die Integration des gPlugM IoT Adapters wird ein entsprechender User mit Passwort benötigt. Die benötigten Parameter können nun auf der Konsole des gPlugM IoT Adapters konfiguriert werden.

* IPv4 Adresse: 192.168.178.232
* Port Nr.: 1883 
* Benutzer: xxxx
* Passwort: xxxx
* Die Werte für Topic bzw. Fulltopic sind hier vorgegeben


_(User und Passwort sind in der MQTT zugehörigen Dokumentation aufgeführt)_

<img width="200" height="400" alt="mqtt" src="https://github.com/user-attachments/assets/5b20dc55-1f7c-4077-b6a5-f68866076085" />

In meinem Fall lautet der Topic: "tele/gPlugM_43DC2C"

Dies kann mit dem MQTT Explorer überprüft/verifiziert werden:

<img width="1225" height="250" alt="mqttex" src="https://github.com/user-attachments/assets/e26c0d29-092c-45bc-be17-6b74f26a1276" />

## Konfiguration des bzw. der MQTT Topics

### Interessant
MQTT-Topics die einen Präfix "homeassistant" aufweisen, werden automatisch durch Home Assistant erkannt und in Home Assistant übernommen (dieser Umstand trifft in unserem Fall nur zu, wenn die Tasmota Integration auf Home Assistant installiert ist).

**Topics mit einem anderen Präfix müssen manuell konfiguriert werden bzw. werden durch die zugehörige App (z.B.: bei der Home Assistant App [Zigbee2MQTT](https://www.zigbee2mqtt.io/)) konfiguriert.** 

Bei der manuellen Konfiguration unterscheidet man zwischen einer temporären und einer dauerhaften Konfiguration:

* Temporär: Die Konfiguration erfolgt über die Benutzeroberfläche des Mosquitto MQTT Brokers. Nach einem Neustart von Home Assistant bzw. von MQTT geht diese Konfiguration verloren b.z.w. muss neu gemacht werden.
* Dauerthaft: Um ein dauerhaftes Abonnement für ein MQTT-Topic zu erstellen, muss die Konfiguration in Home Assistant angepasst werden. Dies geschieht in der Regel über die configuration.yaml-Datei.

### Temporäre, manuelle Konfiguration
Die manuelle Konfiguration erfolgt über die Benutzeroberfläche des Mosquito MQTT Brokers:  _"Einstellungen / Geräte & Dienste"_ danach wird die Integration MQTT gewählt. In den MQTT-Einstellungen kann dann das MQTT-Topic (in unserem Falle: **"tele/gPlugM_43DC2C/SENSOR**" abonniert werden.

<img width="552" height="630" alt="Abo" src="https://github.com/user-attachments/assets/2dd53ad2-9e7f-4f16-b08f-b87c2addbde2" />

### Dauerhafte, manuelle Konfiguration
Die Konfiguration wird in der Datei configuration.yaml vorgenommen. Dabei wird das Attribut ["state_topic"](https://www.home-assistant.io/integrations/sensor.mqtt/) verwendet.

```yaml
homeassistant:
  customize:
    sensor.gplugm_z_ei:
      state_topic: "tele/gPlugM_43DC2C/SENSOR"
      unit_of_measurement: "kWh"
      device_class: energy
      state_class: total_increasing

```
Im obigen Beispiel wurden weiter Anpassungen/Konfigurationen vorgenommen. Diese sind notwendig und werden im nachfolgenden Kapitel "Anpassungen/Konfiguration der Home Assistant Umgebung" besprochen.

### Automatische Konfiguration oder Autodiscovery
Der nachfolgende Abschnitt beschreibt, wie MQTT Topics automatisch konfiguriert werden können. Dabei ist folgendes zu beachten:
* Es hat in der Vergangenheit einige Veränderungen/Anpassungen bei gegeben. Und zwar auf Seite Home Assistant und auf Seite Tasmota. Dieser Text gibt den Aktuellen Stand des Wissens vom Oktober 2026 wider.
* Auch wen Topics automatisch konfiguriert werden können bzw. eine Autodiscovery möglich ist, werden aber immer noch manuelle Konfigurationsschritte wie im nachfolgenden Kapitel "Anpassungen/Konfiguration der Home Assistant Umgebung" aufgeführt sind benötigt. Aus meiner Sicht stellt sich dann die Frage, ob man nicht alles an zentraler Stelle manuell konfiguriert oder nicht? Die Meinungen dazu sind vielfältig…

Fazit:
Autodiscovery von MQTT Topics ist möglich und funktioniert auch einwandfrei, insofern die geforderten Randbedingungen erfüllt sind. Gemäss meinem heutigen Wissensstand (Oktober 2026) sind diese Bedingungen erfüllt.

Hier eine (eben nicht kurze) Beschreibung zum Thema Autodiscovery, die ich von Google Gemini "erhalten" habe

#### Begin - Google Gemini
Der Unterschied zwischen den beiden Autodiscovery-Varianten in Home Assistant liegt im Grunde darin, wer das Sagen hat und wie die Geräte-Informationen formatiert sind.
Beide nutzen MQTT im Hintergrund, aber sie sprechen eine andere "Sprache".
Der direkte Vergleich
1. Das klassische MQTT Autodiscovery (Home Assistant Standard)
   * Wie es funktioniert: Das ist das allgemeine Protokoll, das von Home Assistant vorgegeben wird. Jedes beliebige Smart-Home-Gerät (egal ob Tasmota, ein selbstgebauter Arduino oder ein Zigbee2MQTT-Gateway) kann eine Nachricht an ein bestimmtes Thema (meistens homeassistant/...) senden. In dieser Nachricht steht im JSON-Format: "Hallo, ich bin ein Temperatursensor, das ist mein Name und auf diesem MQTT-Kanal sende ich meine Daten."
   * Vorteil: Extrem flexibel. Es ist der universelle Standard für alles, was kein eigenes Home Assistant-Addon hat.
   * Nachteil für Tasmota: Der Tasmota-Chip muss die Struktur von Home Assistant exakt nachbauen. Das verbraucht auf den kleinen ESP8266-Chips recht viel Speicher und Rechenleistung.
2. Das Tasmota Autodiscovery (Die heute native Tasmota-Integration)
   * Wie es funktioniert: Hier nutzt Home Assistant die offizielle Tasmota-Integration. Tasmota-Geräte senden standardmäßig ein eigenes Entdeckungs-Signal auf dem MQTT-Kanal tasmota/discovery/. Die Tasmota-Integration in Home Assistant lauscht speziell auf dieses Signal, versteht die Tasmota-eigene Struktur perfekt und legt das Gerät sofort an.
   * Vorteil: Perfekt auf Tasmota abgestimmt. Es unterstützt herstellerseitig komplexe Geräte (wie Tasmota-Schalter, Dimmer oder Relais) viel stabiler. Zudem spart es Ressourcen auf dem Gerät selbst, weil Tasmota keine "fremden" HA-Formate emulieren muss.
   * Wichtige Einstellung: Damit das funktioniert, muss in der Tasmota-Konsole der Befehl SetOption19 0 aktiv sein (das ist bei neueren Tasmota-Versionen der Standard).
Kurz gesagt: Früher hat Tasmota sich so verstellt, dass es wie ein allgemeines MQTT-Gerät aussah (SetOption19 1). Heute nutzt man die offizielle Tasmota-Integration (SetOption19 0), bei der Home Assistant Tasmota direkt an der eigenen "Stimme" erkennt.
Wo kann ich mich weiter dazu informieren?
Für die tiefergehende Einrichtung und Hintergrundinfos sind diese offiziellen Dokumentationen die besten Anlaufstellen:
* Für Tasmota-Geräte (Empfohlener Weg):
Die offizielle [Tasmota Dokumentation für Home Assistant](https://tasmota.github.io/docs/Home-Assistant/) erklärt genau, wie die native Integration funktioniert und welche Konsolenbefehle (wie z. B. SetOption30 um zu definieren, ob ein Relais ein Licht oder ein Schalter ist) wichtig sind.
* Für die Home Assistant Seite der Integration:
In der [Home Assistant Tasmota Integration Anleitung](https://www.home-assistant.io/integrations/tasmota/) siehst du, welche Voraussetzungen deine Tasmota-Firmware erfüllen muss (mindestens Version 9.2).
* Falls du eigene Geräte via MQTT einbinden willst:
Wenn du wissen möchtest, wie das allgemeine Protokoll aufgebaut ist (z.B. für DIY-Projekte), hilft dir die [Home Assistant MQTT Discovery Dokumentation](https://www.home-assistant.io/integrations/mqtt/#mqtt-discovery).
#### End - Google Gemini
# 5. Verbindungstest zwischen dem gPlugM IoT Adapter und Home Assistant
Auf der Home Assistant Instanz waren zuerst keine Entitäten ersichtlich. Das Problem bzw. die Ursache konnte mit der App MQTT Explorer lokalisiert werden. Auf dem MQTT Explorer sind die durch den gPlugM IoT Adapter gelieferten Daten ersichtlich. Das zugehörige MQTT-Topic lautet "**tele/gPlugM_43DC2C/SENSOR**".

<img width="1200" height="311" alt="exp1" src="https://github.com/user-attachments/assets/3f385988-b384-4c0f-93e8-a56f39942823" />

Diese Abbildung ist etwas älter (die Tasmota Integration war zu diesem Zeitpunkt nicht installiert) und zeigt die Werte des Topics: "tele/gPlugM_43DC2C/SENSOR" auf.

<img width="1200" height="350" alt="exp2" src="https://github.com/user-attachments/assets/1c66eca5-8bc5-46ff-9722-4061b1796343" />

Diese Abbildung ist aktueller (Stand Juli 2026). Es fällt auf, dass ein weiterer Topic vorhanden ist. Er lautet: "tasmota/discovery/94A99043DC2C". Dieser Topic wurde durch die Tasmota Integration automatisch generiert und zeigt neben der Konfiguration ("**tasmota/discovery/94A99043DC2C/config**") auch auf, wann der gPlugM Adapter zuletzt gestartet wurde ("**tasmota/discovery/94A99043DC2C/sensors**").
# 6. Anpassungen/Konfiguration der Home Assistant Umgebung
Nachdem das MQTT Topic erfolgreich Abonniert wurde, sind entsprechenden Entitäten in Home Assistant sichtbar. Diesen Entitäten kann ein passender Name zugewiesen werden. In unserem Fall wir der _Entität sensor.gplugm_z_ei_ der Name "**Bezug Gesamtenergie (HT und NT)**" zugewiesen.

<img width="500" height="700" alt="ed1" src="https://github.com/user-attachments/assets/35d514e2-f293-4ba2-844e-e73f839795df" />

Abbildung: Bezug Gesamtenergie (HT und NT)

<img width="500" height="700" alt="ed2" src="https://github.com/user-attachments/assets/359ebe49-a845-43b9-bed1-7695a394bd08" />

Abbildung: Bezug Hochtarif (HT)

<img width="500" height="700" alt="ed3" src="https://github.com/user-attachments/assets/9561b621-bca9-4e2c-aeef-571a7e4d1f9e" />

Abbildung: Bezug Niedertarif (NT)

Home Assistant benötigt für die Visualisierung/Auswertung der durch den gPlugM IoT Adapter gelieferten Messwerte Eigenschaften wie:

unit_of_measurement
device_class
state_class


Die dazu benötigte Konfiguration muss in der Datei configuration.yaml vorgenommen werden:

Hier ein Ausschnitt (aus der Datei configuration.yaml) für die Messwerte in [kWh] bzw. Entitäten:
* sensor.gplugm_z_ei
* sensor.gplugm_z_ei1
* sensor.gplugm_z_ei2

```yaml
homeassistant:
  customize:
    sensor.gplugm_z_ei:
      state_topic: "tele/gPlugM_43DC2C/SENSOR"
      unit_of_measurement: "kWh"
      device_class: energy
      state_class: total_increasing
    sensor.gplugm_z_ei1:
      state_topic: "tele/gPlugM_43DC2C/SENSOR"
      unit_of_measurement: "kWh"
      device_class: energy
     state_class: total_increasing
    sensor.gplugm_z_ei2:
      state_topic: "tele/gPlugM_43DC2C/SENSOR"    
      unit_of_measurement: "kWh"
      device_class: energy
      state_class: total_increasing
```

Hier ein Ausschnitt (aus der Datei configuration.yaml) für die Messwerte in [kW] bzw. Entitäten:
* sensor.gplugm_z_pi:
* sensor.gplugm_z_po:

```yaml
homeassistant:
  customize:
    sensor.gplugm_z_pi:
      state_topic: "tele/gPlugM_43DC2C/SENSOR"
      unit_of_measurement: "kW"
      device_class: power
      state_class: measurement
    sensor.gplugm_z_po:
      state_topic: "tele/gPlugM_43DC2C/SENSOR"
      unit_of_measurement: "kW"
      device_class: power
      state_class: measurement
```
Good to know:
* [device_class](https://www.home-assistant.io/integrations/sensor/#device-class): energy 
* [device_class](https://www.home-assistant.io/integrations/sensor/#device-class): power 
* [state_class: total_increasing](https://developers.home-assistant.io/blog/2021/08/16/state_class_total/) -  Beschreibt, dass dieser Messwert sich permanent erhöht (wird als immer grösser)
* [state_class: measurement](https://developers.home-assistant.io/blog/2021/08/16/state_class_total/) - Beschreibt dass es sich um einen wechselnden Messwert handelt (z.B.: Spannung, Stromstärke, Leistung)

Tipp: Die Konfiguration bzw. Die YAML-Syntax unbedingt prüfen (Entwicklerwerkzeuge von Home Assistant)
 
Interessant sind die Helpers in Home Assistant. Sie sind ein sehr nützliches Tool, um den Verbrauch von Zählern (z.B. für Strom, Wasser, Gas, Heizung) über bestimmte Zeiträume zu verfolgen und automatisch zurückzusetzen. Sie sind ideal, um aggregierte Verbrauchsdaten für das Home Assistant Energie-Dashboard oder für eigene Auswertungen zu generieren. Weitere Infos zum Thema Utility Meter sind hier zu finden: 
https://www.home-assistant.io/integrations/utility_meter/
 
Die nachfolgend aufgeführten Helpers nutzen folgende Entitäten:

* sensor.gplugm_z_ei
* sensor.gplugm_z_ei1
* sensor.gplugm_z_ei2

```yaml
utility_meter:
  energy_in_daily_ei:
    source: sensor.gplugm_z_ei
    cycle: daily
  energy_in_weekly_ei:
    source: sensor.gplugm_z_ei
    cycle: weekly
  energy_in_monthly_ei:
    source: sensor.gplugm_z_ei
    cycle: monthly
  energy_in_yearly_ei:
    source: sensor.gplugm_z_ei
    cycle: yearly
 
  energy_in_daily_ei1:
    source: sensor.gplugm_z_ei1
    cycle: daily
  energy_in_weekly_ei1:
    source: sensor.gplugm_z_ei1
    cycle: weekly
  energy_in_monthly_ei1:
    source: sensor.gplugm_z_ei1
    cycle: monthly
  energy_in_yearly_ei1:
    source: sensor.gplugm_z_ei1
    cycle: yearly
 
  energy_in_daily_ei2:
    source: sensor.gplugm_z_ei2
    cycle: daily
  energy_in_weekly_ei2:
    source: sensor.gplugm_z_ei2
    cycle: weekly
  energy_in_monthly_ei2:
    source: sensor.gplugm_z_ei2
    cycle: monthly
  energy_in_yearly_ei2:
    source: sensor.gplugm_z_ei2
    cycle: yearly
```
Tipp: Die Konfiguration bzw. Die YAML-Syntax unbedingt prüfen (mittels der Entwicklerwerkzeuge von Home Assistant)

Als Alternative bietet sich die Konfiguration der Utiliy Meter via GUI an. Die ist möglich ab der Version 2022.4 von Home Assistant. Und zwar über: _Einstellungen ➔ Geräte & Dienste ➔ Helfer_.

<img width="500" height="900" alt="Helper Wasser" src="https://github.com/user-attachments/assets/ee9654f1-6fd1-4910-9dac-ac37289674ea" />

Abbildung: Konfiguration des Helpers vom Typ "Utility Meter"

Anmerkung: Persönlich habe ich den Eindruck, dass die Konfiguration via GUI besser und übersichtlicher ist.

# 7. Exception Handling
Es kann der Fall eintreten, dass keine Daten vom Sensor geliefert werden. In meinem Fall trat dies nach einem Sensor-Reset des gPlugM Adapters oder nach einem Update des MQTT Brokers ein. (In diversen Foren  wird erwähnt, dass derselbe Effekt nach einem Decodier-Fehler oder einem WLAN Unterbruch auftreten könne.) Diese Störung führt zu "peaks" im Energy Dashboard und natürlich auch in der Datenbank. Um dies zu verhindern müssen die gelieferten Daten überprüft un wo notwendig angepasst werden. Hier eine Beispiel für den Gesamtverbrauch der el. Energie bezeichnet mit "Strom Wirkleistung Bereinigt"

```yaml
template:
  - sensor:
      - name: "Strom Wirkleistung Bereinigt"
        unique_id: strom_wirkleistung_bereinigt
        unit_of_measurement: "kW"
        device_class: power
        state_class: measurement
        state: >
          {% set raw = states('sensor.gplugm_z_pi') %}
          {% set last = this.state | float(0) %}
          
          {# Prüfen, ob der Rohwert eine gültige Zahl ist #}
          {% if raw in ['unavailable', 'unknown', 'none'] or raw is none %}
            {{ last }}
          {% else %}
            {% set val = raw | float(0) %}
            {# Wenn der neue Wert kleiner ist als der alte (Absturz/Reset) oder 0, behalte den letzten Wert #}
            {% if val < last or val == 0 %}
              {{ last }}
            {% else %}
              {{ val }}
            {% endif %}
          {% endif %}
```



# 8. Konfiguration / Anpassung des Energie Dashboards.
Home Assistant beinhaltet bereits bei der Installation ein Dashboard zum Thema Energie. Damit kann der der Bezug aber auch die Lieferung von Energie erfasst werden. In diesem Fall ist nur die Lieferung von elektrischer Energie erfasst.

Bezug am 12. März 2026
<img width="1200" height="400" alt="edb1" src="https://github.com/user-attachments/assets/a3ea2803-85b4-42ef-81ab-bde59e2145d1" />

Bezug über den Zeitraum vom 1. bis am 12. März (morgens)
<img width="1200" height="400" alt="edb2" src="https://github.com/user-attachments/assets/787b1d45-85e4-43bb-8b5e-56de1c34899d" />
