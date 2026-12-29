# ProLink – Native Tune Real-Time Control

Revision 0.3 · Review R01–R05 erhalten · kostenoptimierte Codex-Modellzuordnung · 28.12.2026
Arkelvo/Superrack-Router-Module · Branch `prolink-tune-development` · Ausgangsstand `6f23984901fafdd0f95c14e1476f198e833b0870`

Verbindlicher Tune-Plan ergänzend zu [ProLink](prolink-plan.md). Der historische Transportplan bleibt erhalten. Der Planreview ist abgeschlossen. Kein technischer Nachweis ergibt sich allein aus der Planfreigabe. Einstieg T00. Vor produktiver Implementierung ist die Architekturentscheidung in T06 durch Jan erforderlich.

## Ziel und Grenzen

Ein Companion-Tastendruck soll z. B. Rack 12, Insert 3, Tune RT auf F♯ Natural Minor stellen und die erreichte Tonart verifizieren. Primär SuperRack Performer unter Windows, danach macOS. SuperRack SoundGrid separat qualifizieren. Nur natives ProLink für den neuen Steuerpfad. Keine MIDI-Ausgabe oder MIDI-Ausweichlösung, WMSD-Treiber, Host-Installation, GUI-Automation, OCR, Live-Datenbankänderung, Snapshot-Ersatz oder Mixing-Station-Abhängigkeit. Bestehende MIDI-Konfigurationen, Debugging, V11 und übrige Funktionen erhalten.

| ID | Anforderung | Rang |
|---|---|---|
| F01–03 | Grundton, Skala und kombinierte Tonart setzen | Muss |
| F04–05 | Grundton und Skala aktuell lesen | Muss |
| F06–09 | Rack und Slot gezielt adressieren, Plugin identifizieren, Wirkung zurücklesen | Muss |
| F10–11 | Frei gewählte Gruppe, später alle geeigneten Instanzen | Soll |
| F12–14 | Receive/Lock berücksichtigen, externe Änderungen erkennen, enharmonische Schreibweisen erhalten | Soll |
| F15–16 | Bypass und weitere Parameter | Später |

**A primär:** Ziel direkt über Rack, Slot und Parameter ansprechen, unabhängig von UI und Fokus. **B als Backup:** Instanz und Parameter automatisch über ProLink fokussieren und die vorhandene V11-Steuerung verwenden. Beide Wege sind unbewiesen. B ist eine Entwicklungsalternative, kein automatischer Laufzeitfallback. Manuell vorbereiteter Fokus genügt keinem der beiden Ziele.

## Fortschritt und Arbeitsweise

| Paket | Umfang | Stand | Abschluss |
|---|---|---|---|
| AP1 | T00–02 Bestandsaufnahme und Forschung | erledigt | Forschungsreview durchgeführt |
| AP2 | T03 lesende Charakterisierung | Messreihe vorbereitet, Live-System erforderlich | Live-Evidenz |
| AP3 | T04–06 Lösungsnachweis | offen | Architekturreview mit Jan |
| AP4 | T07–09 Einzelinstanz | offen | bestätigte Tonart |
| AP5 | T10–11 Gruppen und Companion | offen | Funktionsreview |
| AP6 | T12–13 Qualifikation und Integration | offen | Releaseentscheidung |

Diese Tabelle, Checkliste und Journal im selben Dokument fortschreiben. Status offen / aktiv / blockiert / erledigt. Pro Schritt Datum, geprüften Commit, Belege mit Pfad und Version, Tests und Resultate, offene Punkte und nächste Aufgabe festhalten. Keine fehlenden Messungen als bestanden markieren. Bei Blockade unabhängige Aufgaben weiterführen. Keine parallele Roadmap.

TDD für Codeänderungen: reproduzierbar roter Test, minimale Änderung, grün, Refactoring, Regression und unabhängiges Review. Orchestrator koordiniert getrennte Forschungs-, Protokoll-, Implementierungs-, Test- und Review-Aufgaben per Subagenten. Keine überlappenden Schreibbereiche. CI bündeln, vorhandene Abhängigkeiten bevorzugen. Keine Änderungen an Fremdrepos. Keine erfundenen Nachrichten oder unbestätigten Adressen senden. Offene Entscheidungen gesammelt vorlegen.

## Verbindliche Codex-Modellzuordnung (kostenoptimiert)

Ziel ist der geringste voraussichtliche Gesamtaufwand bei unveränderten technischen Qualitäts- und Evidenzanforderungen. Standard ist Luna. Sol ist die gezielte Eskalation für überdurchschnittlich komplexe Teilaufgaben. Astra bleibt anspruchsvollen unabhängigen Reviews oder begründeter sehr hoher Komplexität vorbehalten. Keine pauschale Zuweisung eines teureren Modells für ein gesamtes Arbeitspaket.

Vor Sessionstart die tatsächlich auswählbaren Modelle und Reasoning-Stufen des lokalen Codex-Clients prüfen. Bevorzugte konkrete Modellkennungen (sofern dort verfügbar): `gpt-6-luna`, `gpt-6.2-sol`, `gpt-6.3-astra`. Bei abweichenden Modellnamen oder veränderter Verfügbarkeit die günstigste geeignete Variante der jeweiligen Familie wählen und dokumentieren. Keine festen Preise annehmen. Andere verfügbare Luna-Varianten dürfen gewählt werden, wenn sie für die Aufgabe geeignet und nachweislich günstiger sind. Modellwahl bzw. tatsächliche Zuweisung muss vom ausführenden Client unterstützt werden; die Plandatei erzwingt sie technisch nicht.

| Kürzel | Modell | Reasoning | Verwendung |
|---|---|---|---|
| L-L | Luna (bevorzugt gpt-6-luna) | low | Inventar, Dateisuche, Evidenzextraktion, einfache Tests, Dokumentation, Git |
| L-M | Luna | medium | Quellcodeanalyse in abgegrenzten Bereichen, TDD, normale Implementierung, Diagnose, Testauswertung und Routine-Review |
| S-M | Sol (bevorzugt gpt-6.2-sol) | medium | Gezielte Eskalation bei komplexen Protokoll-, Zustands-, Nebenläufigkeits- oder Architekturfragen |
| S-H | Sol | high | Nur wenn medium an einer nachweislich komplexen Teilfrage nicht ausreicht |
| A-M | Astra (bevorzugt gpt-6.3-astra) | medium | Anspruchsvoller unabhängiger Review an kritischen Gates, insbesondere R01/R02; außergewöhnlich komplexe, eng abgegrenzte Analyse nur bei begründetem Bedarf |
| A-H | Astra | high | Ausnahme bei sehr hoher Komplexität oder einem kritischen Review, für das Astra medium nachweislich nicht genügt |

