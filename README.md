# Vevor-BLE-ESPHOME

# ESPHome – Vevor Diesel Standheizung (BLE)

Integration einer **Vevor Diesel-Standheizung mit Bluetooth (BLE)** in [ESPHome](https://esphome.io).  
Damit lässt sich die Heizung über Home Assistant oder die ESPHome-Weboberfläche komfortabel steuern und überwachen.

---

## Unterschiede zu [Bruciatore_BLE](https://github.com/edwardtfn/Bruciatore_BLE)

Diese Implementierung arbeitet mit **drei UUIDs**:

- `fff0` → Service UUID  
- `fff1` → Characteristic (Empfang, Notify)  
- `fff2` → Characteristic (Senden, Write)  

👉 Die Werte sind im Code definiert und können bei Bedarf angepasst werden.  
Dadurch ist die Lösung flexibler und auch für verschiedene Modellvarianten der Heizung nutzbar.

---

## Features

- 🔥 Heizung **Ein/Aus**  
- 🌡️ Zieltemperatur (Automatik-Modus)  
- 💨 Gebläsestufen (Manuell-Modus)  
- 🔄 Moduswechsel: Automatik ↔ Manuell  
- 🌬️ Lüftermodus  
- 🏔️ Höhenmodus (High Altitude Mode)  
- 📊 Sensoren:
  - Betriebsmodus (Manuell/Automatik) momentan nur von manuell auf Automatik
  - Heizungsstatus (inkl. Phasen: Aufwärmen, Zündung, Heizen etc.)  
  - Raumtemperatur  
  - Schalentemperatur  
  - Batteriespannung  
  - Zielwert  
  - Fehlercode (E2 bis E10, CO-Alarm)  
  - Daten aktuell (Verbindung zur Heizung)  

---

## Sicheres Schalten

Die Heizung kennt für Ein und Aus nur **einen Umschaltbefehl**. Deshalb gilt:

- Gesendet wird nur, wenn der gemeldete Zustand vom gewünschten abweicht. Ohne Bestätigung wird bis zu dreimal gesendet.
- Während Abkühlen oder Lüften wird "Ein" abgelehnt.
- Ein Neustart des ESP schaltet die Heizung nicht.
- Kommt 30 s lang nichts von der Heizung, stehen die Werte auf unbekannt, und Temperatur- und Stufenbefehle sind gesperrt.

⚠️ Das ist keine Sicherheitseinrichtung. Die Heizung verbrennt Kraftstoff: CO-Melder verwenden und nicht unbeaufsichtigt betreiben, wo das gefährlich ist. Nutzung auf eigene Gefahr.

Die Zuordnung der Raumtemperatur und der Fehlercodes stammt aus [homeassistant-diesel-heater](https://github.com/Spettacolo83/homeassistant-diesel-heater) (MIT).

---

## Voraussetzungen

- ESP32-Board (z. B. `esp32dev`)  
- Installiertes [ESPHome](https://esphome.io)  
- Vevor Diesel-Standheizung mit Bluetooth (BLE)  

---

## Installation

1. YAML in dein ESPHome-Projekt übernehmen.  
2. In den **Substitutions** anpassen:  

   ```yaml
   substitutions:
     name: bt-vevor-ble
     friendly_name: Diesel_Standheizung
     heater_mac: "XX:XX:XX:XX:XX:XX"   # MAC-Adresse eintragen
     service_uuid: "0000fff0-0000-1000-8000-00805f9b34fb"
     char_fff1_uuid: "0000fff1-0000-1000-8000-00805f9b34fb"
     char_fff2_uuid: "0000fff2-0000-1000-8000-00805f9b34fb"
