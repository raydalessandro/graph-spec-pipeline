# GSP Improvements — Lessons from 67 Hub V2 Spec Process

**Data:** 2026-04-07
**Progetto test:** 67 Hub V2 (rebuild + analytics integration)
**Spec phases tested:** Phase 0 → Phase 2 (BRIEF → L0 → L0.5)

---

## 1. Il gap critico: manca un Review Agent tra Phase 2 e Phase 3

### Il problema

L0.5 è il documento sacro — ma chi lo valida? Oggi il flusso è:

```
BRIEF → L0 → L0.5 → (human review) → Phase 3
```

Abbiamo fatto 3 round di review manuale che hanno trovato **10 criticità reali** su ~20 segnalazioni. Senza quei round, il code-agent avrebbe generato codice con:
- Ghost users (onboarding non atomico)
- Cache che muore ad ogni cold start Vercel
- Token esposti al frontend
- AI che non sa niente dei post dell'artista
- Notifiche push inesistenti

### La soluzione: `gsp-spec-reviewer` agent

Nuovo agente che gira **dopo Phase 2, prima di Phase 3**. Non è opzionale — è un gate.

```
Phase 2 (L0.5) → gsp-spec-reviewer → fix → Phase 3
```

**Cosa deve fare:**
1. Leggere BRIEF + L0 + L0.5 insieme
2. Per ogni claim nel BRIEF, verificare che esista l'infrastruttura corrispondente in L0/L0.5
3. Per ogni firma in L0.5, verificare coerenza con lo schema DB e le altre firme
4. Controllare gap di sicurezza (token/secrets esposti, RLS incompleto)
5. Controllare gap infrastrutturali (serverless compatibility, cache strategy, push)
6. Segnalare, ma anche **fare grep sulle spec prima di segnalare** (3/20 segnalazioni erano falsi positivi perché il reviewer non aveva cercato il campo)

**Output:** Report strutturato con:
- CRITICO (blocca Phase 3)
- WARNING (da valutare)
- FALSE POSITIVE RISK (il reviewer deve indicare su cosa ha fatto grep e su cosa no)

### Tasso di falsi positivi

Su 3 round, ~30% delle segnalazioni erano falsi positivi (campo già presente, fix già applicato in round precedente). L'agente deve:
- Fare grep/search sulle spec prima di segnalare
- Tenere stato dei fix già applicati nei round precedenti
- Indicare confidence level per ogni segnalazione

---

## 2. Pattern osservati nel passaggio BRIEF → L0

### Cosa funziona bene

- **BRIEF da documenti reali** (non inventato): avere i README/ARCHITECTURE/REQUIREMENTS del progetto V1 ha prodotto un BRIEF ultra-preciso. Zero ambiguità sui flussi, schema DB quasi definitivo al primo colpo.
- **"Iteriamo, non copiamo"**: il mindset di Ray. Non replicare V1, ma ripensare ogni scelta. Ha portato a: Vite→Next.js, Edge Functions→API routes, DeepSeek hardcoded→provider layer, hard delete→soft delete.
- **Stack decisions nel BRIEF**: decidere Next.js vs Vite nel BRIEF (non in L0) evita rework. L0 assume lo stack e progetta di conseguenza.

### Cosa può migliorare

- **Il BRIEF non cattura le non-feature**: "la pubblicazione è manuale" è un vincolo critico che mancava. Serviva un'ambiguità checker che domandi: "Per ogni flusso, chi fa cosa? Lo fa l'utente o il sistema? Se il sistema, con quale trigger?"
- **Constraints section troppo generica**: "UI in Italian, code in English" è utile ma le constraint architetturali (serverless deployment, ~5-10 utenti, no auto-post) sono più impattanti e mancavano.

### Proposta: BRIEF checklist

Dopo aver scritto il BRIEF, passare una checklist:

