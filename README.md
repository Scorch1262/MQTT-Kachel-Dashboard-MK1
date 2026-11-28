# MQTT-Kachel-Dashboard-MK1

Lokales Web-Dashboard, das Werte aus **MQTT-Topics als Kacheln** anzeigt – im
dunklen, technischen Design des Drucker Dashboards MK6. Ein einziges
Python-Skript (`app.py`), **keine Zusatzpakete**, keine Cloud.

**Version: 1.11.0**

![Vorschau: Kachel-Ansicht am Rechner und auf dem iPhone](docs/vorschau.png)

| Plattform | Lieferform | Entsteht in |
|---|---|---|
| Windows | `MQTT-Kachel-Dashboard.exe` | GitHub Actions |
| macOS (Apple Silicon) | `MQTT-Kachel-Dashboard.app` | GitHub Actions |
| GL.iNet Brume 2 | Offline-Installationspaket `…-brume2-offline.tar.gz` | GitHub Actions |
| beliebig mit Python ≥ 3.7 | `python3 app.py` | – |

## Funktionen

- **Mehrere MQTT-Broker gleichzeitig**: beliebig viele Broker (bis 20) auf der Webseite eintragen
  (Name, Host, Port, Benutzer/Passwort, optional TLS), je mit **„Verbindung testen“** und eigenem
  Verbindungsstatus. Jede Kachel wird im Editor einem Broker zugeordnet – Werte, weitere Topics,
  Aktionen und Schaltflächen laufen dann über diesen Broker. Fällt ein Broker aus, laufen die
  anderen ungestört weiter.
- Alle empfangenen Topics werden mitgelesen (Filter einstellbar, Standard `#`) und
  stehen im **Topic-Browser** bzw. in der **Topic-Suche** der Kachel zur Auswahl.
- Jede Kachel zeigt den Wert eines Topics mit
  - frei wählbarer **Einheit** (W, °C, %, kWh …),
  - **Symbol** aus 42 Logos (Waschmaschine, Trockner, Spülmaschine, Server, E-Fahrrad,
    Solaranlage, Lampe, Steckdose, Batterie, Wallbox, Heizung, Wärmepumpe …),
  - optional **JSON-Feld** (z. B. `ENERGY.Power` bei Tasmota) – per Klick aus dem
    aktuellen Inhalt wählbar,
  - **Nachkommastellen** und **Faktor** (z. B. 0,001 für W → kW),
  - beliebig vielen **Schwellwerten**: *erreicht / überschreitet / unterschreitet /
    ist gleich / ungleich / Text enthält* → Text in wählbarer Farbe auf der Kachel
    (Kachelrahmen, Symbol und Wert färben sich mit).
- **Weitere Topics je Kachel:** z. B. neben der Leistung zusätzlich den Schaltzustand
  (`stat/steckdose/POWER`) – angezeigt werden die Texte der zutreffenden Bedingungen,
  etwa „Eingeschaltet“ / „Ausgeschaltet“ – **oder** der aktuelle Wert mit Bezeichnung und Einheit
  (z. B. „Spannung 231 V“, mit eigenem JSON-Feld, Faktor und Nachkommastellen).
- **Aktion beim Antippen:** je Kachel ein Topic + Payload (z. B. `cmnd/steckdose/POWER` /
  `TOGGLE`), optional mit Rückfrage und als „retained“. Alternativ **Umschalten**: bei jedem
  Antippen wird abwechselnd Wert 1 / Wert 2 gesendet (z. B. 1 → 0 → 1), passend zum aktuellen
  Wert des Topics. Kacheln mit Aktion tragen ein kleines Blitz-Symbol.
- **Schaltfläche mit 3 Bereichen** (Kachel-Art im Editor), z. B. für Rollläden: oben „Hoch“,
  Mitte „Stopp“, unten „Runter“ – jeder Bereich mit eigener Beschriftung und **beliebig vielen
  Topics mit eigenem Payload** (werden beim Antippen nacheinander gesendet, je mit retained-Option).
  Jeder Bereich kann sich **als „betätigt“ einfärben**, wenn sein Status-Topic (leer = erstes
  Sende-Topic, optional JSON-Feld) einen Vergleichswert hat – z. B. „Runter“ orange bei `closed`.
  Optional zeigt ein Status-Topic einen Wert darüber an (z. B. Position in %).
- **Schmale Kacheln** (Breite „Schmal“ = halbe Breite) für jede Kachel-Art – auf dem iPhone passen
  so vier schmale Kacheln nebeneinander.
