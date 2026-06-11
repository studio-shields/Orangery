# Admin-gate — bygg-blueprint

> **Status:** `stable`
> **Typ:** feature
> **Stack:** Supabase (Auth + Postgres + RLS) + valfri serverside framework. Mönstret är portabelt — allowlist-tabell + middleware fungerar på alla stacks.

Den minsta möjliga grunden för admin-gating: en `allowed_members`-tabell,
en `is_admin()`-DB-funktion, och ett par middleware-helpers
(`requireAuth`, `requireAdmin`). Varje annan blueprint som säger
"admin-gated" förutsätter något i den här stilen.

Liten yta, hög hävstång — bygger du fler admin-features senare slipper du
återuppfinna detta varje gång.

## 1. Vad är det?

Authorization separat från authentication:

- **Authentication** (vem är du?) — Supabase Auth, gjort.
- **Authorization** (vad får du göra?) — denna blueprint.

Tre delar:

1. **`allowed_members`-tabell** — radlista över emails med roller
   (`admin` / `member`). Sanningskälla. Editas via SQL eller en valfri
   liten admin-UI.
2. **`is_admin(email)`-funktion** — DB-side helper som RLS-policies kan
   referera från andra tabeller.
3. **`requireAuth` / `requireAdmin`-helpers** — server-side guards som
   API-routes och sid-routes anropar för att kasta 401/403.

### Tradeoffs vs alternativen

| Alternativ | Fördel | Nackdel |
|---|---|---|
| **`allowed_members`-tabell** (denna) | Inspekterbar via dashboard. Inga JWT-refreshes. Lätt att seeda från env. RLS-vänlig. | Extra DB-tabell att underhålla. |
| **Roll-enum på `users`-tabellen** | En tabell mindre. | Behöver migration vid rollförändring för seedade users. |
| **Supabase custom claims i JWT** | Snabb (ingen DB-roundtrip per request). | Kräver JWT-refresh vid rollbyte. Svårare att inspektera. |
| **Env-variabel med admin-emails** | Noll DB-yta. | Inte audit:bart, ingen UI, deploy krävs för ändring. |

`allowed_members` är det säkra default-valet för småteam (< 50 admins,
sällan ändringar). Byt till JWT-claims om varje request gör admin-check
och DB-roundtripen syns i p95.

## 2. Datamodell

```sql
create table allowed_members (
  email text primary key,
  role text not null default 'member'
    check (role in ('admin', 'member')),
  added_by text,
  added_at timestamptz not null default now()
);

-- Snabb lookup för guards.
create index allowed_members_role_idx on allowed_members (role);

-- DB-side helper. Andra tabellers RLS-policies refererar den.
create or replace function is_admin(check_email text)
returns boolean
language sql stable security definer set search_path = public as $$
  select exists (
    select 1 from allowed_members
    where email = check_email and role = 'admin'
  );
$$;

-- Bekvämlighets-overload för 'mig själv'.
create or replace function is_admin()
returns boolean
language sql stable security definer set search_path = public as $$
  select is_admin(auth.email());
$$;

revoke execute on function is_admin(text) from anon, authenticated;
grant execute on function is_admin() to authenticated;

-- RLS — bara admins ser och redigerar listan.
alter table allowed_members enable row level security;

create policy allowed_members_admin_select on allowed_members
for select to authenticated using (is_admin());

create policy allowed_members_admin_insert on allowed_members
for insert to authenticated with check (is_admin());

create policy allowed_members_admin_update on allowed_members
for update to authenticated using (is_admin()) with check (is_admin());

create policy allowed_members_admin_delete on allowed_members
for delete to authenticated using (is_admin());
```

### Bootstrap — den första admin:en

Klassiska hönan-och-ägget-problemet: ingen kan inserta i tabellen utan
att vara admin, men ingen är admin förrän någon inserterats.

Lösningen är en seed:ad rad via service-role i en migration:

```sql
-- supabase/migrations/<timestamp>_seed_first_admin.sql
insert into allowed_members (email, role, added_by)
values ('din-email@exempel.se', 'admin', 'seed')
on conflict (email) do update set role = excluded.role;
```

Service-role-key bypassar RLS, så denna kör vid första deploy. Därefter
hanteras listan via UI eller dashboard.

## 3. System-prompt

N/A — ingen AI involverad.

## 4. API-routes

### Server-side helpers (`src/lib/auth.ts`)

```ts
import { createServerClient } from "@supabase/ssr";
import { cookies } from "next/headers";

async function client() {
  const store = await cookies();
  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll: () => store.getAll(),
        setAll: (toSet) =>
          toSet.forEach(({ name, value, options }) => store.set(name, value, options)),
      },
    },
  );
}

export async function requireAuth() {
  const supa = await client();
  const { data: { user } } = await supa.auth.getUser();
  if (!user?.email) throw new Response("unauthorized", { status: 401 });
  return { user, supa };
}

export async function requireAdmin() {
  const { user, supa } = await requireAuth();
  const { data, error } = await supa
    .from("allowed_members")
    .select("role")
    .eq("email", user.email!)
    .single();
  if (error || data?.role !== "admin") {
    throw new Response("forbidden", { status: 403 });
  }
  return { user, supa };
}
```

Använd i en API-route:

```ts
// src/app/api/dev/chat/route.ts
export async function POST(req: Request) {
  await requireAdmin();
  // ... resten av handlern
}
```

Eller i en sid-route:

```ts
// src/app/admin/page.tsx
export default async function AdminPage() {
  await requireAdmin(); // kastar Response 403, Next renderar fel-page
  return <AdminDashboard />;
}
```

