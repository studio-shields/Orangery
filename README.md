# Orangery

Ett kurerat bibliotek av **blueprints** — självständiga specs designade
att klistras in i Claude/Opus-sessioner för att snabbt bygga eller etablera
återkommande saker i nya appar.

Två typer:

- **Feature-blueprints** — något du bygger i koden (datamodell, API,
  UI, system-prompt). Följer 9-sektions-strukturen nedan.
- **Operations-blueprints** — manuella rutiner utanför koden
  (säkerhetschecklista, runbooks, incident response). Följer en struktur
  som passar deras innehåll.

Varje blueprint är en markdown-fil som ska kunna implementeras eller köras
av en annan Opus-session utan att ha sett originalprojektet.

## Hur du använder en blueprint

1. Hitta blueprinten du vill bygga i tabellen nedan.
2. Öppna en ny Claude Code- eller Opus-session i ditt projekt.
3. Klistra in raw-länken till blueprintens `README.md` i prompten,
   tillsammans med:
   > "Implementera denna blueprint i den här appen enligt bygg-ordningen i
   > sektion 7. Anpassa stack-specifika delar till mitt projekt."
4. Opus läser blueprinten, ställer ev. klargörande frågor om din
   arkitektur, och bygger funktionen steg för steg.

Eftersom blueprints är self-contained kan du också ladda ner en, redigera
för din stack, och köra den lokalt.

## Blueprints

| Namn | Typ | Beskrivning | Status | Länk |
|---|---|---|---|---|
| **ticket-master** | feature | Chatta med Opus om utvecklingsidéer → spara samtalet som strukturerad utvecklings-ticket i Postgres. Admin-gated brainstorm-yta + ticket-lista. | `stable` | [`ticket-master/`](./ticket-master/README.md) |
| **security-checklist** | operations | Portabel säkerhetschecklista för solo-grundare/småteam SaaS — MFA, backups, DPA, extern granskning. Fasindelad, taggad per projekttyp (AI/e-post/betalningar/team/EU), med stack-mappning och valfri interaktiv admin-sida. | `stable` | [`security-checklist/`](./security-checklist/README.md) |

**Status-betydelser:**

- `stable` — använd i produktion, beprövad i minst en levande app
- `draft` — komplett spec men ännu inte verifierad i produktion
- `experimental` — under utveckling, kan ändras eller dras tillbaka

## Lägg till en ny blueprint

1. Kopiera [`_template/README.md`](./_template/README.md) till
   `<din-blueprint>/README.md`.
2. Fyll i alla 9 sektioner.
3. Sätt status (`stable` / `draft` / `experimental`) i header.
4. Lägg till en rad i blueprint-tabellen ovan.
5. Öppna PR.

## Konventioner

Varje blueprint är en mapp med en `README.md` och en header som anger
status, typ och stack.

**Feature-blueprints** följer denna 9-sektions-struktur:

1. **Vad är det?** — kort intro, värdet, vem det är för.
2. **Datamodell** — SQL-migrations, tabellscheman, RLS-policies, vilken
   form data har.
3. **System-prompt** — om blueprinten involverar AI, den prompt-text som
   styr modellens beteende. Statisk, kurerad, ingen filläsning.
4. **API-routes** — endpoints med signaturer, auth-gating, exempelkod.
5. **UI** — komponenter, tillstånd, beteende, designkonventioner.
6. **Sid-route** — var i appen funktionen lever, hur den kopplas ihop.
7. **Bygg-ordning** — numrerad sekvens en implementatör följer från noll
   till klart. Varje steg verifierbart för sig.
8. **Inte i v1** — vad som medvetet utelämnas från första versionen.
9. **Sammanfattning på en mening** — TL;DR.

**Operations-blueprints** följer en struktur som passar deras innehåll
(checklistor i faser, runbook-steg, incident-flöden) och flaggar
avvikelsen från 9-sektions-mallen i sin header. De ska fortfarande vara
self-contained och stack-agnostiska där möjligt.

### Designprinciper

- **Markdown-only.** Ingen kod-runtime, inga npm-paket, ingen CLI, inga
  generatorer. Blueprints är specs Opus läser och implementerar.
- **Self-contained.** En blueprint ska kunna implementeras utan att
  läsaren har sett några andra filer i repot.
- **Stack-agnostiska där möjligt, explicita där nödvändigt.** Säg
  "Next.js + Supabase + Anthropic" tydligt i header om så är, men skriv
  beskrivningar så att en utvecklare på en annan stack förstår mappningen.
- **Säkerhet i varje blueprint.** Om en blueprint involverar
  AI/användarinput/uppladdade filer — inkludera en sektion om allowlist,
  auth-gating, rate limits.

## Licens

MIT. Se [LICENSE](./LICENSE).