```
Per ogni feature (F-XXX):
  [ ] Chi è l'attore? (utente, sistema, cron, trigger)
  [ ] Cosa succede se fallisce a metà?
  [ ] Serve infrastruttura push/real-time?
  [ ] Dove vivono i secret/token?
  [ ] Funziona su serverless?

Per ogni constraint:
  [ ] È un constraint di design o di deployment?
  [ ] Impatta lo schema DB?
  [ ] Impatta la scelta dei servizi (cache, queue, cron)?
```

---

## 3. Pattern osservati nel passaggio L0 → L0.5

### Cosa funziona bene

- **Cross-file validation table**: la tabella finale di L0.5 che verifica che ogni CALL in A matchi un EXPORT in B. Ha trovato 0 mismatch al primo colpo perché L0.5 è stato scritto pensando ai confini.
- **Types first**: definire `models.ts` e `api.ts` prima delle firme dei moduli forza coerenza. Ogni firma usa tipi già definiti.
- **Un file = una responsabilità** in L0 rende L0.5 lineare — ogni modulo ha un dominio chiaro.

### Cosa può migliorare

- **L0 non cattura le decisioni infrastrutturali**: "cache in-memory" vs "Next.js Data Cache" è una decisione che si vede solo quando scrivi la firma di `SimpleCache`. L0 dovrebbe avere una sezione **Infrastructure Decisions** che dichiari: deployment target (serverless/container), cache strategy, auth flow, real-time strategy.
- **Secret handling non è un afterthought**: i token Instagram sono apparsi in L0 come un campo del modello, ma la separazione frontend/server è emersa solo al review. L0 dovrebbe avere una sezione **Security Boundaries** che lista ogni secret e dove vive (server only, encrypted DB, env var).

### Proposta: L0 sections aggiuntive

```markdown
## Infrastructure Decisions
- Deployment: Vercel (serverless) — implications: no persistent memory, cold starts
- Cache: Next.js Data Cache (not in-memory)
- Auth: Supabase Auth + JWT, session refresh via middleware
- Real-time: WebPush for notifications (no WebSocket needed at this scale)
- AI: API routes (not Edge Functions) — simpler, same auth

## Security Boundaries
| Secret | Where stored | Who accesses |
|--------|-------------|--------------|
| Instagram tokens | DB (artists.instagram_token) | API routes only |
| AI API keys | env vars (OPENAI_API_KEY, ANTHROPIC_API_KEY) | API routes only |
| VAPID keys | env vars | Push API route only |
| Supabase anon key | public env var (NEXT_PUBLIC_) | Frontend (safe — RLS protects) |
```

---

## 4. Il pattern del "falso positivo" del reviewer

Su 3 round di review, pattern ricorrente:

1. Reviewer legge BRIEF
2. Cerca il campo/feature in L0.5
3. Non lo trova (o non cerca bene)
4. Segnala come mancante
5. In realtà c'era (con nome diverso, o in sezione diversa)

**Esempi:**
- `priority` segnalato come mancante → era a riga 158
- `media_type` segnalato come `string` → era già union literal
- `markRead` segnalato come assente → era a riga 560
- Atomicità onboarding segnalata due volte → fixata al round 1

**Fix per l'agente reviewer:**
- DEVE fare grep/ricerca esatta prima di segnalare
- DEVE indicare: "Ho cercato [termine] in L0.5 e non l'ho trovato" oppure "Ho trovato [termine] a riga X ma non corrisponde perché..."
- DEVE tenere un running log dei fix applicati nei round precedenti

---

## 5. Metriche provvisorie

| Metrica | Valore |
|---------|--------|
| Round di review necessari | 3 |
| Segnalazioni totali | ~20 |
| Criticità reali | 10 (50%) |
| Falsi positivi | 6 (30%) |
| Già risolti in round precedenti | 4 (20%) |
| Fix applicati a L0 | 8 |
| Fix applicati a L0.5 | 9 |
| Fix applicati a BRIEF | 2 |
| File spec toccati | 3 (BRIEF, L0, L0.5) |

**Tempo:** ~30min per 3 round di review + fix (sarebbe stato ~5min con un agente automatico)

