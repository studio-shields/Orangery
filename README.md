# Orangery

Ett kurerat bibliotek av **feature-blueprints** — självständiga specs
designade att klistras in i Claude/Opus-sessioner för att snabbt bygga
återkommande funktioner i nya appar.

Varje blueprint är en markdown-fil som beskriver allt en annan Opus-session
behöver för att implementera funktionen rakt av — datamodell, system-prompt,
API-routes, UI-komponenter, bygg-ordning, säkerhetsöverväganden — utan att
ha sett originalprojektet.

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

| Namn | Beskrivning | Status | Länk |
|---|---|---|---|
| **ticket-master** | Chatta med Opus om utvecklingsidéer → spara samtalet som strukturerad utvecklings-ticket i Postgres. Admin-gated brainstorm-yta + ticket-lista. | `stable` | [`ticket-master/`](./ticket-master/README.md) |
| **admin-gate** | `allowed_members`-tabell + `is_admin()`-DB-funktion + `requireAdmin()`-middleware. Den minsta möjliga primitiven varje admin-gated feature vilar på. | `stable` | [`admin-gate/`](./admin-gate/README.md) |
| **project-map** | Auto-genererad `docs/project-map.auto.md` med tabeller/routes/komponenter, concat:as med AI-system-prompten. Alltid färsk kontext utan att ge AI:n runtime filesystem-access. | `draft` | [`project-map/`](./project-map/README.md) |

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

Varje blueprint är en mapp med en `README.md` som följer denna
9-sektions-struktur:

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
