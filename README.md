# PV-Anlage-Karten

**Deutsch** · [English below](#english)

Lovelace-Karten für Home Assistant, die eine PV-Anlage mit Batteriespeicher übersichtlich darstellen: animierter Energiefluss, Tagesverlauf der Leistung, Energie als Balken für Tag, Woche, Monat und Jahr, Autarkie und Eigenverbrauch, Umweltbeitrag, Status und Anlagendaten. Die Karten lesen die Daten der Community-Integration [`rct_power`](https://github.com/weltenwort/home-assistant-rct-power-integration).

> [!IMPORTANT]
> **Inoffiziell.** Dieses Projekt ist nicht mit der RCT Power GmbH verbunden und wird von ihr weder unterstützt noch geprüft. Alle Markennamen gehören ihren Inhabern und werden nur verwendet, um zu beschreiben, mit welchen Geräten die Karten zusammenarbeiten.
>
> **Ohne Unterstützung.** Die Karten werden so bereitgestellt, wie sie sind. Es gibt keine Hilfe bei der Einrichtung, keine Fehlerbehebung auf Anfrage und keine Zusage für künftige Updates. Wer etwas ändern möchte, darf das Projekt gern kopieren und selbst weiterentwickeln (siehe Lizenz).

Die Bilder zeigen **erfundene Beispieldaten**.

![Übersicht](bilder/uebersicht.png)

![Berichte: Leistung und Energie](bilder/berichte.png)

| Handy | Dunkles Design |
|---|---|
| <img src="bilder/handy.png" width="300"> | <img src="bilder/uebersicht-dunkel.png" width="520"> |

![Anlage](bilder/anlage.png)

## Die Karten

| Karte | Inhalt |
|---|---|
| `custom:rct-energiefluss-card` | Animierter Energiefluss zwischen PV, Haus, Netz und Batterie; je mehr Leistung, desto dichter die Punkte |
| `custom:rct-uebersicht-card` | Erzeugt · Eigenverbrauch · Eingespeist, Knöpfe Heute / Insgesamt |
| `custom:rct-energiestatistik-card` | Ringe für Autarkie und Eigenverbrauch, Zeitraum frei wählbar |
| `custom:rct-umwelt-card` | CO₂-Einsparung und „gepflanzte Bäume“ (Schätzung, Faktoren einstellbar) |
| `custom:rct-status-card` | Online/Offline, Fehlercode, Batteriestatus |
| `custom:rct-leistung-card` | Tagesverlauf in 5-Minuten-Werten mit Ladezustand; Zoom, Verschieben, Kalender |
| `custom:rct-energie-card` | Energie als Balken: Heute, Gestern, Letzte 7 Tage, Woche, Monat, Jahr, Alle Jahre, Insgesamt |
| `custom:rct-anlage-card` | Messwerte zu PV-Modulen, Wechselrichter, Batterie und Netz |

Die Oberfläche ist auf Deutsch.

## Voraussetzungen

- Home Assistant **2024.3** oder neuer
- Integration [`rct_power`](https://github.com/weltenwort/home-assistant-rct-power-integration), eingerichtet und mit den üblichen Entitäts-IDs (`sensor.rct_…`)
- Recorder mit Langzeitstatistik (Standard in Home Assistant). Die Leistungskurve in 5-Minuten-Auflösung gibt es nur für die letzten Tage (Standard: 10), danach nur Stunden- und Tageswerte.

## Installation

**Über HACS (benutzerdefiniertes Repository)**
1. HACS öffnen → ⋮ oben rechts → **Benutzerdefinierte Repositories**
2. Adresse dieses Repositories eintragen, Typ **Dashboard**, hinzufügen
3. „PV-Anlage-Karten“ suchen und herunterladen, danach den Browser neu laden

**Von Hand**
1. `dist/pv-anlage-karten.js` nach `/config/www/` kopieren
2. Einstellungen → Dashboards → ⋮ → **Ressourcen** → hinzufügen: `/local/pv-anlage-karten.js`, Typ **JavaScript-Modul**
3. Browser neu laden

Die Datei enthält bereits ApexCharts für die Diagramme. Es muss nichts weiter installiert werden.

## Beispiel-Dashboard

```yaml
views:
  - title: Übersicht
    type: sections
    max_columns: 3
    sections:
      - type: grid
        cards:
          - type: custom:rct-energiefluss-card
          - type: custom:rct-uebersicht-card
      - type: grid
        cards:
          - type: custom:rct-energiestatistik-card
      - type: grid
        cards:
          - type: custom:rct-umwelt-card
          - type: custom:rct-status-card
  - title: Berichte
    type: panel
    cards:
      - type: vertical-stack
        cards:
          - type: custom:rct-leistung-card
          - type: custom:rct-energie-card
  - title: Anlage
    type: panel
    cards:
      - type: custom:rct-anlage-card
        pv_infos:
          - [Module, "25 × 400 Wp = 10 kWp"]
          - [Ausrichtung, "Süd, 30°"]
        batterie_infos:
          - [Hersteller, "Beispiel GmbH"]
          - [Typ, "Speicher 10 kWh"]
```

## Einstellungen

Alle Einstellungen sind freiwillig.

| Schlüssel | Karte | Bedeutung | Standard |
|---|---|---|---|
| `titel` | alle | Überschrift | je Karte |
| `zeitraum` | Energie, Energiestatistik | Start-Zeitraum: `heute`, `gestern`, `7tage`, `woche`, `monat`, `jahr`, `gesamt`, `summe` | `heute` |
| `hoehe` | Energie, Leistung | Diagrammhöhe in px | 300 / 340 |
| `max_kw` | Energiefluss | Leistung, bei der die Punkte am dichtesten laufen | 10 |
| `schwelle_w` | Energiefluss | darunter gilt ein Fluss als „kein Fluss“ | 20 |
| `ring_groesse` | Energiestatistik | Breite eines Rings in px | 360 |
| `co2_kg_pro_kwh` | Umwelt | eingesparte kg CO₂ je kWh PV | 0,4 |
| `kg_co2_pro_baum` | Umwelt | kg CO₂ je „Baum“ | 350 |
| `offline_nach_min` | Status | „Offline“, wenn so lange kein neuer Wert kam | 10 |
| `batterie` | alle | `false` bei Anlagen **ohne Batterie**: Batterie, SOC und Batteriestatus werden ausgeblendet, im Energiefluss sitzt das Haus unten auf dem Ring | `true` |
| `pv_infos` | Anlage | eigene Zeilen oben bei PV-Module: Liste aus `[Name, Text]` | leer |
| `batterie_infos` | Anlage | eigene Zeilen oben bei Batterie, z. B. Hersteller und Typ | leer |
| `erster_tag` | Leistung | frühester wählbarer Tag | 2015-01-01 |
| `fein_tage` | Leistung | so viele Tage hält Home Assistant 5-Minuten-Werte | 10 |
| `e` | alle außer Anlage | andere Entitäts-IDs, z. B. `e: { pv: sensor.mein_pv }`; die Leistungskarte übernimmt `pv`, `verbrauch`, `netz`, `batterie`, `soc` | Namen von `rct_power` |
| `entitaeten` | Leistung | wie `e`, nur für die Leistungskarte (hat Vorrang) | Namen von `rct_power` |
| `ha_ab` | Energie, Energiestatistik | erster Tag mit Daten in der Statistik von Home Assistant (für „Insgesamt“) | 2015-01-01 |

Vorzeichen: Netz **+** = Bezug, **−** = Einspeisung; Batterie **+** = Entladen, **−** = Laden.

## Grenzen

- Ausgelegt für **einen** Wechselrichter mit zwei PV-Strings, mit oder ohne Batterie (`batterie: false`). Mehrere Batterien oder Wechselrichter werden nicht getrennt dargestellt.
- Die Werte für CO₂ und Bäume sind grobe Schätzungen.
- Ältere Tage zeigt die Leistungskarte als Stundenmittel aus der Langzeitstatistik von Home Assistant; 5-Minuten-Werte hält Home Assistant nur etwa 10 Tage.
- Browser und Home Assistant sollten in **derselben Zeitzone** stehen. Die Karten rechnen Tage und Uhrzeiten in der Zeitzone des Browsers; weicht sie ab (z. B. Tablet mit anderer Einstellung), verschieben sich Tagesgrenzen und Stunden.
- Ändert sich die Integration `rct_power` oder Home Assistant, können Karten leer bleiben. Eine Anpassung ist nicht zugesagt.

## Lizenz

- Eigener Code: **[EUPL-1.2](LICENSE)** (European Union Public Licence). Die Lizenz gibt es amtlich in allen EU-Sprachen, auch auf [Deutsch](https://interoperable-europe.ec.europa.eu/collection/eupl/eupl-text-eupl-12).
- Enthalten: **ApexCharts 4.7.0** unter der [MIT-Lizenz](LICENSE-apexcharts). Bewusst diese Version: ApexCharts steht ab Version 5 unter einer anderen Lizenz.
- Ohne Gewähr und ohne Haftung im Rahmen der Lizenz.

**Stichworte:** Home Assistant, Lovelace, Dashboard, Karte, Photovoltaik, PV-Anlage, Solaranlage, Batteriespeicher, Energiefluss, Autarkie, Eigenverbrauch, Wechselrichter, rct_power, HACS

---

<a id="english"></a>
# PV-Anlage-Karten (English)

Lovelace cards for Home Assistant that give a clear view of a PV system with battery storage: animated energy flow, daily power curve, energy bars for day, week, month and year, self-sufficiency and self-consumption, environmental contribution, status and system details. The cards read data from the community integration [`rct_power`](https://github.com/weltenwort/home-assistant-rct-power-integration).

> [!IMPORTANT]
> **Unofficial.** This project is not affiliated with, endorsed or reviewed by RCT Power GmbH. All trademarks belong to their owners and are used only to describe which devices the cards work with.
>
> **No support.** The cards are provided as is. There is no help with setup, no bug fixing on request and no promise of future updates. You are welcome to fork the project and develop it further yourself (see licence).

The screenshots show **made-up sample data**. **The card interface is in German.**

## Cards

| Card | Shows |
|---|---|
| `custom:rct-energiefluss-card` | Animated energy flow between PV, house, grid and battery; more power, denser dots |
| `custom:rct-uebersicht-card` | Generated · self-consumed · fed in, switchable today / total |
| `custom:rct-energiestatistik-card` | Rings for self-sufficiency and self-consumption, selectable period |
| `custom:rct-umwelt-card` | CO₂ saved and "trees planted" (estimate, factors configurable) |
| `custom:rct-status-card` | Online/offline, fault code, battery status |
| `custom:rct-leistung-card` | Daily power curve in 5-minute values with state of charge; zoom, pan, calendar |
| `custom:rct-energie-card` | Energy bars: today, yesterday, last 7 days, week, month, year, all years, total |
| `custom:rct-anlage-card` | Readings for PV modules, inverter, battery and grid |

## Requirements

- Home Assistant **2024.3** or newer
- Integration [`rct_power`](https://github.com/weltenwort/home-assistant-rct-power-integration), set up with its usual entity IDs (`sensor.rct_…`)
- Recorder with long-term statistics (Home Assistant default). The 5-minute power curve is only available for the last few days (default 10); after that only hourly and daily values.

## Installation

**With HACS (custom repository)**
1. Open HACS → ⋮ top right → **Custom repositories**
2. Enter the address of this repository, type **Dashboard**, add
3. Search for "PV-Anlage-Karten", download, then reload the browser

**Manually**
1. Copy `dist/pv-anlage-karten.js` to `/config/www/`
2. Settings → Dashboards → ⋮ → **Resources** → add `/local/pv-anlage-karten.js` as **JavaScript module**
3. Reload the browser

ApexCharts is already bundled in the file; nothing else needs to be installed.

## Example dashboard and options

See the German section above: the YAML example and the options table apply unchanged. Option names are German: `titel` = title, `zeitraum` = period, `hoehe` = height, `ring_groesse` = ring size, `batterie: false` = system without battery (hides battery, SOC and battery status; house moves to the bottom of the energy-flow ring); `pv_infos` / `batterie_infos` = extra lines for the PV and battery sections, `e` / `entitaeten` = entity IDs.

Signs: grid **+** = import, **−** = export; battery **+** = discharging, **−** = charging.

## Limitations

- Designed for **one** inverter with two PV strings, with or without a battery (`batterie: false`). Several batteries or inverters are not shown separately.
- CO₂ and tree figures are rough estimates.
- Older days in the power card are shown as hourly means from Home Assistant's long-term statistics; Home Assistant keeps 5-minute values for about 10 days only.
- Browser and Home Assistant should use the **same time zone**. The cards compute days and hours in the browser's time zone; if it differs (e.g. a tablet set differently), day boundaries and hours shift.
- Changes to `rct_power` or Home Assistant may leave cards empty. No fix is promised.

## Licence

- Own code: **[EUPL-1.2](LICENSE)** (European Union Public Licence).
- Bundled: **ApexCharts 4.7.0** under the [MIT licence](LICENSE-apexcharts). This version is intentional: ApexCharts uses a different licence from version 5 on.
- No warranty and no liability within the limits of the licence.

**Keywords:** Home Assistant, Lovelace, dashboard, card, photovoltaics, PV system, solar, battery storage, energy flow, self-sufficiency, self-consumption, inverter, rct_power, HACS
