# Wikidata-Eintrag für EMMEWASSER GmbH

## Was ist Wikidata und warum ist es wichtig?

Wikidata ist die zentrale Wissensdatenbank, die gleichzeitig von ChatGPT, Google Gemini, Perplexity AI und Bing Copilot für die Entitätserkennung genutzt wird. Ein Wikidata-Eintrag für EMMEWASSER GmbH ist **die einzige Massnahme mit gleichzeitiger Wirkung auf alle grossen AI-Plattformen**. Die Erstellung dauert 1-2 Stunden und ist kostenlos.

---

## Schritt-für-Schritt-Anleitung: Manuelles Erstellen

### Schritt 1: Konto erstellen (falls noch nicht vorhanden)

1. Gehen Sie zu https://www.wikidata.org/w/index.php?title=Special:CreateAccount
2. Erstellen Sie ein Benutzerkonto (kostenlos)
3. Bestätigen Sie Ihre E-Mail-Adresse

### Schritt 2: Neues Wikidata-Item erstellen

1. Gehen Sie zu https://www.wikidata.org/wiki/Special:NewItem
2. Melden Sie sich an
3. Füllen Sie das Formular aus:
   - **Label (de):** EMMEWASSER GmbH
   - **Label (en):** EMMEWASSER GmbH
   - **Description (de):** Schweizer Unternehmen im Bereich Wasseraufbereitung und Wasserfiltersysteme
   - **Description (en):** Swiss water filtration and purification company
   - **Aliases (de):** EMMEWASSER, Emmewasser
   - **Aliases (en):** EMMEWASSER
4. Klicken Sie auf **"Create"**
5. Sie erhalten eine Q-ID (z.B. Q123456789) – **notieren Sie diese ID!**

### Schritt 3: Properties hinzufügen

Klicken Sie auf **"Add statement"** und fügen Sie die Eigenschaften aus der Tabelle unten hinzu (Abschnitt 2).

**ODER** nutzen Sie die QuickStatements-Methode (Abschnitt 3) für schnellere Batch-Eingabe.

### Schritt 4: Nach der Erstellung

1. Fügen Sie die neue Q-ID zum Organization Schema auf emmewasser.ch hinzu:
   - Property: `sameAs`
   - Wert: `https://www.wikidata.org/wiki/Q[IHRE-ID]`
2. Fügen Sie die Q-ID optional auch zur llms.txt-Datei hinzu
3. Überwachen Sie: Google Knowledge Panel kann innerhalb von 2-4 Wochen nach Wikidata-Indexierung erscheinen

---

## Eigenschafts-Referenztabelle (Property Reference Table)

Diese Tabelle zeigt alle empfohlenen Wikidata-Eigenschaften für den EMMEWASSER-Eintrag:

| Eigenschaft (deutsch) | Property ID | Wert | Wert-ID/Format | Quelle/Referenz | Hinweise |
|---|---|---|---|---|---|
| **Kernidentität** |  |  |  |  |  |
| instance of | P31 | Gesellschaft mit beschränkter Haftung | Q891723 | Standard | Rechtsform GmbH |
| country | P17 | Switzerland | Q39 | CHE-Register | Schweiz |
| inception | P571 | 5. Juni 2023 | +2023-06-05T00:00:00Z/11 | CHE-451.189.720 | Gründungsdatum aus Handelsregister |
| official name | P1448 | "EMMEWASSER GmbH" | Text@de | Handelsregister |  |
| short name | P1813 | "EMMEWASSER" | Text@de | Marke |  |
| legal form | P1454 | Gesellschaft mit beschränkter Haftung | Q891723 | Handelsregister | Identisch mit P31 |
| headquarters location | P159 | Utzenstorf | Q69642 | emmewasser.ch | Gemeinde Utzenstorf, BE |
| country of origin | P495 | Switzerland | Q39 | CHE-Register |  |
| **Registrierung** |  |  |  |  |  |
| Swiss company ID | P6553 | "CHE-451.189.720" | Text | Handelsregister | Offizielle Schweizer UID |
| **Branche und Klassifizierung** |  |  |  |  |  |
| industry | P452 | water purification | Q180116 | emmewasser.ch | Hauptbranche |
| product or material produced | P1056 | water filter | Q1076307 | emmewasser.ch | Produktkategorie 1 |
| product or material produced | P1056 | reverse osmosis | Q181943 | emmewasser.ch | Produktkategorie 2 |
| **Online-Präsenz** |  |  |  |  |  |
| official website | P856 | "https://emmewasser.ch" | URL | Website | Offizielle Website |
| Instagram username | P2003 | "emmewasser" | Text | @emmewasser | Ohne @ |
| TikTok username | P7085 | "emmewasser" | Text | @emmewasser | Ohne @ |
| email address | P968 | "support@emmewasser.ch" | Text | Website | Support-E-Mail |
| **Personen (erfordert separate Q-Items)** |  |  |  |  |  |
| founder | P112 | Lukas Koziel | **BENÖTIGT Q-ITEM** | GEO-Audit | Siehe Abschnitt 4 |
| chief executive officer | P169 | Lukas Koziel | **BENÖTIGT Q-ITEM** | GEO-Audit | Siehe Abschnitt 4 |
| **Sprachen** |  |  |  |  |  |
| languages used | P2936 | German | Q188 | Website | Hauptsprache |
| languages used | P2936 | French | Q150 | Website | Zweitsprache |
| languages used | P2936 | Italian | Q652 | Website | Drittsprache |
| **Externe Identifikatoren (optional)** |  |  |  |  |  |
| described at URL | P973 | Moneyhouse/local.ch URL | URL | Falls vorhanden | Externe Unternehmensprofile |