- **Gruppen:** Kacheln lassen sich Gruppen zuordnen (*Einstellungen → Gruppen*). Gruppen stehen
  unter den Kacheln ohne Gruppe und lassen sich per Antippen der Überschrift auf-/zuklappen
  (wird je Gerät gemerkt; Startzustand je Gruppe einstellbar). Kacheln ohne Gruppe sind nicht einklappbar.
- Ein kleiner **Punkt oben rechts** auf jeder Kachel wechselt bei jeder neuen MQTT-Nachricht
  des Topics zwischen Grün und Hintergrundfarbe – auch wenn der Wert gleich bleibt.
- Kacheln stehen **nebeneinander**: auf Rechner und iPad richtet sich die Anzahl
  nach der Fensterbreite, auf dem iPhone sind es immer genau zwei.
- **iPhone-tauglich**: große Werte, keine Zoom-Sprünge in
  Eingabefeldern, „Zum Home-Bildschirm“ mit eigenem App-Symbol.
- **Port der Webseite dauerhaft änderbar** – der Server zieht sofort um, die Seite
  leitet automatisch weiter (auf dem Brume wird die Firewall-Regel mitgezogen).
- **Konfiguration herunterladen und hochladen** unter *Einstellungen → Konfiguration sichern / laden*
  (JSON-Datei, Broker-Passwort nur auf Wunsch enthalten). Beim Hochladen wird die bisherige
  Konfiguration als `config.json.vor-upload-<Zeit>` gesichert; Port und Client-ID des Geräts
  bleiben erhalten, ein fehlendes Passwort wird nicht überschrieben.
- Alle Einstellungen in **`config.json` neben der exe/App** (gut lesbares JSON).

---

## 1. Build & Release per GitHub Actions

1. Neues GitHub-Repository anlegen (z. B. `MQTT-Kachel-Dashboard-MK1`).
2. **Den kompletten Inhalt dieses Ordners** hochladen – inklusive des versteckten
   Ordners `.github/` sowie `.gitattributes`.
3. Unter **Actions** startet „Build & Release“ automatisch (oder manuell über
   *Run workflow*). Nach ca. 5–10 Minuten liegt unter **Releases → v1.1.0**:
   - `MQTT-Kachel-Dashboard-v1.1.0-windows.zip`
   - `MQTT-Kachel-Dashboard-v1.1.0-macos-arm64.zip`
   - `MQTT-Kachel-Dashboard-v1.1.0-brume2-offline.tar.gz`
4. Für eine neue Version `APP_VERSION` oben in `app.py` erhöhen und pushen – es
   entsteht automatisch ein neues Release.

Sollte der Release-Schritt mit „403 Resource not accessible“ abbrechen: Unter
*Settings → Actions → General → Workflow permissions* „Read and write permissions“
wählen (der Workflow fordert die Rechte zwar selbst an, manche Organisationen
sperren das aber).

## 2. Windows

Zip entpacken, `MQTT-Kachel-Dashboard.exe` in einen **eigenen Ordner** legen und
starten. Beim ersten Start entsteht daneben die `config.json`, der Browser öffnet
sich automatisch.

- **SmartScreen** („Der Computer wurde durch Windows geschützt“): *Weitere
  Informationen → Trotzdem ausführen* (die exe ist nicht signiert).
- Die **Windows-Firewall** fragt einmalig nach Netzwerkzugriff – für „Private
  Netzwerke“ erlauben, sonst ist die Seite vom iPhone aus nicht erreichbar.
- Beenden: Konsolenfenster schließen oder *Einstellungen → Programm beenden*.

## 3. macOS

Zip entpacken und `MQTT-Kachel-Dashboard.app` **in einen eigenen Ordner**
verschieben (z. B. `~/MQTT-Kachel-Dashboard/`). Die `config.json` liegt dann
direkt neben der App.

- Die App ist nicht notarisiert. Beim ersten Start: Rechtsklick → *Öffnen* →
  *Öffnen*, oder im Terminal:
  `xattr -dr com.apple.quarantine ~/MQTT-Kachel-Dashboard/MQTT-Kachel-Dashboard.app`
- Die App läuft **im Hintergrund ohne Dock-Symbol** und öffnet den Browser.
  Beenden über *Einstellungen → Programm beenden*.
- Wird die App direkt aus „Downloads“ gestartet, verschiebt macOS sie u. U. in einen
  schreibgeschützten Zufallsordner; die Konfiguration landet dann ersatzweise in
  `~/MQTT-Kachel-Dashboard-MK1/config.json` (Pfad steht unter *Einstellungen → Info*).
