# Ravnly – plugin til Claude Code

Markedspladsen **ravnly** med plugin'et **ravnly-live**, der forbinder Claude Code med
[Ravnly](https://pederstudio.github.io/ravnly/) – lokal transskribering af møder på Mac.

Claude kan følge et møde live og løbende skrive referat, beslutninger og opgaver, søge i
tidligere møder og starte eller stoppe Ravnlys live-transskribering.

## Installation

I Claude Code:

```
/plugin marketplace add pederstudio/ravnly-claude
/plugin install ravnly-live@ravnly
```

Kræver Ravnly og Claude Code på en Mac med Apple Silicon. Første gang kan macOS spørge, om
Claude må læse data fra Ravnly – svar ja; det er Ravnlys statusfil (hvor møderne ligger, og om
der optages).

## Andre AI-programmer

Peg MCP-opsætningen (fx i Cursor eller VS Code) på `ravnly-live/bin/ravnly-mcp`.

## Privatliv

Plugin'et kører på din Mac og læser Ravnlys mødefiler. Det, Claude læser, sendes til Anthropic for
at blive behandlet; Ravnly selv sender intet.

Claude er et varemærke tilhørende Anthropic, PBC. Ravnly er ikke tilknyttet, sponsoreret eller
godkendt af Anthropic. Tredjepartslicenser: `ravnly-live/legal/THIRD_PARTY_LICENSES.md`.