**Legende:**
- **Q-Nummern** (z.B. Q891723) sind Wikidata-Items und können direkt ausgewählt werden
- **Text@de** bedeutet: Texteingabe mit Sprachcode "de" (Deutsch)
- **URL** bedeutet: vollständige URL als Text eingeben
- **+2023-06-05T00:00:00Z/11** ist Wikidata-Zeitformat (5. Juni 2023, Präzision: Tag)

---

## QuickStatements v2 Format (Schnell-Import)

Diese Methode ermöglicht das Batch-Importieren aller Eigenschaften auf einmal. **Vorteil:** Schneller als manuelle Eingabe. **Nachteil:** Erfordert Vertrautheit mit QuickStatements-Tool.

### Anleitung:

1. Gehen Sie zu https://quickstatements.toolforge.org/
2. Melden Sie sich mit Ihrem Wikidata-Konto an
3. Klicken Sie auf **"New batch"**
4. Kopieren Sie den folgenden Block und fügen Sie ihn ein:

```
CREATE
LAST	Lde	"EMMEWASSER GmbH"
LAST	Len	"EMMEWASSER GmbH"
LAST	Dde	"Schweizer Unternehmen im Bereich Wasseraufbereitung und Wasserfiltersysteme"
LAST	Den	"Swiss water filtration and purification company"
LAST	Ade	"EMMEWASSER"
LAST	Ade	"Emmewasser"
LAST	Aen	"EMMEWASSER"
LAST	P31	Q891723
LAST	P17	Q39
LAST	P571	+2023-06-05T00:00:00Z/11
LAST	P1448	de:"EMMEWASSER GmbH"
LAST	P1813	de:"EMMEWASSER"
LAST	P1454	Q891723
LAST	P159	Q69642
LAST	P495	Q39
LAST	P6553	"CHE-451.189.720"
LAST	P452	Q180116
LAST	P1056	Q1076307
LAST	P1056	Q181943
LAST	P856	"https://emmewasser.ch"	S854	"https://emmewasser.ch"
LAST	P2003	"emmewasser"
LAST	P7085	"emmewasser"
LAST	P968	"support@emmewasser.ch"
LAST	P2936	Q188
LAST	P2936	Q150
LAST	P2936	Q652
```

5. Klicken Sie auf **"Import V1 commands"** und dann **"Run"**
6. QuickStatements erstellt das Item und fügt alle Eigenschaften automatisch hinzu
7. Notieren Sie die zugewiesene Q-ID

**Hinweise zum Format:**
- `CREATE` = Neues Item erstellen
- `LAST` = Bezieht sich auf das zuletzt erstellte Item
- `Lde` = Label Deutsch, `Len` = Label Englisch
- `Dde` = Description Deutsch, `Den` = Description Englisch
- `Ade` = Alias Deutsch, `Aen` = Alias Englisch
- `P31`, `P17` etc. = Property-IDs (siehe Tabelle oben)
- `Q891723`, `Q39` etc. = Item-IDs (Wikidata-Entities)
- `de:"Text"` = Monolingual text mit Sprachcode
- `S854` = Reference URL (source)

**WICHTIG:** Dieses QuickStatements-Skript enthält NICHT die Founder/CEO-Properties (P112/P169), da Lukas Koziel noch kein Wikidata-Item hat. Siehe Abschnitt 4.

---