- Gebaut für Apple Silicon (M1–M4). Auf Intel-Macs `python3 app.py` verwenden.

## 4. GL.iNet Brume 2 – Zip kopieren und installieren (ohne GitHub)

```
scp MQTT-Kachel-Dashboard-MK1-v1.11.0.zip root@<BRUME-IP>:/tmp/
ssh root@<BRUME-IP>
cd /tmp && unzip -o MQTT-Kachel-Dashboard-MK1-v1.11.0.zip
sh MQTT-Kachel-Dashboard-MK1/install.sh
```

`install.sh` erledigt den Rest: Python3 installieren falls nötig (online per opkg),
Programm nach `/root/MQTT-Kachel-Dashboard-MK1/` kopieren, Autostart und
Firewall-Regel einrichten, starten. Optionen: `--port=8086`, `--ohne-firewall`.
Update = neue Zip genauso entpacken und `install.sh` erneut starten.

## 4b. GL.iNet Brume 2 (Offline-Paket aus dem GitHub-Release)

Der Brume 2 braucht **kein Internet** – das Paket enthält alle Python3-Pakete
(.ipk für OpenWrt 21.02 / aarch64_cortex-a53).

```
scp MQTT-Kachel-Dashboard-v1.1.0-brume2-offline.tar.gz root@<BRUME-IP>:/tmp/
ssh root@<BRUME-IP>
cd /tmp && tar xzf MQTT-Kachel-Dashboard-v1.1.0-brume2-offline.tar.gz
cd MQTT-Kachel-Dashboard-brume2 && sh install.sh
```

(Bei neuerem OpenSSH ggf. `scp -O …`.)

Der Installer
- installiert Python3 nur, falls es noch fehlt (vorhandenes Python bleibt unangetastet),
- kopiert das Programm nach `/root/MQTT-Kachel-Dashboard-MK1/`,
- richtet den **Autostart** ein (`/etc/init.d/mqtt-kachel-dashboard`, procd, startet
  bei Absturz neu),
- gibt den Port in der **Firewall auch für die WAN-Seite** frei (abschaltbar mit
  `--ohne-firewall`),
- zeigt am Ende die Adressen an.

Optionen: `--port=8086` (nur beim ersten Installieren), `--ohne-firewall`.
**Update:** neueres Paket genauso entpacken und `sh install.sh` erneut starten –
`config.json` bleibt erhalten. **Deinstallation:**
`sh /root/MQTT-Kachel-Dashboard-MK1/uninstall.sh` (mit `--alles` inkl. Konfiguration).
Log: `logread | grep python`.

Das Offline-Paket kann auch ohne GitHub auf einem eigenen PC mit Internet gebaut
werden: `brume2/offline-paket-bauen-windows.bat` bzw.
`brume2/offline-paket-bauen-mac.command` (Python 3 nötig) → Ergebnis in `dist/`.

## 5. Bedienung

1. **Einstellungen → MQTT-Broker**: Host/IP und Port eintragen, ggf. Benutzer und
   Passwort, *Verbindung testen*, dann *Speichern & verbinden*. Weitere Broker mit
   **+ Broker hinzufügen**. Bei mehreren Brokern erscheint im Kachel-Editor und im
   Topic-Browser eine Auswahl „Broker“.
2. **Kachel anlegen**: *+ Kachel hinzufügen* (oder im Topic-Browser bei einem Topic
   *+ Kachel*). Topic eintippen – passende Topics mit aktuellem Wert erscheinen zur
   Auswahl. Ist der Inhalt JSON, das gewünschte Feld anklicken.
3. Einheit, Symbol und Schwellwerte festlegen; die **Vorschau** zeigt live, wie die
   Kachel aussieht.
4. Mit den Pfeilen in der Kachelliste die Reihenfolge ändern. **Kopieren** legt eine Kachel mit
   allen Einstellungen direkt unter dem Original an und öffnet die Kopie gleich zum Anpassen.

**Beispiel Waschmaschine** (Leistung in W über eine Messsteckdose), Modus *Nur ersten Treffer*:

| Bedingung | Wert | Text | Farbe |
|---|---|---|---|
| erreicht oder überschreitet | 1500 | Heizt | Orange |
| erreicht oder überschreitet | 5 | Läuft | Grün |
| unterschreitet | 5 | Aus | Grau |

Für Text-Werte (z. B. `ON`/`OFF`) *ist gleich* bzw. *Text enthält* verwenden
(Groß-/Kleinschreibung egal). Verglichen wird der **angezeigte** Wert, also nach
Faktor.

