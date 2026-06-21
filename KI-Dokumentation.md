## Konzept für KI-Dokumentation
### 0 Leitidee

Eine **explorative, sozio-technische Pilot-/Machbarkeits-Feldstudie**, die an einem realen hybriden Großevent drei **Deployment-Systeme** (Cloud-Referenz vs. zwei lokale Konfigurationen) zur **Echtzeit-Dokumentation** vergleicht — bewertet entlang des **TIDE-Frameworks** (Zeitnähe, Inhaltsqualität, Deployment-Effizienz, Experience) und ergänzt um die für Unkonferenzen spezifische Frage, **was KI-Dokumentation mit der partizipativen Selbstdokumentations-Kultur macht.**

Der Anspruch ist bewusst kalibriert: **kein hypothesentestendes Laborexperiment**, sondern eine Feldstudie, deren Wert gerade darin liegt, dass Zeitdruck, Audioqualität, hybride Beteiligung, Datenschutz, Modellwahl und menschliche Nacharbeit *gleichzeitig sichtbar* werden. Kernaussage des späteren Artikels (statt „KI automatisiert Eventdoku"):

> **Unter welchen sozio-technischen Bedingungen kann KI Eventdokumentation in hybriden Unkonferenzen schnell, vertrauenswürdig und nützlich unterstützen — und was bedeutet das für ein Format, dessen Dokumentation traditionell die Teilnehmenden selbst tragen?**

### 1 Konzeptioneller Rahmen / Theorien

Ein **mehrschichtiger Rahmen** — eine übergreifende Linse plus drei Mess-Perspektiven plus eine Querschnittsdimension. Das verbindet die Theorieangebote aller drei Entwürfe sinnvoll, statt sie nebeneinanderzustellen.

**Übergreifende Linse — Socio-Technical Systems (STS).**
Die erzeugte Dokumentation ist nicht „die Leistung eines Modells", sondern das Ergebnis eines Systems aus Veranstaltungsformat, Rollen (Session-Owner, Hybrid Buddies), Raum-/Audiotechnik, Transkriptions- und Inferenz-Pipeline, Prompts und menschlicher Nacharbeit. STS (Trist/Bamforth; Mumford) begründet, warum ihr **Systeme** vergleicht und Kontextvariablen (Audioqualität, Sessiontyp, Online-Anteil) miterhebt. → trägt direkt den „Modell × Hardware"-Confound.

**Mess-Perspektive 1 — Dokumentationsqualität: TIDE.**
Übernahme des TIDE-Frameworks (aus dem SciSpace-Entwurf) als Bewertungsgerüst, weil es **Zeitnähe** als gleichberechtigte Qualitätsdimension einführt — das genuine Novum eures Settings:
- **T**imeliness — Latenz, Bereitstellungszeitpunkt, wahrgenommene Aktualität
- **I**nformational Quality — Vollständigkeit, Faktentreue, Relevanz, Kohärenz (operationalisiert über die PDQI-9-nahe Rubrik + referenzfreie Auto-Eval)
- **D**eployment Efficiency — Kosten, Ressourcen/Energie, Ausfallsicherheit, Skalierbarkeit
- **E**xperience — Nützlichkeit, Vertrauen, Zufriedenheit, Akzeptanz
TIDE ist im Artikel klar als **eigener Beitrag** zu deklarieren (nicht als etablierte Literatur).

**Mess-Perspektive 2 — Akzeptanz: UTAUT2 + Trust.**
Für die Nutzersicht ein **schlanker, modular gekürzter UTAUT2-Kern** (Venkatesh et al.) — Leistungserwartung, Aufwand, Nutzungsabsicht, ergänzt um **Vertrauen** und **Datenschutzpräferenz** als eigene Konstrukte (zentral bei KI-Doku). TAM ist darin enthalten; SERVQUAL-Gedanken (v. a. *Responsiveness* = Zeitnähe) fließen über die TIDE-Dimension E mit ein, ohne ein zweites volles Instrument zu erfordern.

**Mess-Perspektive 3 — Partizipationskultur (Alleinstellung).**
Theoretischer Anschluss an Barcamp/Open-Space-Forschung (Selbstdokumentation als konstitutives Ritual; Participedia/Competendo) und an CSCW-Arbeiten zu Doku als „articulation work" (Asthana et al. 2025). Frage: Entlastet KI die Teilhabe und macht sie für Online-/abwesende TN zugänglicher — oder verdrängt sie ein gemeinschaftsstiftendes Ritual? → der CSCW-/Community-Beitrag, der die Studie von einem reinen Tool-Test abhebt.

**Querschnittsdimension — Hybridität (Präsenz vs. Online).**
Informiert durch **Media Richness** (Daft/Lengel) und **Social Presence** (Short et al.): Präsenz- und Online-TN erleben Sichtbarkeit, Audio und Beteiligung systematisch verschieden. Daher in **allen** Auswertungen als getrennte Strata geführt; die Hybrid-Buddies liefern die Kontextdaten je Session.

> **Kurzform für den Artikel:** STS als Dach → TIDE (Qualität) + UTAUT2/Trust (Akzeptanz) + Partizipationskultur (CSCW-Beitrag), mit Präsenz/Online als durchgängiger Stratum.

### 2 Forschungsfragen (zusammengeführt, an TIDE + Partizipation ausgerichtet)

**FF1 — Machbarkeit/Zeitnähe (T).** Gelingt es, die Dokumentation aller drei Systeme bis zum Veranstaltungsende bereitzustellen? Wie verteilen sich Latenz, Durchsatz und Fehlerklassen je System?

**FF2 — Qualität & Vergleich (I).** Wie unterscheiden sich Cloud-Referenz und die beiden lokalen Konfigurationen in Faktentreue, Vollständigkeit, Struktur, Prägnanz und Relevanz — gemessen durch menschliche Bewertung *und* referenzfreie Auto-Eval?

**FF3 — Deployment-Trade-offs (D).** Welche Abwägungen (Qualität ↔ Latenz ↔ Kosten ↔ Energie ↔ Datenschutz ↔ Ausfallsicherheit) ergeben sich zwischen Cloud und lokal?

**FF4 — Akzeptanz & Präferenz (E).** Wie bewerten Teilnehmende, Session-Owner und Orga Nützlichkeit, Vertrauen und Nutzungsabsicht? Verschiebt sich die Präferenz, wenn Datenschutz/Lokalität transparent gemacht werden? (blind → entblindet)

**FF5 — Hybridität.** Unterscheiden sich Wahrnehmung und Nutzen der KI-Doku zwischen Präsenz- und Online-TN? Welche technisch-sozialen Sessionbedingungen (Audio, Online-Anteil, Hybrid-Buddy anwesend) beeinflussen die Doku-Qualität?

**FF6 — Partizipationskultur.** Verändert die KI-Dokumentation, wie Teilnehmende die Unkonferenz und ihre eigene Beteiligung an der Dokumentation erleben?

> Für eine erste Publikation Schwerpunkt wählen: **Systems/IS-Paper** (FF1–FF3 + TIDE-Framework, Venues ECIS/WI/i-KNOW/HICSS) oder **CSCW-Paper** (FF4–FF6 + Partizipation, Venues CSCW/MuC/C&T). Ein Datensatz, zwei mögliche Artikel.

### 3 Was bereits steht — und entlastet

Eure Vorarbeit nimmt die größten Blocker weg:
- **Einwilligung zur Datenerfassung + KI-Auswertung** liegt vor → operativ entscheidend (kein Erhebungsstopp).
- **DSGVO-Voraussetzungen** geschaffen → der heikelste Punkt (Cloud-Übertragung außerhalb EU) ist abgedeckt; der **lokale Pfad** bleibt als datensouveräne Alternative ein *inhaltliches Argument* der Studie, nicht nur Compliance.
- **Creative-Commons-Lizenzierung** (CC BY) → Open-Science-Bereitstellung von Instrumenten, Daten und Prompts ist ohne Zusatzklärung möglich und erhöht Zitierbarkeit/Glaubwürdigkeit.
- **Erprobtes Evaluationsmodell aus loscon22** (Feedback-/Hybrid-Experience-Formular, Abschlussrunde, Orga-Retro) → wiederverwendbar und vergleichbar.

**Offen und nicht nachholbar:** ein **Ethikvotum** (falls eine Hochschule beteiligt ist) lässt sich in 2 Tagen nicht mehr einholen — im Artikel offen als Limitation benennen; die vorhandene informierte Einwilligung trägt die Erhebung dennoch.

### 4 Der entscheidende Hebel: Live-Erhebung bei Einlass/Eröffnung

Du hast genannt, dass ihr **mündlich am Anfang** (vor Ort und online) informieren und sogar **abfragen** könnt. Das ist der Schlüssel, um trotz fehlender Vorlaufzeit eine **Pre-Messung** zu retten — sie muss nur ultrakurz und live-tauglich sein.

**Pre-Messung als Live-Mikro-Umfrage im Eröffnungsplenum** (≈ 2 Minuten):
- **Vor Ort:** Handzeichen/„Steht-auf-wenn"-Abfrage *oder* — besser auswertbar — ein QR-Code auf der Eröffnungsfolie zu einem 4–5-Item-Live-Poll (Mentimeter/ein Etherpad-Formular/Discord-Poll).
- **Online:** derselbe Link im Teams-/Discord-Chat, zeitgleich.
- Inhalt: Teilnahmeform, KI-Vorerfahrung, Cloud-vs-lokal-Grundhaltung, Datenschutzbedenken, Erwartung an die KI-Doku (Items siehe B.6.1).

**Symmetrisch dazu: Post-Messung im Schlussplenum** mit eigenem **5-Minuten-Slot** (genau wie loscon22 mit fester Abschlussrunde). Das ist der wirksamste Hebel für eine brauchbare Rücklaufquote im hybriden Live-Setting.

**Pre/Post anonym verknüpfen (optional, aber wertvoll):**
Live-Polls liefern normalerweise nur **aggregierte Querschnitte** (Pre ≠ dieselbe Person wie Post) — eine *gruppenbezogene* Veränderungsmessung. Wollt ihr **personenbezogene Paardaten** (echte Veränderung pro Person) ohne Klarnamen, nutzt einen **selbstgenerierten anonymen Code**: z. B. „2. Buchstabe des Vornamens der Mutter + Tag des eigenen Geburtstags (TT) + 1. Buchstabe des Geburtsorts". Dieselbe Anweisung im Pre- und Post-Poll erzeugt denselben Code → Paarung möglich, DSGVO-konform, ohne Identifikation. Trennt echte Within-Person-Verschiebung (z. B. Vertrauen) von Stichprobenartefakten.

<head></head><h3 data-heading="5 Machbarkeit: MUST / SHOULD / COULD" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">5 Machbarkeit: MUST / SHOULD / COULD</h3><h4 data-heading="MUST — in den nächsten 2 Tagen (sonst dauerhaft verloren)" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">MUST — in den nächsten 2 Tagen (sonst dauerhaft verloren)</h4><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li><strong>Pipeline-Logging instrumentieren</strong><span class="Apple-converted-space"> </span>(Schema in B.6.2). Pro Session × System automatisch: Zeitstempel je Stufe, Tokens, Auslastung, Fehler.<span class="Apple-converted-space"> </span><strong>Live nicht protokollierte Telemetrie ist später nicht rekonstruierbar.</strong><span class="Apple-converted-space"> </span>Höchste Priorität.</li><li><strong>Modellkonfiguration final festlegen + exakt dokumentieren</strong><span class="Apple-converted-space"> </span>— Modellname, Version/Quantisierung, Hardware, Temperatur,<span class="Apple-converted-space"> </span><strong>identischer Prompt</strong><span class="Apple-converted-space"> </span>für alle Systeme. (Klärt vorab die Diskrepanz: deine Beschreibung = Claude-Cloud + Gemma ~26B/Mac mini + Qwen3 ~8B/MacBook; die offizielle loscon-Seite nennt Claude Sonnet 4.6 + GPT-OSS 120B/IONOS + Qwen3.5 9B/OpenRouter.<span class="Apple-converted-space"> </span><strong>Dokumentiert, was tatsächlich läuft</strong><span class="Apple-converted-space"> </span>— es ist der Kern des Cloud-vs-lokal-Vergleichs.)</li><li><strong>Outputs revisionssicher speichern</strong><span class="Apple-converted-space"> </span>— jede der drei Zusammenfassungen pro Session mit eindeutiger Session-ID + System-ID + Zeitstempel ablegen (Roh-Output, vor jeder Nachbearbeitung).</li><li><strong>Eröffnungs-Mikro-Poll (Pre)</strong><span class="Apple-converted-space"> </span>vorbereiten (QR + Online-Link) und am Vorabend 22.06. mit 3–5 Personen pilotieren.</li><li><strong>Schlussplenum-Slot (5 Min.) für die Post-Befragung</strong><span class="Apple-converted-space"> </span>mit der Orga fest verabreden + QR/Link bereitlegen.</li><li><strong>1–3 „Anchor-Sessions" bestimmen</strong>, die viele besuchen (z. B. eine Keynote) — für den<span class="Apple-converted-space"> </span><strong>blinden A/B/C-Vergleich</strong>(B.6.3). Nur dort müssen TN alle drei Versionen lesen; das löst das Problem, dass nicht jede:r alle Systeme für alle Sessions bewerten kann.</li><li><strong>Hybrid-Buddy-Kurzbogen</strong><span class="Apple-converted-space"> </span>(B.6.6) verteilen — bestehende Rolle als Beobachtungsinstrument; null Zusatzpersonal.</li></ol><h4 data-heading="SHOULD — organisierbar, mittlerer Aufwand" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">SHOULD — organisierbar, mittlerer Aufwand</h4><ol start="8" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li><strong>Lean Post-Event-Fragebogen (Core)</strong><span class="Apple-converted-space"> </span>online (B.6.4) — Link im Schluss-Slot, offen bis ~7 Tage danach, Reminder nach 3 Tagen.</li><li><strong>Session-Owner-Selbstbewertung</strong><span class="Apple-converted-space"> </span>(B.6.5) — wer seine Session kennt, bewertet die eigene Doku (methodisch wertvoll, geringer Aufwand).</li><li><strong>3–5 Gold-Standard-Referenzen</strong><span class="Apple-converted-space"> </span>(leichte redaktionelle Referenzzusammenfassung für ausgewählte Sessions) → ermöglicht ROUGE/BERTScore auf der Teilstichprobe.</li><li><strong>Referenzfreie Auto-Eval</strong><span class="Apple-converted-space"> </span>(CREAM-/MESA-artig, LLM-as-a-Judge) über<span class="Apple-converted-space"> </span><em>alle</em><span class="Apple-converted-space"> </span>Sessions → skalierbare Qualitätszahl ohne Referenz; gegen die menschliche Stichprobe validieren.<span class="Apple-converted-space"> </span><strong>Judge-Bias beachten:</strong><span class="Apple-converted-space"> </span>nicht das Cloud-Modell über seine eigene Ausgabe richten lassen — ein unbeteiligtes Drittmodell oder mehrere Judges nutzen.</li></ol><h4 data-heading="COULD — nach dem Event, wenn Ressourcen da sind" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">COULD — nach dem Event, wenn Ressourcen da sind</h4><ol start="12" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li><strong>6–10 Kurzinterviews + 1 Fokusgruppe</strong><span class="Apple-converted-space"> </span>(Orga, Session-Owner, Hybrid Buddies, Online-/Präsenz-TN).</li><li><strong>Edit-Analyse</strong><span class="Apple-converted-space"> </span>der nachträglichen Korrekturen im Copedia-Wiki (welches System brauchte am meisten Nacharbeit = objektives Qualitätssignal).</li><li><strong>Energiemessung</strong><span class="Apple-converted-space"> </span>(Messsteckdose an Mac mini/MacBook) — bei eurem Nachhaltigkeitsfokus ein Alleinstellungsmerkmal; Wattstunden/CO₂ pro Zusammenfassung.</li><li><strong>Mehrjahresvergleich</strong><span class="Apple-converted-space"> </span>mit den archivierten Unkonferenzbänden früherer loscon.</li><li><strong>PLS-SEM</strong><span class="Apple-converted-space"> </span>des Akzeptanzmodells — nur bei ausreichendem Rücklauf; sonst ehrlich deskriptiv bleiben.</li></ol><blockquote style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><p><strong>Faustregel:</strong><span class="Apple-converted-space"> </span>Lieber MUST sauber + SHOULD teilweise als alles halb. Mit MUST + ein paar SHOULD-Punkten ist bereits ein solider Artikel möglich.</p></blockquote><h3 data-heading="6 Konkrete Instrumente" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">6 Konkrete Instrumente</h3><h4 data-heading="6.1 Eröffnungs-Mikro-Poll (Pre) — 4–5 Items, live, vor Ort + online" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">6.1 Eröffnungs-Mikro-Poll (Pre) — 4–5 Items, live, vor Ort + online</h4><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">7-stufig (1 = stimme gar nicht zu … 7 = stimme voll zu), außer P1.</p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li><strong>P1</strong><span class="Apple-converted-space"> </span>Ich nehme teil: ☐ vor Ort ☐ online ☐ wechselnd/Satellit</li><li><strong>P2</strong><span class="Apple-converted-space"> </span>Ich nutze KI-Werkzeuge regelmäßig in meiner Arbeit.<span class="Apple-converted-space"> </span><em>(KI-Vorerfahrung)</em></li><li><strong>P3</strong><span class="Apple-converted-space"> </span>Ich erwarte, dass die KI-Dokumentation für mich nützlich sein wird.<span class="Apple-converted-space"> </span><em>(Erwartung/PE-Baseline)</em></li><li><strong>P4</strong><span class="Apple-converted-space"> </span>Ich habe Bedenken beim Datenschutz, wenn Beiträge an Cloud-Dienste gehen.<span class="Apple-converted-space"> </span><em>(Datenschutz-Baseline)</em></li><li><strong>P5</strong><span class="Apple-converted-space"> </span>Lokale KI (auf eigener Hardware) ist mir lieber als Cloud-KI, auch bei etwas geringerer Qualität.<span class="Apple-converted-space"> </span><em>(Cloud-vs-lokal-Grundhaltung)</em></li><li><em>(optional)</em><span class="Apple-converted-space"> </span><strong>Anonymer Code</strong><span class="Apple-converted-space"> </span>(für Pre/Post-Paarung, Anleitung siehe B.4).</li></ul><h4 data-heading="6.2 Pipeline-Logging-Schema (MUST) — eine Zeile pro Session × System" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">6.2 Pipeline-Logging-Schema (MUST) — eine Zeile pro Session × System</h4><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Als CSV/JSON live mitschreiben. Mindestfelder:</p>
Feld | Beispiel | Zweck
-- | -- | --
session_id | D1-R2-S3 | eindeutige Session
system_id | cloud / local_a / local_b | Modellkonfiguration
model_name_version | claude-… / gemma-…-q4 | Reproduzierbarkeit
hardware | MacMini-M… / MBP-18GB | Deployment
t_session_end | ISO-Zeitstempel | Bezugspunkt Zeitnähe
t_transcript_ready | ISO | ASR-Latenz
t_summary_ready | ISO | Inferenz-Latenz
t_published | ISO | End-to-End bis veröffentlichbar
tokens_in / tokens_out | int | Durchsatz, Kontextlast
tokens_per_sec | float | Geschwindigkeit
error_flag / error_type | bool / OOM,timeout,api_fail,pipeline | Robustheit
human_edit_minutes | float | Nachbearbeitungsaufwand (sehr aussagekräftig!)
cost_or_energy | €/Lauf bzw. Wh | Deployment-Effizienz
audio_quality | 1–3 (vom Hybrid Buddy) | Kontextvariable
n_onsite / n_online | int | Hybrid-Kontext

<blockquote style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><p>Ohne diese Live-Daten lässt sich am Ende nur sagen,<span class="Apple-converted-space"> </span><em>wie gut die Texte waren</em><span class="Apple-converted-space"> </span>— nicht, ob Live-Doku realistisch<span class="Apple-converted-space"> </span><strong>skalierbar</strong><span class="Apple-converted-space"> </span>ist. Genau das ist FF1/FF3.</p></blockquote>


#### 6.3 Anchor-Session: blinder A/B/C-Vergleich

Für 1–3 stark besuchte Sessions werden die **drei anonymisierten Zusammenfassungen** (zufällige Reihenfolge, als „System X/Y/Z", Entblindung erst danach) nebeneinander vorgelegt. Pro Person je System dieselben 6 Items (7-stufig) — das ist die saubere **Within-Subjects-Vergleichsdatenbasis**:

- **Q1** gibt die wichtigsten Inhalte korrekt wieder *(Faktentreue)*
- **Q2** enthält alle wesentlichen Punkte *(Vollständigkeit)*
- **Q3** enthält nichts Überflüssiges *(Prägnanz)*
- **Q4** ist klar und verständlich *(Kohärenz)*
- **Q5** hat einen logischen Aufbau *(Struktur)*
- **Q6** trifft Atmosphäre/„Geist" der Session *(kontextuelle Angemessenheit)*

Danach: **Ranking** der drei Versionen (1–3) nach Gesamtqualität + 1 Item „Unterschiede waren für mich klar erkennbar".

#### 6.4 Lean Post-Event-Fragebogen (Core) — ~5–7 Min., für alle TN

Bewusst kurz (Rücklauf!). Reihenfolge der A/B/C-Bewertung randomisieren.

**A · Kontext (3):** Teilnahmeform; Rolle (TN/Vortragende/Workshop/Orga); Anzahl besuchter Sessions; *anonymer Code (s. o.)*.

**B · Anchor-Vergleich (s. B.6.3):** die 6 Items × 3 Systeme + Ranking *(nur wer die Anchor-Session besucht hat)*.

**C · Nützlichkeit & Akzeptanz — UTAUT2/TAM (5):**
- Die KI-Doku hilft mir, Inhalte nachzuvollziehen/zu erinnern. *(PE)*
- Sie erschließt mir Sessions, an denen ich nicht teilgenommen habe. *(PE)*
- Sie zu finden und zu nutzen war einfach. *(EE)*
- Ich würde KI-Doku bei künftigen Events nutzen wollen. *(BI)*
- Ich würde sie meiner Organisation empfehlen. *(BI)*

**D · Vertrauen & Datenschutz (4):**
- Ich halte die Inhalte für faktisch verlässlich. *(Trust-Genauigkeit)*
- Ich würde sie ohne vollständige Gegenprüfung verwenden. *(Trust-Handlung)*
- Mir ist wichtig, dass Beiträge nicht an externe Cloud-Server gehen. *(Datenschutzpräferenz)*
- Ich akzeptiere etwas geringere Qualität zugunsten einer lokalen, datenschutzfreundlichen Lösung. *(Trade-off)*

**E · Cloud vs. lokal — entblindet (2):** nachdem offengelegt wurde, welches System Cloud bzw. lokal war:
- Im Alltag würde ich das Cloud-System bevorzugen, auch mit Datenschutzrisiko.
- Eine lokale Lösung auf Consumer-Hardware wäre für meine Zwecke ausreichend.

**F · Hybridität (2):** Ich fühlte mich unabhängig von meiner Teilnahmeform gut eingebunden. / Online- und Vor-Ort-TN hatten vergleichbare Beteiligung.

**G · Partizipation (2 — Alleinstellung):**
- Die KI-Doku hat mich entlastet / mir Beteiligung an der Dokumentation genommen *(bipolar/2 Items)*.
- Selbst zu dokumentieren gehört für mich zum Format einer Unkonferenz.

**H · Gesamt (3):** Gesamtzufriedenheit (1–7); Weiterempfehlung/NPS (0–10); 1 Freitext „Was sollte verbessert werden?".

→ Kern ≈ 25–30 Items inkl. Anchor-Block — deutlich schlanker als der 54-Item-Entwurf, ohne die zentralen Konstrukte zu verlieren.

#### 6.5 Session-Owner-Kurzbogen (pro eigener Session)

- Meine Session ist inhaltlich korrekt wiedergegeben. / Die wichtigsten Punkte sind enthalten. / Keine problematischen Fehlinterpretationen. (1–7)
- Wie viel redaktionelle Nacharbeit war nötig? (Minuten)
- Welche **3 Punkte fehlen**? / Welche **3 Punkte sind falsch**? (Freitext)
- Welche Version (X/Y/Z) ist aus deiner Sicht die beste und warum?

#### 6.6 Hybrid-Buddy-Beobachtungsbogen (pro Session, ~30 Sek.)

- Tonqualität: ☐ gut ☐ mittel ☐ schlecht
- Beteiligung Online vs. Vor-Ort: ☐ ausgewogen ☐ Vor-Ort dominiert ☐ Online dominiert
- Technikstörungen: ☐ keine ☐ leicht ☐ erheblich (kurz: welche)
- Anzahl online / vor Ort (Schätzung)
- War die Session „dokumentationsgeeignet"? ☐ ja ☐ eingeschränkt ☐ nein

Diese Felder fließen direkt als Kontextvariablen ins Logging (B.6.2) und in FF5.

### 7 Auswertung

- **FF1 (T):** deskriptiv — Anteil der Sessions, deren Doku je System vor Veranstaltungsende fertig war; Latenzverteilungen (Box-Plots); Fehlerraten. Eine Kernabbildung: **Qualität vs. Latenz/Kosten/Energie** als Pareto-Streudiagramm.
- **FF2 (I):** drei Systeme pro Dimension. Da dieselben Sessions in allen Bedingungen → **gepaarte Verfahren** (Friedman bzw. lineare gemischte Modelle, Session als Random Effect). Auto-Eval (CREAM/MESA-artig) als Vollerhebung, an der menschlichen Stichprobe validiert (ICC/gewichtetes Kappa). **Effektstärken statt nur p-Werte** (kleines N).
- **FF3 (D):** mehrdimensionale Trade-off-Matrix Cloud vs. lokal (Qualität, Geschwindigkeit, Kosten, Energie, Datenschutz, Reproduzierbarkeit, Resilienz).
- **FF4 (E):** UTAUT2-Konstrukt-Scores (Mittelwerte, Cronbachs α); Pre→Post-Vergleich (aggregiert, bei Code paarweise) für Erwartung/Vertrauen; blind→entblindet für die Cloud-vs-lokal-Präferenz.
- **FF5 (Hybridität):** Präsenz vs. Online als Strata (Mann-Whitney/gemischte Modelle); Sessionkontext (Audio, Online-Anteil, Buddy) als Prädiktoren der Doku-Qualität.
- **FF6 (Partizipation):** Likert deskriptiv + thematische Analyse der Freitexte/Interviews.
- **Integration (Mixed Methods):** Joint-Display-Tabellen — wo technische Metrik und subjektive Bewertung *auseinanderfallen*, ist der Einstieg für die qualitative Vertiefung.

**Statistik-Realismus:** Mit einem Event ist N (TN/Sessions) begrenzt. Als **Pilot-/Feasibility-Studie mit explorativem Vergleich** rahmen; Effektstärken + Konfidenzintervalle + qualitative Triangulation sind glaubwürdiger als überdehnte Signifikanztests oder ein voll spezifiziertes PLS-SEM.

### 8 Limitationen

- **Single-Case, KI-affine Community** (Motto „AI for Work that Works!") → Akzeptanz nach oben verzerrt; keine Generalisierung.
- **Modell × Hardware konfundiert** → Vergleich von *Deployment-Systemen*, nicht isolierten Modellen (bewusst so gerahmt).
- **Identische Prompts** maximieren interne Validität, spiegeln aber nicht die je System optimale Konfiguration.
- **ASR als Vorstufe** propagiert Transkriptionsfehler in alle Zusammenfassungen (für die Gold-Standard-Teilstichprobe kontrollieren; WER berichten).
- **Sprache Deutsch** → lokale Modelle oft schwächer in nicht-englischen Sprachen; berichtenswerte Bedingung.
- **Live-Polls = überwiegend Querschnitt** (paarweise nur mit anonymem Code); kein Ethikvotum mehr möglich (informierte Einwilligung trägt dennoch).
- **Judge-Bias** bei LLM-as-a-Judge → Drittmodell/mehrere Judges, an Menschen verankert.
