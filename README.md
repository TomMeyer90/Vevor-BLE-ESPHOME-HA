# Vevor Diesel-Standheizung (BLE): ESPHome + Home Assistant + Dashboard

Erweiterung zu [Knutnoh/Vevor-BLE-ESPHOME](https://github.com/Knutnoh/Vevor-BLE-ESPHOME) (MIT-Lizenz;
beim Veröffentlichen den Lizenzhinweis des Originals beibehalten).

> **Sicherheit:** Abgas immer sicher ins Freie führen. Ein eigenständiger CO-Melder ist Pflicht, erst recht bei
> unbeaufsichtigtem Heizen („Warm um“, Zeitplan, NFC). Die Heizung nie im Betrieb vom Strom trennen.
> Nutzung auf eigene Verantwortung; nicht alle Funktionen sind an jeder Heizung erprobt.

## Funktionen

- Animiertes Dashboard mit zwei Ansichten (Bedienung, Details) und Schnittgrafik der Heizung
- Ein/Aus-Knopf inklusive Steckdose und Nachlauf, Abschaltschutz, Unterspannungsschutz
- „Warm um …“ mit gelernter Aufheizrate, Zeitplan, NFC-Tag, Handy-Meldung mit Knöpfen (abschaltbar)
- Tank, Verbrauch, Kosten (Diesel und Strom), Wartungserinnerungen (alles Schätzwerte)

## Inhalt

| Datei | Zweck |
|---|---|
| `esphome/vevor-standheizung.yaml` | ESPHome-Config |
| `homeassistant/dashboard.yaml` | Lovelace-Dashboard |
| `homeassistant/package-standheizung.yaml` | Start/Stopp, Zeitplan, Tank, Schutzfunktionen (Basis) |
| `homeassistant/package-standheizung-extras.yaml` | Restlaufzeit, Kosten, Wartung |
| `homeassistant/package-standheizung-komfort.yaml` | „Warm um“, Handy-Meldung, NFC |
| `homeassistant/automation-abschalten-nach-abkuehlen.yaml` | Optional: Steckdose nach dem Abkühlen abschalten |
| `homeassistant/automation-co-alarm-benachrichtigung.yaml` | Optional: Meldung bei CO-Alarm |

## Voraussetzungen

- ESP32 mit eigener Stromversorgung, WLAN-Steckdose mit Leistungsmessung für das Netzteil der Heizung
- Ein Raumtemperatursensor in Home Assistant
- HACS-Karten: `button-card`, `mushroom`, `apexcharts-card`, `auto-entities`, `card-mod`

## Einrichtung

1. **ESPHome:** `secrets.yaml` mit `wifi_ssid` und `wifi_password` anlegen und flashen. Das Passwort des
   Fallback-WLANs in der Config ändern. Die Heizung über den Button **Heizung suchen** koppeln (oder
   `heater_mac` eintragen).
2. **Entitäten ersetzen:** In allen Dateien unter `homeassistant/` per Suchen/Ersetzen die eigenen IDs eintragen:

   | Platzhalter | Bedeutung |
   |---|---|
   | `diesel_standheizung_5bacf8` | Präfix deines ESP32 (Gerätename + MAC-Suffix) |
   | `switch.standheizung_steckdose` | WLAN-Steckdose |
   | `switch.standheizung_kindersicherung` | Kindersicherung der Steckdose |
   | `sensor.standheizung_steckdose_leistung` | Leistungsmessung in W |
   | `sensor.raum_temperatur` | Raumtemperatursensor |

   Hat die Steckdose keine Kindersicherung, die zugehörigen Schritte in den Skripten löschen.
3. **Eigene Helfer für die Laufzeit:** `sensor.standheizung_laufzeit_aktuell`,
   `sensor.standheizung_laufzeit_heute` und `sensor.letzter_einschaltzeitpunkt` sind nicht enthalten.
   Selbst anlegen oder die Kacheln aus dem Dashboard entfernen.
4. **Pakete:** Die drei `package-*.yaml` nach `config/packages/` kopieren, dabei als `standheizung.yaml`,
   `standheizung_extras.yaml` und `standheizung_komfort.yaml` benennen. In `configuration.yaml`:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

   Danach Home Assistant neu starten.