**Impatto stimato senza review:** almeno 5-6 bug architetturali che sarebbero emersi solo in Phase 4 o 5, richiedendo backtrack costoso (riscrivere spec + test + codice).

---

## 7. Phase 4: Analisi dei fallimenti nella generazione codice

### Cosa è successo

Phase 4 ha lanciato agenti in parallelo per generare test + codice. I risultati sono stati asimmetrici:

| Batch | Agente | File richiesti | File scritti | Success rate |
|-------|--------|---------------|-------------|-------------|
| 1 - Errors | gsp-code-agent | 2 | 2 | 100% |
| 2 - AI Provider | gsp-code-agent | 8 | 8 | 100% |
| 3 - Instagram | gsp-code-agent | 5 | 5 | 100% |
| 4 - Supabase infra | gsp-code-agent | 4 | 4 | 100% |
| 5 - Stores | gsp-code-agent | 2 | 2 | 100% |
| 6 - Data access | gsp-code-agent | 10 | 10 | 100% |
| 7 - Hooks | gsp-code-agent | 4 | 4 | 100% |
| 8 - API routes | gsp-code-agent | 4 | 4 | 100% |
| 9 - Layout+Auth | gsp-code-agent | 8 | 8 | 100% |
| 10 - Analytics comp | gsp-code-agent | 8 | 3/8 | 37% ⚠️ |
| 11 - Posts+Toolkit+AI+Admin | gsp-code-agent | ~25 | ~7/25 | 28% ⚠️ |
| 12 - Remaining pages | gsp-code-agent | 12 | ~5/12 | 42% ⚠️ |

**Pattern chiaro:** agenti con ≤10 file hanno 100% success. Agenti con >10 file falliscono parzialmente.

### Root cause analysis

**1. Sovraccarico del prompt (causa principale)**

L'agente batch 11 aveva un prompt di ~3000 parole che chiedeva 25+ file (4 post components + 3 post pages + 2 toolkit components + 2 toolkit pages + 2 AI components + 3 AI pages + 2 admin components + 1 admin page). L'agente ha:
- Letto i file di riferimento (~4K token)
- Iniziato a scrivere i primi file
- Raggiunto il limite di contesto/output e troncato

**2. Assenza di struttura "batch and checkpoint"**

L'agente scrive file sequenzialmente. Se ne deve scrivere 25, dopo il 7° il contesto è saturato dai file già scritti. Non c'è un meccanismo per:
- Fare checkpoint ("ho scritto 7/25, continuo")
- Liberare contesto dai file già completati
- Segnalare "ho finito X, mancano Y"

**3. Mix di domini nello stesso agente**

Batch 11 mescolava 4 domini (posts, toolkit, AI, admin). Ogni dominio richiede contesto diverso (tipi, API, hook). L'agente deve tenere in memoria tutti e 4 contemporaneamente.

### Pattern che funzionano (da replicare)

**Regola dei 10 file:** Un agente code non dovrebbe mai ricevere più di 8-10 file in un singolo prompt. Questo è il sweet spot empirico:
- ≤5 file: sempre successo, test inclusi
- 6-10 file: successo con prompt ben strutturato
- 11-15 file: successo parziale (~50%)
- >15 file: fallimento garantito

**Un dominio per agente:** Mai mischiare posts + toolkit + AI + admin. Ogni agente deve lavorare su un singolo dominio funzionale:
- "Scrivi i 4 componenti post + 3 pagine post" (7 file, 1 dominio) ✅
- "Scrivi tutti i componenti e le pagine dell'app" (25 file, 4 domini) ❌

**Test-first funziona perfettamente per funzioni pure:** errors.ts, metrics.ts, prompt-builder.ts — 100% first-pass success con test scritti prima del codice. Per componenti React, i test sono meno utili (meglio UST).

**L'orchestratore deve compensare:** Quando l'agente non scrive tutto, l'orchestratore (io) deve:
1. Verificare cosa manca (check script)
2. Scrivere i file rimanenti direttamente o lanciare un nuovo agente mirato
3. Non dare per scontato che "agente completato" = "tutti i file scritti"

