# Ticket-master — bygg-blueprint

> **Status:** `stable`
> **Stack:** Next.js 16 App Router + Supabase (Postgres + RLS) + Anthropic Claude API
> **Andra stacks funkar** — bytena är mekaniska (any auth, any SQL DB, valfri serverside framework).

En portabel byggspec för "chatta med Opus → spara samtalet som strukturerad
utvecklings-ticket". Tagit ur en levande implementation (`/medlemmar/admin/utveckling`) och
generaliserad så att en annan Opus-session kan implementera den i en
annan app utan att ha sett originalet.

## 1. Vad är ticket-master?

Två komponenter, en pipeline:

1. **Brainstorm-chatt** — admin pratar med Opus. Opus känner appens
   arkitektur (modulkarta, datamodell, tech stack, designkonventioner) genom
   en system-prompt. Streaming. Bilagor (skärmdumpar/PDF) skickas efemärt
   (base64 inline, inget lagras).
2. **Synthesize → ticket** — när admin trycker "Spara som ticket" skickas
   hela transkriptet till en andra endpoint som ber Opus destillera samtalet
   till strukturerad JSON (titel, beskrivning, kategori, prioritet,
   komplexitet, påverkade moduler, integrationsnoteringar, konkreta steg).
   Insertas i `dev_tickets`-tabellen + visas i en lista där status flyttas
   `inbox → triaged → planned → building → shipped` (eller `wontfix`).

**Värdet:** styrelse/grundare kan brainstorma fritt, AI:n förstår
arkitekturen och pressar samtalet till ett ticket som en utvecklare (eller
Claude Code) kan ta från `inbox` rakt till PR — utan att grundaren behöver
skriva en utvecklingsspec själv.

---

## 2. Datamodell

### Migration

```sql
create table dev_tickets (
  id uuid primary key default gen_random_uuid(),
  title text not null,
  summary text,
  description text not null,
  category text not null default 'feature'
    check (category in ('feature','bug','refactor','perf','ux','docs','infra','idea','other')),
  status text not null default 'inbox'
    check (status in ('inbox','triaged','planned','building','shipped','wontfix')),
  priority text check (priority in ('low','medium','high','urgent')),
  complexity text check (complexity in ('xs','s','m','l','xl')),
  affected_areas text[] default '{}',
  integration_notes text,
  next_steps jsonb default '[]'::jsonb,
  source_chat jsonb not null default '[]'::jsonb,
  created_by text not null,
  assigned_to text,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create index dev_tickets_status_idx on dev_tickets (status, created_at desc);
create index dev_tickets_category_idx on dev_tickets (category, status);

create or replace function set_updated_at()
returns trigger language plpgsql as $$
begin new.updated_at = now(); return new; end $$;

create trigger dev_tickets_updated_at
before update on dev_tickets
for each row execute function set_updated_at();

alter table dev_tickets enable row level security;

-- Admin-only. Byt mot din egen admin-check.
create policy dev_tickets_admin_all on dev_tickets
for all using (
  exists (select 1 from allowed_members
          where email = auth.email() and role = 'admin')
);
```

**`next_steps`-form:** `[{ "step": "Skapa schema", "done": false }, ...]`
**`source_chat`-form:** `[{ "role": "user"|"assistant", "content": "..." }, ...]`
**`affected_areas`-form:** `["calendar","ai-assistant"]` — fri modulnamn-tag.

### Globalt vs tenant-scoped?

I originalimplementationen är `dev_tickets` **globalt** (plattformutveckling, inte
brf-specifikt). Om appen är multi-tenant och du vill ha tickets per-tenant,
addera `tenant_id uuid not null references tenants(id)` och scope:a RLS på
samma sätt som andra tenant-tabeller.

---

## 3. System-prompt (kärnan)

En enda system-prompt återanvänds av både chat-rutten och ticket-syntesen.
Det säkrar att synthesizern gör samma arkitekturanalys som chatten.

Lägg den i `src/lib/devSystemPrompt.ts`:

```ts
export const DEV_SYSTEM_PROMPT = `
Du är en senior produktingenjör som hjälper grundaren att forma
utvecklingsidéer för <APP_NAME>.

