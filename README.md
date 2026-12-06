# Proposal Intelligence: KI-gestützte Angebotserstellung

*12-Stunden-Hackathon · START Stuttgart, Capgemini und Lovable · 2026 · Team aus 4 Personen*

> **Hinweis:** Dieses Repository stellt das Projekt vor. Der Quellcode und die Hackathon-Daten sind nicht öffentlich. Einblick in den Code gebe ich gerne auf Anfrage.

<!-- Screenshots oder ein kurzes Demo-GIF hier einfügen, z. B. ![Angebotsansicht](bilder/angebot.png) -->

---

## Worum geht es?

Wenn ein Kunde eine Ausschreibung (Request for Proposal, RfP) verschickt, müssen Vertriebsteams in kurzer Zeit ein überzeugendes Angebot erstellen. Das Wissen dafür ist über viele Teams verteilt: Account-Teams kennen den Kunden, Portfolio-Teams kennen die eigenen Leistungen. Heute heißt das: viele Expertinnen und Experten in einen Raum holen, Unterlagen zusammensuchen, abstimmen.

Die Aufgabe im Hackathon war, für einen fiktiven IT-Dienstleister eine Plattform zu bauen, mit der auch Vertriebsmitarbeitende **ohne technischen Hintergrund** mithilfe eines KI-Agenten von der Ausschreibung zu einem **belastbaren Angebotsentwurf** kommen, **ohne dass vertrauliche Informationen bei den falschen Personen landen**.

Das Wissen lag dabei in sogenannten **Wissens-Bundles** vor: Ordner mit verknüpften Markdown-Dokumenten im Format *Open Knowledge Format (OKF)*. Jedes Dokument hat eine Vertraulichkeitsstufe (öffentlich, intern, vertraulich). Die besondere Schwierigkeit: Zwei der Kunden sind Wettbewerber. Das Team des einen Kunden darf auf keinen Fall vertrauliche Informationen über den anderen sehen.

## Was die Anwendung kann

Nach der Anmeldung führt die Oberfläche in fünf Schritten durch den gesamten Prozess:

| Schritt | Was passiert |
|---|---|
| **0. Anmelden** | Anmeldung als eine Person mit Rolle (z. B. Bid Manager eines Kunden-Teams, Portfolio-Lead, neue Mitarbeitende). Die Rolle bestimmt, was diese Person sehen darf. |
| **1. Anfrage** | Ausschreibung als Markdown-Datei per Drag-and-drop hochladen. Die App erkennt den Kunden und liest die einzelnen Anforderungen aus. |
| **2. Kundenlage** | Kompakte Übersicht über den Kunden: Ausgangslage, Ansprechpartner, Risiken. Was in den Daten nicht dokumentiert ist, wird ausdrücklich als Lücke markiert, statt etwas zu erfinden. |
| **3. Wissen** | Passende Wissens-Bundles finden und verbinden: Suche in Alltagssprache („Was brauchst du?“), Vorschläge mit Treffern, Beschreibung, zuständiges Team, Umfang und Aktualität je Bundle. Die Auswahl schränkt den KI-Agenten wirklich ein. |
| **4. Erstellung** | Der Agent erstellt das Angebot. Man kann eigene Hinweise mitgeben („Was weißt du, was die KI nicht weiß?“) und sieht den Fortschritt. |
| **5. Angebot** | Drei Ergebnisse: **A** Angebotspräsentation für den Kunden, **B** interne Angebotsnotiz, **C** Quellenkarte, die jede Aussage einer Quelle zuordnet. Bearbeiten, prüfen und als PDF oder Markdown exportieren. |

Dazu kommt ein **Zugriffsprotokoll**: Welche Dokumente wurden verwendet, welche wurden verweigert und warum. Es lässt sich filtern und als CSV oder JSON exportieren.

### Automatische Prüfung vor dem Export

Bevor ein Angebot exportiert werden darf, prüft die Anwendung den Text und markiert Funde direkt im Dokument:

