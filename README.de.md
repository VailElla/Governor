<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <strong>Deutsch</strong> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português</a>
</p>

<p align="center">
<img src="Resources/GovernorIcon-RBY-Ring.png" width="128" height="128" alt="Governor icon">
</p>

<h1 align="center">Governor</h1>

<p align="center">
Ein Menüleisten-Tool, das die Strommodi von macOS automatisch basierend auf der Nutzerinaktivitätszeit und dem durchschnittlichen CPU-Nutzungsgrad der letzten 15 Sekunden wechselt.
</p>

<p align="center"><strong>v0.2.3 · settings hover help fix · build 7</strong></p>

> [!IMPORTANT]
> Die mit `script/package_test_release.sh` erstellten v0.2.3-Pakete sind mit `UNNOTARIZED` markiert. Prüfen Sie die Quelle und den SHA-256 jedes Downloads, bevor Sie sie manuell installieren. Diese Builds verwenden ad hoc Signaturen und fehlt sowohl die Developer-ID-Signierung als auch die Apple-Notarisation. Gatekeeper blockiert den ersten Start. Apple verlangt Notarisation für Apps mit einem `SMAppService`-LaunchDaemon, daher können diese Builds keinen persistenten Root-Helper registrieren. Build 7 fordert bei der ersten Aktivierung automatischer Wechsel in jedem Governor-Prozess Administratorberechtigung an. Die Berechtigung verfällt beim Beenden, und es erscheint keine Eintragung in Login Items.

## Merkmale

- Wählt automatisch die verfügbaren Modi zwischen Niedrige Leistung, Automatisch und Hohe Leistung aus.
- Verwendet den durchschnittlichen CPU-Bedarf der letzten 15 Sekunden als Lastgrundlage, ohne Momentwerte zu nutzen.
- Wechselt zu Niedrige Leistung, wenn der Benutzer lange inaktiv war und die Last gering ist; bewertet erneut sofort nach Wiederaufnahme der Operationen.
- Wechselt automatisch zu Automatisch, wenn Hohe Leistung nicht verfügbar ist, ohne anhand des Modellnamens Annahmen über die Fähigkeiten zu treffen.
- Sie können wählen, die integrierte Bildschirmhelligkeit vor dem Wechsel zu Niedrige Leistung zu speichern; sie wird nach dem Verlassen nach einer vorgegebenen Wartezeit wieder aufgenommen.
- Aktive und inaktive Zustände verwenden separate Erfassungsintervallen, wobei Sekunden die Standardeinheit sind; für aktive Zustände können Sie Millisekunden, Sekunden oder Minuten auswählen, während für inaktive Zustände Millisekunden oder Sekunden ausgewählt werden können.
- Im Einstellungsfenster können Sie `English` oder `中文` wählen. English ist beim ersten Start standardmäßig; wenn die bevorzugte Sprache des Systems als Chinesisch erkannt wird, ist Chinesisch beim ersten Start standardmäßig. Diese Einstellung wird nach manueller Auswahl gespeichert und wird durch spätere Änderungen der Systemsprache nicht überschrieben.
- Im Einstellungsfenster können Sie die Standardwerte von Regeln und Optionen sofort wiederherstellen, ohne den aktuellen Zustand des Automatisierungsschalters zu ändern.
- Wenn das System erkennt, dass der Benutzer den Modus in den Systemeinstellungen oder in anderen Softwareprogrammen manuell ändert, kann in den Einstellungen ausgewählt werden, ob die automatische Steuerung pausiert werden soll.
- Wenn die Automatisierung deaktiviert ist oder Sie normal beenden, wird der Modus vor der Übernahme wiederhergestellt, sobald die Sicherheitsbedingungen erfüllt sind.
- Die kostenlose manuelle Installationsversion verlangt für jeden Governor-Prozess einmal die Administratorberechtigung, wenn die automatische Umschaltung zum ersten Mal aktiviert ist; nach erfolgreicher Autorisierung ist bei dieser Ausführung für die automatische Umschaltung kein Passwort eingeben erforderlich, und sie wird ungültig, nachdem der Governor deaktiviert wurde.
- Die notariell beglaubigte Freigabe registriert den integrierten Root-Helper über `SMAppService` beim ersten Aktivieren; nachdem der Administrator dies einmal in „Login Items“ genehmigt hat, werden Bildschirmsperre/Entsperrung, Neustart der Anwendung beim Verlassen sowie anschließende Aktivierungen nicht mehr eine Eingabe des Administrator-Passworts erfordern.

## Standardwechselregeln