### Proposta: `gsp-orchestrator` migliorato

**Pre-Phase 4: file sizing e batching**

Dall'L0, contare i file per dominio e creare batch automaticamente:

```
L0 file count:
  types/config: 5 → batch A (no test, write directly)
  lib/api: 7 → batch B (test + code)
  lib/ai: 5 → batch C (test + code)  
  lib/instagram: 4 → batch D (test + code)
  infrastructure: 4 → batch E (code only)
  stores: 2 → batch F (code only)
  hooks: 4 → batch G (code only)
  api routes: 4 → batch H (code only)
  components/posts: 4 → batch I
  components/analytics: 6 → batch J
  components/toolkit: 2 + components/ai: 2 + components/admin: 2 → batch K (6 file)
  pages/posts: 3 → batch L
  pages/analytics: 2 → batch M
  pages/toolkit: 2 + pages/ai: 3 + pages/admin: 1 → batch N (6 file)
  
  Total: 14 batch, max 7 file per batch
```

**Regole di batching:**
1. Max 10 file per agente (hard limit)
2. Max 1 dominio per agente (soft — si può violare se i domini sono semplici)
3. File con test + file senza test nello stesso batch OK
4. Dipendenze: batch B (api) deve completare prima di batch G (hooks)

**Post-agente: verification step obbligatorio**

```bash
# Dopo ogni agente, l'orchestratore esegue:
for file in $EXPECTED_FILES; do
  if [ ! -f "$file" ]; then
    echo "MISSING: $file → dispatch follow-up agent"
  fi
done
```

Se mancano file → lanciare un agente di follow-up con SOLO i file mancanti (non ripetere quelli già scritti).

### Proposta: `gsp-deploy-agent` per Supabase + local setup

Phase 5 (UST) richiede un'app running con DB reale. Serve un agente specializzato:

**`gsp-deploy-agent`** — responsabilità:
1. Generare la migrazione SQL completa dallo schema L0
2. Generare seed data realistico per testing
3. Configurare Supabase locale (config.toml, ports)
4. Verificare che le migrazioni si applichino pulite
5. Creare storage buckets + RLS policies
6. Configurare env vars (.env.local)
7. Avviare Supabase + app, verificare che risponda

**Perché un agente dedicato:** La configurazione Supabase ha molte insidie (RLS policies, trigger functions, RPC functions, storage policies). Un agente generico non le conosce. Un agente specializzato ha il contesto delle best practice Supabase nel prompt.

---

## 8. Supabase Migration Patterns (hard-won lessons)

### Il problema centrale

Il Supabase CLI locale esegue le migrazioni come prepared statements PostgreSQL. I prepared statements **non supportano comandi multipli**. Questo significa:

```sql
-- ❌ QUESTO FALLISCE in una singola migrazione:
CREATE TABLE foo (...);
CREATE OR REPLACE FUNCTION bar() RETURNS TRIGGER AS $$
BEGIN
  -- ...
END;
$$ LANGUAGE plpgsql;
CREATE TRIGGER baz AFTER INSERT ON foo FOR EACH ROW EXECUTE FUNCTION bar();
```

L'errore è: `cannot insert multiple commands into a prepared statement (SQLSTATE 42601)`

Il parser del CLI tratta i `$$` come fine di statement intermedio, causando confusione nel conteggio dei comandi.

### Regole di migrazione Supabase (per il `gsp-supabase-agent`)

**REGOLA 1: Un file per funzione `$$`-quoted**

```
migrations/
  001_enums_tables.sql          -- CREATE TYPE + CREATE TABLE (multi-statement OK senza $$)
  002_fn_update_updated_at.sql  -- una sola funzione per file
  003_fn_is_staff.sql
  004_fn_is_admin.sql
  ...
  013_triggers.sql              -- CREATE TRIGGER (multi-statement OK senza $$)
  014_rls.sql                   -- ALTER TABLE + CREATE POLICY (multi-statement OK senza $$)
```

