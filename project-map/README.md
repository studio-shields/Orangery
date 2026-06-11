# Project-map — bygg-blueprint

> **Status:** `draft`
> **Typ:** feature (build-time + request-time)
> **Stack:** Postgres + valfri serverside framework (exempel: Next.js App Router + Supabase). Mönstret är portabelt — DB-introspektion och route-traversal mappas mekaniskt till andra stacks.

En auto-genererad projektkarta (`docs/project-map.auto.md`) som
kompletterar din statiska AI-system-prompt med **alltid färska** strukturella
signaler: tabellnamn + kolumner, API-routes, toppnivå-komponenter.
Genereras vid build/CI, concat:as med system-prompten vid request-tid.

Resultat: Opus vet exakt vilka tabeller och endpoints som finns, kan
föreslå mappningar mot riktiga kolumner — men har **aldrig sett din
källkod, dina secrets, eller din data**. Allt kontextarbete sker offline
med kurerad output.

## 1. Vad är det?

`ticket-master/README.md` sektion 3 nämner detta som "Alternativ B" och
beskriver värdet kort. Denna blueprint specificerar hela mönstret.

Två tidpunkter, en datafil:

1. **Build/CI-tid** — ett Node-script kör mot din databas (introspektion
   via en `security definer`-RPC) och ditt filsystem (route- och
   komponentskanning), och skriver markdown till `docs/project-map.auto.md`.
2. **Request-tid** — din AI-system-prompt-byggare läser den committed
   markdownen (eller importerar den som strängmodul) och concat:ar den
   under den statiska system-prompten.

**Värdet:**

- AI:n känner alltid till nya tabeller/routes utan att du manuellt
  uppdaterar prompten
- Inga runtime-filesystem-access — eliminerar exfiltrations-vektor
- Outputen är commit:ad → fullt auditbar diff vid varje deploy
- Funkar för vilken AI-feature som helst (ticket-master, agentlika
  endpoints, RAG-grounding, kod-suggestion) — det är en delad
  context-leverantör

**Använd inte om:** appen har < 5 tabeller eller ändras sällan — statisk
prompt räcker. Värdet kommer när schemat rör sig snabbare än din vilja att
uppdatera prompten.

## 2. Datamodell

### Output-format (`docs/project-map.auto.md`)

```markdown
# Projektkarta (auto-genererad 2026-06-09)

> Genererad av `scripts/generate-project-map.ts`. Innehåller ENDAST
> publika strukturella signaler (tabell-/kolumnnamn, route-paths,
> komponentnamn). Aldrig source code, secrets eller data.

## Tabeller
- dev_tickets (id, title, status, category, created_at, ...)
- members (id, brf_id, email, role, ...)
- ...

## API-routes
- GET /api/economy/summary
- POST /api/dev/chat
- POST /api/dev/tickets/save
- ...

## Toppnivå-komponenter
- src/components/admin/EconomistView.tsx — Ekonomikonsult-hub
- src/components/DevBrainstormChat.tsx — brainstorm-chat med Opus
- ...
```

Stabil struktur. Diff på filen efter varje deploy = sammanfattning av
arkitekturändringar — användbart även utanför AI-kontexten.

### Introspekt-RPC

Att querya `information_schema` direkt från service-role-klienten funkar
men exponerar mer än nödvändigt. En `security definer`-funktion låter dig
låsa exakt vad som returneras:

```sql
create or replace function introspect_public_schema()
returns jsonb language sql security definer set search_path = public as $$
  select jsonb_agg(
    jsonb_build_object(
      'table', t.table_name,
      'columns', (
        select jsonb_agg(
          jsonb_build_object('name', c.column_name, 'type', c.data_type)
          order by c.ordinal_position
        )
        from information_schema.columns c
        where c.table_schema = 'public' and c.table_name = t.table_name
      )
    )
    order by t.table_name
  )
  from information_schema.tables t
  where t.table_schema = 'public' and t.table_type = 'BASE TABLE';
$$;

revoke execute on function introspect_public_schema() from anon, authenticated;
-- Endast service-role (CI/build) anropar den.
```

## 3. System-prompt — integration

