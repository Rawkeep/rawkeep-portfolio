# Rawkeep — Portfolio

**Von manuell zu autonom.** KI-Agenten, RAG-Wissenssysteme und maßgeschneiderte
Apps, die Geschäftsprozesse end-to-end übernehmen. Lokal-first, DSGVO by design,
Human-in-the-Loop.

> **Prinzip in allem hier: das LLM schlägt vor, der Code entscheidet.**
> Entscheidungen, Grenzwerte und Freigaben liegen in deterministischem Code —
> das Sprachmodell formuliert, es entscheidet nicht.

🌐 [rawkeep.com](https://rawkeep.com) · ✉️ hi@rawkeep.com · 📍 Köln/Rösrath

Diese Seite gibt es auch als Web-Ansicht: **[portfolio.rawkeep.com](https://portfolio.rawkeep.com)**
(Quelle: [`index.html`](./index.html)).

**Legende:** 🟢 Live · 🔓 Open Source · 📦 Produkt (Quellcode nicht öffentlich) · 🧪 Werkzeug/Prototyp

---

## Export, Handel & Logistik

Das Kerngeschäft: Außenhandel, Zoll, Compliance und Dokumente — Fachwissen aus
dem Groß- und Außenhandel, in Software gegossen.

| Projekt | Was es leistet | Stack | Status |
|---------|----------------|-------|--------|
| **EIS — Export Import Suite** ⭐ | Das Flaggschiff: Export-Logistik-Plattform für 196 Länder, 46+ Dokumentarten, Zoll- und Sanktions-Compliance, autonomer KI-Modus mit lokalem LLM und Freigabe durch den Menschen, SAP-Anbindung. | HTML-Monolith + React · Express/SQLite · Fly.io | 🟢 [eis.rawkeep.com](https://eis.rawkeep.com) 📦 |
| **Export Afrika Pro** | Desktop- und Mobil-Generation des Flaggschiffs — eine einzige Datei, offline lauffähig, als Electron- und Capacitor-Build. | HTML · Electron · Capacitor | 📦 |
| **RAQ Sales** | Mandantenfähige Vertriebsplattform auf dem Export-Unterbau: Pipeline, CRM, Angebote, Rechnungen — offline-first und verschlüsselt. | Offline-first HTML · Express/SQLite | 🟢 [sales.rawkeep.com](https://sales.rawkeep.com) 📦 |
| **Welt Export-Karten** | 197 Länder als interaktive Sammelkarten: Dokumente, Zoll, HS-Codes, Incoterms, Frachtrouten, Ländervergleich und KI-Export-Assistent. | Statisch · Express · Stripe · Fly.io | 🟢 [karten.rawkeep.com](https://karten.rawkeep.com) 📦 |
| **Anfragen-App** | Frachtanfragen, Paletten- und Containerkalkulation für den Export-Vertrieb — offline-first PWA. | Vanilla JS PWA · GitHub Pages | 🔓 [Code](https://github.com/Rawkeep/anfragen-app) |
| **Switcher** | Bildlicher Import/Export-Assistent für 196 Länder: Pflicht-Checklisten, DE/EN/FR, druckbar, komplett offline. | Single-File HTML | 🧪 |
| **EIS DocMacros** | Export-Dokumente (CoC, CAD, Versandauftrag, Labels, Gefahrgut IMO/IATA) per Klick als PDF im Corporate Design, Daten direkt aus Excel. | Excel-/Word-VBA | 🧪 |
| **SAP Joule Agent & Export-MCP** | Dokumentprüfung mit deterministischer Decision-Engine, Prozess-Modellierung mit BPMN-/n8n-Export und ein MCP-Server, der zehn Export-Werkzeuge an Claude Desktop, Cursor & Co. andockt. | Python · Pydantic · MCP | 🧪 |

## KI-Plattformen, Agenten & Engines

| Projekt | Was es leistet | Stack | Status |
|---------|----------------|-------|--------|
| **ProzessOS** ⭐ | KI-Betriebssystem für Unternehmensprozesse: modellieren, ausführen, verdiente Autonomie in vier Stufen, Audit-Chain, BPMN-/n8n-Export, Human-in-the-Loop. | Python · Pydantic · FastAPI · SQLite | 🔓 [Code](https://github.com/Rawkeep/ProzessOS) |
| **GroundedRAG** ⭐ | RAG ohne Halluzination: jede Antwort ist quellenverifiziert oder wird verweigert. Die Gates stehen im Code, nicht im Prompt. | Python · SQLite/FTS5 · Ollama | 🔓 [Code](https://github.com/Rawkeep/grounded-rag) |
| **Copilot Enterprise** | Experten-Toolkit für GitHub Copilot im Unternehmen: Readiness-Assessment, Governance- und DSGVO-Prüfung, Rollout-Planung, Metriken und Seat-Hygiene — Auswertung ausschließlich aggregiert. | Python · Pydantic · MCP | 🔓 [Code](https://github.com/Rawkeep/copilot-enterprise) |
| **Content-Pilot** | Deutsches KI-Content-Studio: eine Idee wird zu plattformgerechten Posts. Die Zeichenlimits erzwingt der Code, nicht das Modell. | Python · CLI + Web-UI | 🔓 [Code](https://github.com/Rawkeep/content-pilot) |
| **VPS-Arena** | Always-on KI-Agent auf einem VPS, der Software-Builds on demand erzeugt; ein SQLite-Knowledge-Graph dient als Gedächtnis. | Python · SQLite · Ollama | 🔓 [Code](https://github.com/Rawkeep/vps-arena) |
| **Folder-Agent** | Ein Agent, fest gebunden an genau einen lokalen Datenordner: liest PDF und Excel und arbeitet nur mit dem, was dort liegt. | Node · Express · Claude API | 🔓 [Code](https://github.com/Rawkeep/folder-agent) |
| **devteam — das Rawkeep-Werk** | Autonomes Dev-Team (LLM-Rollen entwerfen, deterministische Gates entscheiden) plus Architekt (Architektur-/Design-Briefing vor der ersten Zeile Code), Kundenseiten-Fabrik (komplette Webseite in Sekunden — 13 Branchen-Designs, Scroll-Effekte, mehrsprachig, auf Wunsch sofort live), Angebots-Generator und Go-Live-Kits (Sicherheits-Header, Uptime-/Qualitäts-Wächter, Monatsreport). Auch Mobile (Flutter). | Python · Claude/Ollama · Web-UI + App | 📦 |
| **Workflow-Engine** | Selbstlernende Workflow-Engine mit Reifegradmodell (Observer → Autonomous) und Export-Fachmodul — der Vorläufer von ProzessOS. | Python · FastAPI · ChromaDB | 🧪 |
| **AGENTIC** | Domain-isolierte Multi-Agent-Plattform: 36 autonome Agenten mit Tool-Use-Loop, Cron-Scheduler, Audit-Log und sechs Steuerungskanälen. | Python · Claude API · Docker | 📦 |
| **OrgMind** | Lokale KI-Wissensplattform fürs Unternehmen: RAG-Chat, 25 Enterprise-Module, 2FA und RBAC, 100 % offline, EU-AI-Act-Dokumentation. | React · FastAPI · ChromaDB · Ollama | 📦 |
| **Mythos** | KI-Content-Fabrik: Text, Bild und Video erzeugen, planen und auf Plattformen veröffentlichen. | React · Express · Multi-LLM | 📦 |
| **BrokerPilot** | KI-Copilot für Broker, Banker und Investoren: Leads, Marktanalyse, Kampagnen, Client-Portal. | React · Express · LangGraph | 📦 |

## Immobilien, Bau & Handwerk

| Projekt | Was es leistet | Stack | Status |
|---------|----------------|-------|--------|
| **Immodular** | Enterprise-Immobilienverwaltung: OCR-Rechnungserfassung, Buchhaltung, KI-Auswertung, mehrsprachige Oberfläche. | Django · React · Redis | 🟢 [immodular.rawkeep.com](https://immodular.rawkeep.com) 📦 |
| **Gerüst-Verleih** | Online-Mietsystem-Template: Katalog, Verfügbarkeit, Mietkorb, Admin — übertragbar auf andere Verleihbetriebe. | React · Express · SQLite | 🔓 [Code](https://github.com/Rawkeep/geruest-verleih) |
| **Muthandcraft** | SEO-optimierte Website für einen Full-Service-Handwerksbetrieb. | Statisch | 🔓 [Code](https://github.com/Rawkeep/Muthandcraft) |

## Alltag & Consumer

| Projekt | Was es leistet | Stack | Status |
|---------|----------------|-------|--------|
| **Smart Meal** | KI-Essensberater mit Allergie-Sicherheit, Fridge-Mode und Wochenplan — offline-fähig, ohne Tracking. | React · Express/SQLite · Fly.io | 🟢 [smartmeal.rawkeep.com](https://smartmeal.rawkeep.com) 📦 |
| **Circle Keeper** | Beziehungs-CRM: Balance-Monitor, Introvert-Mode, smarte Reminder. | React · Express · Multi-LLM (BYOK) | 🔓 [Code](https://github.com/Rawkeep/circle-keeper) |
| **Care-Diary** | Lokal-first Gesundheitsverlauf für chronisch Erkrankte und Angehörige — alle Daten bleiben im Browser. Die App dokumentiert, der Arzt entscheidet. | TypeScript · PWA · IndexedDB | 🔓 [Code](https://github.com/Rawkeep/care-diary) |
| **FlipFlow Pro** | Arbitrage-Engine über eBay, Etsy, Kleinanzeigen und Vinted mit KI-Scoring und Chrome-Extension. | React · Express | 📦 |
| **Maison Mara** | Kundenwebseite für ein Kölner Beauty-Studio (Waxing · Sugaring · Facials): mobile-first, WhatsApp-Buchung, Preisliste, Scroll-Effekte — aus der Rawkeep Kundenseiten-Fabrik. | Statisch · design-kit · Cloudflare | 🟢 [Live](https://rawkeep.com/demos/maison-mara/) |

## Westafrika-Ökosystem

Software für Märkte, in denen Netz teuer und Strom unzuverlässig ist: alles
offline-first, FR/EN, ohne Build-Werkzeug lauffähig.

| Projekt | Was es leistet | Stack | Status |
|---------|----------------|-------|--------|
| **Togo Logistics** | Last-Mile-Lieferung für Lomé: Geo-Pins statt Adressen, Nachnahme in XOF, Mobile Money, Fahrer-App offline-first. | Flutter · Express | 📦 |
| **Togo POS** | Offline-Kasse für informelle Händler: Bluetooth-Bondruck, Lagerführung, Mobile Money, OTR-Steuermodul. | Flutter · SQLite | 📦 |
| **TCHA AGRO** | Mehrsprachige Website und digitale Visitenkarte (DE/EN/FR) für das TCHA AGRO Business Center in Togo. | Statisch | 🔓 [Code](https://github.com/Rawkeep/tcha-agro) |
| **Agri-Aggregator** | Ankauf, Lager und Verkaufsmarge für Ernte-Aggregatoren — Verlust-KPI, CSV-Stammdatenaustausch, komplett offline. | Vanilla JS | 🔓 [Code](https://github.com/Rawkeep/agri-aggregator) |
| **Agri-Trace** | Chargen-Rückverfolgbarkeit für Agrar-Lieferketten: Ereigniskette, Split und Merge, QR-Chargenpass, Rückruf-Simulation. | Vanilla JS | 🔓 [Code](https://github.com/Rawkeep/agri-trace) |
| **Agri-Lease** | Verleih von Landmaschinen und Bewässerungstechnik: Buchungskalender, Abrechnung, Wartungswarnung, Auslastung. | Vanilla JS | 🔓 [Code](https://github.com/Rawkeep/agri-lease) |
| **Cold-Chain-Manager** | Solare Kühlraum-Verwaltung: Ein- und Auslagerung, Temperatur-Alarme, Verderb-Risiko, Abrechnung pro Kiste. | Vanilla JS | 🔓 [Code](https://github.com/Rawkeep/cold-chain-manager) |
| **Feed-Mill** | Futtermittel-Produktion steuern: Rezepturen, Herstellkosten, Lager, Verkauf — FR/EN. | Vanilla JS | 🔓 [Code](https://github.com/Rawkeep/feed-mill) |
| **Market-Link** | Matching zwischen Abnehmern und Erzeugern im Agrarhandel: Bedarfsmeldung, Deckungsgrad, Zuverlässigkeits-Score, Preisboard. | Vanilla JS | 🔓 [Code](https://github.com/Rawkeep/market-link) |

## Werkzeuge & Sichtbarkeit

| Projekt | Was es leistet | Stack | Status |
|---------|----------------|-------|--------|
| **Prozess-Demos** (10×) | Zehn interaktive Prozess-Demos aus „Prozess-Modellierung als Service“: Simulation, KPIs, BPMN-2.0- und n8n-Export — ohne Anmeldung ausprobierbar. | Vanilla JS, 0 Dependencies | 🟢 [Demos](https://rawkeep.com/demos/prozesse/) 🔓 |
| **VBA Workflow Pro** | Offline-PWA: Datenregeln visuell bauen (WENN / SELECT CASE) und als VBA-Automation exportieren, mit Charts und PDF-Ausgabe. | Vanilla JS PWA · Capacitor | 🔓 [Code](https://github.com/Rawkeep/vba-workflow-pro) |
| **FIM-CV** | Mehrsprachiges, ATS-optimiertes CV und Portfolio (DE/EN/FR). | Statisch · GitHub Pages | 🔓 [Code](https://github.com/Rawkeep/FIM-CV) |
| **Stil-Galerie** | Vier Design-Stufen für Webseiten live vergleichen — von schlicht bis immersiv (Parallax, Scroll-Effekte), je Stufe eine fiktive Firma. So wählen Kunden ihren Stil. | Vanilla JS · design-kit (0 CDN) | 🟢 [Demo](https://rawkeep.com/demos/stile/) |
| **rawkeep.com** | Die Agentur-Website samt KI-Ökosystem-Landkarte (DE/EN/FR) — statisch, kein Framework, kein Tracking. | Statisch · Cloudflare | 🟢 [rawkeep.com](https://rawkeep.com) |

---

## Wie hier gebaut wird

- **Lokal-first.** Der Standardfall ist: Daten bleiben auf dem Gerät oder im
  eigenen Netz. Lokale LLMs (Ollama & Co.) statt Cloud-Zwang.
- **Deterministische Gates.** Entscheidungen, Schwellwerte und Sperren stehen in
  Code und Tests. Das Modell schlägt vor, der Code entscheidet.
- **Human-in-the-Loop.** Autonomie wird verdient, nicht vorausgesetzt: erst
  beobachten, dann vorschlagen, dann ausführen.
- **Offline und ohne CDN.** Bibliotheken werden mitgeliefert, keine externen
  Requests zur Laufzeit, kein Tracking.
- **DSGVO by design.** Datensparsamkeit, Auswertung nur aggregiert,
  Löschbarkeit von Anfang an mitgedacht.

## Portfolio pflegen

Neues Projekt aufnehmen: eine Zeile in der passenden Tabelle oben **und** eine
`<article class="card">` im gleichen Abschnitt von [`index.html`](./index.html).
Beides ist bewusst von Hand gepflegt — kein Build, keine Abhängigkeiten.

Status-Kennzeichnung: 🟢 Live · 🔓 Open Source · 📦 Produkt (Quellcode nicht
öffentlich) · 🧪 Werkzeug/Prototyp.

---

© Rawkeep · Frakibou Imqhamed · [rawkeep.com](https://rawkeep.com) · hi@rawkeep.com