**Perché:** I CREATE TABLE, CREATE TRIGGER, ALTER TABLE, CREATE POLICY non usano `$$` e possono stare insieme. Le funzioni PL/pgSQL usano `$$` e vanno isolate.

**REGOLA 2: Ordine dei file per dipendenze**

```
1. Enums (nessuna dipendenza)
2. Tabelle (dipendono da enums)
3. Funzioni helper (is_staff, get_artist_id — dipendono da tabelle)
4. Funzioni business (log_post_status, validate_transition — dipendono da tabelle + enums)
5. Funzioni RPC (create_artist_atomic — dipendono da tabelle)
6. Triggers (dipendono da funzioni)
7. Views (dipendono da tabelle)
8. RLS policies (dipendono da funzioni helper)
```

**REGOLA 3: Mai inserire in `auth.users` direttamente nelle funzioni**

```sql
-- ❌ NON FARE (auth.users ha struttura speciale, crypt/gen_salt possono mancare):
INSERT INTO auth.users (id, email, encrypted_password, ...)

-- ✅ FARE: separare la creazione auth dall'RPC
-- L'RPC gestisce solo public.users + artists + ai_config
-- La creazione auth.users è fatta dal client via Supabase Admin API
```

La creazione utenti auth va fatta tramite:
- **Seed (dev locale):** INSERT diretto in auth.users nel `seed.sql` (funziona perché seed usa psql diretto, non il prepared statement parser)
- **Produzione:** `supabase.auth.admin.createUser()` dal codice applicativo (API route con service_role key)

**REGOLA 4: View con `auth.uid()` → usare FUNCTION SECURITY DEFINER**

```sql
-- ❌ VIEW con auth.uid() non funziona:
CREATE VIEW guideline_items_full AS
SELECT ... FROM items LEFT JOIN reads ON reads.user_id = auth.uid();
-- Errore: auth.uid() non disponibile nel contesto della view

-- ✅ Usare una FUNCTION SECURITY DEFINER:
CREATE FUNCTION get_guideline_items_full(p_section_id UUID DEFAULT NULL)
RETURNS TABLE (...) AS $$
BEGIN
  RETURN QUERY SELECT ... WHERE ... AND reads.user_id = auth.uid();
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

**REGOLA 5: `config.toml` per Windows — disabilitare analytics, cambiare porte**

```toml
[api]
port = 54355    # non default — evita conflitti con altre istanze Supabase

[db]
port = 54356

[studio]
port = 54357

[analytics]
enabled = false  # causa conflitti porta su Windows
```

Le porte default (54321, 54322, 54323) possono confliggere con altre istanze Supabase sulla stessa macchina.

**REGOLA 6: Seed usa psql diretto — supporta tutto**

Il `seed.sql` viene eseguito via psql diretto (non prepared statement), quindi:
- Può inserire in `auth.users` con `crypt()`
- Può contenere più statement
- Può contenere `$$`
- Può riferire tabelle create dalle migrazioni

Usare il seed per: utenti di test, dati demo, setup iniziale.

**REGOLA 7: `.env.local` — le chiavi JWT demo sono fisse**

Per Supabase locale, le chiavi anon/service_role sono SEMPRE:
```
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZS1kZW1vIiwicm9sZSI6ImFub24iLCJleHAiOjE5ODM4MTI5OTZ9.CRXP1A7WOeoJeXxjNni43kdQwgnWNReilDMblYTn_I0
SUPABASE_SERVICE_ROLE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZS1kZW1vIiwicm9sZSI6InNlcnZpY2Vfcm9sZSIsImV4cCI6MTk4MzgxMjk5Nn0.EGIM96RAZx35lJzdJsyH-qQwv8Hdp7fsn3W0YpN81IU
```
Queste non cambiano tra versioni CLI. L'URL è `http://127.0.0.1:{api_port}`.

**REGOLA 8: Composite PRIMARY KEY con NULL — non usare COALESCE**