- **Vertrauliche Quelle** in einem Dokument für den Kunden
- **Wörtlich übernommene vertrauliche Passagen**, auch ohne Quellenverweis
- **Verweise auf Quellen, die es nicht gibt**
- **Nicht beantwortete Anforderungen** aus der Ausschreibung
- **Übrig gebliebene Platzhalter** und fehlende Informationen

Schwere Funde **sperren den Export**, bis sie behoben sind. Zu jedem Fund erklärt die App, warum er ein Problem ist und wie man ihn behebt. Korrekturen lassen sich rückgängig machen, danach wird automatisch neu geprüft. Hinweise und Warnungen sperren den Export nicht. Zum Schluss bestätigt man ausdrücklich, das Dokument geprüft zu haben.

## Architektur

```mermaid
flowchart LR
    UI["Web-Oberfläche<br/>(React, TypeScript)"] -- "REST / JSON" --> API["REST-API<br/>(FastAPI)"]
    Agent["KI-Agent<br/>(OpenCode)"] -- "MCP" --> MCP["MCP-Server"]
    API --> Core["Python-Kern<br/>Suche · Zugriffsregeln ·<br/>Schwärzung · Protokoll"]
    MCP --> Core
    Core --> DB[("SQLite<br/>Volltextindex")]
    Core --> Bundles[("Wissens-Bundles<br/>(Markdown)")]
```

- **Ein Kern, zwei Zugänge:** Die Oberfläche spricht über eine REST-API mit dem Backend, der KI-Agent über das *Model Context Protocol (MCP)*. Beide nutzen denselben Python-Kern. Dadurch sehen Mensch und Agent garantiert dasselbe, und die Zugriffsregeln existieren nur an einer Stelle.
- **Zugriffsschutz in der Datenschicht:** Die Regeln greifen nicht nur im Prompt, sondern beim Abruf der Daten. Auch wenn man den Agenten auffordert, seine Anweisungen zu ignorieren, bekommt er gesperrte Inhalte nicht.
- **Regeln als Daten:** Personen, Rollen und Zugriffsregeln liegen in Konfigurationsdateien. Eine Regel zu ändern oder eine Person hinzuzufügen erfordert keine Codeänderung.
- **Alles lokal:** Wissensdaten, Index und Zugriffsprüfung laufen auf dem eigenen Rechner. Es werden keine Daten an externe Dienste übertragen.
- **Testmodus:** Die Oberfläche funktioniert auch ohne laufendes Backend mit Testdaten. So konnte sie im Hackathon parallel zum Backend entstehen.

## Team und mein Beitrag

Wir waren ein Team aus **vier Personen** und haben die Arbeit nach einem gemeinsam festgelegten Schnittstellenvertrag aufgeteilt: Backend-Kern, Oberfläche, Zugriffsschutz sowie Agent-Skill und Angebot.

**Mein Beitrag:**
- **UI/UX:** Konzeption und Umsetzung der Weboberfläche, vom Benutzerfluss in fünf Schritten über die Bundle-Auswahl bis zur Angebotsansicht mit Prüfung und Export. Ziel war, dass Vertriebsmitarbeitende ohne technisches Wissen und ohne Anleitung zurechtkommen.
- **Anbindung Frontend und Backend:** Verbindung der Oberfläche mit der Python-REST-API, inklusive Rückfall auf Testdaten, wenn kein Server läuft, und durchgängiger Tests vom Hochladen der Ausschreibung bis zum fertigen Angebot.
## Technologien

**Oberfläche:** React 19 · TypeScript · TanStack Start und Router · Tailwind CSS · Radix UI · Vitest und Testing Library

**Backend (Team):** Python · FastAPI · SQLite mit Volltextsuche (FTS5) · Model Context Protocol (MCP) · OpenCode

**Prototyping:** Lovable

---

*Die im Hackathon verwendeten Unternehmen, Personen und Daten sind fiktiv und wurden von den Veranstaltern bereitgestellt. Sie sind nicht Teil dieses Repositorys.*
