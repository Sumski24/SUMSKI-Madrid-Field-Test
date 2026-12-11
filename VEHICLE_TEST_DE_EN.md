# Fahrzeugtest / Vehicle test — SUMSKI Madrid
Stand / Updated: 2026-12-11

## Geltungsbereich / Scope

Dieses Protokoll dient ausschließlich der Prüfung einer bereits eingerichteten, originalen kabellosen Android-Auto-Verbindung im Stand. Es ist keine Installations-, Root- oder Update-Anleitung. Das Projekt ist nicht auf eine Fahrzeugmarke beschränkt. Die derzeit veröffentlichte Reservierungsseite akzeptiert weiterhin ausschließlich HyperOS 031 und Ford Explorer EV (2025); diese Vorlage erweitert das Formular nicht. HyperOS 036 bleibt bis zur bestätigten Systemintegration und zum Fahrzeugtest des Betreibers ungeprüft.

This protocol only checks an existing original wireless Android Auto connection while parked. It is not a setup, root or firmware-update guide. The project is not tied to a car brand. The currently deployed reservation form still accepts only HyperOS 031 and Ford Explorer EV (2025); this document does not change it. Firmware 036 remains unverified pending the owner's system-integration and vehicle test.

## Voraussetzungen / Requirements

- Xiaomi 18 Pro Max China, madrid/M154FF, locked bootloader, Android 17.
- Confirmed reference firmware / bestätigte Referenz: OS4.0.31.0.XEOCNXM.
- Reference kernel / Referenzkernel: 6.18.21-android17-5-g805aa6adea19-abogki576585092-4k.
- Bereits eingerichtetes originales Android Auto; Fahrzeug unterstützt kabelloses Android Auto / original Android Auto already configured; vehicle supports wireless Android Auto.
- Keine neue Installation, kein Firmwarewechsel, kein Adapter, kein USB für den Verbindungstest / no new installation, firmware change, adapter or USB connection for the test.
- Ausschließlich sicher geparkt testen / test only when safely parked.

## Durchführung / Procedure

1. Fahrzeugmodell, Baujahr, Infotainmentversion (falls bekannt), Telefon-Firmware und Android-Auto-Version notieren. / Record vehicle model, year, infotainment version (if known), phone firmware and Android Auto version.
2. Fahrzeug im Stand einschalten und die vorhandene kabellose Verbindung ohne USB/Adapter starten. Die tatsächliche Android-Auto-Oberfläche am Fahrzeugdisplay bestätigen. / Start the parked vehicle and use the existing wireless connection without USB or an adapter; confirm the actual Android Auto interface on the vehicle display.
3. Verbindung beenden, Fahrzeug nach Herstellervorgabe ausschalten. Beim nächsten Fahrzeugstart im Stand prüfen, ob Android Auto ohne manuelle Wiederverbindung startet. / End the connection, switch off the vehicle normally as specified by its manufacturer. At the next parked vehicle start, check whether Android Auto reconnects without manual action.
4. Ergebnis und etwaige Fehlermeldung im geschützten Testservice melden. Keine persönlichen Dumps, VIN, Kontodaten oder Rückmeldecodes veröffentlichen. / Report the outcome and any error in the protected test service. Never publish personal logs, VIN, account details or feedback codes.

## Ergebnisvorlage / Result template

| Merkmal / Field | Ergebnis / Result |
| --- | --- |
| Testdatum / Date | |
| Fahrzeug, Baujahr / Vehicle, year | |
| Infotainment (optional) | |
| Firmware | |
| Android Auto version | |
| Kabellose Projektion ohne USB/Adapter / Wireless projection without USB/adapter | Erfolg / Fehler / Nicht geprüft — Pass / Fail / Not tested |
| Automatische Wiederverbindung / Automatic reconnection | Erfolg / Fehler / Nicht geprüft — Pass / Fail / Not tested |
| Fehlermeldung / Error message (optional, no personal data) | |

Beide Verbindungstests müssen erfolgreich sein, um dieses Protokoll als bestanden zu werten. Bluetooth-Kopplung allein oder eine Reservierung/Download beweisen keine funktionierende Projektion. / Both connection checks must pass. Bluetooth pairing, reservation or download alone do not prove working projection.

## Teilnahme / Participation

[Offizielle Live-Seite / Official live page](https://sumski-madrid-einzeltest.fabledfudge.chatgpt.site/). Genau ein kostenloser Testplatz. Die tatsächlichen Zulassungsbedingungen stehen auf der Live-Seite; bei Abweichungen gilt das aktuelle Formular. Andere Fahrzeuge sind für eine spätere Erweiterung vorgesehen. / Exactly one free test place. The live form defines the actual eligibility rules. Other vehicles are of interest for a later expansion.

Nicht Bestandteil / Out of scope: vollständige Erstinstallation, Hey Google, Wallet, Morphe, KI-Tastenfunktion, Verkauf oder Freigabe weiterer Testplätze. / Full first-time setup, Hey Google, Wallet, Morphe, AI-button functionality, sales or additional test places.
