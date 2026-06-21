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