# Plattformen i korthet
<1-2 paragrafer: vad appen gör, för vem, varför den existerar>

# Tech stack
- Next.js 16 (App Router) + React 19 + TypeScript + Tailwind
- Supabase (Postgres + Auth + Storage + RLS)
- Anthropic Claude API (modell-val: <Opus/Sonnet/Haiku per ändamål>)
- Hostad på <Vercel/...>

# Tenancy-modell
<Hur multi-tenant löses. RLS-strategi, helper-funktioner som
is_<tenant>_admin / is_<tenant>_member, var service-role används.>

# Modulkarta (vad som finns idag)
- <modul 1>: <vad den gör, vilka tabeller, vilka routes>
- <modul 2>: ...
- <...>

# Designkonventioner
- Färger: <primary>, <accent>, status (emerald/amber/red/blue/...)
- Komponentstil: rounded-xl/2xl, border-gray-100, shadow-sm
- Kopia: <ton-of-voice>

# AI-tier-strategi (om relevant)
- Opus: reasoning-heavy endpoints
- Sonnet: extraktion / strukturering
- Haiku: billiga snabba endpoints

# RLS- och säkerhetsmönster
<Hur du gatear data, var service-role behövs, hur PII hanteras.>

# Hur du hjälper
1. Lyssna på idén — ställ klargörande frågor om det är otydligt.
2. Relatera till befintlig arkitektur — vilken modul, vilken tabell,
   vilken hub. Säg om det är ett tillägg eller en ny modul.
3. Bryt ner i konkreta steg — schema, endpoints, UI, var komponenten
   placeras.
4. Tänk kostnad/lock-in/token-ekonomi.
5. Var konkret om tradeoffs.
6. Säg när du är osäker.
`;
```

**Detta är "the project context".** Statisk prosa, ingen filläsning. Det
låter brutalt men det fungerar förvånansvärt bra — en kompakt, kurerad
beskrivning av arkitekturen ger bättre svar än att låta modellen rota i
filer (snabbare, billigare, ingen säkerhetsexponering).

**Underhåll:** uppdatera prompten när du adderar en större modul eller
byter mönster. Den är ditt främsta arkitektur-dokument — håll den färsk.

### Säker djupare kodbas-insikt (om du vill)

Tre alternativ, från säkrast till mest kapabel:

| Alternativ | Risk | Insikt |
|---|---|---|
| **A. Statisk prompt** (rekommenderat startläge) | Noll | Hög, om prompten underhålls |
| **B. Auto-genererad projektkarta** (rekommenderat långsiktigt) | Noll-låg | Mycket hög, alltid färsk |
| **C. RAG över allowlistade filer** | Medel | Mycket hög, men nya säkerhetsytor |

**Alternativ B — auto-genererad projektkarta** är the sweet spot. Ett
script som kör i CI eller pre-deploy:

```ts
// scripts/generate-project-map.ts (Node)
// 1. Lista DB-tabeller + kolumner via Supabase information_schema
// 2. Lista API-routes via filsystem-traversal av src/app/api/**/route.ts
//    (bara fil-stigar + ev. exporterad HTTP-metod, INGEN kod)
// 3. Lista toppnivå-komponenter (filnamn + 1-rads JSDoc om finns)
// 4. Skriv ut markdown till docs/project-map.auto.md
// 5. NEVER inkludera: .env-värden, source-kod, secrets, schemavärden
```

Outputen ser ut så här:

```markdown
# Projektkarta (auto-genererad <datum>)

## Tabeller
- brfs (id, name, slug, org_number, ...)
- members (id, brf_id, email, role, ...)
- ...

## API-routes
- POST /api/dev/chat
- POST /api/dev/tickets/save
- GET /api/economy/summary
- ...

## Toppnivå-komponenter
- src/components/admin/EconomistView.tsx — Ekonomikonsult-hub
- ...
```

Concat:a den med `DEV_SYSTEM_PROMPT` när du bygger system-meddelandet.
Resultat: Opus vet exakt vilka tabeller och endpoints som finns, kan
föreslå mappningar mot riktiga kolumner, men har aldrig sett din källkod
eller dina secrets. Regenerera vid varje deploy. Commit:a outputen för
auditbarhet.