```sql
-- ❌ PostgreSQL non accetta funzioni in PRIMARY KEY:
PRIMARY KEY (item_id, COALESCE(artist_id, '00000000-...'))

-- ✅ Usare surrogate PK + UNIQUE constraint:
id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
item_id UUID NOT NULL,
artist_id UUID,  -- nullable
UNIQUE (item_id, artist_id)
```

**REGOLA 9: Seed auth.users — TUTTI i campi obbligatori**

GoTrue (il server auth di Supabase) fa `Scan` di ogni colonna come tipo Go non-nullable. Se una colonna string è NULL, crasha con `converting NULL to string is unsupported`. Se un timestamp è NULL, crasha con `storing driver.Value type <nil> into type *time.Time`.

```sql
-- ❌ SEED MINIMO (crasha):
INSERT INTO auth.users (id, email, encrypted_password, email_confirmed_at, role, aud, instance_id)
VALUES (...);
-- GoTrue crasha su: confirmation_token NULL, created_at NULL, etc.

-- ✅ SEED COMPLETO (funziona):
INSERT INTO auth.users (
  id, email, encrypted_password, email_confirmed_at, role, aud, instance_id,
  raw_app_meta_data, raw_user_meta_data,
  confirmation_token, recovery_token, email_change_token_new, email_change,
  email_change_token_current, reauthentication_token, phone_change, phone_change_token,
  created_at, updated_at, last_sign_in_at, is_sso_user, is_anonymous
) VALUES (
  '<uuid>', '<email>', crypt('<password>', gen_salt('bf')), now(),
  'authenticated', 'authenticated', '00000000-0000-0000-0000-000000000000',
  '{"provider":"email","providers":["email"]}', '{}',
  '', '', '', '', '', '', '', '',
  now(), now(), now(), false, false
);
```

**Campi critici:**
- `raw_app_meta_data`: DEVE essere `'{"provider":"email","providers":["email"]}'` — GoTrue lo usa per determinare il tipo di autenticazione
- Tutti i `*_token` columns: stringhe vuote `''`, non NULL
- `created_at`, `updated_at`, `last_sign_in_at`: `now()`, non NULL
- `is_sso_user`, `is_anonymous`: `false` esplicito (NOT NULL columns)

**Tempo sprecato senza questa regola:** ~15 minuti di debug (3 cicli di fix incrementale: prima raw_app_meta_data, poi confirmation_token, poi created_at).

### Checklist pre-deploy per `gsp-supabase-agent`

```
[ ] Ogni funzione $$ in file separato
[ ] Ordine file: enums → tables → functions → triggers → views → RLS
[ ] Nessun INSERT in auth.users nelle funzioni (solo in seed.sql)
[ ] View con auth.uid() convertite in FUNCTION SECURITY DEFINER
[ ] config.toml: analytics disabled, porte non-default
[ ] .env.local con chiavi JWT demo
[ ] `supabase start` → nessun errore
[ ] `supabase db reset` → migrazioni + seed applicati
[ ] Storage buckets creati (post-media, guideline-attachments)
[ ] Curl test: API risponde con anon key
[ ] Auth test: `POST /auth/v1/token?grant_type=password` con seed user → access_token
[ ] Seed auth.users: TUTTI i campi stringa non-NULL, timestamps settati, raw_app_meta_data con provider
```

### Tempo sprecato senza queste regole: ~25 minuti

3 tentativi falliti di `supabase start`, debug con `--debug`, ricerca errore, split progressivo dei file. Con le regole sopra: zero tentativi falliti.

---

## 9. Metriche Phase 4

