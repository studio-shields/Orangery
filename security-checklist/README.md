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
> Användning: kopiera in i nytt projekt, stryk det som inte gäller
> (taggarna och stack-mappningen nedan hjälper), bocka av.

> **Avviker från Orangery's 9-sektions-konvention.** Detta är ett
> operations-blueprint, inte en feature-blueprint — strukturen följer
> faserna istället för datamodell/API/UI/bygg-ordning. Bilagan längst ner
> visar hur listan kan göras interaktiv som en feature-blueprint i din
> egen app.

---

## Om du bara hinner fem saker idag

1. **MFA på primär e-post** — återställningskanalen till allt annat
2. **Hårdvarunyckel på GitHub** — koden + deploy-kedjan
3. **Lösenordshanterare med unika lösenord överallt**
4. **PITR på databasen + ett första restore-test**
5. **Secret scanning + push protection på repot**

Resten av Fas 1 är fortfarande "denna vecka" — men de här fem stänger de
största dörrarna först.

---

## Anpassa till ditt projekt

### Stack-mappning

Checklistan använder konkreta tjänstenamn som exempel. Byt rakt av:

| Roll | Exempel i listan | Vanliga motsvarigheter |
|---|---|---|
| Databas | Supabase | Neon, PlanetScale, AWS RDS, Fly Postgres, egen Postgres |
| Hosting/deploy | Vercel | Netlify, Cloudflare Pages, Fly.io, Railway, AWS |
| AI-leverantör | Anthropic | OpenAI, Google, Mistral, AWS Bedrock |
| E-post | Resend | Postmark, AWS SES, Mailgun, Brevo |
| Betalningar | Stripe | Paddle, Lemon Squeezy, Adyen |
| Repo + CI | GitHub | GitLab, Bitbucket |

Principen per rad är leverantörsoberoende: *kontot som kan röra X ska ha
MFA, nyckeln som kan läsa Y ska kunna roteras, leverantören som lagrar Z
ska ha signerat DPA.*

### Taggar — stryk det som inte gäller

- `[AI]` — appen anropar en AI-leverantör
- `[e-post]` — appen skickar e-post (transaktionellt eller utskick)
- `[betalningar]` — du tar betalt via en betalleverantör
- `[team]` — fler än en person har access
- `[B2B]` — du säljer till företag
- `[EU]` — GDPR-specifikt. Utanför EU/EES: ersätt med din jurisdiktions
  motsvarighet (CCPA/CPRA, UK GDPR, ...) — strukturen är densamma:
  avtal med varje underleverantör som rör persondata.

Otaggade rader gäller alla projekt.

---

## Fas 1 — Denna vecka (kritiska, blockerande)

### MFA + hårdvarunyckel

> **Rekommenderad hårdvarunyckel:** [YubiKey 5C NFC](<AFFILIATE_LINK>) —
> funkar med alla tjänsterna nedan via WebAuthn/FIDO2. **Köp alltid två**
> (primär + backup låst hemma). Tappad nyckel utan backup = utelåst från
> ditt eget bolag.
> <!-- AFFILIATE_LINK: ersätt placeholdern ovan med din egen affiliate-URL (Yubico/Amazon/etc). Lämna kvar disclosure-raden nedan. -->
>
> *Köp via länken stödjer Orangery — affiliate-arvode, ingen extra kostnad för dig.*

- [ ] **GitHub — hårdvarunyckel + MFA**
  Phishing av grundaren är vanligaste sättet småbolag hackas. SMS-MFA räcker inte.
  *Var:* GitHub → Settings → Password and authentication → Two-factor methods → Security keys

- [ ] **Hosting (Vercel/motsv.) — hårdvarunyckel + MFA**
  Deploy-tokens skickar din kod till prod. Måste skyddas hårdast möjligt.
  *Var:* Vercel → Account Settings → Security → Two-Factor Authentication

- [ ] **Databas (Supabase/motsv.) — hårdvarunyckel + MFA**
  DB-kontot har full dataaccess via dashboard.
  *Var:* Supabase → Account → Multi-factor Authentication

- [ ] **AI-leverantör (Anthropic/OpenAI) — MFA** `[AI]`
  API-keys till AI-tjänsten. Komprometterad = stora kostnader på din räkning.
  *Var:* Anthropic Console → Profile → Security → MFA