| Szene | Ergebnis |
|---|---|
| CPU > 60% | Hohe Leistung; automatisch verwenden, wenn die aktuelle Umgebung dies nicht unterstützt |
| CPU ≤ 60%, erreiche die festgelegte Inaktivitätszeit | Niedrige Leistung |
| CPU ≤ 60%, der Benutzer betreibt weiterhin | Automatisch |
| Benutzer ändert manuell den Systemmodus | Standard: Fortsetzung der Automatisierung; wenn „Automatisierung nach manuellem Wechsel pausieren“ aktiviert ist, pausieren und warten, bis der Benutzer auf „Automatisierung fortsetzen“ klickt |
| Berechtigung, Lesen oder Wechsel fehlgeschlagen | Weitere Schreibvorgänge stoppen und im Menüband den Grund anzeigen |

Die Standard-Timer für fortlaufende Inaktivität beträgt 5 Minuten. Wenn aktiv, erfolgt die Erkennung standardmäßig alle 5 Sekunden; wenn inaktiv, erfolgt die Erkennung standardmäßig alle 1 Sekunde; der Bereich der Erkennungsintervalle liegt zwischen 100 Millisekunden und 3600 Sekunden. Die Helligkeitswiederherstellung ist standardmäßig aktiviert, und die Wartezeit beträgt standardmäßig 0 Millisekunden; Sie können einen Wert von 0–1000 Millisekunden eingeben.

## Systemanforderungen

- macOS 13 oder neuer
- Macs, die die `pmset`-Strommodus-Schnittstelle unterstützen (die Verfügbarkeit von High Power wird vom System in Echtzeit erkannt)
- Swift 6.2 oder neuer (wenn aus Quellcode kompiliert)
- Die kostenlose manuelle Installationsversion erfordert ein lokales Administratorkonto, um die automatische Umschaltung zu aktivieren; die Autorisierung ist erneut erforderlich, jedes Mal, wenn Governor erneut geöffnet wird
- Um den persistenten Root-Helper zu aktivieren, muss eine App mit Developer ID signiert und von Apple notarisiert sein; das Administratorkonto muss sie nur einmal in „Sign-in Items“ während der initialen Registrierung genehmigen

## Von Quellcode aufbauen

Governor ist eine SwiftUI-Menüleisten-Anwendung, die vom Swift Package Manager verwaltet wird. Das Ausführen des Unified-Skripts stoppt den alten Prozess, baut, erzeugt `dist/Governor.app`, fügt ad-hoc Entwicklungssignaturen hinzu und startet sie; dieses lokale Anwendungspaket eignet sich nicht zum Hochladen oder Verteilen:

```bash
./script/build_and_run.sh
```

Bauen Sie nur lokale Entwicklungsanwendungspakete und validieren Sie sie:

```bash
./script/build_and_run.sh --bundle-only
```

Prozess und Signatur erstellen, starten und verifizieren:

```bash
./script/build_and_run.sh --verify
```

Debug- und Log-Modus:

```bash
./script/build_and_run.sh --debug
./script/build_and_run.sh --logs
./script/build_and_run.sh --telemetry
```

Um sicherzustellen, dass bei der Upgrade-Installation die Präferenzen und Anwendungscontainer älterer Versionen bei den Nutzern erhalten bleiben, verwendet die Bundle-ID des erzeugten Pakets weiterhin `com.ella.MacPower`; alle sichtbaren Anwendungsnamen, Binärnamen und Release-Asset-Namen sind Governor.

Beim Upgrade von MacPower beenden Sie zunächst die alte Anwendung und verschieben `/Applications/MacPower.app` in den Papierkorb, installieren anschließend `Governor.app`; lassen Sie es nicht zu, dass beide Anwendungen weiterhin gespeichert bleiben oder gleichzeitig ausgeführt werden. Governor wird weiterhin die vorhandenen Einstellungen lesen.

## Test

```bash
./script/run_tests.sh
```

Testabdeckung von Entscheidungsgrenzen, eine 15-Sekunden-CPU-Fensterzeit, optionale Pausen nach manueller Modifikation, Abbruch bei Fehler, Wiederherstellung von Modus und Helligkeit, Schutz vor gleichzeitigem Umschalten, Sprachbeibehaltung, die Initialregistrierungs-Zustandsmaschine von `SMAppService` sowie alle `pmset`-Berechtigungstabellen für den Root-Helper. Systemabhängigkeiten werden während des Tests durch Test-Doubles ersetzt; Tests fordern keine echte Administratorberechtigung an, setzen die lokale Maschine in den Schlafmodus, starten sie neu, schalten sie aus, loggen sie aus oder trennen sie vom Netz, fordern weder die echte Root-Helper-Berechtigung an noch starten sie diese. Das Release-Skript überprüft die signierte Bundle-Struktur des Daemons, die DMG/ZIP-Dekompressions- und Montagefunktionen, Signaturen sowie SHA-256.

## Freies Installationspaket für manuelle Installation (UNNOTARIERT)