```ts
// src/lib/aiSystemPrompt.ts
import { DEV_SYSTEM_PROMPT } from "./devSystemPrompt";
import projectMap from "../../docs/project-map.auto.md?raw"; // Vite/Next bundler-raw-import

export function buildSystemPrompt(extras?: string) {
  return [
    DEV_SYSTEM_PROMPT,
    "---",
    projectMap,
    extras ?? "",
  ].filter(Boolean).join("\n\n");
}
```

Använd `buildSystemPrompt()` i varje AI-endpoint istället för
`DEV_SYSTEM_PROMPT` direkt. Då plockar **alla** AI-features upp den färska
kartan automatiskt.

Om din bundler inte stödjer `?raw`-import: läs filen vid serverstart med
`fs.readFileSync(...)` och cacha — markdownen är liten (typ < 50 KB) och
ändras bara mellan deploys.

## 4. API-routes

N/A. Detta är build-time + request-time-integration, inga egna endpoints.

> Anti-mönster: skriv **aldrig** en endpoint som genererar projektkartan
> on-demand från användarrequest. Då har du byggt en
> tabell-introspekt-yta. Generation tillhör CI, output är commit:ad.

## 5. UI

N/A.

## 6. Sid-route

N/A.

## 7. Bygg-ordning

1. **RPC i databasen.** Kör SQL från sektion 2. Verifiera med
   `select introspect_public_schema()` som service-role.