- [ ] **Betalleverantör (Stripe/motsv.) — MFA** `[betalningar]`
  Kontot kan ändra payout-konto och läsa kunddata. Pengar = främsta målet.
  *Var:* Stripe → Profile → Security → Two-step authentication

- [ ] **Domän-registrar — MFA**
  Stulen domän = full takeover av kunders sajter. Välj registrar som stödjer hårdvarunyckel.

- [ ] **Primär e-post — MFA**
  E-post = återställningskanal för allt annat. Måste skyddas allra hårdast.

### Lösenord & återställning

- [ ] **Lösenordshanterare med unika lösenord överallt**
  Återanvänt lösenord = någon annans läcka blir din breach. Team: delat
  valv (1Password/Bitwarden), aldrig lösenord i Slack/mail.

- [ ] **MFA-återställningskoder sparade offline**
  Tappad hårdvarunyckel utan recovery codes = utelåst från ditt eget
  bolag. Skriv ut, lägg i kassaskåp/bankfack.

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

- [ ] **Rotera AI-API-key** `[AI]`
  Samma logik. Skapa ny, ta bort gammal, uppdatera env.

- [ ] **Rotera deploy hooks**
  Stulen deploy-hook = angripare kan trigga deploys.
  *Var:* Vercel project → Settings → Git → Deploy Hooks

- [ ] **Verifiera admin-allowlist (env-variabel med admin-emails e.d.)**
  Bara dina aktuella adresser ska finnas där. Inga gamla medgrundare/anställda.

### Miljö- & nyckelhygien

- [ ] **Separata nycklar för dev och prod**
  Prod-secrets ska aldrig ligga i lokala `.env`-filer. En läckt dev-nyckel
  ska inte kunna läsa kunddata.

- [ ] **Minsta möjliga scope på varje API-nyckel**
  AI-leverantör: workspace-scoped keys med spend limits. Databas:
  publishable key i klienten, service-role enbart server-side.

### GitHub-säkerhet

- [ ] **Secret scanning + push protection påslaget**
  Stoppar dig från att råka pusha en API-nyckel. Belt + suspenders ovanpå ev. Gitleaks i CI.
  *Var:* GitHub repo → Settings → Code security → Secret scanning + Push protection

- [ ] **Branch protection på main**
  Blockera force-push; kräv PR om ni är fler än en. En kapad laptop ska
  inte kunna skriva om historiken eller deploya osedd kod.
  *Var:* GitHub repo → Settings → Branches → Add ruleset

- [ ] **Dependabot security updates påslaget**
  Kända CVE:er i dependencies är den billigaste attackvägen. Auto-PR:ar
  patchar innan någon hinner exploatera dem.
  *Var:* GitHub repo → Settings → Code security → Dependabot

### Network

- [ ] **WAF + rate limit på inloggningsendpoint**
  Stoppar bot-attacker (lösenordsgissning, credential stuffing).
  *Var:* Vercel project → Firewall → Configure (eller Cloudflare motsv.)

### Domän & DNS

- [ ] **Registrar-lock (transfer lock) + DNSSEC om registraren stödjer**
  Försvårar domänkapning via social engineering mot registraren.
  *Var:* registrarens domäninställningar

- [ ] **SPF + DKIM + DMARC på din domän** `[e-post]`
  Utan dem kan vem som helst skicka mail "från" din domän till dina
  kunder. Börja med DMARC `p=none` + rapporter, skärp till
  `quarantine`/`reject` när legitima flöden är verifierade.
  *Verifiera:* MXToolbox eller dmarcian

### DPA-signering (GDPR) `[EU]`

> GDPR Art 28 — varje sub-processor som hanterar personuppgifter ska ha
> signerat DPA. Utan = lagbrott från första betalande kund.

- [ ] **Databas-leverantörens DPA** — t.ex. https://supabase.com/legal/dpa
- [ ] **Hosting-leverantörens DPA** — hanterar all request-data. https://vercel.com/legal/dpa
- [ ] **AI-leverantörens DPA** `[AI]` — tar emot dokument-/användarinnehåll. https://www.anthropic.com/legal/dpa
- [ ] **E-postleverantörens DPA** `[e-post]` — adresser går genom dem. T.ex. https://resend.com/legal/dpa
- [ ] **Egen DPA-mall för dina kunder** `[B2B]`
  Du = personuppgiftsbiträde, kunden = ansvarig. Måste tillhandahållas vid signering.