**iPhone:** Seite in Safari öffnen → Teilen → *Zum Home-Bildschirm*.

**Port ändern:** *Einstellungen → Webseite → Port* → *Speichern*. Die Seite springt
automatisch auf den neuen Port. Ist der Port belegt, erscheint eine Meldung und der
alte bleibt aktiv. Ist der gespeicherte Port beim Programmstart belegt, weicht das
Programm vorübergehend auf den nächsten freien Port aus (steht im Konsolenfenster).

## 6. Die Datei `config.json`

Liegt neben exe/App/`app.py` und kann (bei beendetem Programm) mit jedem Editor
bearbeitet werden. Ist sie fehlerhaft, wird sie als `config.json.defekt-<Datum>`
gesichert und das Programm startet mit Standardwerten.

```json
{
  "server": { "port": 8085, "host": "0.0.0.0", "titel": "MQTT Kacheln", "browser_oeffnen": true },
  "broker": [
    { "id": "b1", "name": "Haus", "host": "192.168.1.10", "port": 1883, "benutzer": "", "passwort": "",
      "tls": false, "tls_zertifikat_nicht_pruefen": false,
      "client_id": "kachel-ab12cd", "topic_filter": "#", "keepalive": 30 },
    { "id": "b2", "name": "Garage", "host": "192.168.1.20", "port": 1883, "benutzer": "", "passwort": "",
      "tls": false, "tls_zertifikat_nicht_pruefen": false,
      "client_id": "kachel-cd34ef", "topic_filter": "#", "keepalive": 30 }
  ],
  "kacheln": [
    {
      "id": "k1a2b3c4d", "name": "Trockner", "topic": "tele/trockner/SENSOR",
      "json_feld": "ENERGY.Power", "einheit": "W", "nachkommastellen": 0, "faktor": 1.0,
      "symbol": "trockner", "treffer_modus": "alle",
      "schwellwerte": [ { "vergleich": ">", "wert": "100", "text": "Trocknet", "farbe": "orange" } ],
      "zusatz_topics": [
        { "topic": "stat/trockner/POWER", "json_feld": "", "treffer_modus": "erster",
          "schwellwerte": [ { "vergleich": "==", "wert": "ON", "text": "Eingeschaltet", "farbe": "gruen" },
                            { "vergleich": "==", "wert": "OFF", "text": "Ausgeschaltet", "farbe": "grau" } ] }
      ],
      "klick_topic": "cmnd/trockner/POWER", "klick_payload": "TOGGLE",
      "klick_retain": false, "klick_bestaetigen": true,
      "klick_modus": "fest", "klick_wert_1": "1", "klick_wert_2": "0",
      "klick_zustand_topic": "", "klick_zustand_json": "",
      "typ": "anzeige", "breite": "normal", "gruppe": "", "broker": "b1"
    }
  ]
}
```

- `vergleich`: `>=`, `>`, `<=`, `<`, `==`, `!=`, `enthaelt`
- `farbe`: `gruen`, `orange`, `rot`, `blau`, `gelb`, `lila`, `grau`
- `nachkommastellen`: `-1` = automatisch
- `broker`: Liste der Broker; in jeder Kachel verweist `broker` auf die `id` des Brokers
- `typ`: `anzeige` oder `dreifach` (Schaltfläche mit `tasten`: drei Einträge mit `text`,
  `sendungen` = Liste aus `topic`/`payload`/`retain`, sowie `status_wert`, `status_topic`, `status_json`); `breite`: `normal` oder `schmal`; `gruppe`: ID aus der Liste `gruppen`
  (`{"id", "name", "eingeklappt"}`) oder leer
- `klick_modus`: `fest` (immer `klick_payload`) oder `umschalten` (abwechselnd `klick_wert_1` /
  `klick_wert_2`; Zustand aus `klick_zustand_topic`, leer = `klick_topic`)
- Das Passwort steht im Klartext in der Datei – `config.json` daher nicht weitergeben
  (ist per `.gitignore` vom Repo ausgeschlossen).

## 7. Hinweise

- Die **Client-ID** muss pro Programm-Instanz und Broker eindeutig sein. Laufen zwei Instanzen
  mit derselben Client-ID am selben Broker, werfen sie sich gegenseitig raus.
- Konfigurationen älterer Versionen (ein einzelner Broker) werden beim Start automatisch in die
  Broker-Liste übernommen („Broker 1“); Client-ID und Kachel-Zuordnung bleiben erhalten.
