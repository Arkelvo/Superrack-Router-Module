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
| AP1 | T00–02 Bestandsaufnahme und Forschung | offen, Start T00 | Forschungsreview |
| AP2 | T03 lesende Charakterisierung | offen | Live-Evidenz |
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

- [ ] **T00 / G00** Remote-HEAD, Arbeitsbaum und jeweils geltende Projektvorgaben prüfen. Alle Branches, Issues und PRs inventarisieren. Insbesondere main (Bezug 6497309a), t3/309e7c30 (35cb9fc6), v0.10.0-rack-snapshot (6a9894b7) mit dem Tune-Branch vergleichen. Keine automatische Zusammenführung. Vorhandene Tests und Paketbau gemäß Repo ermitteln, unveränderte Baseline ausführen, bekannte Fehler und fehlende Forschungsartefakte dokumentieren. Gate benötigt reproduzierbaren Ausgangsstand und bewertete Branchdifferenzen.
- [ ] **T01 / G01** Interne Forschung und externe Quellen abgleichen. Pro Eigenschaft Quelle, Version, Schnittstelle, ID, Datentyp, Wertebereich, Lese-/Schreibnachweis, Identitätsmerkmale und Widersprüche erfassen. E0 Hypothese, E1 statisch, E2 unabhängig gestützt, E3 beobachtet, E4 wiederholt gelesen und geschrieben, E5 live qualifiziert. Getrennt nach Schnittstelle, Host, Plugin-Version und Plattform bewerten.
- [ ] **T02 / G02** Vorhandene SuperRack-, RemoteConsoleOSC-, MixerCore-, SurfaceDriver-, MyRemote-, Tune-, Touch-&-Turn- und V6–V11-Artefakte einschließlich Graphen und Datenbanken inventarisieren und auswerten. Katalog R01–R10 für Pluginbefehle, Controllerbefehle, Instanzidentität, Metadaten, Parameterauswahl, Ownership, Antwortzuordnung, ProLink-Varianten, UI-Abhängigkeit und Konkurrenz erstellen. Je Funktion bestätigt / implementiert aber unbestätigt / nur intern / fokusgebunden / unbelegt / versionsspezifisch ausgeschlossen unterscheiden. Fehlende Quellen ausdrücklich ausweisen. Keine aktiven Schreibversuche in AP1.

### Forschungsquellen und Startbefunde

- [TuneSync e48f037e](https://github.com/flaviusemil/tunesync/tree/e48f037e) – docs/DESIGN.md, crates/tunesync/src/{tune,apply}.rs, crates/control/src/mixer.rs und lv1-surface. WMSD als Vergleich. Eigene statische Root Automation ID 82 (Tune 17.1.42.50), Host-Index 40 durch TuneSync gestützt, Scale 39, Send to All 41 dokumentiert, Receive 42. Keine ProLink-Adressen. 17 Schreibweisen für 12 Tonklassen, TuneSync 11 gegenüber V11 44 Skalenoptionen. Versions- und Schnittstellenunterschiede klären. LVLM Mono, LVLS Stereo unbestätigt.
- [DM7-Link 01b228ea](https://github.com/jepawi/DM7-Link/tree/01b228ea/engine/rackbridge) – prolink.py und tnt.py für LAWO, Ownership, verspätete Rückmeldungen und Regelung. [Kite 31521608](https://github.com/ntncardoso/kite/blob/31521608/kite/prolink.py) – IPv6-Discovery und Navigation separat vergleichen. [Companion Surface](https://github.com/miglourenco/companion-surface-updates) nur ergänzend. Quellen als Wissen auswerten, keine ungeprüfte Codeübernahme.
- Intern lib/prolink-tune-{root-model,scale-control,diagnostics}.js, prolink-focus-audit.js, prolink-controller-state.js, prolink-controller-capabilities.js, prolink-discrete-control.js, actions.js und zugehörige Tests prüfen. V11 kann fokussierten Scale Type zyklisch setzen. Root und Key sind gesperrt.

- [ ] **T03 / G03** Isolierte Testsession. Rack 1 Slot 1 Tune Mono, Rack 2 Fremdplugin vor Tune, Rack 3 zwei gleiche Tunes, Rack 4 Stereo, Rack 5 CLA-76. Nur manuelle Bedienung durch Tester und lesende ProLink-Diagnose. Host-/Plugin-Builds, Transport, Betriebssystem und exakte Schritte protokollieren. tune_trace_start/stop, tune_capture_focus und prolink_focus_audit_start/mark/stop nutzen. Getrennte Aufzeichnungen wegen 80 Ereignissen und 24 Markierungen. Überlauf ausschließen.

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
