# Versionskontrolle

| Version  | Änderung     | Datum      | Autor             |
| :------: |:-------------| :----------| -----------------:|
| 2.0      | Wiki Version | 29.07.2026 | Hans Peter Durand |

# Ausgangslage
Seit dem Jahr 2021 ist in unserem Haus ein Smart Meter vom Typ E450 (Firma Landis & Gyr) installiert und im operationellen Betrieb. Aus diversen Gründen bin ich daran interessiert, wann und wieviel elektrische Energie (Hoch- und Niedertarif) ich beziehe. Der Energiedienstleister ist die [Energie Thun AG](https://energiethun.ch/). 
Seit nahezu zwei Jahren betreibe ich zwei Instanzen (eine Test- und Produktions-Plattform) von Home Assistant. [Home Assistant](https://www.home-assistant.io/) ist eine kostenlose, quelloffene Software zum Thema Hausautomation. Mittels dieser Software will ich den elektrischen Energieverbrauch visualisieren/auswerten und mir ein Abbild des aktuellen Energieverbrauchs zu machen.
Per Zufall bin ich auf [Produkte der Firma Gantrisch Energie AG](https://gplug.ch/) gestossen, welche unter anderem auch in Home Assistant integriert werden können. Es besteht bereits eine Beschreibung für das Produkt gPlugD ([Integration gPlug in Home Assistant](https://gplug.ch/blog/integration-gplug-in-home-assistent/)).  

Diese Dokumentation beschreibt die Integration auf der Test Plattform von Home Assistant. Sie ist eine Ergänzung zu den bestehenden Dokumentationen der Firma Gantrisch Energie AG und soll weiteren zukünftigen Benutzern die Integration erleichtern. Die Dokumentation widerspiegelt meinen Stand des Wissens vom Juli 2026.

<img width="1887" height="600" alt="E450-gPlugM" src="https://github.com/user-attachments/assets/0296bdc0-0e97-41cd-9108-8a2ea75d7420" />



# Ist Zustand
Als IoT-Adapter für den Landis + Gyr (L+G) Smart Meter E450 eignet sich das [Produkt gPlugM](https://gplug.ch/produkte/gplugm/).
Folgende Komponenten und Software Versionen werden eingesetzt

## Software
### Smart Meter:
* Landis & Gyr E450

### Home Assistant
* 2026.07 Bestehend aus:
  * Core 2026.7.4
  * Supervisor 2026.07.3
  * Operating System 18.1
  * Frontend 20260624.6
* Folgende Integration ist aus meiner Sicht notwendig ja unabdingbar
  * Tasmota - Mit dieser Integration kann die Tasmota basierte Autodiscovery von MQTT Topics genutzt werden.
* Folgende Apps werden benötigt:
  * Mosquito MQTT Broker 7.1.0
  * MQTT Explorer 1.0.3 (Hilfreich für Fehlersuche). Es gibt seit einiger Zeit auch ein MQTT-Client der unter Windows oder Linux betrieben werden kann ([Link](https://mqtt-explorer.com/)). Ebenfalls sehr empfehlenswert.

### gPlugM IoT-Adapter
* Modell: gPlugM (Tasmota Version: 15.3.0 [tasmota32])