### Optional: management-endpoints

Behöver du admin-UI (sektion 5) kommer dessa:

```ts
// GET /api/admin/members
export async function GET() {
  const { supa } = await requireAdmin();
  const { data } = await supa
    .from("allowed_members")
    .select("email, role, added_by, added_at")
    .order("added_at", { ascending: false });
  return Response.json({ members: data ?? [] });
}

// POST /api/admin/members  { email, role }
export async function POST(req: Request) {
  const { user, supa } = await requireAdmin();
  const { email, role } = await req.json();
  if (!email || !["admin", "member"].includes(role)) {
    return Response.json({ error: "invalid input" }, { status: 400 });
  }
  const { error } = await supa
    .from("allowed_members")
    .upsert({ email, role, added_by: user.email });
  if (error) return Response.json({ error: error.message }, { status: 500 });
  return Response.json({ ok: true });
}

// DELETE /api/admin/members/:email
export async function DELETE(_req: Request, { params }: { params: { email: string } }) {
  const { user, supa } = await requireAdmin();
  if (params.email === user.email) {
    return Response.json({ error: "kan inte ta bort sig själv" }, { status: 400 });
  }
  await supa.from("allowed_members").delete().eq("email", params.email);
  return Response.json({ ok: true });
}
```

Notera den sista guarden — låt aldrig en admin radera sig själv via UI:n,
det är den vanligaste vägen till "vi har ingen admin kvar". DB-nivå
kan också gå hela vägen och blockera om det vore sista admin:en.

## 5. UI (valfritt)

`AdminMembersTable.tsx` — liten lista, lägg-till-formulär, radera-knapp.

Tillstånd:
- `members: Member[]` — fetchas från `/api/admin/members`
- `newEmail: string`, `newRole: "admin" | "member"`

Beteende:
- Form överst — input + role-select + "Lägg till"
- Tabell under — email, roll-chip, "added by" + datum, soptunna
- Optimistisk update vid add/delete
- Disable:a soptunnan på egen rad

Designkonventioner (matchar Orangery-default):
- Admin-chip: `bg-emerald-100 text-emerald-700`
- Member-chip: `bg-gray-100 text-gray-700`
- Rounded-xl card, border-gray-100

## 6. Sid-route

`src/app/admin/members/page.tsx`:

```tsx
import { requireAdmin } from "@/lib/auth";
import { AdminMembersTable } from "@/components/AdminMembersTable";

export default async function MembersPage() {
  await requireAdmin();
  return (
    <div className="max-w-3xl mx-auto p-6 space-y-6">
      <header>
        <h1 className="text-2xl font-semibold">Admin-medlemmar</h1>
        <p className="text-gray-600">
          Vem har tillgång till admin-ytorna. Egen rad kan inte raderas.
        </p>
      </header>
      <AdminMembersTable />
    </div>
  );
}
```

## 7. Bygg-ordning

1. **Migration** — kör SQL från sektion 2. Verifiera med
   `select * from allowed_members` och `select is_admin('test@example.com')`.
2. **Seed:a första admin** — separat migration eller manuell SQL.
3. **`src/lib/auth.ts`** — `requireAuth` + `requireAdmin`.
4. **Smoke-test guarden** — wrap:a en ny endpoint
   `GET /api/admin/ping` som returnerar `"pong"`. Anropa både
   inloggad/utloggad och inloggad-icke-admin. Du ska få 200/401/403.
5. **Använd guarden i alla admin-routes** — sök upp ev. `// TODO: admin`
   eller motsvarande och wrap:a.
6. **(Valfritt) Management-endpoints + UI** — om SQL-redigering inte
   räcker.
7. **(Valfritt) Audit-logg** — en `admin_actions`-tabell som
   `requireAdmin` logger varje accept till. Värt det när teamet växer
   eller en kund kräver det.

### Stack-mappning

| Komponent | Supabase + Next.js (referens) | Annat |
|---|---|---|
| Auth-introspektion | `supa.auth.getUser()` server-side | Clerk: `auth()` från `@clerk/nextjs`. NextAuth: `getServerSession()`. Egen JWT: verifiera och dekodera. |
| Allowlist-lookup | Supabase-klient + RLS | Vilken Postgres-klient som helst. Mongo: en `admins` collection. |
| Guard-helper | `requireAdmin()` som kastar `Response` | Express middleware: `(req, res, next) => ...`. Hono: `c.notFound()` / `c.forbidden()`. |

Principen: en allowlist + en helper som varje route anropar. Allt annat är
implementationsdetaljer.

## 8. Inte i v1

- **Fler roller än `admin`/`member`** — addera när någon faktiskt behöver
  något emellan. Förtidigt: super-admin vs admin vs editor. Skiplaget:
  börja platt.
- **Per-resurs ACL** ("denna user kan editera X men inte Y") — börjar
  bli RBAC, helt egen yta.
- **Audit-logg av admin-aktioner** — viktigt vid kompliansgranskning,
  men inte first-pass.
- **Self-service onboarding** — admins kan bjuda in via email-länk.
  Komplext att göra säkert; börja med "lägg till email manuellt".
- **Multi-tenant scope** — om appen är multi-tenant ska tabellen ha en
  `tenant_id`-kolumn och guarden behöver scope-parameter. Lägg till
  när du har > 1 tenant.

## 9. Sammanfattning på en mening

**En `allowed_members`-tabell + en `is_admin()`-DB-funktion + en
`requireAdmin()`-helper — den minsta möjliga primitiven som varje
admin-gated feature i appen kan vila på, utan att återuppfinnas varje
gång.**
