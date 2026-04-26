---
layout: default
title: Datenschutzerklärung
---

# Datenschutzerklärung — Schneebesen

*Stand: 26. April 2026*

## Kurzfassung

- **Deine Rezepte bleiben auf deinem iPhone und in deinem persönlichen iCloud-Konto.**
- **Es gibt keinen Server der App.** Niemand außer dir hat Zugriff — es sei denn, du teilst deine Sammlung selbst aktiv mit einer anderen Person.
- **Kein Tracking, keine Analytics, keine Werbung, keine Drittanbieter-SDKs.**
- **KI-Foto-Import ist optional** und nutzt deinen eigenen Anthropic API-Key. Nur wenn du ein Foto verarbeiten lässt, wird es an Anthropic übermittelt.

---

## Verantwortlich für die Datenverarbeitung

Frederik Saxinger
E-Mail: [frederik.saxinger@yahoo.de](mailto:frederik.saxinger@yahoo.de)

## Welche Daten werden verarbeitet?

Schneebesen speichert ausschließlich Daten, die du selbst eingibst oder importierst:

- Rezepte (Titel, Beschreibung, Zubereitung, Tipps, Nährwerte)
- Zutatenlisten und Zubereitungsschritte
- Tags / Kategorien
- Wochenplan und automatisch generierte Einkaufslisten
- Optional: Rezeptfotos
- App-Einstellungen
- Optional: dein Anthropic API-Key (siehe unten)

Es werden **keine** Standortdaten, Kontakte, Mikrofon- oder Sensordaten verarbeitet. Es wird **keine Werbe-ID** ausgelesen. Die Kamera- und Foto-Bibliothek-Berechtigung wird nur dann angefragt, wenn du selbst aktiv ein Foto auswählst.

## Wo werden die Daten gespeichert?

1. **Lokal auf deinem iPhone** — in der von Apple bereitgestellten geschützten App-Datenbank (Core Data). Rezeptfotos liegen im privaten Documents-Verzeichnis der App.
2. **In deinem persönlichen iCloud-Konto**, sofern iCloud auf deinem Gerät aktiviert ist. Die Synchronisation der Rezeptdaten erfolgt über Apples CloudKit-Dienst und liegt ausschließlich in deinem privaten iCloud-Bereich. Apple ist hierfür Auftragsverarbeiter.
3. **Anthropic API-Key** — falls hinterlegt, wird er ausschließlich im **iOS Keychain** gespeichert. Der Key wird **nicht** in iCloud-Backups übertragen, **nicht** mit anderen Apple-Geräten synchronisiert und **kann nicht** innerhalb der App ausgelesen werden.

Du kannst die iCloud-Synchronisation jederzeit unter
**Einstellungen → [dein Name] → iCloud → Apps mit iCloud → Schneebesen** aktivieren oder deaktivieren.

## Wer hat Zugriff?

Standardmäßig nur du. Der Entwickler hat **keinerlei Zugriff** auf deine Rezepte — es existiert kein Server, der diese Daten empfangen würde.

**Wenn du die Teilen-Funktion nutzt** (siehe unten), kann eine von dir explizit eingeladene Person dieselben Rezepte sehen und bearbeiten. Du kannst die Einladung jederzeit widerrufen.

Apple kann auf in iCloud abgelegte Daten unter den Bedingungen seiner eigenen Datenschutzrichtlinie zugreifen:
<https://www.apple.com/legal/privacy/>

## Teilen mit anderen Personen (CloudKit Sharing)

Schneebesen erlaubt es dir, deine gesamte Rezeptsammlung mit **einer ausgewählten Person** zu teilen — etwa mit Partner:in oder Mitbewohner:in.

- Die Einladung erfolgt über Apples Standardmechanismus (`UICloudSharingController`) per iMessage, E-Mail oder Link.
- Die andere Person erhält **Lese- und Schreibrechte** auf deine geteilten Rezepte, Tags und den Wochenplan.
- Die geteilten Daten liegen weiterhin in deinem iCloud-Konto; Apple stellt nur den Zugriff für die eingeladene Person her.
- Du kannst das Teilen jederzeit beenden. Die andere Person verliert dann den Zugriff.

## KI-Foto-Import (Anthropic Claude)

Die App bietet die optionale Funktion, Rezepte aus Fotos automatisch zu extrahieren. Diese Funktion ist **nur dann aktiv, wenn du selbst einen Anthropic API-Key in den Einstellungen hinterlegst** und ein Foto zur Verarbeitung auswählst.

Bei jeder Verwendung der Funktion gilt:

- Das ausgewählte Foto wird über eine HTTPS-verschlüsselte Verbindung an Anthropic (`api.anthropic.com`) übertragen.
- Anthropic verarbeitet das Foto, um Titel, Zutaten und Zubereitung zu extrahieren, und sendet die strukturierten Daten zurück.
- Die Übertragung erfolgt **direkt von deinem Gerät an Anthropic** — der Entwickler von Schneebesen sieht oder speichert die übertragenen Inhalte nicht.
- Die Verarbeitung unterliegt Anthropics Datenschutz­bedingungen:
  <https://www.anthropic.com/legal/privacy>

Wenn du die Funktion nicht verwenden möchtest, hinterlege einfach keinen API-Key. Alle anderen Funktionen der App stehen dir uneingeschränkt zur Verfügung.

## Datenweitergabe

Außer dem oben beschriebenen optionalen KI-Foto-Import findet **keine Weitergabe** an Dritte statt. Insbesondere:

- keine Werbenetzwerke
- keine Analytics- oder Crash-Reporting-Dienste
- keine Cloud-Speicherung außerhalb von iCloud
- keine externen APIs oder SDKs

## Mitteilungen / Push-Benachrichtigungen

Push-Benachrichtigungen werden ausschließlich von Apples CloudKit-Dienst zur stillen Synchronisation deiner Rezepte zwischen deinen Geräten verwendet. Es werden **keine inhaltlichen Push-Nachrichten** versendet.

## Deine Rechte nach DSGVO

Du hast das Recht auf:

- **Auskunft** über deine Daten — alle gespeicherten Daten sind in der App selbst einsehbar.
- **Berichtigung** falscher Daten — direkt in der App möglich.
- **Löschung** — Rezepte in der App löschen, *Einstellungen → Daten → Alle Daten löschen* nutzen, oder die App deinstallieren. Beim Deinstallieren werden alle lokalen Daten und der API-Key entfernt. iCloud-Daten kannst du zusätzlich in den iPhone-Einstellungen unter *Apple-ID → iCloud → Speicher verwalten* löschen.
- **Datenübertragbarkeit** — über die zukünftige Export-Funktion (in Entwicklung).
- **Beschwerde bei einer Aufsichtsbehörde** (z. B. Österreichische Datenschutzbehörde, <https://www.dsb.gv.at>).

## Änderungen dieser Datenschutzerklärung

Diese Erklärung kann in zukünftigen App-Versionen angepasst werden. Die jeweils aktuelle Fassung ist unter
<https://frederiksaxinger.github.io/schneebesen-privacy/> einsehbar.

---

[Support →](support/)