Keine routinemäßige Verwendung von xhigh, max, ultra oder persistent. Orchestrator mit Luna medium starten und nur den konkreten anspruchsvollen Entscheidungsschritt eskalieren. Nach Eskalation verbleibende Routinearbeiten wieder Luna zuweisen. Ein fehlender Hardwarezugang, fehlende Artefakte oder fehlende Nutzerentscheidung ist kein Grund für ein stärkeres Modell.

### Modellmatrix pro Phase und Rolle

Die Standardzuordnung gilt für den ausführenden Agenten. Die Eskalationsspalte ist eine begrenzte Option bei konkretem Bedarf, keine automatische Modellwechselanweisung. Reviews bleiben unabhängig; ein stärkeres Reviewmodell ersetzt keinen Testnachweis.

| Phase | Standard-Ausführung | Eskalation bei Bedarf | Unabhängiger Review |
|---|---|---|---|
| T00 | L-L | L-M bei komplizierten Branchdifferenzen | L-M |
| T01 | L-M, Extraktion L-L | S-M bei widersprüchlichen ID-/Versionsmodellen | L-M; S-M bei ungelösten Widersprüchen |
| T02 | L-M, Inventar L-L | S-M/S-H für schwer nachvollziehbare Protokollpfade; A-M nur bei sehr hoher Komplexität nach begründeter Eskalation | L-M; S-M bei komplexer Evidenz |
| T03 | L-M, Messdatenerfassung L-L | S-M bei mehrdeutiger Fokus-/Instanzkorrelation | L-M; S-M bei widersprüchlichen Messungen |
| T04 | L-M für Evidenz und Tests | S-M/S-H für direkte Adressierung; A-M nur bei sehr hoher Komplexität | A-M für kritischen G04-Nachweis (R01/R02) |
| T05 | L-M für Evidenz und Tests | S-M/S-H für Fokus-/Ownership-Konflikte; A-M nur bei sehr hoher Komplexität | A-M für kritischen G05-Nachweis (R01/R02), sofern B untersucht wird |
| T06 | L-M für Zusammenfassung | S-M für technische Alternativenbewertung | A-M für Architekturentscheidung, sofern nicht bereits durch G04/G05 ausreichend abgedeckt; Jan entscheidet |
| T07 | L-M für TDD und abgegrenzte Implementierung | S-M/S-H für komplexe Zustands- und Nebenläufigkeitslogik | L-M für Routine; A-M für kritische Zielbindung/Readback, falls neu oder wesentlich geändert |
| T08 | L-M | S-M bei komplexer Parametermodellierung | L-M; S-M bei komplexen Zustandsübergängen |
| T09 | L-M | S-M/S-H bei Teilzuständen oder komplexer Koordination | L-M; A-M nur bei neuem kritischem R01/R02-Risiko |
| T10 | L-M | S-M bei Gruppenkoordination und Lock-Semantik | L-M; S-M bei komplexen Mehrinstanzfällen |
| T11 | L-M, Dokumentation L-L | S-M nur bei komplexer Migration | L-M |
| T12 | L-L für reproduzierbare Testläufe, L-M für Auswertung | S-M bei schwieriger Fehler-/Audioanalyse | A-M für abschließenden sicherheitskritischen Qualifikationsreview |
| T13 | L-M, Git/Paket/Dokumentation L-L | S-M für komplexe Integration | L-M für Routine; A-M nur für substanzielle kritische Änderungen seit T12 |

### Zuweisung und Eskalation

- Aufgaben in zusammenhängende, überprüfbare Pakete bündeln. Pro Paket explizit Modellkennung und Reasoning-Stufe für jeden Subagenten setzen, soweit der Client dies erlaubt. Kontext mit relevanten Dateien, Evidenzen, Testbefehlen und Akzeptanzkriterien begrenzen; unnötige Vollanalyse und wiederholte Reviews vermeiden.
- Erst vorhandene Quellen, Tests und Diagnosemöglichkeiten nutzen. Wenn eine abgegrenzte Frage wegen technischer Komplexität nicht zuverlässig beantwortet wird, gezielt von L-L zu L-M bzw. L-M zu S-M eskalieren. Eine klar erkennbar komplexe Aufgabe darf direkt an Sol gehen, wenn eine Luna-Vorstufe nur redundante Arbeit erzeugen würde.
- Astra nicht für Standardimplementierung, Datensammlung, Routine-Tests, Dokumentation oder Git-Operationen einsetzen. Bei nicht als kritischer Review ausgewiesenen Aufgaben nur nach konkreter Begründung sehr hoher Komplexität eskalieren. A-H ausschließlich begründete Ausnahme. Unabhängige Routine-Reviews mit Luna, bei Bedarf Sol. Kritische Reviews nach Tabelle bündeln und vorhandene gültige Review-Evidenz wiederverwenden, solange der geprüfte Gegenstand unverändert ist.
- Bei jeder Eskalation im Fortschrittsjournal dokumentieren: Aufgaben-ID, ursprüngliches Modell/Reasoning, konkrete Schwierigkeit, neue Zuweisung und erwarteter Nutzen. Tatsächlich genutzte Modelle, relevante Wiederholungen und Ergebnis erfassen. Nach Abschluss wieder auf den günstigeren Standard zurückgehen.
- Unterstützt der Client keine per-Agenten-Modellzuweisung, tatsächliche Einschränkung offenlegen und die Aufgabe mit dem günstigsten geeigneten verfügbaren Modell ausführen. Für notwendige stärkere Reviews ggf. separate Session nutzen. Keine Modellzuweisung oder unabhängige Prüfung behaupten, die nicht tatsächlich erfolgte.
- TDD, Evidenzklassen, Negativtests, R01–R05 und Quality Gates bleiben unverändert. Modelleinsparung darf keine Abnahmeprüfung entfallen lassen.

## T00–T03 · Grundlage

- [x] **T00 / G00** Remote-HEAD, Arbeitsbaum und jeweils geltende Projektvorgaben prüfen. Alle Branches, Issues und PRs inventarisieren. Insbesondere main (Bezug 6497309a), t3/309e7c30 (35cb9fc6), v0.10.0-rack-snapshot (6a9894b7) mit dem Tune-Branch vergleichen. Keine automatische Zusammenführung. Vorhandene Tests und Paketbau gemäß Repo ermitteln, unveränderte Baseline ausführen, bekannte Fehler und fehlende Forschungsartefakte dokumentieren. Gate benötigt reproduzierbaren Ausgangsstand und bewertete Branchdifferenzen.
- [x] **T01 / G01** Interne Forschung und externe Quellen abgleichen. Pro Eigenschaft Quelle, Version, Schnittstelle, ID, Datentyp, Wertebereich, Lese-/Schreibnachweis, Identitätsmerkmale und Widersprüche erfassen. E0 Hypothese, E1 statisch, E2 unabhängig gestützt, E3 beobachtet, E4 wiederholt gelesen und geschrieben, E5 live qualifiziert. Getrennt nach Schnittstelle, Host, Plugin-Version und Plattform bewerten.
- [x] **T02 / G02** Vorhandene SuperRack-, RemoteConsoleOSC-, MixerCore-, SurfaceDriver-, MyRemote-, Tune-, Touch-&-Turn- und V6–V11-Artefakte einschließlich Graphen und Datenbanken inventarisieren und auswerten. Katalog R01–R10 für Pluginbefehle, Controllerbefehle, Instanzidentität, Metadaten, Parameterauswahl, Ownership, Antwortzuordnung, ProLink-Varianten, UI-Abhängigkeit und Konkurrenz erstellen. Je Funktion bestätigt / implementiert aber unbestätigt / nur intern / fokusgebunden / unbelegt / versionsspezifisch ausgeschlossen unterscheiden. Fehlende Quellen ausdrücklich ausweisen. Keine aktiven Schreibversuche in AP1.

