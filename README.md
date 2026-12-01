# KI-Sichtbarkeit im Ruhrgebiet 2026 — Open-Data-Studie (N = 86)

Offener, vollständig anonymisierter Messdatensatz von **[Fame4You (KI-Agentur, Herne)](https://www.fame4you.io/ki-agentur)** zur technischen SEO- und KI-Sichtbarkeit (**Generative Engine Optimization / GEO**) mittelständischer Unternehmens-Websites im Ruhrgebiet.

- **Vollständiger Studienbericht & Einordnung:** [fame4you.io/blog/ki-sichtbarkeit-ruhrgebiet-studie-2026](https://www.fame4you.io/blog/ki-sichtbarkeit-ruhrgebiet-studie-2026)
- **Kostenloses Prüf-Tool (identische Engine, 10 Sek., ohne E-Mail):** [fame4you.io/website-check](https://www.fame4you.io/website-check)
- **SEO & GEO Optimierung:** [fame4you.io/geo-agentur](https://www.fame4you.io/geo-agentur)
- **KI-Agenten & Firmen-App:** [fame4you.io/ki-agenten](https://www.fame4you.io/ki-agenten)

---

## Methodik & Stichprobe

- **Messdatum:** 26. November 2026
- **Stichprobe:** 109 reale, deduplizierte Unternehmens-Domains aus 5 Ruhrgebiet-Großstädten (**Herne, Bochum, Dortmund, Essen, Gelsenkirchen**)
- **Auswertbar (`N = 86`):** 86 sauber erreichbare Unternehmens-Websites; 23 Domains (21,1 %) lieferten Verbindungs-, SSL- oder Timeout-Fehler und wurden aus der Score-Wertung ausgeschlossen.
- **Datenschutz:** Alle Datensätze in [`data/ruhrgebiet_2026_anonymized.json`](data/ruhrgebiet_2026_anonymized.json) und [`data/ruhrgebiet_2026_anonymized.csv`](data/ruhrgebiet_2026_anonymized.csv) sind vollständig anonymisiert (`RUHR-001` bis `RUHR-086`, ohne Firmennamen oder Domains).

---

## Kernergebnisse (N = 86)

| Kennzahl | Ergebnis | Anteil |
|---|---:|---:|
| **SEO-Score (Ø / Median)** | **87,8** / 92 | — |
| **GEO-Score KI-Sichtbarkeit (Ø / Median)** | **74,8** / 71 | — |
| Keine verknüpfte `Person`-Entität | 78 / 86 | **90,7 %** |
| Kein maschinenlesbares Aktualitätsdatum (`dateModified`) | 68 / 86 | **79,1 %** |
| Kein `Organization`- oder `LocalBusiness`-Schema | 54 / 86 | **62,8 %** |
| Überhaupt kein JSON-LD (0 Blöcke) | 44 / 86 | **51,2 %** |
| H1-Mängel | 34 / 86 | **39,5 %** |
| Kein Canonical auf Startseite | 32 / 86 | **37,2 %** |
| Meta-Description mangelhaft/fehlend | 31 / 86 | **36,0 %** |
| Keine XML-Sitemap auffindbar | 20 / 86 | **23,3 %** |
| `llms.txt` vorhanden | 22 / 86 | **25,6 %** |
| `OAI-SearchBot` / `GPTBot` per `robots.txt` blockiert | 1 / 86 | **1,2 %** |

### Nach Branchen-Cluster

| Branchen-Cluster | n | SEO (Ø) | GEO (Ø) | Anteil ohne JSON-LD |
|---|---:|---:|---:|---:|
| Handwerk & Ausbau | 41 | 91,3 | 79,8 | 36,6 % (15 / 41) |
| Bauunternehmen & Tiefbau | 18 | 91,7 | 78,7 | 50,0 % (9 / 18) |
| Architektur & Ingenieurbüros | 27 | 79,8 | **64,5** | **74,1 %** (20 / 27) |

### Nach Stadt

| Stadt | n | SEO (Ø) | GEO (Ø) |
|---|---:|---:|---:|
| Essen | 18 | 91,9 | 81,3 |
| Herne | 17 | 88,4 | 75,4 |
| Dortmund | 18 | 86,8 | 73,8 |
| Bochum | 16 | 86,4 | 71,8 |
| Gelsenkirchen | 17 | 85,1 | 71,0 |

---

## Zitierhinweis & Lizenz

Daten und Auswertung stehen unter **CC BY 4.0** zur freien Verwendung in Presse, Forschung und Fachbeiträgen mit Quellenangabe:

> **Quelle:** Fame4You — KI-Sichtbarkeit im Ruhrgebiet 2026 (`https://www.fame4you.io/blog/ki-sichtbarkeit-ruhrgebiet-studie-2026`)

## Öffentlicher Remote MCP-Server (SEO & GEO Audit)

Die Prüf-Engine dieser Studie ist auch als kostenloser, zustandsloser Remote-MCP-Server (Streamable HTTP / JSON-RPC 2.0, ohne API-Key) für Claude Desktop, Cursor und KI-Agenten verfügbar:

- **MCP-Endpunkt:** `https://www.fame4you.io/api/mcp`
- **MCP-Repository & Doku:** [Keystroke-droid/fame4you-geo-mcp](https://github.com/Keystroke-droid/fame4you-geo-mcp) · [fame4you.io/website-check#mcp](https://www.fame4you.io/website-check#mcp)