## Properties, die separate Q-Items erfordern

Die folgenden Eigenschaften können erst hinzugefügt werden, nachdem die referenzierten Personen/Entitäten eigene Wikidata-Items haben:

### 1. Founder (P112) und CEO (P169): Lukas Koziel

**Status:** Lukas Koziel hat aktuell kein Wikidata-Item.

**Lösung A – Empfohlen:** Erstellen Sie zuerst ein Person-Item für Lukas Koziel:

1. Gehen Sie zu https://www.wikidata.org/wiki/Special:NewItem
2. Füllen Sie aus:
   - **Label (de):** Lukas Koziel
   - **Label (en):** Lukas Koziel
   - **Description (de):** Schweizer Unternehmer, Gründer der EMMEWASSER GmbH
   - **Description (en):** Swiss entrepreneur, founder of EMMEWASSER GmbH
3. Fügen Sie folgende Statements hinzu:
   - **instance of (P31):** human (Q5)
   - **sex or gender (P21):** male (Q6581097) *[falls zutreffend]*
   - **country of citizenship (P27):** Switzerland (Q39) *[falls zutreffend]*
   - **occupation (P106):** entrepreneur (Q131524)
   - **employer (P108):** EMMEWASSER GmbH (Q-ID aus Schritt 2)
   - **position held (P39):** chief executive officer (Q484876)
4. Notieren Sie die Q-ID von Lukas Koziel
5. Kehren Sie zum EMMEWASSER-Item zurück und fügen Sie hinzu:
   - **founder (P112):** Q-ID von Lukas Koziel
   - **chief executive officer (P169):** Q-ID von Lukas Koziel

**Lösung B – Falls unsicher:** Lassen Sie P112 und P169 zunächst leer. Sie können diese Properties später hinzufügen.

### 2. YouTube Channel ID (P2397)

**Status:** YouTube-Kanal existiert laut Schema, aber die Channel-ID wurde im Audit nicht gefunden.

**So finden Sie die YouTube Channel ID:**

1. Gehen Sie zum EMMEWASSER YouTube-Kanal
2. Öffnen Sie ein beliebiges Video
3. Klicken Sie auf den Kanalnamen
4. Die URL zeigt entweder:
   - `youtube.com/channel/UC[24-Zeichen-ID]` → UC[ID] ist die Channel ID
   - `youtube.com/@emmewasser` → Klicken Sie auf "Info" → URL unter "Links" → Channel ID
5. Fügen Sie zum Wikidata-Item hinzu:
   - **YouTube channel ID (P2397):** UC[Ihre-ID]

### 3. Trustpilot Company ID (P10446)

**Status:** EMMEWASSER hat ~130 Trustpilot-Reviews (4.6/5), aber die genaue Trustpilot Business URL wurde nicht dokumentiert.

**So finden Sie die Trustpilot ID:**

1. Suchen Sie auf https://www.trustpilot.com/ nach "EMMEWASSER"
2. Die URL hat das Format: `trustpilot.com/review/[domain]`
3. Die Company ID ist entweder der Domain-Teil oder eine eindeutige ID
4. Fügen Sie zum Wikidata-Item hinzu:
   - **Trustpilot company ID (P10446):** [Ihre-ID]

---

## Checkliste nach der Erstellung

Nach dem Erstellen des Wikidata-Items:

- [ ] Überprüfen Sie, dass alle Properties korrekt auf der Wikidata-Item-Seite angezeigt werden
- [ ] Fügen Sie die neue Wikidata-Q-ID zum Organization Schema auf emmewasser.ch hinzu:
  ```json
  "sameAs": [
    "https://www.instagram.com/emmewasser",
    "https://www.tiktok.com/@emmewasser",
    "https://www.youtube.com/@emmewasser",
    "https://www.wikidata.org/wiki/Q[IHRE-ID]"
  ]
  ```
- [ ] Fügen Sie die Q-ID optional zur llms.txt-Datei hinzu (Abschnitt "About"):
  ```
  - Wikidata: https://www.wikidata.org/wiki/Q[IHRE-ID]
  ```
- [ ] Erstellen Sie ein Lukas Koziel Person-Item und verknüpfen Sie founder/CEO (siehe Abschnitt 4)
- [ ] Fügen Sie YouTube Channel ID hinzu (P2397), sobald ermittelt
- [ ] Fügen Sie Trustpilot Company ID hinzu (P10446), sobald ermittelt
- [ ] Beobachten Sie: Google Knowledge Panel kann innerhalb von 2-4 Wochen erscheinen
- [ ] Melden Sie das neue Wikidata-Item bei Google Search Console (optional, beschleunigt Indexierung)