5. **Dashboard:** Neues Dashboard → Raw-Konfigurationseditor → Inhalt von `dashboard.yaml` einfügen.
6. **Werte einstellen:** Mindestspannung, Wunschtemperatur, Heizdauer, Tankgröße, Diesel- und Strompreis,
   Service- und Freibrenn-Intervall. Neue Zahlenfelder stehen anfangs auf dem Minimum.

## Änderungen gegenüber dem Original

- **CO-Alarm:** Die Heizung meldet ihn als Störungscode 11. Das Original zeigt ihn im Fehlertext
  (`CO-Alarm`). Zusätzlich gibt es hier den Binary-Sensor `CO-Alarm` (Geräteklasse Kohlenmonoxid) für
  Dashboard und Automationen.
- **Betriebszustand:** Gemessener Ablauf `0, 1, 3, 7, 5` beim Start und `3, 1, 0` beim Abkühlen.
  Code 5 ist der Normalbetrieb („Heizen“), Code 7 heißt „Stabilisierung“. Unbekannte Codes erscheinen als
  „Zustand N“. Dazu der Diagnose-Sensor `Betriebszustand Code`.
- **ESP Status:** Binary-Sensor für die Verbindung ESP ↔ Home Assistant. Ob die Heizung selbst Daten
  liefert, zeigt der Sensor `Daten aktuell` aus dem Original.
- **Dieselverbrauch (geschätzt):** `Kraftstoffrate` (L/h) und `Dieselverbrauch gesamt` (L, bleibt nach einem
  Neustart erhalten). Die Rate kommt aus den Verbrauchswerten je Gebläsestufe laut Anleitung
  (Substitutions `rate_l1` … `rate_l6`, im Automatikmodus `rate_auto` als Durchschnitt) und zählt nur, wenn die
  Heizung brennt. Es ist eine Schätzung und keine Messung. Bei fehlenden Daten oder einer Störung steht die
  Rate auf 0.
- **Fehler-Sensor:** Heißt wie in dieser Config-Reihe `Heizung Fehler` (Original: `Fehler`), damit die
  Entity-ID gleich bleibt.
- **Raumtemperatur:** wie im Original `Byte 11 − 30`.
- **Modus** wechselt in beide Richtungen, **Zieltemperatur** wird direkt gesetzt (mit Einzelschritten als Rückfall).
- **Zusätzliche Werte:** volle Schalentemperatur, Höhe, Höhenmodus, Auto Start/Stopp (nur Anzeige), Button „Uhr stellen“.
  Protokollangaben aus [homeassistant-diesel-heater](https://github.com/Spettacolo83/homeassistant-diesel-heater) (MIT).

## CO-Alarm im Dashboard

Bei Alarm erscheint oben ein rotes, pulsierendes Banner, die Hero-Karte wird rot (`CO-ALARM`) und der
Fehlerstatus zeigt `CO-Alarm`. Zum Testen der Darstellung in Home Assistant unter Entwicklerwerkzeuge →
Zustände den Zustand von `binary_sensor.diesel_standheizung_5bacf8_co_alarm` kurzzeitig auf `on` setzen
(beim nächsten Update überschreibt ihn die Heizung wieder).

**Wichtig:** Dieser Alarm ist eine Meldung der Heizung und ersetzt keinen eigenständigen CO-Melder.

## Automation „Abschalten nach Abkühlen“

Die Steckdose wird nicht mehr bei „Schalentemperatur < 50 °C“ ausgeschaltet, denn der erste Messwert nach
dem Einschalten ist immer kalt. Die Automation startet nur, wenn der Status auf „Kühlphase“ wechselt,
wartet dann auf „AUS“ und Schale < 50 °C, prüft nach einer Minute erneut und schaltet erst dann ab.
Zusätzlich gibt es ein Sicherheitsnetz: steht die Heizung 60 Minuten auf „AUS“ und die Steckdose ist noch an,
wird ebenfalls abgeschaltet (zweiten Auslöser `leerlauf` löschen, wenn das nicht gewünscht ist).

**Sicherheitshinweis:** Die Heizung nie im Betrieb vom Strom trennen – immer erst die Kühlphase abwarten.





## Mitwirkende
- Basis: [Knutnoh](https://github.com/Knutnoh)
- Erweiterungen: TomMeyer90, mit Unterstützung von Claude (Anthropic)