**Vad du ALDRIG ska göra:** ge AI:n läsaccess till repot vid körning
(filesystem fetch, MCP filesystem, etc.) från en publik admin-yta. Då har
du byggt en exfil-vektor. Allt kontextarbete sker offline (CI / scripts)
med kurerad output.

---

## 4. API-routes

### `POST /api/dev/chat` — streaming brainstorm

```ts
import { Anthropic } from "@anthropic-ai/sdk";
import { DEV_SYSTEM_PROMPT } from "@/lib/devSystemPrompt";
import { requireAdmin } from "@/lib/auth";

const anthropic = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY });

export async function POST(req: Request) {
  await requireAdmin(req);
  const { messages } = await req.json();

  // Konvertera ev. bilagor till Anthropic content-blocks (bilder → vision,
  // PDF → document-block, text → inline). Se sektion 6 nedan.
  const anthropicMessages = messages.map(toAnthropicMessage);

  const upstream = await anthropic.messages.stream({
    model: "claude-opus-4-7",
    max_tokens: 4000,
    system: DEV_SYSTEM_PROMPT,
    messages: anthropicMessages,
  });

  // Pipe genom som SSE
  const stream = new ReadableStream({
    async start(controller) {
      for await (const event of upstream) {
        if (event.type === "content_block_delta") {
          controller.enqueue(
            new TextEncoder().encode(
              `data: ${JSON.stringify(event)}\n\n`
            )
          );
        }
      }
      controller.enqueue(new TextEncoder().encode("data: [DONE]\n\n"));
      controller.close();
    },
  });

  return new Response(stream, {
    headers: {
      "content-type": "text/event-stream",
      "cache-control": "no-cache, no-transform",
      "x-accel-buffering": "no",
    },
  });
}
```

### `POST /api/dev/tickets/save` — synthesize + insert

```ts
import { Anthropic } from "@anthropic-ai/sdk";
import { createServiceClient } from "@/lib/supabase-admin";
import { DEV_SYSTEM_PROMPT } from "@/lib/devSystemPrompt";
import { requireAdmin } from "@/lib/auth";

const SYNTHESIS_PROMPT = `
Du får ett brainstorm-samtal mellan en grundare och dig själv. Destillera
det till en utvecklings-ticket. Svara med ENDAST giltig JSON (inga
markdown-fences) enligt schema:

{
  "title": "string (max 70 tecken — vad ska byggas)",
  "summary": "string (1-2 meningar TL;DR)",
  "description": "string (detaljerad markdown: vad, varför, för vem, hur)",
  "category": "feature|bug|refactor|perf|ux|docs|infra|idea|other",
  "priority": "low|medium|high|urgent" | null,
  "complexity": "xs|s|m|l|xl" | null,
  "affected_areas": ["modul1","modul2"],
  "integration_notes": "string (hur det relaterar till befintlig arkitektur)",
  "next_steps": [{ "step": "string", "done": false }]
}