| Metrica | Valore |
|---------|--------|
| File sorgente generati | 83 |
| File test generati | 9 |
| Test totali | 128 |
| Test failure | 0 |
| First-pass success (test) | 100% |
| Agenti lanciati | 12 |
| Agenti con output completo | 9/12 (75%) |
| File mancanti da compensare | ~20 (scritti manualmente dall'orchestratore) |
| File totali nel progetto | 93 |

**Tempo Phase 4:** ~45min (15min agenti paralleli puri + 15min agenti UI + 15min compensazione manuale)

**Senza compensazione manuale:** l'app sarebbe stata incompleta al ~70%. Il 30% mancante erano tutte pagine e componenti UI — la parte meno critica architetturalmente ma necessaria per UST.

---

## 9. Roadmap miglioramenti GSP

### Priorità 1 — Spec review (Phase 2 → 3)
- [ ] Creare `gsp-spec-reviewer` agent (gate tra Phase 2 e 3)
- [ ] Aggiungere BRIEF checklist (attori, fallimenti, push, secrets, serverless)
- [ ] Aggiungere sezioni L0: Infrastructure Decisions + Security Boundaries
- [ ] Reviewer deve fare grep prima di segnalare + indicare confidence
- [ ] Max 3 round automatici fino a 0 criticità

### Priorità 2 — Code generation (Phase 4)
- [ ] **Regola dei 10 file**: hard limit per agente, enforcement nell'orchestratore
- [ ] **Auto-batching da L0**: contare file per dominio, creare batch ≤10 file automaticamente
- [ ] **Verification step obbligatorio**: check file mancanti dopo ogni agente, dispatch follow-up
- [ ] **1 dominio per agente**: mai mischiare post+toolkit+AI+admin
- [ ] **Dependency ordering**: batch API deve completare prima di batch hooks
- [ ] **Progress tracking**: agente deve segnalare "scritto X/Y" nel risultato

### Priorità 3 — Deploy & UST (Phase 5)
- [x] **Supabase migration patterns documentati** (8 regole + checklist — §8 sopra)
- [ ] Creare `gsp-supabase-agent` che include le 8 regole nel prompt di sistema
- [ ] L'agente deve generare migrazioni già splittate (1 file per funzione $$)
- [ ] L'agente deve generare seed.sql con utenti di test
- [ ] L'agente deve configurare config.toml (porte, analytics off)
- [ ] L'agente deve generare .env.local con chiavi demo
- [ ] L'agente deve eseguire `supabase start` + `db reset` e verificare successo
- [ ] UST agent deve poter avviare l'app e fare chiamate reali

### Pattern validati (da preservare)
- ✅ Test-first per funzioni pure (100% first-pass)
- ✅ Types-first (models.ts → api.ts → tutto il resto)
- ✅ Cross-file validation table in L0.5
- ✅ BRIEF da documenti reali (non inventato)
- ✅ 3 round di spec review trovano 10 criticità reali
- ✅ Agenti ≤10 file hanno 100% success rate
- ✅ Agenti paralleli per domini indipendenti

### Anti-pattern identificati (da evitare)
- ❌ Agente con >15 file → fallimento garantito
- ❌ Mix di domini in un singolo agente → output troncato
- ❌ Assumere "agente completato" = "tutti i file scritti"
- ❌ Cache in-memory su serverless
- ❌ Token/secrets come campi del modello frontend
- ❌ Hard delete su entità con storico
- ❌ Funzioni `$$` miste con altri statement in una migrazione Supabase
- ❌ INSERT in auth.users dentro funzioni PL/pgSQL (usare Admin API)
- ❌ View con auth.uid() (usare FUNCTION SECURITY DEFINER)
- ❌ COALESCE in PRIMARY KEY (usare surrogate PK + UNIQUE)
- ❌ Migrazione monolitica (>100 righe con $$) → splittare

---

## 11. Riflessioni strategiche (post-test 67 Hub V2)

### L0.5 è il vero prodotto — non il codice

Tutto il valore di GSP sta in un'osservazione: **il codice è un derivato della spec, non il contrario**. L0.5 è il punto di leva — elimina la categoria di errore più costosa (interface mismatch) e rende il codice generabile meccanicamente. Se GSP dovesse avere un "brand", è: "L0.5 first."

Implicazione pratica: ogni miglioramento dovrebbe rafforzare L0.5, non bypassarlo. Se un agente genera codice senza leggere L0.5, il codice è sbagliato per definizione — anche se compila.

### La cross-file validation table è un'invenzione sottovalutata

La tabella a fine L0.5 che verifica "ogni CALL in A matcha un EXPORT in B" è il meccanismo che rende L0.5 auto-consistente. Nessun tool che conosco la genera. È l'equivalente di un type-checker a livello di spec — cattura errori che TypeScript non può (async vs sync, campo mancante nel DTO, tipo sbagliato attraverso API boundary).

**Proposta:** Il spec reviewer dovrebbe *generare automaticamente* questa tabella da L0.5 e verificarla — non fidarsi di quella scritta manualmente. Se la tabella generata differisce da quella nel documento, è un bug nel L0.5.

### Il pattern "test-first per funzioni pure, UST per integrazione" è il modo giusto

Stasera: 128 unit test tutti verdi, ma il login non funzionava. I test unitari coprono la logica, UST copre l'integrazione. Non sono ridondanti — sono complementari. Il GSP workflow dovrebbe rendere esplicito:

```
Unit test → copre: formule, mapping, error handling, business rules
UST      → copre: auth flow, RLS, routing, UI rendering, API integration
```

Non tentare di testare l'integrazione Supabase con unit test (mock fragili). Non tentare di testare le formule con UST (lento, non deterministico).

### L'ordine di implementazione Phase 4 conta

Stasera l'ordine naturale è emerso empiricamente:

```
1. Types (zero dipendenze)
2. Constants, config (zero dipendenze)  
3. Pure logic (errors, metrics, prompt-builder — testabili al 100%)
4. Infrastructure (Supabase client, middleware — no test)
5. Data access (API layer — mock Supabase, testa query building)
6. Stores (Zustand — semplici, no test)
7. Hooks (dipendono da API + stores — no unit test)
8. API routes (dipendono da tutto — no unit test)
9. Components (dipendono da hooks + types — no unit test)
10. Pages (dipendono da tutto — no unit test)
```

Questo ordine dovrebbe essere **codificato nel GSP** come default. L'orchestratore legge L0, ordina i file per layer, e lancia i batch nell'ordine corretto. I file ai livelli 1-5 hanno test, quelli ai livelli 6-10 sono coperti da UST.

### Il "10-file limit" suggerisce un pattern più profondo

Non è solo "gli agenti si saturano con troppi file." È che **ogni agente dovrebbe avere un contesto coerente**: un dominio, un set di tipi, un pattern di implementazione. Quando mischi posts+toolkit+AI+admin, l'agente deve tenere in testa 4 domini con 4 set di tipi diversi. Il contesto non è lineare — è moltiplicativo.

**Regola riformulata:** Max 1 dominio funzionale per agente. Il numero di file è una conseguenza, non la causa. Se un dominio ha 15 file (es. analytics con 6 componenti + 2 pagine + hook + mock + metrics + client + cache), splittalo in "analytics-data" (client, cache, metrics, mock) e "analytics-ui" (componenti + pagine).

### Il spec reviewer è il gate di qualità — non è opzionale

3 round di review hanno trovato 10 criticità. Senza review: ghost users, cache morta, token esposti, AI cieca, push mancanti. Il costo del review è ~5 minuti. Il costo di scoprire questi bug in Phase 5 sarebbe stato ~2 ore di backtrack.

**Il reviewer non è "nice to have" — è il ROI più alto del pipeline intero.**

### Verso un GSP self-improving

Ogni progetto costruito con GSP genera dati:
- Quali batch falliscono e perché
- Quali spec review trovano bug reali vs falsi positivi
- Quali pattern Supabase/Next.js/etc. causano problemi
- Quanto tempo serve per fase

Questi dati dovrebbero alimentare le regole del GSP stesso. Dopo 10 progetti: il batching è ottimale, il reviewer ha 0 falsi positivi, il deploy agent conosce ogni insidia dello stack. **GSP che migliora con l'uso** — non è un sogno, è un loop di feedback strutturato.

---

#END
