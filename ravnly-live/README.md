# Ravnly live – Claude-plugin

Forbinder Claude Code med Ravnly, en lokal transskriberingsapp til Mac. Claude kan følge et
møde, mens det foregår, og løbende lave det, du beder om (referat, beslutningslog, opgaver …),
søge i tidligere møder og starte eller stoppe Ravnlys live-transskribering.

Alt kører på din Mac: Claude starter plugin'ets lille program `ravnly-mcp`, som læser Ravnlys
mødefiler, og beder Ravnly starte eller stoppe live via `ravnly://`. Det, Claude læser, sendes dog
til Claude for at blive behandlet – fortæl mødedeltagerne, at mødet optages.

**Installation:** brug KOPIÉR OPSÆTNING i Ravnlys live-fane, og indsæt de to linjer i Claude Code:

```
/plugin marketplace add pederstudio/ravnly-claude
/plugin install ravnly-live@ravnly
```

Kræver Ravnly og Claude Code. Første gang kan macOS spørge, om Claude må læse data fra Ravnly –
svar ja; det er Ravnlys statusfil (hvor møderne ligger, og om der optages).

**Andre AI-programmer (Cursor, VS Code …):** peg MCP-opsætningen på `bin/ravnly-mcp` i plugin'et.

**Brug:** "følg mødet og lav et løbende referat", "hvad besluttede vi i fredags?",
"start optagelsen".

Claude er et varemærke tilhørende Anthropic, PBC. Ravnly er ikke tilknyttet, sponsoreret eller
godkendt af Anthropic.