### Forschungsquellen und Startbefunde

- [TuneSync e48f037e](https://github.com/flaviusemil/tunesync/tree/e48f037e) – docs/DESIGN.md, crates/tunesync/src/{tune,apply}.rs, crates/control/src/mixer.rs und lv1-surface. WMSD als Vergleich. Eigene statische Root Automation ID 82 (Tune 17.1.42.50), Host-Index 40 durch TuneSync gestützt, Scale 39, Send to All 41 dokumentiert, Receive 42. Keine ProLink-Adressen. 17 Schreibweisen für 12 Tonklassen, TuneSync 11 gegenüber V11 44 Skalenoptionen. Versions- und Schnittstellenunterschiede klären. LVLM Mono, LVLS Stereo unbestätigt.
- [DM7-Link 01b228ea](https://github.com/jepawi/DM7-Link/tree/01b228ea/engine/rackbridge) – prolink.py und tnt.py für LAWO, Ownership, verspätete Rückmeldungen und Regelung. [Kite 31521608](https://github.com/ntncardoso/kite/blob/31521608/kite/prolink.py) – IPv6-Discovery und Navigation separat vergleichen. [Companion Surface](https://github.com/miglourenco/companion-surface-updates) nur ergänzend. Quellen als Wissen auswerten, keine ungeprüfte Codeübernahme.
- Intern lib/prolink-tune-{root-model,scale-control,diagnostics}.js, prolink-focus-audit.js, prolink-controller-state.js, prolink-controller-capabilities.js, prolink-discrete-control.js, actions.js und zugehörige Tests prüfen. V11 kann fokussierten Scale Type zyklisch setzen. Root und Key sind gesperrt.

- [ ] **T03 / G03** Isolierte Testsession. Rack 1 Slot 1 Tune Mono, Rack 2 Fremdplugin vor Tune, Rack 3 zwei gleiche Tunes, Rack 4 Stereo, Rack 5 CLA-76. Nur manuelle Bedienung durch Tester und lesende ProLink-Diagnose. Host-/Plugin-Builds, Transport, Betriebssystem und exakte Schritte protokollieren. tune_trace_start/stop, tune_capture_focus und prolink_focus_audit_start/mark/stop nutzen. Getrennte Aufzeichnungen wegen 48 Änderungen in der Tune-Trace sowie 80 Ereignissen und 24 Markierungen im Fokus-Audit. Überlauf ausschließen.

| T03 | Messreihe |
|---|---|
| 01–03 | Speed, Scale Type, Scale Root einzeln anklicken und Meldungen vergleichen |
| 04–05 | Alle 17 Schreibweisen, besonders C♯/D♭, Text und Rohwert |
| 06–08 | Skalenwechsel, Chromatic, User Scale, Nebenwirkungen auf Root |
| 09–10 | Send to All und Receive/Lock beobachten |
| 11–13 | Identische Instanzen mit gleichen Werten, Slotwechsel, Mono/Stereo |
| 14–17 | Fenster schließen, Rack wechseln, Snapshot wechseln, Reconnect |

G03 benötigt dokumentierte Root-/Scale-Semantik, Identitätsgrenzen, Abhängigkeiten und Fokusverhalten. Fehlende Live-Evidenz bleibt offen.

## T04–T06 · Lösungsnachweis

Vor aktiven Tests nur einen belegten Zugriffsweg in einer isolierten Testsession verwenden. Ersten Schreibversuch auf eine bestätigte Testinstanz beschränken, alle anderen Instanzen als Negativkontrolle beobachten. Keine Tests während einer Produktion.

- [ ] **T04 / G04 – A** Zuerst Root und Scale adressiert lesen. Zwei identische Instanzen im selben und in verschiedenen Racks, leere, entfernte, ersetzte und fremde Slots unterscheiden. Einzelne Änderung mit Rücklesen, dann beide Parameter bei geschlossenem Fenster, fremdem Rack im Fokus und geänderten Slots prüfen. PASS nur bei eindeutiger Rack-/Slot-/Plugin-Bindung, unabhängigem Lesen und Schreiben beider Parameter und unveränderten Fremdzielen. PARTIAL für Teilnachweis, BLOCKED bei fehlender Evidenz, FAIL nur bei belegter Ungeeignetheit der Version.
- [ ] **T05 / G05 – B** Bei offenem oder unvollständigem A automatische Auswahl von Instanz, Root und Scale nachweisen. Receive/Send to All getrennt untersuchen. Kein blindes Durchschalten. Vor jedem Write Verbindung, Ziel, Plugin, Parameter, Wert, Bedienkontext und Schreibsperre prüfen. Manuelle Eingriffe, gleichnamige Slots, Rackwechsel, Pluginentfernung, Abbruch und späte Antworten testen. Ansicht nur bei bekanntem Ausgangszustand ohne zwischenzeitlichen Bedienereingriff optional wiederherstellen. Ohne R01 kein produktives B. Bei vollständigem A darf B begründet zurückgestellt werden.
- [ ] **T06 / G06** Evidenz mit Jan reviewen. Bei bestätigtem A dieses wählen, sonst bestätigtes B vorlegen. Bei Teilnachweisen Kombination separat entscheiden. Bei fehlender sicherer Lösung keine produktive Schreibfunktion. Technische Machbarkeit und Live-Freigabe getrennt bewerten. Vor T07 Entscheidung dokumentieren.

### Verbindliche Review-Auflagen

1. **R01 / P0** Zielbindung des Writes oder wirksame exklusive Kontrolle nachweisen. Gleiche Properties können bei Instanzwechsel die contextVersion unverändert lassen. Vorprüfung, Pluginname und OwnTouchAndTurnControl allein reichen nicht. Fokuswechsel zwischen Prüfung und Versand gezielt testen. Ohne Schutz bleibt B experimentell.
2. **R02 / P0** Operation mit Verbindungsgeneration, Session soweit erkennbar, Ziel, Parameter, Operations-ID, Sollwert und Zeitfolge verknüpfen. Nur frischen, eindeutig zugeordneten Readback bestätigen. Eine lokale ID allein genügt nicht. Verspätete, doppelte, vertauschte Antworten, manuelle Änderungen und Sessionwechsel negativ testen. Timeout nach Versand ergibt outcome_unknown. Weder automatisch wiederholen noch auf B umschalten.
3. **R03 / P1** Bereits T04/T05 isoliert mit Audio prüfen, ob bis zu 43 Zwischenschritte und getrennte Root-/Scale-Writes hörbar wirken. Vor Freigabe messbare Grenzen für Umschaltdauer und Gruppenversatz festlegen. Songwechsel in Gesangspausen und Wechsel bei aktivem Gesang separat qualifizieren. Hörbare Zwischenstufen schließen die zweite Stufe aus.
4. **R04 / P1** Alte Diagnosebuttons tune_set_root und tune_set_key bleiben ohne Schreibwirkung. Neue produktive IDs verwenden. Upgrade mit persistierter Alt-Konfiguration testen.
5. **R05 / P1** Bei Lock, unbekanntem oder veraltetem Receive-Status Einzelziel blockieren, Gruppenziele einzeln überspringen und ausweisen. Ist Receive über ProLink nicht feststellbar, vor geänderter Einzelzielregel Jan entscheiden lassen.

## T07–T13 · Umsetzung und Abnahme

- [ ] **T07** Vorhandenen ProLinkService und V11 wiederverwenden. Gemeinsamer TuneControlService mit Zielauflösung, Parametermodell, Fähigkeiten, Operationskoordination, Schreibsperre, Rückleseprüfung und Cache. Nur freigegebenen Zugriff implementieren. Interne Operationen resolveTarget, getCapabilities, readRoot, readScale, setRoot, setScale, setKey, verifyState, cancelOperation sind keine OSC-Befehle. Bei Trennung Kontext verwerfen, keinen Auftrag wiederholen.
- [ ] **T08** Root und Scale einzeln mit verifizierter Semantik umsetzen. 17 Schreibweisen und 44 Optionen erhalten, unbestätigte Varianten sperren. Zustände pending, sent, confirmed, unchanged, mismatch, timeout, outcome_unknown, partial_update, stale, stale_response, ambiguous_response, target_changed, unsupported, blocked testen. Versand allein ist kein Erfolg.
- [ ] **T09** Set Key liest Istzustand, validiert Ziel, schreibt nur nötige Änderungen in gemessener Reihenfolge, kontrolliert Zwischenzustände und liest beide Endwerte zurück. Teiländerung explizit ausweisen, kein automatisches Rollback. Keine unbelegte Atomarität zusagen.
- [ ] **T10** Single und frei definierte Selection zuerst, All eligible später. R05 anwenden, Pluginwechsel und Versionsunterschiede beachten. Ergebnis je Instanz und Gruppenversatz melden. Send to All nur mit bestätigtem Wirkungsbereich und Lock-Verhalten.
- [ ] **T11** Companion-Actions tune_rt_set_root, tune_rt_set_scale, tune_rt_set_key, tune_rt_read_key, tune_rt_set_group_key, Transpose und Refresh nur soweit unterstützt. Feedback für Tonart, Root, Scale, Erreichbarkeit, Sperre, laufende, fehlgeschlagene oder teilweise Änderung und unbekannte Werte. Variablen für Root/Scale samt Rohwert, Key, Rack, Slot, Identität, Busy, Status und Fehler. Presets für zwölf Töne, Major, Natural/Harmonic Minor, Chromatic, Halbton ±, Tonart und Status. R04 nachweisen.
- [ ] **T12** Bis zu 748 Kombinationen auf fachliche Gültigkeit prüfen, Chromatic und User Scale separat. Enharmonik, Wiederholung, mehrere Slots und Instanzen testen. Vorgeschlagene Lastziele: 1.000 Wechsel, 50 Reconnects, 100 manuelle Fokuswechsel, 100 Wechsel identischer Instanzen, 50 Snapshot-Wechsel, 2 h Dauerbetrieb. Zeit bis Versand, Wirkung und Bestätigung, Nachrichtenzahl und Gruppendrift erfassen, Median/p95/p99/Maximum berichten. Keine Fremdänderung, falsche Bestätigung, Wiederholung alter Aufträge, MIDI-Ausgabe aus Tune-ProLink, Lock-Verletzung oder Regression. Plattformen und beide R03-Stufen separat ausweisen.
- [ ] **T13** Hauptentwicklung erneut vergleichen, doppelte Implementierungen vermeiden, vollständige Tests, Paketbau und Upgrade-Test. Hilfe, Changelog, Versionsmatrix und Grenzen aktualisieren. Abschließendes Review vor Merge und Release. Keine automatische Veröffentlichung.

## Journal

| Datum | Bezug | Ergebnis | Nächster Schritt |
|---|---|---|---|
| 28.12.2026 | 6f239849 | Planreview R01–R05 eingearbeitet. Keine neuen Live- oder Testnachweise. | T00 Baseline |
| 28.12.2026 | c0bf382 | Revision 0.3: verbindliche Luna-Standardzuweisung, Sol-Eskalation und begrenzte Astra-Ausnahmen inklusive Modellmatrix T00–T13. Keine Änderung des Forschungs- oder Implementierungsstands. | T00 Baseline |
| 29.12.2026 | ccbfb762 | T00 erledigt. GitHub- und lokale Basis abgeglichen, Branchdifferenzen bewertet. Baseline: Jest 240/242, Smoke 118/118, Paketbau Exit 0. Reviewhinweis zu zwei Branchdiff-Metriken eingearbeitet. | T01/T02 Quellenabgleich |
| 29.12.2026 | e48f037e, f1da8b40, ccbfb762 | T01 erledigt. TuneSync- und Companion-Surface-Code mit lokaler Tune-Diagnose abgeglichen. Ranges und Host-IDs dokumentiert, ProLink-Root und Receive offen. Unabhängig geprüft. | T03 Root, Scale und Lock beobachten |
| 29.12.2026 | 01b228ea, 31521608, 35cb9fc6, ccbfb762 | T02 erledigt. DM7-Link, Kite und lokale Evidenzen im R01–R10-Katalog bewertet. Zehn portable Codec-Vektoren lokal bestätigt. Keine neuen Live-Nachweise. Unabhängiger AP1-Review ohne P0/P1. | T03 isolierte Live-Messreihe, danach T04/T05 nach Evidenz |

## AP1 · Forschungsbericht

### T00 · Ausgangsstand und Tests

Der lokale Arbeitsbaum war zu Beginn sauber. GitHub und der lokale Tune-Branch zeigten auf `ccbfb76206a4b94a7685a99cae7beb47581e17b2`. Der Diff seit `c0bf382` enthält ausschließlich Planrevision 0.3 mit der Modellmatrix. Kein geltendes `AGENTS.md` gefunden. Projektvorgaben in `.github/copilot-instructions.md`, `.github/git-commit-instructions.md` und Test-/Paketvorgaben in `package.json` geprüft. Der bestehende Plan und der Forschungsbericht bleiben gemäß Auftrag auf Deutsch. Der bereits gestartete Orchestrator lief mit Sol medium. T00-Inventar und Baseline liefen mit Luna low. T01, T02 und der unabhängige AP1-Review wurden Luna medium zugewiesen.

| Branch | GitHub-Stand | Ergebnis des Vergleichs |
|---|---|---|
| `main` | `6497309a` | Gemeinsame Basis aller drei Entwicklungszweige. Tune liegt drei Commits voraus: V6–V12-Funktionen und Tests in `6f23984`, danach zwei Plancommits. 32 geänderte Dateien. |
| `t3/309e7c30` | `35cb9fc6` | Zwei eigene Commits für A0-Automation und R09-Plugin-Control. 109 Dateien seit gemeinsamer Basis, 133 im direkten Baumdiff gegen Tune. Alternative Controller-/UI-Implementierung mit kollidierender Switch-Signatur. Lokaler Branch `main` zeigt ebenfalls auf `35cb9fc6`. |
| `v0.10.0-rack-snapshot` | `6a9894b7` | Drei eigene Commits für Rackzustand, Dashboard/Navigation und Snapshot-ID/-Position. 11 Dateien seit gemeinsamer Basis, 41 im direkten Baumdiff gegen Tune. Überschneidungen bei Rackbeobachtungen, UI und Feedbacks. |

GitHub listete 16 Branches, sämtlich als lokale Remote-Tracking-Refs vorhanden. Die übrigen zwölf sind historische Patch-, MIDI-, ProLink- oder CI-Zweige. Die Issues-Schnittstelle lieferte ausschließlich die Einträge der zwölf PRs. PR #12 ist offen (`t3/309e7c30 → main`), PRs #1–11 sind geschlossen. Für AP1 sind #7–8 (ProLink und Windows), #10–11 (Erweiterungen und Tap Tempo) sowie #12 (alternativer Controllerpfad) relevant. Kein Branchwechsel und keine Zusammenführung. [Branches](https://github.com/Arkelvo/Superrack-Router-Module/branches/all) · [Issues](https://github.com/Arkelvo/Superrack-Router-Module/issues?q=is%3Aissue) · [PRs](https://github.com/Arkelvo/Superrack-Router-Module/pulls?q=is%3Apr)

| Lokaler Test auf `ccbfb762`, Windows, Node 22.23.1 | Ergebnis |
|---|---|
| `npm.cmd test -- --runInBand` | Exit 1. Jest sammelt zusätzlich die für `node:test` geschriebenen Smoke-Dateien ein. |
| `npm.cmd test -- --testPathPattern=__tests__` | Exit 1. 32/33 Suiten und 240/242 Tests bestanden. `prolink-tune-diagnostics.test.js:97` erwartet einen leeren String und erhält `undefined`. Zeile 119 erwartet eine Mock- oder Spy-Funktion. Die Testdatei stammt aus `6f23984`. |
| `$smoke = Get-ChildItem tools -Filter '*.test.js' \| ForEach-Object FullName`, dann `node --test $smoke` | Exit 0. 118/118 bestanden. Test-Doubles und lokale Frame-Fixtures, keine Live-Hostmessung. |
| `npm.cmd run package` | Exit 0. Companion-Paket `waves-superrack-router-0.8.2.tgz` gebaut. PowerShell meldete Ausführungsrichtlinien-Warnungen. |

Die Fehler gehören zur unveränderten Baseline. G00 verlangt ihre reproduzierbare Erfassung. Vor Implementierungsregressionen ist eine getrennte Bewertung der Testkonfiguration und der beiden Assertions erforderlich. Für AP1 wurde kein CI-Lauf angestoßen.

Der unabhängige AP1-Review prüfte Baseline, R01–R05, Rollen und Grenzen der Schnittstellen, den R09-Signaturwiderspruch und die AP2-Reproduzierbarkeit. Er meldete keine P0-/P1-Befunde. Der P2-Befund zur Vergleichsbasis ist durch Angabe beider Branchdiff-Metriken eingearbeitet. Die Reconnect-Verlustgrenze ist im Messablauf ausdrücklich dokumentiert.

### T01 · Tune-Parameter nach Schnittstelle

| Eigenschaft | TuneSync / WMSD-Host | Bestehendes Projekt / ProLink | Bewertung |
|---|---|---|---|
| Root | Parameterindex 40, ganzzahlige Codes 0–16 im double-Feld plus Text. F♯ = 8, G♭ = 9 im WMSD-Modell. | `lib/prolink-tune-root-model.js` überliefert Automation-ID 82 aus Tune 17.1.42.50 mit gleicher Reihenfolge. Ursprüngliches Analyseartefakt fehlt. | E2 für Übereinstimmung der 17 Schreibweisen und ihrer Reihenfolge in den verfügbaren Tabellen; E1 für dokumentierten WMSD-Index, historischer Hinweis für ID 82; E0 für ProLink-Root-Adresse und Rohwertabbildung. |
| Scale | Parameterindex 39, ganzzahlig 0–10 im double-Feld plus Text. Natural Minor = 3. 11 Optionen im TuneSync-Code. | V7/V11 enthalten 44 UI-Optionen, Natural Minor als 3. V7 nennt historische Rohwertstichproben 0–9 und 43. Weitere Name/Rohwert-Paare beruhen auf der UI-Reihenfolge. | E1 statische Modelle mit Überlappung. 11 ist die Grenze von TuneSync, kein Nachweis einer Hostgrenze. Stichproben ohne Primärdaten als historisch vermerkt. |
| Instanz | Tracktyp, Track, Insert, Plugin-Sektion 4. Kanal −1 für Slot-Metadaten, Control-ID 0 Name und 1 Code. Parameterkanal und Control-ID 11 für Wert/Text. `LVLM` dokumentierter Mono-Code, `LVLS` im Code akzeptierte Stereo-Hypothese. | Controller-/Pluginlabels in generischen Properties. Kein belegter Rack-/Slot-/Instanzschlüssel in deren Form. | E1 für WMSD-Adressmodell. E0 für Stereo-Code und ProLink-Instanzbindung. |
| Send to All | Host-Index 41 laut TuneSync-Dokumentation. TuneSync verwendet gezielte Einzelwrites und löst Send to All nicht aus. | Keine verifizierte Semantik, Reichweite oder Abbildung für ProLink. | E1 Dokumentationsbefund zur Host-API. E0 für ProLink. |
| Receive / Lock | Index 42, double mit 1 = Rcv, 0 = Lock plus passendem Text. `discover` kennzeichnet unpassendes Layout; `apply` überspringt dieses und Lock. | Kein verifizierter, aktueller und zielgebundener Lock-Leseweg. | E1 für API und Schutzpfad. R05 bleibt für ProLink offen. |

Die Quellenbasis `e48f037ec3774ca39f59ddf827033beb01968dac` ist weiterhin der GitHub-HEAD von TuneSync. TuneSync beschreibt die Parameter zuerst für LV1 16.5.189.293 und nennt später Windows-Tests mit LV1 17.3.135.220, SuperRack Performer und SoundGrid 15.15.12.13 sowie SoundGrid Studio 14.9.0.566. Performer und SoundGrid sind damit auch als WMSD-Hostkontext relevant. Windows Studio hat trotz derselben ABI-Versionsangabe ein gesondertes Nachrichtenlayout. Die Mac-Ergebnisse beziehen sich auf LV1 17.3.108 unter macOS 12.7.6. Diese Fremdberichte liefern keine ProLink-Messdaten und belegen keine Stereo-Qualifikation. [TuneSync Testmatrix](https://github.com/flaviusemil/tunesync/blob/e48f037e/README.md#L253-L288) · [Host- und Versionsunterschiede](https://github.com/flaviusemil/tunesync/blob/e48f037e/docs/DESIGN.md#L683-L718)

Der TuneSync-Code liest und validiert je Slot Layout, Root, Scale und Receive anhand von Wert und Text. Er sendet Touch, Control und Release über Host-Callbacks, fragt die Änderung während eines begrenzten lokalen Wartefensters von 400 ms ab und prüft danach die geänderten Parameter. Das Zeitfenster gehört zur Host-API. Die Prüfungen zeigen, welche Semantik bei einem ProLink-Gegenstück benötigt würde. Die Codes, APIs und Ergebnisse bleiben getrennt. [Tune-Modell](https://github.com/flaviusemil/tunesync/blob/e48f037e/crates/tunesync/src/tune.rs#L1-L53) · [Mono/Stereo](https://github.com/flaviusemil/tunesync/blob/e48f037e/crates/tunesync/src/tune.rs#L115-L119) · [Send to All](https://github.com/flaviusemil/tunesync/blob/e48f037e/docs/DESIGN.md#L75-L96) · [Instanzscan](https://github.com/flaviusemil/tunesync/blob/e48f037e/crates/tunesync/src/apply.rs#L114-L203) · [Schreibprüfung](https://github.com/flaviusemil/tunesync/blob/e48f037e/crates/tunesync/src/apply.rs#L286-L345) · [Host-Callbacks](https://github.com/flaviusemil/tunesync/blob/e48f037e/crates/control/src/mixer.rs#L22-L74)

Companion Surface am Stand `f1da8b406893ab9736de8df11091418c2752e0d6` ergänzt E1 zur LV1-WMSD-Struktur. `getx/setx` führen ein Adresstupel mit Tracktyp, Track, Gruppe, Sektionsart, Sektionsindex und Control-ID. Der `val`-Reply führt Adresse, Status, Wert und Text, und `props` liest Control-Metadaten. Das sind Felder dieser Bridge über Host-Callbacks. [Adressierung](https://github.com/miglourenco/companion-surface-updates/blob/f1da8b406893ab9736de8df11091418c2752e0d6/companion_surface.c#L2604-L2609) · [Control-Metadaten](https://github.com/miglourenco/companion-surface-updates/blob/f1da8b406893ab9736de8df11091418c2752e0d6/companion_surface.c#L3098-L3123)

### T02 · Lokale Quellen, Evidenz und Protokollkatalog

- `docs/PROLINK_{OBSERVATIONS,REQUESTS,CONTROLLER_STATE,CONTROLLER_WRITE,DEBUGGING}.md` enthalten historische Beobachtungen und statische Zusammenfassungen. Die dokumentierte relative Wirkung bei Speed und Note Transition sowie die ausbleibende Wirkung bei Scale Type und CLA-76 Analog trotz positivem ResultCommand sind erneut zu messen. Für Performer 15.15.12.13 dokumentiert der historische Bericht `SwitchControllerValue` mit OSC-Bool, `true` als Schritt für den gewählten Controller und `false` ohne Wirkung im untersuchten Zweig. Das originale REA-Material, SuperRack-/RemoteConsoleOSC-/MixerCore-/SurfaceDriver-/MyRemote-Extrakte, Datenbanken und Rohmitschnitte waren im Arbeitsbaum und im geprüften Dokumenten-/Evidenzbestand nicht verfügbar.
- Der lokale, ignorierte Ordner `knowledge-graph/mixing-station` enthält eine portable Zusammenfassung für Mixing Station 3.2.0, einen Graphen und zwei erhaltene isolierte Probe-Ausgaben. `original-codec-vectors.txt` deckt Rack- und Snapshot-Nachrichten ab. Ein Node-Vergleich mit dem lokalen `encodeOsc` ergab 10/10 bytegleiche Vektoren für `ShowRackByID`, `RecallSnapshot` und `HighlightSnapshot`. `original-state-probe.txt` dokumentiert lokale Zustandsfelder. Der gespeicherte Validator-Hash weicht von der lokalen Graph-JSON ab. Python und der Launcher waren in dieser Umgebung nicht ausführbar. Der Bytevergleich bestätigt nur die abgelegten Encoder-Fixtures. Peer-, DSP- und Tune-Instanzverhalten bleiben offen.
- V6/V7 modellieren lesende Tune-Erfassung und die vorhandene Scale-Schrittschaltung. V8 zeichnet Fokuswechsel auf. V9 enthält das statische Root-Modell. V10 sammelt einzelne fokussierte Switch-Beobachtungen. V11 verallgemeinert die Schrittschaltung auf feste Profile, V12 ergänzt Vorschau und modulinterne Schreibsperre. `main.js` dispatcht dekodierte Frames an Observations und Tune-Diagnose. `actions.js`, `feedbacks.js`, `variables.js` und `presets.js` stellen Diagnose und bestehende Controls bereit. Die Smoke-Fixtures prüfen diese Verdrahtung sowie den Regelkreis unter simulierten Änderungen.
- Der Branch `35cb9fc6` enthält `automation/evidence/EV-R09-01-LIVE-CAPTURES.json` mit `,ii`-Bytes, Verweis auf Unit-Testvektoren und ausstehendem Hash. Ein separater verifizierbarer Mitschnitt ist dort nicht referenziert. `automation/evidence/R09-06-LIVE-RESULTS.json` steht auf `NOT_PERFORMED`. Die Integer-Variante ist ein statischer Branchbefund mit widersprüchlicher Provenienz zur Bool-Variante auf Tune. Keine Signatur daraus übernehmen. [R09-Vektoren](https://github.com/Arkelvo/Superrack-Router-Module/blob/35cb9fc6/automation/evidence/EV-R09-01-LIVE-CAPTURES.json) · [R09-Livestatus](https://github.com/Arkelvo/Superrack-Router-Module/blob/35cb9fc6/automation/evidence/R09-06-LIVE-RESULTS.json)

Die R01–R10 dieses Katalogs nummerieren Forschungsfelder. Die verbindlichen Review-Auflagen R01–R05 stehen separat im Plan.

| Feld | Lokaler Befund | Einstufung für Tune auf Performer |
|---|---|---|
| R01 Pluginbefehle | `ShowRackByID` mit UI-Nr. minus eins. `NavigateRack`, `NavigatePlugin` und `ShowPlugin` im Codec und in Actions. | Rack-Navigation historisch beobachtet. Plugin-Navigation implementiert, konkrete Slotbindung und Parameterfokus offen. |
| R02 Controllerbefehle | Subscription per `RequestControllerInfoUpdates(bool)`, relative Schritte per `ChangeControllerValue(int32)`, V7/V11 per `SwitchControllerValue(bool)`. | Fokusgebunden. Historische Wirkung je Profil, neue Primärevidenz ausstehend. Absolutes, adressiertes Lesen/Schreiben unbelegt. |
| R03 Instanzidentität | Rack-Metadaten und Kommando-ID; generische Notifications ohne nachgewiesenen Rack-, Slot- oder Instanzschlüssel. | Rackname und Label reichen nicht für die Bindung an einen Insert. |
| R04 Metadaten | Properties mit 13 Feldern; Value enthält Anzeigetext und rohen Zahlenwert. Feld 2 bei diskreten Profilen ein Zählkandidat. | E1 Parser-Schema. Feld 2 und Root-Hostindex liefern keine ProLink-Parameteradresse. |
| R05 Parameterauswahl | Aktuelle UI-Auswahl kann über Notifications beobachtet werden. `ShowPlugin` hat gemäß Codec kein Slot- oder Parameterargument. | Automatische, deterministische Auswahl von Root und Scale unbelegt. |
| R06 Ownership | `NotifyTouchAndTurnControlOwnership` wird erfasst, die lokale Schreibsperre koordiniert eigene Aktionen. | Besitzmeldung und lokale Serialisierung belegen keine exklusive Kontrolle über Host, Bediener und andere Clients. |
| R07 Antwortzuordnung | `ResultCommand` und bekannte `Give*`-Antworten haben Request-IDs. Generische Controller-Notifications haben keine Zuordnung zum Write. | Bestätigung einer Antwort möglich. Erfolgreicher Versand, ResultCommand und zeitnahes Value-Event sind kein kausaler Tune-Readback. |
| R08 ProLink-Varianten | IPv6-Discovery und Wave/TCP/OSC im Service. Tune-Boolprofil und R09-Integerprofil unterscheiden sich. | Transport separat von Clienttyp und Controller-Kommandos bewerten. Hostversionen separat prüfen. |
| R09 UI-Abhängigkeit | V7/V11 erwarten manuell gewählten Controller. Navigations-ACK und angezeigter Controller können unterschiedlichen Kontexten angehören. | Fokusunabhängigkeit und Verhalten bei geschlossenem Fenster unbelegt. |
| R10 Konkurrenz | Gleiche Properties erneuern `lastSeenAtMs`, erhöhen `contextVersion` nicht. Eigene Navigation wird während V7/V11 blockiert. | R01/R02 bleiben offen bei identischen Instanzen, externem Fokuswechsel, verspäteten Events und Reconnect. |

**DM7-Link:** Bezugscommit `01b228ea0c8b02249d17951a32ff1bf05bfccc9c` ist weiterhin GitHub-HEAD. Der LAWO-Endpunkt verwendet direkt konfiguriertes TCP und einen Peer-initiierten Init/HandshakeAck-Ablauf. Der Code serialisiert Befehle und ordnet Resultate über eine ID zu. `show_plugin` sendet `ShowRackByID` und relative `NavigatePlugin`-Schritte, ausgehend von einem im Quellkommentar beschriebenen Reset auf das erste Plugin. Der Rückkanal bestätigt damit weder eine absolute Slotidentität noch die Auswahl von Root/Scale. Die Referenz berichtet `ShowRackByID` für Performer 15.15.12.13. [Transport und Befehle](https://github.com/jepawi/DM7-Link/blob/01b228ea/engine/rackbridge/prolink.py#L1-L42) · [Rack und Navigation](https://github.com/jepawi/DM7-Link/blob/01b228ea/engine/rackbridge/prolink.py#L278-L288) · [Plugin-Schritte](https://github.com/jepawi/DM7-Link/blob/01b228ea/engine/rackbridge/prolink.py#L381-L395)

DM7-Link sendet `OwnTouchAndTurnControl` und `RequestControllerInfoUpdates(true)` einmal pro Link, verarbeitet eine Owner-Zahl und akzeptiert bei Properties optional ein vorangestelltes Integer-Feld. Seine generische Werteauswertung entnimmt Text und double, ohne dieses Feld an eine Write-Operation zu binden. Der Faderregler wertet zeitbasierte Rückmeldungen aus (60 ms bei Rückmeldung, 250 ms ohne Rückmeldung) und kann danach eine weitere Korrektur berechnen. Identischer Name und Range lösen dort keinen Kontextreset aus. Dieses Verhalten liefert E1 und sinnvolle Negativfälle für AP2/AP3. Es erfüllt die Projektauflagen für Zielbindung und unklaren Write-Ausgang nicht. [Ownership-Setup](https://github.com/jepawi/DM7-Link/blob/01b228ea/engine/rackbridge/prolink.py#L435-L470) · [Notifications](https://github.com/jepawi/DM7-Link/blob/01b228ea/engine/rackbridge/prolink.py#L828-L845) · [Fader-Zeitverhalten](https://github.com/jepawi/DM7-Link/blob/01b228ea/engine/rackbridge/tnt.py#L43-L58) · [Kontext und Daten](https://github.com/jepawi/DM7-Link/blob/01b228ea/engine/rackbridge/tnt.py#L143-L187) · [Weitere Korrekturen](https://github.com/jepawi/DM7-Link/blob/01b228ea/engine/rackbridge/tnt.py#L215-L243)

**Kite:** Bezugscommit `3152160853a8e282c792dc801bd95c8e362776dc` ist weiterhin GitHub-HEAD. Kite und der lokale generische ProLink-Service verwenden IPv6-Multicast `ff12::7776:40123`, eine Konsole als TCP-Listener, Hello vom Controller zuerst und Wave Typ 5 für OSC. Kite verwendet standardmäßig TCP 57999 und Hello alle 400 ms, lokal sind es dynamischer Port und 250 ms. Die GitHub-Quelle beschreibt Tests mit Performer 15.15.12.13. Kite behandelt `ShowRackByID` als Rackindex, `ShowRack` als Inputindex, liefert relatives `NavigatePlugin` und verwaltet Rackinventar. Die Codepfade liefern keine Plugin-Instanz-/Parameter-ID. `NotifySingleRackConfigChanged` wird ausdrücklich mit einem vermuteten Shape geparst. Kite verbindet Antworten lokal über die Transaktions-ID. Der Test `tests/test_protocol_session.py` ist ein lokaler Sessiontest und keine neue Hostmessung. [Kite-Discovery und Verbindung](https://github.com/ntncardoso/kite/blob/31521608/kite/prolink.py#L191-L348) · [Kite-Rackmeldungen und ACK](https://github.com/ntncardoso/kite/blob/31521608/kite/prolink.py#L398-L504) · [Kite-Test](https://github.com/ntncardoso/kite/blob/31521608/tests/test_protocol_session.py)

### Entscheidung nach AP1

Die unabhängigen Implementierungen stützen Rackindex-Navigation und fokusgebundene Steuerung (E2 im jeweiligen gemeinsamen Umfang). Neu belegt sind die WMSD-Adressstruktur auch als relevante Vergleichsquelle für Performer, der konkrete DM7-Link-Ablauf für Schrittfolge und Ownership-Beobachtung sowie der gegenläufige Hello-Ablauf der LAWO-Variante. Die beiden Skalenlisten widerlegen eine Gleichsetzung der 11 TuneSync-Optionen mit dem 44er-Profil. Der CLA-2A-Wert im DM7-Link-Quellkommentar liefert ein Gegenbeispiel zur Gleichsetzung eines Controller-Rohwerts mit dem Zahlenwert des Labels. Kein bereitliegender Quellcode liefert einen adressierten Tune-Write über ProLink. [DM7-Link-Readback-Beispiel](https://github.com/jepawi/DM7-Link/blob/01b228ea/engine/rackbridge/tnt.py#L1-L18)

- **A:** Direkter Zielpfad bleibt vorrangig. Offen sind ein belegter ProLink-Befehl, stabiler Rack-/Slot-/Plugin-Schlüssel, Root-/Scale-/Receive-Adressierung und korrelierter Readback. Erst einen belegten Getter und seine Zielbindung prüfen. Die statischen IDs liefern Prüfwerte für die Semantik.
- **B:** Rack-Neuauswahl plus relative Plugin-Navigation ist ein prüfbarer Ansatz für AP3. Offen sind beobachtbare Slotidentität, automatische Auswahl beider Parameter, Schutz bei Wechsel zwischen identischen Instanzen und ein kausaler Readback. Dazu kommen Root-Schreibsemantik, Lock und Audioauswirkung des Scale-Zyklus.
- **Empfehlung:** T03 lesend durchführen und dieselbe dokumentierte Testsession für die späteren Gates verwenden. A zuerst bewerten, B nur bei offenem oder unvollständigem A weiter qualifizieren. Bleiben Zielbindung, aktuelles Receive oder korrelierter Readback offen, bleibt T06 der Entscheidungspunkt über die weitere Forschung und eine mögliche Freigabe.

### AP2 · Vorbereitete Messdurchführung für T03

1. Isolierte Performer-Testsession gemäß T03 oben vorbereiten. Companion-/Modul-Commit, Host- und Plugin-Build pro Mono/Stereo, Betriebssystem, Transport und Zeitzone erfassen. Rack 3 enthält zwei gleich konfigurierte Tunes. Zusätzlich Werte über zwei Racks angleichen, damit ein stummer Wechsel auch rackübergreifend geprüft werden kann. Nur manuelle Hostbedienung und die vorhandenen lesenden Diagnosen verwenden.
2. Pro Messabschnitt `tune_trace_start` mit `root`, `scale` oder `other` aufrufen, bei verwertbaren Samples `tune_capture_focus` ausführen und nach `tune_trace_stop` `tune_debug_export_json` sichern. Für Speed, Send to All und Receive den Capture-Modus `raw` wählen. Capture verlangt einen gepaarten Wert aus den letzten 15 Sekunden. Wiederholte identische Werte erneuern dieses Diagnosealter nicht. Die Tune-RX-Trace hält 48 veränderte Ereignisse und unterdrückt Wiederholungen pro Pfad. Der Fokus-Audit hält 80 Ereignisse und 24 Markierungen. `prolink_focus_audit_start/mark/stop` und `prolink_focus_audit_json` für Kontextgrenzen nutzen. Überläufe prüfen, Teilabschnitt bei Bedarf verkürzen.
3. Pro manueller Aktion Istziel aus Rack, Slot und sichtbarem Plugin protokollieren. Properties und Value in Reihenfolge, Label, Rohwert, Alter, lokalen Kontextzähler, Ownership-Meldung und sichtbaren Hostwert gegenüberstellen. Fehlende oder gekürzte Felder als solche markieren. Duplikatunterdrückung im Export kann einen scheinbar stummen Wechsel erzeugen. Falls diese Unterscheidung entscheidend ist, im isolierten Aufbau einen vollständigen zeitgestempelten Mitschnitt des relevanten ProLink-Stroms heranziehen. Die vorhandenen Rack- und Snapshot-Getter sind optional lesende Kontrollen für Request-ID und Sessiongrenzen. Ihre Antworten liefern keine Plugin-Zuordnung.
4. T03-01–10 in kurzen Abschnitten durchführen. Je Root-Schreibweise sichtbares UI-Label und beobachteten Rohwert erfassen. Änderungen zwischen Major/Natural Minor und Chromatic/User Scale einschließlich Nebenwirkungen auf Root und Zustand von Receive/Lock erfassen. Send to All ausschließlich in der isolierten Testsession manuell mit beobachtbaren Kontrollinstanzen charakterisieren. Fehlendes Plugin-Feld im Export als unbekannt verbuchen.
5. T03-11–17 als Negativkontrollen durchführen. Gleiche Werte bei Instanz- und Rackwechsel, Fremdslot, Mono/Stereo und geschlossenes Fenster prüfen. Beim Reconnect den unterbrochenen Fokus-Audit sichern und eine neue Tune-Trace pro Verbindung starten. Die Tune-Trace wird beim Reset verworfen. Ein Trace ohne eindeutiges Instanzmerkmal belegt nur den beobachteten Fokusdatenstrom.
6. G03 pro Messreihe mit Build, Rohdatenreferenz, visueller Kontrolle und Grenzen bewerten. Sobald T04/T05 einen belegten Schreibpfad haben, dieselbe isolierte Session für Zielkontrollen und R03-Audio nutzen. 1 und bis zu 43 Scale-Schritte sowie getrennte Root-/Scale-Writes testen. Umschaltdauer und hörbare Zwischenstufen mit identischem Testsignal in Gesangspause und bei anliegendem Gesang separat erfassen. Aktive Testpfade gehören zu AP3.
7. Für R04 bei der späteren Implementierung eine persistierte Konfiguration mit `tune_set_root` und `tune_set_key` einspielen und auslösen. Beide IDs rufen heute den blockierten Diagnosepfad auf. Die Negativprüfung muss auch bei verbundenem Ziel und gültigen Eingaben keinen Write beobachten.
