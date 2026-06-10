# Security-checklist — operations-blueprint

> **Status:** `stable`
> **Typ:** Operations — manuella åtgärder utanför koden
> **Stack:** Stack-agnostisk (exempel-tjänster: Next.js + Supabase + Vercel + Anthropic — byt mot din egen)

> Portabel checklista med manuella säkerhetsåtgärder som måste göras
> **utanför koden** — MFA, backups, secret-rotation, DPA-signering,
> extern granskning. Generaliserad från ett produktionsprojekt
> (Next.js + Supabase + Vercel + Anthropic) men gäller i princip vilken
> småbolags-SaaS som helst. Byt ut tjänstenamnen mot din stack.
>
> **Fasindelningen:** Fas 1 = gör denna vecka (blockerande för säker
> tillväxt). Fas 2 = innan ~25 betalande kunder. Fas 3 = skalfas,
> innan ~100 kunder. Löpande = månads-/kvartalsrutin.
>
> Användning: kopiera in i nytt projekt, stryk det
> som inte gäller din stack, bocka av.

> **Avviker från Orangery's 9-sektions-konvention.** Detta är ett
> operations-blueprint, inte en feature-blueprint — strukturen följer
> faserna istället för datamodell/API/UI/bygg-ordning. Bilagan längst ner
> visar hur listan kan göras interaktiv som en feature-blueprint i din
> egen app.

---

## Fas 1 — Denna vecka (kritiska, blockerande)

### MFA + hårdvarunyckel

- [ ] **GitHub — hårdvarunyckel + MFA**
  Phishing av grundaren är vanligaste sättet småbolag hackas. SMS-MFA räcker inte.
  *Var:* GitHub → Settings → Password and authentication → Two-factor methods → Security keys

- [ ] **Hosting (Vercel/motsv.) — hårdvarunyckel + MFA**
  Deploy-tokens skickar din kod till prod. Måste skyddas hårdast möjligt.
  *Var:* Vercel → Account Settings → Security → Two-Factor Authentication

- [ ] **Databas (Supabase/motsv.) — hårdvarunyckel + MFA**
  DB-kontot har full dataaccess via dashboard.
  *Var:* Supabase → Account → Multi-factor Authentication

- [ ] **AI-leverantör (Anthropic/OpenAI) — MFA**
  API-keys till AI-tjänsten. Komprometterad = stora kostnader på din räkning.
  *Var:* Anthropic Console → Profile → Security → MFA

- [ ] **Domän-registrar — MFA**
  Stulen domän = full takeover av kunders sajter. Välj registrar som stödjer hårdvarunyckel.

- [ ] **Primär e-post — MFA**
  E-post = återställningskanal för allt annat. Måste skyddas allra hårdast.

### Backups

- [ ] **Aktivera point-in-time recovery (PITR) på databasen**
  Om någon förstör DB:n kan du rulla tillbaka till valfri sekund senaste dagarna.
  *Var:* Supabase → Project → Settings → Backups

- [ ] **Första restore-test genomfört**
  Otestade backups = inga backups. Skapa branch/kopia, restore till en timme sen, verifiera.

### Rotera secrets

- [ ] **Rotera databasens service-role-key**
  Anta att den läckt. Varje rotation begränsar gamla potentiella läckor.
  *Var:* Supabase → Settings → API → service_role → Reset. Uppdatera hosting-env också.

- [ ] **Rotera AI-API-key**
  Samma logik. Skapa ny, ta bort gammal, uppdatera env.

- [ ] **Rotera deploy hooks**
  Stulen deploy-hook = angripare kan trigga deploys.
  *Var:* Vercel project → Settings → Git → Deploy Hooks

- [ ] **Verifiera admin-allowlist (env-variabel med admin-emails e.d.)**
  Bara dina aktuella adresser ska finnas där. Inga gamla medgrundare/anställda.

### GitHub-säkerhet

- [ ] **Secret scanning + push protection påslaget**
  Stoppar dig från att råka pusha en API-nyckel. Belt + suspenders ovanpå ev. Gitleaks i CI.
  *Var:* GitHub repo → Settings → Code security → Secret scanning + Push protection

### Network

- [ ] **WAF + rate limit på inloggningsendpoint**
  Stoppar bot-attacker (lösenordsgissning, credential stuffing).
  *Var:* Vercel project → Firewall → Configure (eller Cloudflare motsv.)

### DPA-signering (GDPR)