2. **Generation-script** — `scripts/generate-project-map.ts`:

   ```ts
   import { createClient } from "@supabase/supabase-js";
   import { readdir, readFile, writeFile } from "node:fs/promises";
   import { join } from "node:path";

   const ROOT = process.cwd();
   const SRC_API = "src/app/api";
   const SRC_COMPONENTS = "src/components";
   const OUT_PATH = "docs/project-map.auto.md";

   // Tabeller att utesluta — t.ex. interna queue-tabeller vars existens
   // inte tillför AI-kontext. Behåll tom som default.
   const TABLE_BLOCKLIST = new Set<string>([]);

   async function listTables() {
     const supa = createClient(
       process.env.SUPABASE_URL!,
       process.env.SUPABASE_SERVICE_ROLE_KEY!,
     );
     const { data, error } = await supa.rpc("introspect_public_schema");
     if (error) throw error;
     return (data ?? []).filter((t: any) => !TABLE_BLOCKLIST.has(t.table));
   }

   async function walkRoutes(dir: string, base = ""): Promise<string[]> {
     const out: string[] = [];
     const entries = await readdir(join(ROOT, dir), { withFileTypes: true })
       .catch(() => []);
     for (const e of entries) {
       const full = join(dir, e.name);
       const rel = join(base, e.name);
       if (e.isDirectory()) {
         out.push(...(await walkRoutes(full, rel)));
       } else if (e.name === "route.ts" || e.name === "route.js") {
         const body = await readFile(join(ROOT, full), "utf8");
         for (const m of ["GET", "POST", "PATCH", "PUT", "DELETE"]) {
           if (new RegExp(`export\\s+async\\s+function\\s+${m}\\b`).test(body)) {
             out.push(`${m} /api/${base.replace(/\\\\/g, "/")}`);
           }
         }
       }
     }
     return out;
   }

   async function listComponents(dir: string): Promise<string[]> {
     const entries = await readdir(join(ROOT, dir), { withFileTypes: true })
       .catch(() => []);
     const out: string[] = [];
     for (const e of entries) {
       if (!e.isFile() || !e.name.endsWith(".tsx")) continue;
       const body = await readFile(join(ROOT, dir, e.name), "utf8");
       const m = body.match(/^\/\*\*\s*\n?\s*\*?\s*(.+?)\s*(?:\n|\*\/)/m);
       const desc = m?.[1]?.replace(/\*+\s*/g, "").trim();
       out.push(`${join(dir, e.name)}${desc ? ` — ${desc}` : ""}`);
     }
     return out;
   }

   async function main() {
     const [tables, routes, comps] = await Promise.all([
       listTables(),
       walkRoutes(SRC_API),
       listComponents(SRC_COMPONENTS),
     ]);
     const date = new Date().toISOString().slice(0, 10);
     const md = [
       `# Projektkarta (auto-genererad ${date})`,
       "",
       "> Genererad av `scripts/generate-project-map.ts`. Innehåller",
       "> ENDAST publika strukturella signaler (tabell-/kolumnnamn,",
       "> route-paths, komponentnamn). Aldrig source code, secrets, data.",
       "",
       "## Tabeller",
       ...tables.map((t: any) =>
         `- ${t.table} (${t.columns.map((c: any) => c.name).join(", ")})`),
       "",
       "## API-routes",
       ...routes.sort().map((r) => `- ${r}`),
       "",
       "## Toppnivå-komponenter",
       ...comps.sort().map((c) => `- ${c}`),
       "",
     ].join("\n");
     await writeFile(OUT_PATH, md);
     console.log(`Wrote ${OUT_PATH}`);
   }

   main().catch((e) => { console.error(e); process.exit(1); });
   ```

3. **Lokalt smoke-test.** Kör `tsx scripts/generate-project-map.ts` med
   service-role-key i env. Kontrollera att outputen ser rimlig ut, att
   inga values eller PII läckt med.
4. **Commit:a första kartan** — `docs/project-map.auto.md` ska vara
   versionshanterad, både för auditbarhet och för att bundler-imports
   inte ska fallera vid första bygget.
5. **Wire in i prompt-byggaren** — skapa `buildSystemPrompt()` från
   sektion 3, byt ut alla `system: DEV_SYSTEM_PROMPT` mot
   `system: buildSystemPrompt()`.
6. **CI-steg.** Lägg in i deploy-pipen (eller pre-commit):

   ```yaml
   # .github/workflows/regen-project-map.yml (exempel)
   - name: Regenerate project map
     env:
       SUPABASE_URL: ${{ secrets.SUPABASE_URL }}
       SUPABASE_SERVICE_ROLE_KEY: ${{ secrets.SUPABASE_SERVICE_ROLE_KEY }}
     run: |
       pnpm tsx scripts/generate-project-map.ts
       if ! git diff --quiet docs/project-map.auto.md; then
         git config user.email "ci@example.com"
         git config user.name "CI"
         git add docs/project-map.auto.md
         git commit -m "chore: regenerate project map"
         git push
       fi
   ```

7. **Verifiering.** Lägg till en ny tabell i en migration, deploya,
   kontrollera att nästa AI-chat nämner den korrekt.

### Stack-mappning för andra stacks

| Komponent | Postgres + Next.js (referens) | Mappa till |
|---|---|---|
| DB-introspektion | `information_schema` via `security definer`-RPC | MySQL: samma `information_schema`. SQLite: `sqlite_master`. Mongo: `db.getCollectionInfos()`. |
| Route-skanning | `src/app/api/**/route.ts` regex | Express: AST-skanna `app.METHOD(...)`-anrop. FastAPI: skanna `@router.METHOD`. Rails: parse `routes.rb`. |
| Komponentskanning | filsystem + JSDoc-extract | Vue/Svelte: samma men ändra glob + comment-format. |

Principen är konstant: läs strukturen, aldrig värden eller body.

## 8. Inte i v1

- **Skriva ut RLS-policy-bodies** — säg "RLS enabled on X", inte själva
  policyn. Policies kan innehålla emails/strängar du inte vill exponera.
- **Index, constraints, triggers** — strukturellt relevanta men gör
  outputen brusig. Lägg till om en konkret prompt-svaghet kräver det.
- **TypeScript-typer / Zod-scheman** — duplicerar tabell-info; börja
  enkelt.
- **Per-route input/output-scheman** — värdefullt men kräver
  TypeScript-introspektion, en helt egen yta.
- **Storage-buckets, edge functions, queue-topics** — addera när de blir
  arkitektur-kritiska.
- **Internationalisering av sektionsrubrikerna** — håll dem konstanta så
  att system-prompten alltid kan referera dem deterministiskt.

## 9. Sammanfattning på en mening

**Ett build-time-script + en commit:ad markdownfil + en
`buildSystemPrompt()`-funktion som ger AI:n alltid färsk kunskap om
appens tabeller, routes och komponenter — utan att någonsin ge runtime
filesystem- eller schema-access.**