Wenn kein Mitglied im Apple Developer Program vorliegt, kann ein Drag-and-Install-DMG sowie ein Backup-ZIP mit der deutlich markierten `UNNOTARIZED`: erzeugt werden.

```bash
./script/package_test_release.sh
```

Der Skript wird im Release-Modus aufgebaut und setzt ad hoc Signatures an, was bestätigt, dass Gatekeeper es nicht versehentlich als vertrauenswürdige Distribution behandeln wird; das DMG enthält `Governor.app`, einen Drag-and-Drop-Installationsshortcut, der auf `/Applications` verweist, sowie Sicherheitshinweise. Wenn die automatische Umstellung zuerst aktiviert wird, wird macOS die Administratorberechtigung anfordern; die Berechtigung bleibt nur im aktuellen Governor-Prozess erhalten und muss nach dem Beenden erneut erteilt werden. Beispielausgabe auf einem aktuellen Apple Silicon-Gerät lautet:

- `release/Governor-v0.2.3-UNNOTARIZED-macOS-arm64.dmg`
- `release/Governor-v0.2.3-UNNOTARIZED-macOS-arm64.dmg.sha256`
- `release/Governor-v0.2.3-UNNOTARIZED-macOS.zip`
- `release/Governor-v0.2.3-UNNOTARIZED-macOS.zip.sha256`

Prüfen Sie zuerst die SHA-256, öffnen Sie dann DMG und ziehen Sie `Governor.app` zu `Applications`. Die erste Öffnung wird von macOS blockiert; erst wenn Sie bestätigen, dass die Download-Quelle und der Verifizierungswert vertrauenswürdig sind, können Sie in „Systemeinstellungen → Privatsphäre & Sicherheit“ „Noch geöffnet“ auswählen. Diese manuelle Genehmigung fügt nur eine Ausnahme für den aktuellen Mac hinzu und kann die Developer-ID-Unterschrift oder die Apple-Zertifizierung nicht ersetzen.

Lege DMG, ZIP und die entsprechende `.sha256`-Datei in dasselbe Verzeichnis und führe aus:

```bash
cd release
shasum -a 256 -c Governor-v0.2.3-UNNOTARIZED-macOS-arm64.dmg.sha256
shasum -a 256 -c Governor-v0.2.3-UNNOTARIZED-macOS.zip.sha256
```

SHA-256 wird nur verwendet, um Transmissionskorruption oder Dateunterschiede zu erkennen, und kann die Identität des Herausgebers nicht verifizieren. Das `UNNOTARIZED` manuelle Installationstoolpaket darf nicht als offizielle Veröffentlichung mit „signiert“, „notarisiert“, „Developer-ID vertraut“, „von Gatekeeper vertraut“ oder „registrierter Privileg-Helfer“ beschrieben werden. Dieser Session-Autorisierungsbrücke setzt auf Apples veraltete API, die in zukünftigen macOS-Versionen entfernt werden könnte; entferne das Quarantäneattribut nicht über Terminal oder deaktiviere Gatekeeper global nicht – erst nach Verifizierung der Quelle und SHA-256 setze das System so, dass für diese App eine „noch offene“ Ausnahme erstellt wird.

## Unterzeichnung und Notariatisierung einer Hilfsentlassung

`script/package_release.sh` ist ein obligatorischer Schritt für den persistenten Helper v0.2.3, keine optionalen kosmetischen Verfahren. Erst nach Abschluss aller Schritte – Signatur des Developer-IDs, Apple-Zertifizierung, Bindung und Gatekeeper-Verifizierung – kann `SMAppService` den Root-Daemon registrieren; die Anwendung kann weiterhin kostenlos verteilt werden, doch der Betreuer muss diese Apple-Zugangsdaten besitzen. Es handelt sich nicht um eine Erklärung des Vertrauens in das `UNNOTARIZED`-GitHub-Asset.

```bash
export GOVERNOR_SIGNING_IDENTITY='Developer ID Application: Your Name (TEAMID)'
export GOVERNOR_EXPECTED_TEAM_ID='TEAMID'
export GOVERNOR_NOTARY_PROFILE='governor-notary'
./script/package_release.sh
```

Dieser optionale Prozess wird die Team-ID erstellen und verifizieren, die Notarierung einreichen, Dokumente binden und die Gatekeeper-Bewertung durchführen, und anschließend erzeugen:

- `release/Governor-v0.2.3-macOS.zip`
- `release/Governor-v0.2.3-macOS.zip.sha256`

Die SHA-256-Datei wird nur zur Überprüfung der Transmissionsintegrität verwendet und kann die Identität des Verlags nicht nachweisen. Für den detaillierten Verwalterprozess siehe [RELEASING.md](RELEASING.md).

## Berechtigungen und Sicherheitsgrenzen

