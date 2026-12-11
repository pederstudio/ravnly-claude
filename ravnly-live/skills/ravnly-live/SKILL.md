---
name: ravnly-live
description: Arbejd med møder, som Ravnly transskriberer lokalt på Mac'en – følg et møde live, mens det foregår, og lav løbende det, brugeren beder om (referat, beslutningslog, opgaver, spørgsmål …), besvar spørgsmål om tidligere møder, og start/stop Ravnlys live-transskribering. Brug når brugeren siger fx "følg mødet", "lav et løbende referat", "hvad blev der sagt/besluttet i mødet i fredags", "find mødet hvor vi talte om …", "start optagelsen" eller "stop optagelsen", eller nævner Ravnly.
---

# Ravnly live

Ravnly transskriberer møder lokalt og skriver hvert møde som en .md-fil, der vokser, mens der
tales. Du arbejder med møderne gennem Ravnlys MCP-værktøjer (serveren hedder `ravnly`; i Claude
Code fx `mcp__plugin_ravnly-live_ravnly__vent_paa_nyt`). Er værktøjerne udskudte, så hent dem med
ToolSearch ("ravnly"). Første gang kan macOS spørge brugeren, om Claude må læse data fra Ravnly
(Ravnlys statusfil) – sig, at det er nødvendigt for at finde møderne.

| Værktøj | Bruges til |
|---|---|
| `status` | Kører Ravnly, optages der, hvilket møde er aktuelt |
| `vent_paa_nyt` | Følg et møde live: venter og returnerer kun det nye |
| `laes_moede` | Læs et helt møde (eller fra et tidspunkt) |
| `find_moeder` | List møder eller søg på tværs af dem |
| `gem_noter` / `hent_noter` | Gem/hent din egen tekst ved siden af mødet (`<møde>.<navn>.md`) |
| `start_live` / `stop_live` | Start/stop Ravnlys live-transskribering |

## Grundregler

- **Kun det, der faktisk er sagt.** Skeln mellem beslutninger, forslag og løse idéer, og skriv
  hvem ("Mig" = brugeren selv, "Andre" = computerlyden), når det betyder noget. Gæt ikke navne.
- **Privatliv – sig det én gang** første gang i sessionen, du læser et møde: "Transskriptionen
  sendes til Claude for at blive behandlet. Mødedeltagerne bør vide, at mødet optages."
- **Start/stop kun på udtrykkelig opfordring** fra brugeren – aldrig af dig selv.
- **AI-mærkningen bliver stående.** `gem_noter` sætter selv en linje øverst om, at teksten er
  lavet af AI ud fra en maskingenereret transskription. Fjern den ikke, når du skriver filen om.
- **Svar på brugerens sprog.** Mødet kan være på dansk, også med dialekt og uden tegnsætning.

## Spørgsmål om møder

1. `find_moeder` med søgeord (og evt. `fra_dato`/`til_dato`) – eller uden for de nyeste.
2. `laes_moede` på de relevante møder (brug `fra`, hvis svaret er afkortet).
3. Svar kort med kilde: mødets navn og tidsstempel, fx "(Møde 2026-11-06 10.00, 00:14:32)".

## Følg et møde live

Brugerens **formål** er det, der skal laves undervejs, fx "løbende referat", "beslutninger og
opgaver", "spørgsmål vi ikke fik svar på". Mangler det, så spørg kort én gang. Resultatet
gemmes som `gem_noter(navn=<kort navn for formålet, fx "referat">)` – det er den fil, brugeren
følger med i.

Et langt møde må ikke fylde din kontekst. Derfor er du **dirigent** og følger ikke selv mødet:

1. `status`. Optages der ikke, så sig det og spørg, om du skal starte optagelsen (`start_live`)
   eller følge det seneste møde.
2. Sig én linje til brugeren: hvilket møde, formålet og filen, der opdateres
   (`<møde>.<navn>.md` ved siden af mødet). Skriv derefter intet, før mødet er slut.
3. Start en **segmentagent** (Agent-værktøjet, `general-purpose`) med briefen herunder og
   `til` = nu + 600 sekunder (`date +%s` + 600). Afslut din tur.
4. Når agenten melder tilbage:
   - `skift` → start næste segment med det samme (nyt `til`), uden at skrive til brugeren.
   - `besked` → giv `besked` videre til brugeren ordret (fx et link), og start straks næste
     segment med samme `til`.
   - `afsluttet` → afslut som beskrevet nedenfor (eller som formålets skill siger), og giv
     brugeren et kort resumé og filens sti.
   - fejl → fortæl det kort, og spørg om du skal fortsætte.

**Brief til segmentagenten** (udfyld <…>; hele teksten er prompten):

> Du følger et møde live via Ravnlys MCP-værktøjer (hent dem med ToolSearch "ravnly", hvis de er
> udskudte). Møde: `<mødenavn>`. Formål: <brugerens formål>. Resultatfil: navn `<navn>`.
> 1. `hent_noter(moede, "arbejdsnotat")` og `hent_noter(moede, "<navn>")` – det er hvor langt
>    arbejdet er nået. Ingen af dem? Så starter du forfra.
> 2. Gentag: `vent_paa_nyt(moede="<mødenavn>", laeser="<laeser>", til=<til>)`.
>    - `nyt`: indarbejd de nye afsnit i resultatet. Gem med `gem_noter(moede, "<navn>", …)`,
>      når der er en meningsfuld ændring (ikke for hver sætning), og hold `arbejdsnotat`
>      opdateret med det, en efterfølger skal vide (åbne tråde, hvem der er hvem, beslutninger
>      på vej). Skriv kun det, der er sagt.
>    - `timeout`: kald igen.
>    - `skift` eller `afsluttet`: gem resultat og arbejdsnotat, og stop.
> 3. Skriv intet til brugeren. Svar til sidst med én linje JSON:
>    `{"aarsag": "skift|afsluttet|besked", "besked": null, "gemt": <antal gem>, "fejl": null}`.

`<laeser>` er "ravnly-live" (eller formålets skill-navn). Brug den samme i alle segmenter, så
hvert afsnit kun læses én gang. Følger flere formål samme møde, så giv dem hver sin `laeser`.

### Formål, der er en anden skill

Er formålet en anden skill (fx `brugerrejse-fra-moede`, der tegner en brugerrejse i FigJam),
så gør du dens opsætning først (det, dens SKILL.md siger skal ske, før mødet følges – fx at få
et board-link), og tilføjer i briefen:

> Indlæs skill'en `<skill>` (Skill-værktøjet), og følg dens afsnit om "én opdatering" for hvert
> svar med `nyt` i stedet for punkt 2's gem-regler. Kontekst: <det, skill'en skal bruge, fx
> mødefil, board-link, sessionsmappe>. Siger skill'en, at noget skal gives til brugeren med det
> samme, så stop segmentet og svar med `aarsag` "besked" og teksten i `besked`.

Ved `afsluttet` følger du skill'ens afslutning.

## Uden underagenter (fx Claude Desktop)

Følg mødet i samme samtale med `vent_paa_nyt`, men gem resultat og arbejdsnotat ofte. Når
samtalen bliver lang, så sig til brugeren, at en ny samtale kan fortsætte med "fortsæt med at
følge mødet" – den henter arbejdsnotatet og læser videre, hvor du slap.

## Eksempler på formål

- "Løbende referat med beslutninger og opgaver (hvem, hvad, hvornår)."
- "Beslutningslog: kun beslutninger, med tidsstempel."
- "Saml kundens ønsker og bekymringer."
- Vi bruger det selv til at tegne en brugerrejse live i FigJam – et eget formål bygget ovenpå.