- Bei sehr großen Brokern (tausende Topics, Kamerabilder) den **Topic-Filter**
  einschränken, z. B. `haus/#`. Kachel-Topics werden immer zusätzlich abonniert.
- Die Webseite hat **keinen Passwortschutz** – nur im eigenen Netz betreiben.
- Unterstützt MQTT 3.1.1 über TCP und TLS (kein WebSocket).

## Dateien

```
docs/vorschau.png               Vorschaubild für die README
install.sh                      Installation auf dem Brume 2 (startet brume2/install.sh)
app.py                          Programm (Server, MQTT-Client, Webseite)
requirements.txt                nur für den Build (PyInstaller)
assets/icon.ico|icns|png        Programmsymbole
.github/workflows/build.yml     Build & Release (exe, Mac-App, Brume-Paket)
.gitattributes                  hält Zeilenenden der Shell-Skripte korrekt
brume2/build_offline_paket.py   baut das Offline-Paket inkl. Python3-.ipk
brume2/install.sh               Installer auf dem Brume 2
brume2/uninstall.sh             Deinstallation
brume2/LIESMICH-BRUME2.txt      Kurzanleitung im Paket
brume2/offline-paket-bauen-*    Offline-Paket lokal bauen (Windows/Mac)
```

## Versionen

- **1.11.0** – Mehrere MQTT-Broker gleichzeitig: eigene Verbindung je Broker, Broker-Zuordnung je
  Kachel, Broker-Auswahl im Editor und Topic-Browser; alte Konfigurationen werden übernommen.
- **1.10.1** – Seite springt bei neuen Werten nicht mehr nach oben: Kacheln werden gezielt aktualisiert
  statt neu aufgebaut, Scrollposition (Seite und Kachel-Editor) bleibt erhalten.
- **1.10.0** – Kacheln in den Einstellungen kopieren (inkl. aller Einstellungen, Gruppe und Sendungen).
- **1.9.0** – Bereiche der 3-teiligen Schaltfläche: mehrere Topics/Payloads je Bereich,
  Hervorhebung „betätigt“ über Status-Topic + Vergleichswert. Alte Konfigurationen werden übernommen.
- **1.8.0** – Schaltfläche mit 3 Bereichen (eigenes Topic/Payload je Bereich), Option „schmale Kachel“
  (halbe Breite), einklappbare Gruppen.
- **1.7.0** – Konfiguration hochladen und übernehmen (mit automatischer Sicherung).
- **1.6.0** – Konfiguration in den Einstellungen herunterladbar (optional mit Broker-Passwort).
- **1.5.0** – Weitere Topics können statt eines Textes den aktuellen Wert mit Bezeichnung und
  Einheit anzeigen (optional eingefärbt über Bedingungen).
- **1.4.0** – Topic-Namen werden auf den Kacheln nicht mehr angezeigt; Aktion „Umschalten
  zwischen zwei Werten“ (Zustand aus Aktions- oder eigenem Zustands-Topic, optional JSON-Feld).
- **1.3.0** – Weitere Topics je Kachel mit eigenen Bedingungen/Texten (z. B. Ein/Aus-Anzeige);
  Aktion beim Antippen einer Kachel (Topic + Payload, optional Rückfrage/retained).
- **1.2.0** – Nachrichten-Punkt auf jeder Kachel (wechselt bei jeder neuen MQTT-Nachricht
  zwischen Grün und Hintergrundfarbe).
- **1.1.3** – Installer erkennt belegten Port auf dem Brume und weicht automatisch aus,
  wartet bis zu 20 s auf den Start, zeigt bei Fehlern die Log-Meldungen; Modulprüfung
  vollständig; IP-Anzeige repariert.
- **1.1.2** – `install.sh` im Hauptordner: Zip per scp auf den Brume kopieren, entpacken,
  `sh install.sh` – fertig. Installer holt fehlendes Python3 online per opkg.
- **1.1.0** – Standard-Port 8085; Kachelgrößen-Umschalter S/M/L entfernt (iPhone immer
  zwei Kacheln nebeneinander, sonst nach Fensterbreite); Broker-Status nicht mehr auf der
  Kachel-Ansicht; Symbol „E-Fahrrad“; Zeitangabe („gerade eben“) auf den Kacheln entfernt.
- **1.0.0** – Erste Version: Kacheln mit Topic, JSON-Feld, Einheit, Faktor, Symbol und
  Schwellwert-Texten; Topic-Browser; Port per Webseite änderbar; exe/Mac-App/Brume-2-
  Offline-Paket per GitHub Actions.