Der Governor auf App-Seite führt ausschließlich feste, nur-Lese-`pmset -g`-Anfragen aus. Die kostenlose manuelle Installationversion verwendet, nachdem der Benutzer die automatische Umstellung explizit aktiviert hat, eine Brücke zur Administratorenberechtigung auf Sitzungsebene, um die Enumeration-Berechtigungstabelle für den festen Pfad `/usr/bin/pmset` auszuführen; sie akzeptiert keine Shells, ausführbaren Pfade, Umgebungen, willkürliche Befehle oder Parameter und beendet die Berechtigung beim Prozessausgang. Dieser kompatible Pfad verwendet Apples veraltete API und kann nur als eindeutig markierte Lösung für die manuelle Installation genutzt werden.

In der von Developer-ID signierten und notariell beglaubigten Version kann nur der folgende Komponente die Stromeinstellungen ändern: ein Root-Helper, der über `SMAppService` registriert wird. Der Helper enthält nur eine XPC-Methode, deren Eingabe drei Ganzzahlen-Enumerationen ist, die die Stromquelle, den Modus und den Steuerstil repräsentieren; er erzeugt seine eigene feste Lizenztabelle, löscht die Umgebung des Subprozesses, besitzt keinen Shell-, Pfad-, Umgebungs-, Befehl- oder Parameter-Eintrag; Anfragen und Antworten nutzen die `NSSecureCoding`-Erlaubnistabelle.

Wenn Helligkeitswiederherstellung aktiviert ist, gilt diese Funktion nur für den integrierten Bildschirm im System und parst dynamisch die `DisplayServices`-Helligkeitsschnittstelle von macOS im lokalen Prozess; sie erfordert keine Administratorrechte. Wenn die Schnittstelle nicht verfügbar ist oder der Bildschirm sie nicht unterstützt, überspringt sie die Operation sicher, ohne den Wechsel des Strommodus zu beeinflussen.

Für die offizielle App und den Helper erfordert die bidirektionale Nutzung von XPC Code Signing: Der Daemon akzeptiert Verbindungen nur zu dem angegebenen App-Identifikator und Team-ID, und die App verbindet sich nur zum Mach-Dienst des angegebenen Helper-Identifikators und Team-ID. Wenn dies zum ersten Mal explizit aktiviert wird und der Daemon nicht registriert ist, ruft die App `SMAppService.register()` nur einmal auf; wenn Genehmigung erforderlich ist, wird die Automatisierung gestoppt und „Öffnen Sie die Login-Einstellungen“ angezeigt – das Administrator-Passwort wird während Timer, Fehlerwiederholversuch, Bildschirmsperre/Entsperre oder App-Neustart niemals erneut angefordert.

## Bekannte Einschränkungen

- Unterstützt nur macOS 13 und spätere Versionen.
- `dist/Governor.app` wird aus Quellcode erstellt, und die manuelle Installation von DMG- und ZIP-Dateien ist frei; dies sind ad-hoc-Pakete, die nicht von Apple verifiziert sind und für die erste Öffnung die manuelle Genehmigung des Benutzers erfordern; sie können den `SMAppService`-Root-Helper nicht registrieren, können aber bei der ersten Aktivierung des automatischen Wechsels in jedem Prozess die Administratorberechtigung anfordern.
- High Power ist optional nur, wenn das System tatsächlich Unterstützung meldet.
- Die Helligkeitswiederherstellung deckt derzeit nur eingebaute Bildschirme ab; DDC/CI-Helligkeit für externe Displays ist in der ersten Version nicht abgedeckt.
- Die initiale Version fehlen Regeln für den Akku-Anteil, Regeln pro App, geplante Pläne, Benachrichtigungen, Lernfunktionen oder eine fortgeschrittene Diagnoseoberfläche.
- Anwendungen in der Menüleiste verwenden die Aktivierungsrichtlinie `.accessory`; sie zeigen keine Dock-Icons oder das Hauptfenster an.

## Projektstruktur

```text
Sources/Governor/               Menüleisten-App, Systemdienste und Oberfläche
Sources/GovernorCore/           Testbare Entscheidungs- und Steuerungslogik
Sources/GovernorHelperSupport/  XPC-Vertrag und erlaubte pmset-Befehle für root
Sources/GovernorPowerHelper/    XPC-Dienst mit Root-Rechten für freigegebene Befehle
Tests/                          Tests für Kernlogik und Dienste
Resources/                      App-Symbol
script/                         Build-, Test- und Paketierungsskripte
VERSION                         Version, Buildnummer und Release-Tag
RELEASING.md                    Manuelle Installation und optionale Notarisierung
```

## Version

- Aktuelle Version: `0.2.3` (Build `7`)
- Veröffentlichungstag: `v0.2.3`
- Versionname: **Fix für Hilfe bei Hover bei Einstellungen**

## Open-Source-Lizenz

Dieses Projekt ist Open Source unter der [MIT-Lizenz](LICENSE).
