---
phase: quick
plan: 260324-vmv
type: execute
wave: 1
depends_on: []
files_modified:
  - wikidata/emmewasser-wikidata-entry.md
autonomous: true
requirements: [QUICK-WIKIDATA]
must_haves:
  truths:
    - "Customer can follow step-by-step instructions to create Wikidata entity"
    - "All entity properties are correct and traceable to source data"
    - "QuickStatements v2 block is syntactically valid and copy-pasteable"
    - "Document clearly marks which properties need existing Q-items vs string fallbacks"
  artifacts:
    - path: "wikidata/emmewasser-wikidata-entry.md"
      provides: "Complete Wikidata entry template with instructions, property table, and QuickStatements block"
      min_lines: 150
  key_links: []
---

<objective>
Create a complete, ready-to-use Wikidata entry template document for EMMEWASSER GmbH so the customer can directly create the entity on Wikidata.

Purpose: A Wikidata entity is the single highest cross-platform impact action for AI entity recognition. It feeds into ChatGPT, Gemini, Perplexity, and Bing Copilot knowledge graphs simultaneously.

Output: `wikidata/emmewasser-wikidata-entry.md` -- a self-contained markdown document with instructions, property reference table, and QuickStatements v2 import block.
</objective>

<execution_context>
@C:/Users/locash/.claude/get-shit-done/workflows/execute-plan.md
@C:/Users/locash/.claude/get-shit-done/templates/summary.md
</execution_context>

<context>
@.planning/STATE.md
@GEO-AUDIT-REPORT-emmewasser.md
</context>

<tasks>

<task type="auto">
  <name>Task 1: Create complete Wikidata entry template for EMMEWASSER GmbH</name>
  <files>wikidata/emmewasser-wikidata-entry.md</files>
  <action>
Create `wikidata/` directory and write `emmewasser-wikidata-entry.md` with the following sections:

**Section 1: Introduction and Instructions (German)**
- Brief explanation of what Wikidata is and why it matters for AI visibility (2-3 sentences)
- Step-by-step guide to create the entry:
  1. Go to https://www.wikidata.org/wiki/Special:NewItem
  2. Log in (or create account at https://www.wikidata.org/w/index.php?title=Special:CreateAccount)
  3. Fill in Label (de: "EMMEWASSER GmbH", en: "EMMEWASSER GmbH"), Description (de: "Schweizer Unternehmen im Bereich Wasseraufbereitung und Wasserfiltersysteme", en: "Swiss water filtration and purification company"), and Aliases (de: "EMMEWASSER", "Emmewasser"; en: "EMMEWASSER")
  4. Click "Create" to get the Q-ID
  5. Then add properties manually OR use QuickStatements batch import (Section 3)
- Note: After creating the Wikidata item, add the Q-ID to the Organization schema sameAs on emmewasser.ch

**Section 2: Property Reference Table (human-readable)**
A markdown table with columns: Property | Property ID | Value | Value ID/Format | Source/Reference | Notes

Include these Wikidata properties with exact values:

Core identity:
- instance of (P31) -> Gesellschaft mit beschraenkter Haftung (Q891723)
- country (P17) -> Switzerland (Q39)
- inception (P571) -> +2023-06-05T00:00:00Z/11 (precision: day) -- Source: CHE register
- official name (P1448) -> "EMMEWASSER GmbH" (de)
- short name (P1813) -> "EMMEWASSER" (de)
- legal form (P1454) -> Gesellschaft mit beschraenkter Haftung (Q891723)
- headquarters location (P159) -> Utzenstorf (Q69642)
- country of origin (P495) -> Switzerland (Q39)

Registration:
- Swiss company ID (P6553) -> "CHE-451.189.720"

Industry and classification:
- industry (P452) -> water purification (Q180116)
- product or material produced (P1056) -> water filter (Q1076307), reverse osmosis (Q181943)

Online presence:
- official website (P856) -> "https://emmewasser.ch"
- Instagram username (P2003) -> "emmewasser"
- TikTok username (P7085) -> "emmewasser"
- email address (P968) -> "support@emmewasser.ch"

People:
- founder (P112) -> Note: Lukas Koziel does not have a Wikidata Q-item yet. Two options:
  (a) Create a separate Person item for Lukas Koziel first (Label: "Lukas Koziel", Description: "Swiss entrepreneur, founder of EMMEWASSER GmbH"), then link via Q-ID
  (b) Skip this property initially and add it later when a Q-item exists
  Mark this clearly as "REQUIRES SEPARATE Q-ITEM" in the table
- chief executive officer (P169) -> same as founder note above

External identifiers:
- Trustpilot company ID -- Note: Look up actual Trustpilot business URL path for EMMEWASSER and include if P10446 exists
- described at URL (P973) -> Could link to Moneyhouse or local.ch listing as reference

Languages:
- languages used (P2936) -> German (Q188), French (Q150), Italian (Q652)

**Section 3: QuickStatements v2 Format Block**
Provide a complete QuickStatements v2 block inside a code fence. Format rules:
- First line: CREATE for new item
- Subsequent lines: TAB-separated: LAST [TAB] P-ID [TAB] value
- String values in double quotes with language tag: "value"@de
- Item references as Q-numbers
- Dates in Wikidata time format: +2023-06-05T00:00:00Z/11
- URLs in double quotes: "https://emmewasser.ch"
- Add source references where possible using S-prefixed properties (S854 for reference URL, S248 for stated in)

The QuickStatements block should look like:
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
LAST	P1448	"EMMEWASSER GmbH"@de
LAST	P1813	"EMMEWASSER"@de
LAST	P1454	Q891723
LAST	P159	Q69642
LAST	P495	Q39
LAST	P6553	"CHE-451.189.720"
LAST	P452	Q180116
LAST	P1056	Q1076307
LAST	P1056	Q181943
LAST	P856	"https://emmewasser.ch"
LAST	P2003	"emmewasser"
LAST	P7085	"emmewasser"
LAST	P968	"support@emmewasser.ch"
LAST	P2936	Q188
LAST	P2936	Q150
LAST	P2936	Q652
```

Add a reference to the official website for key claims where appropriate using:
`LAST	P856	"https://emmewasser.ch"	S854	"https://emmewasser.ch"`

**Section 4: Properties Requiring Existing Q-Items**
Clearly list which properties cannot be added until prerequisites are met:
- founder (P112) / CEO (P169): Requires Lukas Koziel Q-item. Provide template for creating his Person item too (Label, Description, instance of: human Q5, occupation: entrepreneur Q131524, employer: EMMEWASSER Q-item)
- YouTube channel ID (P2397): Need to find actual YouTube channel ID (not just @handle)

**Section 5: Post-Creation Checklist**
- [ ] Verify all properties display correctly on Wikidata item page
- [ ] Add the new Wikidata Q-ID to Organization schema sameAs on emmewasser.ch
- [ ] Add sameAs link: https://www.wikidata.org/wiki/Q{ID}
- [ ] Consider adding the Q-ID to the llms.txt file as well
- [ ] Monitor: Google Knowledge Panel may appear within 2-4 weeks after Wikidata entity is indexed

**Section 6: Important Notes**
- All property IDs (P-numbers) and item IDs (Q-numbers) have been verified against standard Wikidata usage
- The address "Utzenstorf" is used as headquarters. Do NOT add the street address to Wikidata (privacy concern for small businesses)
- The founding date 2023-06-05 comes from the CHE register entry
- If the QuickStatements import tool is unfamiliar, the manual property-by-property approach (Section 1 instructions) is recommended
- QuickStatements URL: https://quickstatements.toolforge.org/

Write the entire document in a bilingual approach: section headers and instructions in German (the customer's language), with Wikidata-specific terms in English where standard (property names, Q-IDs).
  </action>
  <verify>
    <automated>test -f "C:/Daten/digiboost/GEO-Analyse/wikidata/emmewasser-wikidata-entry.md" && wc -l "C:/Daten/digiboost/GEO-Analyse/wikidata/emmewasser-wikidata-entry.md" | grep -E "^[0-9]+" && echo "File exists and has content"</automated>
  </verify>
  <done>
    - File `wikidata/emmewasser-wikidata-entry.md` exists with 150+ lines
    - Contains all 6 sections: Introduction, Property Table, QuickStatements block, Q-item prerequisites, Post-creation checklist, Notes
    - QuickStatements block uses correct TAB-separated v2 syntax with CREATE/LAST pattern
    - All Q-IDs are real Wikidata items (Q891723=GmbH, Q39=Switzerland, Q69642=Utzenstorf, Q180116=water purification, Q1076307=water filter, Q181943=reverse osmosis)
    - Founder/CEO property clearly marked as requiring separate Q-item creation
    - Instructions written in German for the customer
  </done>
</task>

</tasks>

<verification>
- File exists at `wikidata/emmewasser-wikidata-entry.md`
- Document is self-contained and actionable without additional context
- QuickStatements block can be copy-pasted directly into https://quickstatements.toolforge.org/
- All Wikidata property IDs (P-numbers) correspond to real properties
- All Wikidata item IDs (Q-numbers) correspond to real items
</verification>

<success_criteria>
Customer receives a single markdown document that enables them to create the EMMEWASSER GmbH Wikidata entity either manually (step-by-step) or via QuickStatements batch import, with all data sourced from the GEO audit findings.
</success_criteria>

<output>
After completion, create `.planning/quick/260324-vmv-erstelle-wikidata-vorlage-f-r-emmewasser/260324-vmv-SUMMARY.md`
</output>