### Auth-härdning

- [ ] **Aktivera leaked password protection**
  Stoppar användare från att sätta lösenord som finns i HaveIBeenPwned.
  EN checkbox. (N/A om enbart OAuth/magic links.)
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

### Processer & spårbarhet

- [ ] **Audit-logg på app-nivå etablerad**
  Vem gjorde vad, när — admin-åtgärder, inloggningar, dataexporter.
  Månadsrutinen "granska audit-loggen" förutsätter att den finns. Utan
  logg: ingen forensik vid incident.

- [ ] **Offboarding-rutin skriven** `[team]`
  Lista varje system en person kan ha access till (repo, hosting, DB,
  AI-konsol, registrar, e-post, betalleverantör). Körs samma dag någon
  lämnar. Skriv den medan ni fortfarande är vänner.

- [ ] **Sub-processor-lista publicerad + registerförteckning (Art 30)** `[EU]`
  Kunderna har rätt att veta vilka underleverantörer som rör deras data.
  Registerförteckningen är lagkrav och det första dokumentet
  tillsynsmyndigheten ber om.

---

## Fas 3 — Innan ~100 kunder (skalfas, 6-18 månader)

- [ ] **SOC 2 Type 1** *(~200-400k SEK + tid)*
  Inte för specens skull, utan för att processen tvingar dig städa. Krävs av institutionella kunder.

- [ ] **CISO-as-a-service** *(~10-25k SEK/mån)*
  Säkerhetsexpertis några timmar/månad utan att anställa fulltime.

- [ ] **security@\<domän\> + dedikerad responsibility**
  Tydlig kanal för whitehat-rapporter. Större affärer förväntar sig det.

- [ ] **SSO-konsolidering — en identitetsleverantör för allt** `[team]`
  Google Workspace/motsv. som inloggning till alla tjänster som stödjer
  det. Offboarding blir en knapp istället för tio, och MFA-policyn bor
  på ett ställe.

---

## Löpande

### Månadsvis

- [ ] **Restore-test av PITR** — bekräfta att backups fungerar, innan en kris
- [ ] **Dependency-audit grön på main** (`npm audit` / `pip-audit` / `cargo audit` / motsv.) — verifiera att Dependabot fångat alla high+ severity
- [ ] **Granska audit-loggen för anomalier** (etableras i Fas 2) — spot misstänkt aktivitet innan det blir incident
- [ ] **Databas-leverantörens security advisor genomgången** — nya warnings dyker upp efter schema-ändringar

### Kvartalsvis

- [ ] **Rotera alla secrets** — även om inget hänt; stoppar långlivade läckor från att exploiteras
- [ ] **Access-review** `[team]` — vem har access till vilka system? Jämför mot offboarding-listan, dra in det som inte längre behövs
- [ ] **Granska säkerhetsplanen** — lägg till nya hot/lärdomar, bocka av nya fasade rader

---

## Bilaga: gör checklistan interaktiv i appen (valfritt)

Mönstret som användes i ursprungsprojektet, om du vill rendera listan som
en interaktiv admin-sida med status i DB:

1. **Datafil** `src/lib/founder-checklist.ts` — exportera `CHECKLIST: ChecklistItem[]`
   med `{ id, phase, group, title, why, where?, cost?, tags? }`. `id` är stabilt
   (PK i DB — aldrig döpa om utan migration). `tags` speglar taggarna ovan
   så att sidan kan filtrera bort rader som inte gäller projektet.
2. **Tabell** `security_progress (item_id text PK, checked_at timestamptz,
   checked_by text, note text)` — RLS: bara superadmin.
3. **Sida** som grupperar per fas → grupp, med checkbox + valfri notering
   per rad och progressbar per fas. Räknarna högst upp = `checked / total`.
4. Markdown-filen och datafilen hålls i sync manuellt (kommentar i båda).

Hela poängen: status sparas och audit-loggas så du kan visa kunder/försäkringsbolag
exakt när varje åtgärd gjordes.