> GDPR Art 28 — varje sub-processor som hanterar personuppgifter ska ha
> signerat DPA. Utan = lagbrott från första betalande kund.

- [ ] **Databas-leverantörens DPA** — t.ex. https://supabase.com/legal/dpa
- [ ] **Hosting-leverantörens DPA** — hanterar all request-data. https://vercel.com/legal/dpa
- [ ] **AI-leverantörens DPA** — tar emot dokument-/användarinnehåll. https://www.anthropic.com/legal/dpa
- [ ] **E-postleverantörens DPA (om utskick används)** — adresser går genom dem. T.ex. https://resend.com/legal/dpa
- [ ] **Egen DPA-mall för dina kunder**
  Du = personuppgiftsbiträde, kunden = ansvarig. Måste tillhandahållas vid signering.

### Auth-härdning

- [ ] **Aktivera leaked password protection**
  Stoppar användare från att sätta lösenord som finns i HaveIBeenPwned. EN checkbox.
  *Var:* Supabase → Authentication → Policies → "Leaked password protection"

---

## Fas 2 — Innan ~25 kunder (3-6 månader)

### Extern granskning

- [ ] **Penetrationstest av extern firma** *(~80-150k SEK)*
  Riktiga proffs hittar hål du inte sett. Rapporten är guld vid säljmöten.
  *Leverantörer (SE):* Truesec / Sentor / Cure53

- [ ] **Cyberförsäkring tecknad** *(~30-60k SEK/år)*
  Täcker tillsynsböter + incident response + juridik. Krav från större kunder.
  *Leverantörer (SE):* If / Trygg-Hansa / Hiscox / Dual

- [ ] **Bug bounty-program** *(0 kr på gratisnivå)*
  Whitehat-hackers hittar buggar åt dig istället för kriminella.
  *Plattformar:* Intigriti eller HackerOne

### Beredskap

- [ ] **Jurist på retainer (GDPR-fokus)** *(~10-20k SEK/år)*
  Numret du ringer vid breach. Ha innan du behöver, inte mitt i kris.

- [ ] **Incident response playbook skriven + table-top-övning genomförd**
  Förbered när du är lugn, inte i krisen. (Skriv en `docs/incident-response-playbook.md`.)

---

## Fas 3 — Innan ~100 kunder (skalfas, 6-18 månader)

- [ ] **SOC 2 Type 1** *(~200-400k SEK + tid)*
  Inte för specens skull, utan för att processen tvingar dig städa. Krävs av institutionella kunder.

- [ ] **CISO-as-a-service** *(~10-25k SEK/mån)*
  Säkerhetsexpertis några timmar/månad utan att anställa fulltime.

- [ ] **security@\<domän\> + dedikerad responsibility**
  Tydlig kanal för whitehat-rapporter. Större affärer förväntar sig det.

---

## Löpande

### Månadsvis

- [ ] **Restore-test av PITR** — bekräfta att backups fungerar, innan en kris
- [ ] **`npm audit` grön på main** — verifiera att Dependabot fångat alla high+ severity
- [ ] **Granska audit-loggen för anomalier** — spot misstänkt aktivitet innan det blir incident
- [ ] **Databas-leverantörens security advisor genomgången** — nya warnings dyker upp efter schema-ändringar

### Kvartalsvis

- [ ] **Rotera alla secrets** — även om inget hänt; stoppar långlivade läckor från att exploiteras
- [ ] **Granska säkerhetsplanen** — lägg till nya hot/lärdomar, bocka av nya fasade rader

---

## Bilaga: gör checklistan interaktiv i appen (valfritt)

Mönstret som användes i ursprungsprojektet, om du vill rendera listan som
en interaktiv admin-sida med status i DB:

1. **Datafil** `src/lib/founder-checklist.ts` — exportera `CHECKLIST: ChecklistItem[]`
   med `{ id, phase, group, title, why, where?, cost? }`. `id` är stabilt
   (PK i DB — aldrig döpa om utan migration).
2. **Tabell** `security_progress (item_id text PK, checked_at timestamptz,
   checked_by text, note text)` — RLS: bara superadmin.
3. **Sida** som grupperar per fas → grupp, med checkbox + valfri notering
   per rad och progressbar per fas. Räknarna högst upp = `checked / total`.
4. Markdown-filen och datafilen hålls i sync manuellt (kommentar i båda).

Hela poängen: status sparas och audit-loggas så du kan visa kunder/försäkringsbolag
exakt när varje åtgärd gjordes.
