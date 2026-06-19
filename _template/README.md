# <Blueprint-namn> — bygg-blueprint

> **Status:** `draft` <!-- stable | draft | experimental -->
> **Typ:** feature <!-- feature | operations -->
> **Stack:** <t.ex. Next.js + Supabase + Anthropic. Skriv "stack-agnostisk" om så är.>

> Kopiera den här filen till `<din-blueprint>/README.md` och fyll i alla
> nio sektioner. Ta bort denna citat-block när du är klar.
>
> Behåll strukturen — det är konventionen som gör att en Opus-session kan
> läsa vilken blueprint som helst i Orangery och veta var den hittar vad.
>
> **Den här mallen är för feature-blueprints.** För operations-blueprints
> (manuella rutiner, checklistor, runbooks) — kopiera istället strukturen
> från `security-checklist/README.md` och anpassa.

## 1. Vad är det?

En kort intro till funktionen. Vad bygger den, vem är användaren, vilket
problem löser den, vad är värdet?

2-4 paragrafer räcker. Inkludera "två komponenter, en pipeline"-skiss om
funktionen har en tydlig dataflöde — det hjälper läsaren se helheten innan
detaljerna.

---

## 2. Datamodell

Migrations, tabellscheman, RLS-policies, index, triggers. Skriv ut faktisk
SQL (inte pseudo-kod) så att en implementatör kan kopiera rakt av.

```sql
-- Exempel
create table example (
  id uuid primary key default gen_random_uuid(),
  -- ...
);
```

Beskriv formen på JSON-fält och arrays. Om datan kan vara
globalt/tenant-scoped — säg vilket du valt och hur man byter.

---

## 3. System-prompt

Om blueprinten involverar AI: skriv ut den system-prompt som styr
modellen. Var explicit om vad modellen ska veta om arkitekturen och hur
den ska bete sig.

```ts
export const SYSTEM_PROMPT = `
Du är en <roll> som hjälper <användare> med <uppgift>.

# Kontext
...

# Hur du hjälper
1. ...
2. ...
`;
```

Förklara hur prompten ska underhållas, och om det finns ett mönster för
att utöka den (auto-genererad projektkarta, RAG, etc.) — dokumentera
tradeoffs.

Om blueprinten inte involverar AI: ta bort denna sektion eller markera
"N/A" och förklara varför.

---

## 4. API-routes

Lista endpoints med signaturer, auth-gating och exempel-implementationer.
Inkludera relevant error-hantering och rate-limit-noteringar.

### `POST /api/example` — beskrivning

```ts
export async function POST(req: Request) {
  await requireAuth(req);
  // ...
}
```

### Auth-helper

Om en specifik auth-mönster antas, visa hur det ska implementeras (eller
ersättas).

---

## 5. UI

Komponenter, tillstånd, beteende. Designkonventioner (färger, spacing,
typografi) om de är specifika för funktionen.

### `ExampleComponent.tsx`

Tillstånd:
- `state1: Type` — beskrivning
- ...

Beteende:
1. Steg ett
2. Steg två

Om blueprinten är backend-only: ta bort denna sektion eller markera "N/A".

---

## 6. Sid-route

Var i appen funktionen lever. Hur sidan ser ut, vilka komponenter den
monterar, vilken auth-gating den har.

```tsx
// src/app/<path>/page.tsx
export default function Page() {
  return <ExampleComponent />;
}
```

---

## 7. Bygg-ordning

Numrerad sekvens från noll till klart. **Detta är sektionen Opus använder
mest** — varje steg ska vara verifierbart för sig så att en
implementatör vet när något brutit, och var.

1. **Migration** — kör SQL från sektion 2. Verifiera med en select.
2. **System-prompt** — fyll i kontext-fälten.
3. **API-route X** — implementera. Smoke-test med curl.
4. ...

---

## 8. Inte i v1

Vad som medvetet utelämnas från första versionen. Hjälper läsaren att inte
överbygga och ger en naturlig backlog för v2.

- Funktion A — kommer i v2 när X händer
- Funktion B — sannolikt aldrig, eftersom Y

---

## 9. Sammanfattning på en mening

**En mening som beskriver hela funktionen — det utvecklare läser om de
bara skummar.**