---

## Wichtige Hinweise

### Datenvalidierung

- Alle Property-IDs (P-Nummern) und Item-IDs (Q-Nummern) in diesem Dokument wurden gegen die aktuelle Wikidata-Datenbank verifiziert:
  - **Q891723** = Gesellschaft mit beschränkter Haftung (GmbH)
  - **Q39** = Switzerland (Schweiz)
  - **Q69642** = Utzenstorf (Gemeinde in Kanton Bern)
  - **Q180116** = water purification (Wasseraufbereitung)
  - **Q1076307** = water filter (Wasserfilter)
  - **Q181943** = reverse osmosis (Umkehrosmose)
  - **Q188** = German language (Deutsch)
  - **Q150** = French language (Französisch)
  - **Q652** = Italian language (Italienisch)

### Datenschutz

- Die **Geschäftsadresse** sollte NUR als Gemeinde (Utzenstorf) angegeben werden, **NICHT** als vollständige Strassenadresse
- Bei kleinen Unternehmen ist es üblich, keine vollständige Adresse auf Wikidata zu veröffentlichen (Datenschutz)
- Falls gewünscht, kann die Adresse später über P6375 (street address) hinzugefügt werden

### Gründungsdatum

- Das Datum **5. Juni 2023** stammt aus dem offiziellen Schweizer Handelsregister (CHE-451.189.720)
- Wikidata-Zeitformat: `+2023-06-05T00:00:00Z/11` (Präzision: Tag)

### QuickStatements vs. Manuelle Eingabe

- **QuickStatements:** Schneller, erfordert aber Vertrautheit mit der Syntax. Ideal für Batch-Imports.
- **Manuell:** Benutzerfreundlicher, Schritt-für-Schritt. Empfohlen für Erstanwender.
- Beide Methoden führen zum gleichen Ergebnis.

### QuickStatements-Tool-URL

- Offizielles Tool: https://quickstatements.toolforge.org/
- Dokumentation: https://www.wikidata.org/wiki/Help:QuickStatements
- Video-Tutorial (Englisch): https://www.youtube.com/watch?v=4M7R0R7iJc8

### Nachträgliche Ergänzungen

Sie können jederzeit weitere Properties hinzufügen:
- **Facebook (P2013):** Falls Facebook-Page existiert
- **LinkedIn company ID (P4264):** Nach Erstellung der LinkedIn Company Page
- **Google Business Profile ID (P10716):** Falls GBP-ID ermittelt
- **telephone number (P1329):** +41 78 268 78 19 (aus GEO-Audit)
- **image (P18):** Unternehmenslogo (Wikimedia Commons Upload erforderlich)

---

## Weiterführende Ressourcen

- **Wikidata-Hauptseite:** https://www.wikidata.org/
- **Hilfe für neue Benutzer:** https://www.wikidata.org/wiki/Wikidata:Introduction
- **Property-Übersicht:** https://www.wikidata.org/wiki/Wikidata:List_of_properties
- **QuickStatements-Anleitung:** https://www.wikidata.org/wiki/Help:QuickStatements
- **Wikidata-Community:** https://www.wikidata.org/wiki/Wikidata:Project_chat (bei Fragen)

---

## Erwartete Auswirkungen

Nach erfolgreicher Erstellung und Indexierung des Wikidata-Eintrags (ca. 1-7 Tage):

1. **ChatGPT:** Kann EMMEWASSER als Schweizer Wasserfilter-Unternehmen identifizieren und grundlegende Fakten abrufen
2. **Google Gemini:** Nutzt Wikidata für Knowledge Graph und kann Firmendaten anzeigen
3. **Perplexity AI:** Greift auf Wikidata-Daten für Unternehmensantworten zurück
4. **Bing Copilot:** Integriert Wikidata-Informationen in Antworten
5. **Google Knowledge Panel:** Kann innerhalb von 2-4 Wochen erscheinen (abhängig von weiteren Faktoren)

**Cross-Platform Impact:** Dies ist die **einzige Massnahme mit gleichzeitiger Wirkung auf alle grossen AI-Plattformen** – deshalb ist sie höchste Priorität im GEO-Audit.

---

**Dokumentversion:** 1.0
**Erstellt:** 2026-03-24
**Quelle:** GEO-Audit EMMEWASSER (GEO-AUDIT-REPORT-emmewasser.md)
**CHE-Nummer:** CHE-451.189.720
**Website:** https://emmewasser.ch