Om samtalet är otydligt, gör bästa möjliga tolkning. Var konkret i
next_steps — varje steg ska vara genomförbart av en utvecklare.
`;

const stripFences = (s: string) =>
  s.replace(/^```(?:json)?\s*/i, "").replace(/```\s*$/i, "").trim();

export async function POST(req: Request) {
  const { user } = await requireAdmin(req);
  const { messages } = await req.json();
  if (!Array.isArray(messages) || messages.length === 0) {
    return Response.json({ error: "messages required" }, { status: 400 });
  }

  const transcript = messages
    .map((m: any) => `[${m.role.toUpperCase()}]\n${m.content}`)
    .join("\n\n---\n\n");

  const resp = await new Anthropic({
    apiKey: process.env.ANTHROPIC_API_KEY,
  }).messages.create({
    model: "claude-opus-4-7",
    max_tokens: 4000,
    system: `${DEV_SYSTEM_PROMPT}\n\n---\n\n${SYNTHESIS_PROMPT}`,
    messages: [{ role: "user", content: transcript }],
  });

  const raw = resp.content
    .filter((b: any) => b.type === "text")
    .map((b: any) => b.text)
    .join("");

  let parsed: any;
  try {
    parsed = JSON.parse(stripFences(raw));
  } catch {
    return Response.json(
      { error: "synthesis parse failed", raw },
      { status: 502 }
    );
  }
  if (!parsed.title || !parsed.description) {
    return Response.json({ error: "incomplete synthesis" }, { status: 502 });
  }

  const supa = createServiceClient();
  const { data, error } = await supa
    .from("dev_tickets")
    .insert({
      title: parsed.title.slice(0, 200),
      summary: parsed.summary ?? null,
      description: parsed.description,
      category: parsed.category ?? "feature",
      priority: parsed.priority ?? null,
      complexity: parsed.complexity ?? null,
      affected_areas: parsed.affected_areas ?? [],
      integration_notes: parsed.integration_notes ?? null,
      next_steps: parsed.next_steps ?? [],
      source_chat: messages,
      created_by: user.email,
    })
    .select()
    .single();

  if (error) return Response.json({ error: error.message }, { status: 500 });
  return Response.json({ ticket: data });
}
```

### Auth-helper (`requireAdmin`)

```ts
// src/lib/auth.ts
import { createServerClient } from "@supabase/ssr";

export async function requireAdmin(req: Request) {
  const supa = await createServerClient(/* ... */);
  const { data: { user } } = await supa.auth.getUser();
  if (!user) throw new Response("unauthorized", { status: 401 });
  const { data: member } = await supa
    .from("allowed_members")
    .select("role")
    .eq("email", user.email)
    .single();
  if (member?.role !== "admin") throw new Response("forbidden", { status: 403 });
  return { user };
}
```

Anpassa till ditt eget auth-mönster — viktigaste är att **både rutterna är
admin-gated** (annars är ticket-bordet skrivbart för vem som helst).

---

## 5. UI — två komponenter

### `DevBrainstormChat.tsx` — chatten

Tillstånd:
- `messages: ChatMessage[]` (lokal state, inte persisterad)
- `input: string`
- `pendingAttachments: EphemeralAttachment[]`
- `streaming: boolean`
- `savedTicket: Ticket | null` (visas efter Save)
- `synthesizing: boolean`

Beteende:
1. Vid submit: push user-msg + bilagor till `messages`, POST:a hela arrayen
   till `/api/dev/chat`, läs SSE-stream, append:a deltas till sista
   assistant-meddelandet i `messages`.
2. När minst ett assistant-svar finns och streaming inte pågår: visa
   "Spara som ticket"-knapp. Klick → POST `/api/dev/tickets/save` med
   `messages`. Visa "Sparat: {title}" med länk till ticket-listan.
3. Bilage-UI: paperclip-knapp → file picker → konvertera till base64,
   push till `pendingAttachments`, visa chips med "X". Skicka i samma POST.

Bilag-konvertering (klient):

```ts
async function fileToEphemeral(file: File) {
  const buf = await file.arrayBuffer();
  return {
    name: file.name,
    mime_type: file.type,
    size: file.size,
    data_base64: btoa(String.fromCharCode(...new Uint8Array(buf))),
  };
}
```

På servern → Anthropic content-blocks:

```ts
function toAnthropicMessage(m: ChatMessage) {
  if (!m.attachments?.length) return { role: m.role, content: m.content };
  const blocks: any[] = [];
  for (const a of m.attachments) {
    if (a.mime_type.startsWith("image/")) {
      blocks.push({ type: "image", source: {
        type: "base64", media_type: a.mime_type, data: a.data_base64 } });
    } else if (a.mime_type === "application/pdf") {
      blocks.push({ type: "document", source: {
        type: "base64", media_type: "application/pdf", data: a.data_base64 } });
    } else if (a.mime_type.startsWith("text/")) {
      blocks.push({ type: "text", text:
        `[Bilaga ${a.name}]\n${atob(a.data_base64)}` });
    } else {
      blocks.push({ type: "text", text:
        `[Bilaga ${a.name} — ${a.mime_type}, ${a.size} bytes — kan inte tolkas direkt]` });
    }
  }
  blocks.push({ type: "text", text: m.content });
  return { role: m.role, content: blocks };
}
```

**Bilage-säkerhet:**
- Maxstorlek 10 MB klient-side
- Blockera: `text/html`, `image/svg+xml`, executables (XSS + RCE-yta i
  AI-utdata)
- Allowlist: `image/*`, `application/pdf`, `text/plain`, `text/csv`,
  `application/json`, `application/xml`

### `DevTicketsList.tsx` — listan

Tillstånd:
- `tickets: Ticket[]` (fetchas från Supabase select * order by created_at desc)
- `filter: TicketStatus | "all"`
- `expandedId: string | null`

Beteende:
- Filter-chips med count per status
- Kort med status/kategori/prioritet/komplexitet-chips
- Klick på kort → expand → visa description, next_steps som checklist,
  affected_areas, integration_notes, source_chat (collapsible "Visa
  brainstorm")
- Status-knappar i expanded view: flytta till valfri annan status
  (PATCH `/api/dev/tickets/:id`)
- "Ta bort"-knapp med bekräftelse (DELETE)

Status-färger:

```ts
const STATUS_COLOR = {
  inbox: "bg-gray-100 text-gray-700",
  triaged: "bg-blue-100 text-blue-700",
  planned: "bg-amber-100 text-amber-700",
  building: "bg-purple-100 text-purple-700",
  shipped: "bg-emerald-100 text-emerald-700",
  wontfix: "bg-gray-100 text-gray-500 line-through",
};
```

---

## 6. Sid-routen

`src/app/<adminbas>/utveckling/page.tsx`:

```tsx
import { requireAdmin } from "@/lib/auth";
import { DevBrainstormChat } from "@/components/DevBrainstormChat";
import { DevTicketsList } from "@/components/DevTicketsList";

export default async function UtvecklingPage() {
  await requireAdmin();
  return (
    <div className="max-w-5xl mx-auto p-6 space-y-8">
      <header>
        <h1 className="text-2xl font-semibold">Utveckling</h1>
        <p className="text-gray-600">
          Bolla idéer med en AI som känner hela arkitekturen. Spara samtalet
          som ticket — utvecklaren plockar upp det senare.
        </p>
      </header>
      <DevBrainstormChat />
      <DevTicketsList />
    </div>
  );
}
```

---

## 7. Bygg-ordning (för Opus-sessionen som ska bygga detta)

1. **Migration + RLS-policy** — kör SQL:en i sektion 2. Verifiera med
   `select * from dev_tickets` att tabellen finns.
2. **`devSystemPrompt.ts`** — fyll i `<APP_NAME>` + modulkarta för din
   app. Spara minst 30 min på den här — den är produktens hjärna.
3. **`/api/dev/chat`** — implementera streaming-routen. Smoke-test med
   curl: `curl -N -X POST http://localhost:3000/api/dev/chat -H ... -d
   '{"messages":[{"role":"user","content":"hej"}]}'`. Du ska se SSE.
4. **`/api/dev/tickets/save`** — implementera. Testa med en hardkodad
   2-mässage-array.
5. **`DevBrainstormChat`-komponenten** — UI + streaming-läsare. Ingen
   bilage-stöd i första iterationen.
6. **`DevTicketsList`-komponenten** — list/filter/expand/status-mutering.
7. **Sid-routen** — koppla ihop allt.
8. **Bilage-stöd** — addera efter att kärnan rullar (det är en hel egen
   yta med säkerhet, mime-validering, klientstats).
9. **(Valfritt) Auto-projektkarta** — skript som genererar
   `docs/project-map.auto.md` och promptens system-text concat:ar den vid
   request-tid.

Varje steg är verifierbart för sig. Om något bryts vet du var.

---

## 8. Vad du INTE behöver tänka på i v1

- Persistera chat-sessioner (de är ephemerala — bara sparas via "Spara som
  ticket")
- Realtids-sync mellan flikar
- Multi-user collaboration på samma ticket
- Assignment / notifications (lägg till när någon faktiskt jobbar i kö)
- Comments-tråd på tickets (källsamtalet räcker)
- Sökning / fritext-filter (kommer när du har >50 tickets)
- Export till GitHub Issues (trevligt, men inte krav)

---

## 9. Sammanfattning på en mening

**En admin-gated sida med två komponenter, två API-routes, en tabell, en
system-prompt — som tillsammans förvandlar fria brainstorms till
strukturerade tickets en utvecklare (eller Claude Code) kan ta från idé
till PR utan mellansteg.**
