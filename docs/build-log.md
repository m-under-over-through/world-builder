# Build log

What was done, when, why, how to verify it, what was decided on the way, and what is open. Newest entry at the bottom. Each entry links the learning notes that explain the ideas it introduces. Read this first when coming back to the project.

---

## 2026-10-23, Friday. Phase 0 set up while Marco was away

### Where things stood

Three planning documents existed and nothing else: the architecture and risk plan, the development plan with a schedule to the 16 November newsletter, and the services list. Eleven decisions had been taken that morning. Marco asked for the repository, the conventions, the glossary and the first contracts to be set up, with a detailed log and explainers so he can understand every component and know what is failing when something fails.

### What exists now

- A git repository on `main` with npm workspaces, TypeScript, Vitest, Prettier and a CI workflow. `npm run check` is the gate: typecheck, tests, formatting.
- `packages/contracts`: the shared vocabulary as Zod schemas. Days, UUIDs, slugs, the anonymous code, events, sessions, decks, workshop settings, API routes and request/response shapes, and every error code with its HTTP status and meaning. Tests for each rule.
- `packages/crypto`: sealing an answer to a workshop public key and opening it with the private key, composed from NaCl's box exactly as libsodium's sealed box. Nine tests, including bit-flip tampering.
- `tools/workshop/keygen.ts`: generates a workshop key pair, writes the private key to `.secrets/` with mode 600 and never prints it. A development key for `rural-manufacturing` was generated this way; its public key is in the workshop file.
- `workshops/rural-manufacturing/`: the first workshop folder. `workshop.json` with the decided settings (3 warm-ups, 1 checkpoint, 3 invites, cap 150, 16 Nov to 6 Dec, delete 5 Feb 2027), `deck.json` version 0.1 with the thirteen questions from the notebook sketch, `copy.md` with placeholder text for every screen. The contract tests read these two JSON files, so a bad edit fails `npm test`.
- Documents: `README.md` as the map, `CLAUDE.md` for agents, `docs/glossary.md`, `docs/screen-map.md`, nine decision records in `docs/adr/`, four learning notes in `docs/learn/`, `docs/runbook.md` with an entry for every error code, and this log.
- A test that fails if any error code lacks a runbook heading.

### Decisions made during implementation

Each of these has a decision record; the short version:

1. **npm workspaces, not pnpm** (ADR 0009). pnpm is not installed on this machine and npm is enough at this size. One less global tool.
2. **The code is 16 digits** (ADR 0002). The plan said "a short word code". Digits need no word list, no spelling, and get a numeric keypad. Mullvad's precedent.
3. **Keyed hash, not salted hash** (ADR 0002). A correction to the plan, which said the code would be stored "as a salted hash, the way passwords are stored". Passwords are verified after you know whose row to check; here the server has to find the row from the code alone, so the hash must be deterministic. The server will compute an HMAC with a secret pepper that lives outside the database. The learning note on codes explains why and gives the numbers.
4. **Client at `/<slug>/`, API at `/api/<slug>/`, one origin** (ADR 0008). Makes "this app talks to one host" true and checkable.
5. **Envelope format `v1.<base64>`** (ADR 0003). A visible version so the format can change later.
6. **No readable answer stays on the device** (ADR 0007). Follows from Marco's "what is written is written".
7. **tweetnacl plus noble-hashes instead of libsodium-wrappers** (ADR 0009). See the findings below.
8. **No TypeScript syntax with runtime meaning** (ADR 0009). No enums, no constructor parameter properties, so Node can run tools without a build step.

### Findings on the way (things that did not work the first time)

- **libsodium-wrappers 0.7.16 cannot be loaded as an ES module in Node.** Its `.mjs` entry imports `./libsodium.mjs`, a file the package does not contain. Rather than patch module loading differently in Node and in the browser, the sealed box is now composed in our own code from NaCl's `box` (tweetnacl) and BLAKE2b (noble-hashes), following libsodium's published recipe byte for byte. The four steps are four readable lines. Interoperability with libsodium is by construction and not yet tested against libsodium itself; add a cross-check with PyNaCl to the decrypt drill.
- **Why that happened, investigated the same afternoon at Marco's request.** The library's git repository builds everything into one folder, `dist/modules-esm/`, where the core (`libsodium.mjs`) and the wrapper (`libsodium-wrappers.mjs`) sit side by side, so a relative import of `./libsodium.mjs` works there. On npm the same build is published as two separate packages, `libsodium` and `libsodium-wrappers`. The CommonJS entry had always imported the core by package name (`require("libsodium")`), which npm resolves across packages, so the split never mattered. The ES-module entry was new in 0.7.16, released on 29 December 2025 after sixteen months without a release, and it kept the relative sibling path, which breaks the moment the two files live in different packages. Users reported it the next day (upstream issues 355 and 357); the maintainer, who does not use the JavaScript build himself, asked for a pull request; a contributor fixed it within a day and the fix shipped in 0.8.0 on 6 January 2026. Version 0.8.4 imports `from "libsodium"` by name, ships its own types, and loads in Node. We hit the broken version because the dependency range `^0.7.15` can only ever resolve to the highest 0.7.x, which is 0.7.16. Lessons: a caret range on a 0.x version pins you to a minor line, so check what it actually resolves to; and "widely used" says nothing about a code path nobody used before, which is what the ESM entry was. The decision to stay on tweetnacl and noble-hashes stands (ADR 0009), and 0.8.4 makes a cross-check of our envelopes against real libsodium possible as a test.
- **libsodium's type definitions do not include SHA-256** (it is in the larger "sumo" build). Moot after the switch; fingerprints use noble's SHA-256.
- **Node's type stripping refuses constructor parameter properties.** `constructor(public readonly code: ...)` is TypeScript syntax that implies an assignment; stripping cannot invent it. Node says `ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX`. Fixed by declaring the field explicitly. Rule added to `CLAUDE.md` and ADR 0009.
- **TypeScript 5.9 and `crypto.subtle.digest`**: a `Uint8Array` from a library may be typed over a `SharedArrayBuffer` and is then not accepted as `BufferSource`. Moot after the switch to noble's synchronous `sha256`.

### How to verify by hand

```
npm install
npm run check
node tools/workshop/keygen.ts example --dev     # creates .secrets/dev-example.private-key; delete it after
```

Expected: typecheck silent, 37 tests passing across 6 files, formatting clean. Then, in `node` at the repository root, the snippet in `docs/learn/01-sealed-boxes.md` under "Check it yourself".

### Learning notes written today

- `docs/learn/01-sealed-boxes.md`: public-key encryption, what a sealed box is step by step, the key procedure, what it does not protect.
- `docs/learn/02-codes-hashes-and-peppers.md`: why the code is hashed, why salting cannot work for lookup, what a pepper is, the numbers, rejection sampling.
- `docs/learn/03-schemas-as-contracts.md`: Zod schemas as the vocabulary, validation at boundaries, the workshop folder test, reading a failure.
- `docs/learn/04-repo-anatomy-and-tooling.md`: workspaces, every config file, how tests and tools run, what to run when something fails.

### For Marco this afternoon

1. Read, in this order: `README.md`, `docs/learn/01` and `02`, ADR 0002 and 0003, then skim `packages/crypto/src/index.ts` with the learning note beside it. About forty minutes.
2. Run `npm run check` yourself and read one test file end to end.
3. Pick the subdomain name (no underscore) and add its CNAME at Netlify DNS. Open the accounts in `docs/services.md`. Create the two repositories under the UOT GitHub account, then push this one. (Revised later the same day: ADR 0010.)
4. Generate the production key for `rural-manufacturing` with `node tools/workshop/keygen.ts rural-manufacturing` (no `--dev`), paste the public key and fingerprint into `workshop.json`, store the private key in the vault, print two copies, delete the file. The development key stays for staging.
5. Set the pepper: 32 random bytes, stored as a Worker secret and in the vault, when the API exists next week.
6. Replace `[partner name]` in `workshop.json` and `copy.md`.

### Open questions

- Cross-check the sealed box against libsodium itself (PyNaCl or the Rust crate) before the decrypt drill. By construction it matches; it has not been proven here.
- Whether API request schemas should reject unknown fields (`strict()`) rather than strip them. An independent review of today's code is running; its findings go in the next entry.
- The `[partner name]` placeholder and the partner's confirmation of the cap.

---

## 2026-10-23, Friday, later. Independent review and fixes

### What happened

A second agent reviewed the contracts, the crypto package and the key tool without the author's reasoning, ran the tests, and tried hostile inputs. It reported fourteen findings, eight of them reproduced by running code, and a list of tests worth adding. All were applied in one commit. `docs/learn/05-what-a-review-finds.md` explains each one as a lesson; the short list:

| Finding                                                                                            | Fix                                                      | Test added                                              |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------- | ------------------------------------------------------- |
| Key tool: check-then-write gap, and a planted symlink could redirect the key                       | Exclusive create (`flag: 'wx'`), no pre-check            | keygen refuses an existing file and leaves it untouched |
| Key tool: `.secrets/` relative to the current directory, not the repository                        | Anchored on the tool's own location; `--out` for tests   | keygen tests write to a temp dir                        |
| Key tool: unknown flags ignored, so `--Dev` made a production key                                  | Unknown arguments exit 2; slug validated by the contract | unknown flag or bad slug writes nothing                 |
| Key tool: an existing `.secrets/` kept wider permissions                                           | `chmod 700` after `mkdir`                                | directory mode is 700                                   |
| Deck version unbounded on every event                                                              | At most 4 digits each side                               | over-long version rejected                              |
| Envelope schema accepted strings the crypto package cannot decode                                  | Whole base64 groups, minimum 67 characters               | `v1.A`, `v1.AAAAA`, 63 and 65 characters rejected       |
| Leading byte-order mark dropped on open                                                            | `ignoreBOM: true`                                        | round trip keeps it                                     |
| Lone surrogates silently became U+FFFD; over-long text sealed then stuck in the outbox             | `sealAnswer` refuses both with `CRYPTO_BAD_TEXT`         | half an emoji and 4,001 characters refused              |
| A degenerate ephemeral key opened under any private key (libsodium refuses it, tweetnacl does not) | All-zero shared secret refused before opening            | a forged zero-key envelope is refused                   |
| Request schemas stripped unknown fields                                                            | `strictObject` for events, sessions, join and sync       | extra fields rejected                                   |
| UUIDs accepted in any case and any version                                                         | Lowercase v4 only                                        | uppercase and nil rejected                              |
| Days accepted that do not exist                                                                    | `z.iso.date()`                                           | `2026-02-30` rejected, `2028-02-29` accepted            |
| Code generator could spin forever on a broken random source                                        | Throws on an empty result                                | empty and short sources tested                          |
| Health endpoint published per-workshop participant counts                                          | Slug and status only; counts move to the status command  | schema changed                                          |

Also recorded as comments in the contracts: join shares the rate limit of the authenticated routes; invite tokens are compared as strings; the API must cap request bodies in bytes before parsing JSON; the UI must truncate answers by code points.

### What the review confirmed as correct

The sealed-box construction matches libsodium's recipe step by step. The nonce derivation was checked against Python's BLAKE2b on a fixed input, and that value is now a known-answer test. Rejection sampling is unbiased, measured. Base64 and UTF-8 handling cannot crash or hang. The key tool never prints the private key.

### Still open

- None from the review. The libsodium cross-check that was open here was added later the same day; see the next entry.

### How to verify by hand

```
npm run check
```

Expected: 57 tests passing across 7 files, including the key tool's own tests, which spawn it against a temporary directory.

---

## 2026-10-23, Friday, afternoon. Cross-check against libsodium

### What happened

Marco asked why libsodium-wrappers 0.7.16 had failed to load. The investigation (recorded in the first entry under findings) showed the fix had shipped in 0.8.0 and that 0.8.4 loads cleanly in Node. He approved adding 0.8.4 as a development-only dependency of `@wb/crypto` so our envelopes can be checked against the reference implementation.

### What exists now

`packages/crypto/test/libsodium-interop.test.ts`, six tests:

- libsodium opens what we seal; we open what libsodium seals.
- A key pair made by libsodium works with our functions in both directions, which proves the key format is the same raw 32 bytes.
- Our BLAKE2b-24 nonce equals libsodium's `crypto_generichash(24, ...)` over the same input.
- Both sides refuse the forged envelope with an all-zero ephemeral key.
- The sealed layout is the same size: 32 + 16 + message.

The app and the export tool never load libsodium; it is in `devDependencies` only. One finding on the way: libsodium's `crypto_generichash` takes the key as an explicit argument, `null` for unkeyed, which the type definitions enforce.

### How to verify by hand

```
npm run check
```

Expected: 63 tests passing across 8 files.

---

## 2026-10-23, Friday, late afternoon. Hostname and accounts decided

Marco read the documents, ran the check, and asked whether a subdomain of under-over-through.co and his existing UOT GitHub account would do instead of a new domain and a new organization. Checked: the domain's DNS is at Netlify, mail is Google Workspace, the main site sets no cookies and loads no third-party scripts. Decided: yes to both, recorded as ADR 0010. The exact subdomain name is still to come; it must not contain an underscore, because certificate authorities refuse such names. Changes: the services list is rewritten (draft 0.2); the API moves from "Workers" to "Pages Functions" in the architecture plan, decision records and README, which is the same runtime on the same hostname as the client; the runbook gains entries for the domain and for Netlify DNS with the registrar and expiry fields to fill. No code changed.

---

## 2026-10-24, Saturday. The hostname is worldbuilder

Marco chose `worldbuilder`, so the app lives at `worldbuilder.under-over-through.co` and the first workshop at `/rural-manufacturing/` under it. He also asked whether one subdomain with an argument in the URL could serve several workshops. It can and already does: the workshop is the first path segment, which is better than a query parameter for install scope, storage, the API prefix and readability; the architecture plan, section 5.1, now shows the full URLs and the reasons. Placeholders replaced in the services list, ADR 0010, the runbook entry and the workshop copy file. No code changed.

---

## 2026-10-24, Saturday morning. Repositories created and pushed

Step 1 of Marco's list. Pre-push safety pass: no secret-looking file tracked, the development private key never appears anywhere in history. Then:

- `https://github.com/m-under-over-through/world-builder`, public, the app. Seven commits pushed; `origin` set. The CI workflow ran on GitHub's runner on the first push and passed in 19 seconds: install, typecheck, 63 tests, formatting.
- `https://github.com/m-under-over-through/world-builder-ops`, private, with a README that says what belongs there and why it is separate.

Not yet done, deliberately: branch protection on `main` (require a pull request and a passing CI run), which the development plan calls for from Phase 1 onwards. It is one setting; it means every change from then on, including the integrator's, arrives as a pull request Marco reads. Marco decided to turn it on after the walking skeleton lands, on Friday 30 October; the development plan carries the reminder.

Later the same morning: the nine commits carried Marco's business email from this machine's global git configuration. Nothing in the project needs it, and on a public repository anyone can read it, so the history of both repositories was rewritten to the account's GitHub noreply address (dates and content unchanged) and force-pushed, which is safe while nobody else has cloned. This repository's local git configuration now uses the noreply address; the global configuration is untouched. Marco turns on "keep my email private" and "block command line pushes that expose my email" on GitHub, so a future slip would be refused at push. Rule of thumb recorded: rewriting history is cheap on day one and disruptive once branches and pull requests exist.

In progress on Marco's side: the vault and the recovery codes (step 2). Next: the production key (step 3).

---

## 2026-10-24, Saturday, late morning. Production key for rural-manufacturing

Step 3. Marco ran the key tool himself after setting up the vault. The private key file was never read into a transcript: a short script derived the public key from it, printed only the public key and fingerprint, and sealed and opened a probe string to prove the pair works. File modes checked: 600 inside a 700 folder.

- Production public key, now in `workshops/rural-manufacturing/workshop.json`: fingerprint `07aa-8913-bfb4-1cd7`. This is what the trust page prints.
- The development key moved to `workshop.staging.json` (fingerprint `de7f-523e-d6db-ad50`): staging builds seal to it, so drills on staging open with the development private key and the production private key never leaves the vault. A schema and a contract test cover the new file and assert the two keys differ.
- Done the same morning: private key into the vault as a secure note with a hidden custom field and the fingerprint in the notes, two printed copies in two sealed envelopes, then the file deleted. Before deletion the clipboard was compared against the key without displaying either; it did not hold it. Only the development key file remains on disk. Custody for `rural-manufacturing` is complete; the decrypt drill runs once the first sealed answer exists on staging.

---

## 2026-10-24, Saturday, midday. Zero-cost hosting (ADR 0011)

The first partner's budget is small and the next use is a class; the project is an experiment. Marco asked for a setup that costs nothing without giving up security. Since every privacy and security property is in the code, the change is to hosting only: Netlify (already his, already the domain's DNS host) serves the client and the API as a Netlify Function on the same hostname; Neon's free tier in US East, with a `staging` branch; nightly dumps from GitHub Actions to a Backblaze bucket with Object Lock and to a workflow artifact; Better Stack free with a backup heartbeat. Cloudflare drops out. Monthly cost: zero.

What the free tiers take away and what covers it: a six-hour restore window (nightly dumps, and the device now keeps accepted events for fourteen days and re-sends any the server lacks, which is `EVENT_RETENTION_DAYS` in the contracts); a usage allowance that can pause the site (Netlify alerts, one paid month as the lever); thinner logs (the health endpoint and the error codes carry the signal). Documents rewritten: services 0.3, the account walkthrough, the hosting sections of the architecture plan, the runbook's service entries, builder notes. Account signups pause on Cloudflare; Neon, Backblaze and Better Stack proceed.

---

## 2026-10-28, Wednesday. Accounts open; the partner is named

Marco opened the three free accounts: Neon (project `red-union-82272211`, US East Ohio, Postgres 18, default branch `production`, branch `staging`), Backblaze (bucket `world-builder-backups`, Object Lock on, region `us-east-005`), Better Stack (one monitor on the main site for now). Identifiers are on vendor pages in the ops repository's `runbook/`. The partner is Mechanism; the project runs pro bono under Under Over Through, so the organiser line is "Under Over Through x Mechanism" and the answers are owned jointly by Under Over Through and Mechanism (corrected the same day from an earlier assumption that UOT alone owned them), with Under Over Through running the system and the spreadsheet shared with Mechanism at the end. Placeholders replaced in the workshop file, the copy file and the trust page text. Still open on Marco's side: the domain's auto-renew and holding account.

---

## 2026-10-28, Wednesday afternoon. The walking skeleton

### What exists now (branch `skeleton`, pull request to `main`)

The thinnest path through every part of the system, all real, deployed to a preview on Netlify, and walked end to end in a browser against the local stack:

- `packages/db`: the schema from the architecture plan as Drizzle tables, one generated SQL migration, the queries (every one scoped by workshop or participant), the workshop loader. Tests run the real SQL on PGlite, a Postgres compiled to WebAssembly that runs inside the test process, so `npm test` needs no database and CI no service. 13 tests, including the cross-workshop proofs.
- `apps/api`: the Hono app with every route in the contracts; the keyed hash of the code; byte caps before parsing; strict schemas; error codes on every path; rate limits without addresses (ADR 0012); the open window. `netlify/functions/api.mts` hands `/api/*` to it; `apps/api/dev.ts` runs it locally with a local Postgres. 16 tests through `app.request()`.
- `apps/web`: Svelte and Vite. Wave and invite links, join, consent, one session of W warm-ups then C checkpoints, answers sealed on the device before storage, an outbox synced in bounded batches, accepted events kept fourteen days and re-sent if the server lacks them, "I have a code" continuing from the server's record, the privacy panel with live values, delete me. 11 tests for the pure logic and the store.
- `tools/workshop/export.ts` opens a workshop's answers on your machine with the private key file and writes a CSV with fresh pseudonyms. `tools/ops/pepper.ts` makes a pepper the way keygen makes a key. `tools/ops/migrate.ts` and `tools/workshop/sync.ts` run in the Netlify build so no connection string touches a laptop.
- Two new error codes with runbook entries: `REQUEST_INVALID`, `REQUEST_TOO_LARGE`. ADR 0012 for the libraries and the rate limiting. Learning note 06 walks an answer through the files.

### The walkthrough, as it happened

Open the wave link; the URL is cleaned to `/rural-manufacturing/`; New here; consent; card 1 of 4 "What is a typical Tuesday night?"; an answer with an emoji saved, "Synced."; card 2 set aside; two more answers; "That is a session." with the code masked; reveal; the privacy panel: cookies 0, one host, key `de7f-…` (local), 1 session and 4 events on the server, sealed. The database rows start with `v1.`; the export tool, run with the development key, wrote the three answers back in plain text, emoji intact, and nothing for the set-aside card. Then the device storage wiped, "I have a code", the code typed: card 1 was the one warm-up not yet answered, and the panel showed the earlier answers still on the server.

### Findings on the way

- The local on-disk Postgres is one process at a time: stop the development API before running the export locally. Neon has no such limit. Written into learning note 06.
- "Cards already answered" came from the device store only, so a wiped device repeated the first card. The client now combines the device's record with the server's. Found by the walkthrough, not by a test; a test for `sessionCards` with a server-provided set would have caught it, and the UI builder's brief will say so.
- A session row is created when a session starts, so an open-and-leave produces an empty session. Harmless; "sessions count" can later count only sessions with events.
- `npm install` with several packages in one command sometimes installed only the first; `npm ls` afterwards is the habit now.
- Prettier formats Svelte only with its plugin, and a chained command stopped silently when the formatter failed. Added the plugin; check exit codes, not output.
- A type that is a union of two database drivers cannot call methods whose generics differ; typing the connection as the common Postgres base fixed it (ADR 0012).
- Web Crypto wants a `Uint8Array` over a plain `ArrayBuffer`; one from a library may be typed over a shared buffer. Copy into a fresh array.

### How to verify by hand

```
npm run check                                   # 105 tests, svelte-check, formatting
npm run dev:api                                 # terminal 1
npm run dev:web                                 # terminal 2, then open localhost:5173/rural-manufacturing/join/wave-1
node tools/workshop/export.ts rural-manufacturing --key .secrets/dev-rural-manufacturing.private-key   # with the API stopped
```

### For Marco: the staging deploy needs two secrets, set once in Netlify

1. `node tools/ops/pepper.ts staging` writes `.secrets/staging.pepper`; `pbcopy < .secrets/staging.pepper`; in Netlify, Project configuration, Environment variables, add `WB_PEPPER` with the value scoped to **Branch deploys** and **Deploy previews** only; paste the same into the vault as "World Builder: staging pepper"; delete the file.
2. In Neon, project `world-builder`, branch `staging`, copy the connection string (role `neondb_owner`, database `neondb`, the direct one or the pooled one both work with the HTTP driver). In Netlify add `DATABASE_URL`, same two scopes. Into the vault as "World Builder: Neon staging connection string".
3. The click path for both, field by field, is section 5 of `docs/account-setup.md`. Say so, and the `staging` branch gets created from `skeleton`; its first deploy applies the migration, loads the workshop, and the health endpoint at `https://staging--worldbuilder-uot.netlify.app/api/health` reports the database. Production's two values come in hardening week, scoped to **Production** only.

### Still open

- The first-session intro, the Later pile, install prompts and dictation hints: week two, UI builder.
- The deck engine with seeded shuffle and defer rules: week two, deck builder.
- The backup job, the Better Stack heartbeat, drills: Thursday and Friday.
- Branch protection on `main`: Friday, after this lands.

---

## 2026-10-28, Wednesday evening. Staging secrets set; the first deploy failed at the function; the function is now bundled

### What

- Marco set `WB_PEPPER` and `DATABASE_URL` in Netlify for the Deploy Previews and Branch deploys contexts, both marked secret. `docs/account-setup.md` gained section 5 with the click path, field by field, including what the free plan does with the scopes once the secret flag is on. One pepper was generated, set, and then lost before it reached the vault; Netlify never shows a secret again, so it was replaced with a fresh one (nothing had been stored under it) and the vault came first the second time.
- The `staging` branch was created from `skeleton` and deployed. The build ran (migration, workshop sync, client), but every `/api/*` path answered 502 with `Cannot find module '/var/task/node_modules/@wb/contracts/src/index.ts' imported from /var/task/netlify/functions/api.mjs`. Netlify's packager had turned the function into JavaScript but left the workspace packages outside the file, and its copy of them carried manifests without the TypeScript source behind the links.
- The fix: the build now makes the function file itself. `tools/ops/bundle-api.ts` bundles `netlify/functions/api.mts` with esbuild into `netlify/functions-build/api.mjs`, one file with no imports left to resolve, and refuses to finish if any import other than a Node module would remain outside. `netlify.toml` runs it as the third build step and names that folder as the functions directory. The deploy's commit is baked into the file, so `/api/health` now reports the exact commit that is running.
- `@wb/db` was split so the function's import graph never contains PGlite: the package root exports the schema, the queries and `connectNeon`; the dispatcher that also knows PGlite, and the migrator, moved to `@wb/db/connect`, used by tools, tests and the local server. `Db` lives in `packages/db/src/types.ts`.
- The health route had a flaw the bundle test exposed: it checked the rate limit before its own database guard, so an unreachable database would have produced a 500 `SERVER_ERROR` instead of the 503 the monitor expects. The limiter now sits inside the guard.
- Tests: `apps/api/test/bundle.test.ts` walks the import graph from the function entry (reaches the app, the contracts, the Neon connector; never PGlite, the tools-only connector, or `@wb/crypto`), then builds the real bundle into a temporary folder, checks its text, and runs it in a plain Node process with a database host that cannot exist, expecting 503, `ok: false`, `dbReachable: false` and the baked-in version. `app.test.ts` gained "health when the database is unreachable". 110 tests.
- esbuild is a declared development dependency now (ADR 0012); it was already installed through drizzle-kit and Vite. ADR 0011 has an amendment. Learning note 07 explains imports, links, and bundling. The runbook has an entry for "function answers 502 on every path", with the one-minute rollback. The ops runbook (private) records the variable names, contexts and vault item names, and the staging compute.

### Why

A deployed function runs from a zip on a server with no repository and no `npm install`. Whatever it imports has to be in the zip, already JavaScript. Leaving that to a packager's heuristics put the first failure at the first request, in production-like conditions, with the cause three layers away. Making the artefact ourselves puts the failure at build time, with the import's name, and leaves one readable file as what runs.

### How to verify

```
npm run check                                              # 110 tests, incl. the graph and bundle tests
node tools/ops/bundle-api.ts --commit $(git rev-parse HEAD)   # writes netlify/functions-build/api.mjs, prints size and version
grep -c "^import" netlify/functions-build/api.mjs          # 0: nothing left to resolve
```

Then the staging deploy: the Netlify deploy log has the line `bundle-api: wrote ... (NNN KB, version <commit>)`, and `curl https://staging--worldbuilder-uot.netlify.app/api/health` answers 200 with `"ok":true`, `"dbReachable":true`, the commit as `version`, and the workshop `rural-manufacturing` as `open`. Learning note 07 has the by-hand run of the bundle with a database that cannot exist.

### Decisions made on the way

- **Our own bundling step, not `node_bundler = "esbuild"` in `netlify.toml`.** That setting would make Netlify's packager inline packages too, but it would also follow the literal dynamic import of PGlite into the artefact, and which packager Netlify picks for a TypeScript function is a heuristic that has changed before. One tool we run, with a check and a test, is legible; a setting whose behaviour we infer from a failure is not.
- **Not minified.** Bytes do not matter at 1.2 MB on a function; a readable artefact does.
- **The Neon connector at the package root, the dispatcher at a sub-path**, rather than hiding the PGlite import from the bundler with a non-literal specifier. The split states the rule in the package's shape and a test enforces it.
- **The limiter inside health's guard**: a health check must describe the outage, not become part of it.

### Open

- The bundle is 1.2 MB, a third of it Zod's translations of its own error messages. Harmless; worth a look if cold starts ever matter.
- CI failed once on this branch with a test timing out at 5 seconds: a sync test on PGlite took 5.2 s on the shared runner while eighteen test files ran side by side. The test timeout is now 30 s in `vitest.config.ts`. If a test needs anything near that, it is the test that is wrong, not the limit.
- The first join on staging answered `WORKSHOP_CLOSED`, correctly: the workshop opens on 16 November and the API refuses joins outside the window. To try staging before then, `workshop.staging.json` may now name an earlier `opensDay` (strict schema, ADR 0004 amendment); the sync tool stores it for staging and the folder's day for production, the client uses the same day to word its screen, and a participant who arrives before the opening day sees "Not open yet. This opens on 16 November 2026." instead of a bare error code. Tests in contracts and db.
- Walked on staging in the browser pane after the second redeploy (commit `2071c16`): the wave link cleaned itself to the workshop address and counted the open; New here, consent, join 200; four cards, three answered (one with an emoji) and one set aside, "Synced." after each; the session end with the masked code; the privacy panel: 0 cookies, one host (`staging--worldbuilder-uot.netlify.app`), microphone, camera and location blocked by policy, key `de7f-523e-d6db-ad50 (staging)`, 1 session and 4 events sealed on the server, 0 waiting. `/api/health` then reported `eventsToday: 4`. The API sets no cookie on any path. Staging's data is disposable; this test participant stays.
- One thing the panel got wrong: "Version: local". Vite only exposes variables that start with `VITE_`, and Netlify's commit is `COMMIT_REF`. `apps/web/vite.config.ts` now defines `import.meta.env.VITE_COMMIT_REF` from it at build time, so the panel and `/api/health` report the same commit; on a laptop the panel still says "local". Verified on staging at commit `e87d838`: the panel and `/api/health` show the same version, and a reload of the page found the saved code and the four sealed events.
- Staging verified after the redeploy, about 45 seconds after the push: `https://staging--worldbuilder-uot.netlify.app/api/health` answered 200 with `ok: true`, `version: fbec63f` (the pushed commit), `dbReachable: true`, no backup yet, and `rural-manufacturing` as `open`. The API answers with HSTS and no cookie; the client page carries the self-only Content Security Policy.

---

## 2026-10-29, Thursday. The skeleton is on main; production serves the client; two gaps the production deploy showed, closed

### What

- Pull request 1 (`skeleton` into `main`) merged with a merge commit, `2e47c07`, after Marco tried staging on his phone and read the log. Four checks passing, one skipped. The tree on `main` is identical to the skeleton's last commit `d6b6c35`; the merge commit only records the merge, so the hashes this log quotes stay in `main`'s history.
- Netlify deployed `main` to production within a minute: `https://worldbuilder.under-over-through.co` serves the client at version `2e47c07` with the self-only Content Security Policy and HSTS. The `skeleton` branch is kept on GitHub for now. The `staging` branch deploy stays at `d6b6c35`, the same tree.
- Production has no API until hardening week, by plan: the Production context has no `WB_PEPPER` and no `DATABASE_URL`, so the build's migration and sync steps did nothing (as designed) and the function threw at its first request. Netlify turned that into a 502 whose body was its own exception record (`DATABASE_URL is not set for this deploy context`, with a stack trace of file positions in the bundle; nothing secret, nothing personal). That showed two gaps, both closed in the same afternoon:
  1. **The function had no error code for "my secrets are missing".** It now reads its three pieces of configuration (`DATABASE_URL`, `WB_PEPPER`, the pepper's shape) inside one guard; when any is missing it logs one line per function instance naming the variable, never its value, and answers every `/api/*` path with 503 and the new code `SERVER_NOT_CONFIGURED`, before the app exists, so the answer never depends on the database. The code is in the contracts and the runbook; the bundle test now builds the file once and runs it three ways in plain Node: unreachable database (503, `ok: false`, the baked-in version, as before), no `DATABASE_URL` (503 with the code on health and on a join), no pepper or a short one (503 with the code).
  2. **A new arrival before the opening day was only turned away by the API.** The client checked the day itself only for a returning participant, so on production today "New here" led to consent and then "Something went wrong: CLIENT_SYNC_FAILED". Now one small function, `apps/web/src/lib/days.ts`, says where a day falls against the workshop's days (`before`, `open`, `after`), and the client uses it for a new arrival as well as a returning participant: before any request, "Not open yet. This opens on 16 November 2026." or "This workshop has closed." The server stays the authority, with `WORKSHOP_CLOSED` once a request is made; the screen is the same either way. Tests for the rule in `apps/web/test/days.test.ts`; the wiring in `App.svelte` is two lines and has no component test, the client has no harness for one yet.
- 119 tests.

### How to verify

```
git log --oneline -2 origin/main           # 2e47c07 Merge the walking skeleton into main, then d6b6c35
git diff --stat d6b6c35 2e47c07            # prints nothing: same tree
npm run check                              # 119 tests, incl. the three bundle runs
node tools/ops/bundle-api.ts && env -u DATABASE_URL -u WB_PEPPER node -e "import('./netlify/functions-build/api.mjs').then(async (m) => { const r = await m.default(new Request('http://localhost/api/health')); console.log(r.status, await r.text()); })"
```

The last line prints the log line `SERVER_NOT_CONFIGURED DATABASE_URL is not set for this deploy context`, then `503 {"error":"SERVER_NOT_CONFIGURED","message":...}`. Once this is on `main`: `curl -s https://worldbuilder.under-over-through.co/api/health` answers 503 with that body instead of Netlify's exception record, and the production address itself shows "Not open yet. This opens on 16 November 2026." in place of the welcome screen; staging, whose opening day is 28 October, still shows the welcome screen.

### Decisions made on the way

- **A merge commit, not a squash.** This log quotes commits by hash; a squash would have left those hashes only on a branch that may be deleted.
- **`staging` not fast-forwarded to the merge commit.** Same tree; a rebuild would only change the version string. From here, `main` is production, pull requests get deploy previews against the staging database, and `staging` is fast-forwarded to `main` whenever the stable staging address should show what production will.
- **Production secrets stay unset until hardening week**, as planned on 28 October, even though the domain now serves the client. Nobody has the address before the newsletter on 16 November; and with this change a visitor who finds it early is told the opening day.
- **The not-configured answer comes from the function, not the app.** The app needs a database to exist; the answer must not. It is also kept for the instance's life: variables change only with a deploy, and a deploy makes new instances, so re-reading them per request would only repeat the log line.
- **The client's day check is the same rule at both ends**, opening and close, for a new arrival and for a returning participant, in one function with a test, instead of two comparisons written out in two places.

### Open

- Thursday's monitor in Better Stack goes on staging's health endpoint until production has its secrets; on production it would alert for a known reason, and `SERVER_NOT_CONFIGURED` is now the body it would see.
- Next, per the plan: the backup job in the ops repository, the Backblaze application key, the monitor. Friday: restore and decrypt drills, branch protection on `main`, the walkthrough.

---

## 2026-10-29, Thursday afternoon. The nightly backup job; Marco's first phone test

### What

- The backup job, in the ops repository (`world-builder-ops`, commit `7a00b0d`): `.github/workflows/backup.yml` runs `scripts/backup.sh` at 07:17 UTC for each database whose connection string is set, and on demand. One whole-database dump as plain SQL and one export per workshop (its own rows, one CSV per table), each sealed to the backup key with `age` on the runner, uploaded to the Backblaze bucket under `<target>/database/<day>/` and `<target>/workshops/<slug>/<day>/`, and kept as the run's artifact for 14 days. Then a `backup_runs` row per file, which `/api/health` reports as `lastBackupAt`; rate buckets older than an hour deleted; the Better Stack heartbeat pinged, or its `/fail` address on failure.
- `scripts/test-backup.sh` runs the script with stand-ins for `pg_dump`, `psql`, `age`, `aws` and `curl` and checks the file names, the bucket keys, the rows, the heartbeat, the refusal of a malformed slug, and that none of the stand-in secrets reached a log or a file. The ops repository's `checks.yml` runs it with shellcheck on every push. Thirteen checks; the first version failed one of them, because the loop split slugs on spaces and the fixture's `bad slug!` became two words, one of which passed the shape check. Slugs are now read one per line.
- Ops runbook pages: `backups.md` (new: the job, secrets and variables, retention, checks, how to run by hand, how to restore, what can go wrong), `backblaze.md` (the key, Object Lock 14 days, the lifecycle rule), `betterstack.md` (the heartbeat; the health monitor on staging), `neon.md` (direct strings for `pg_dump`; the `backup` role for production, with its grants).
- The drill scripts, in the ops repository (its pull request 1, commit `fd81f60`): `scripts/unseal.sh` opens one sealed file with the backup key and says what it holds; `scripts/restore.sh` opens a dump, loads it into a scratch database and prints a count per table next to the source's, after refusing a pooled string, a database that already holds tables and a dump that is not ours; `scripts/test-restore.sh` checks both with stand-ins, 12 checks; `runbook/restore-drill.md` is Friday's procedure with the expected observations. Written on Thursday evening while Marco was away, so that Friday's drill is a run and not a build.
- `.prettierignore` gains `.claude/worktrees`: the app keeps session worktrees inside the checkout (excluded from git locally, not through `.gitignore`), and `npm run check` was reading a built function bundle in one of them.
- Here: `docs/account-setup.md` section 6, the click path for the five values (backup key with `age-keygen`, Backblaze key and the two bucket rules, the direct Neon string, the heartbeat, the monitor); the runbook's Backups entry rewritten; ADR 0011 amended (14 days, not 30; one job per database); learning note 08.

### Why

The plan makes backups a week-one item that cannot follow later. The free tier's six-hour window is covered by two copies at two other vendors, each a file nobody can open without the backup key, and a heartbeat turns a backup that silently stops into a morning alert.

### How to verify

```
git clone git@github.com:m-under-over-through/world-builder-ops.git && bash world-builder-ops/scripts/test-backup.sh   # ok: 13 checks passed
bash world-builder-ops/scripts/test-restore.sh   # ok: 12 checks passed
```

Once the five values are set (section 6 of `docs/account-setup.md`): `gh workflow run backup.yml --repo m-under-over-through/world-builder-ops -f target=staging`, watch it under Actions, then `curl -s https://staging--worldbuilder-uot.netlify.app/api/health` shows `lastBackupAt` today, Backblaze shows today's folder, and the heartbeat is up.

### Decisions made on the way

- **14 days, everywhere, not 30.** The trust page says the last copies expire within two weeks of the deletion day; a 30-day artifact would have broken that by itself. Object Lock, the lifecycle rule and the artifact all say 14.
- **Deletion is stopped by the lock, not by the key.** Backblaze's console cannot make a key without the delete capability; the bucket's governance-mode lock is what no application key can override. The plan's "write and list, no delete" is delivered that way.
- **Plain SQL dumps.** A restore is `psql < file`, readable with `less`; size does not matter at a few megabytes.
- **The owner's string for staging, a `backup` role for production.** Staging's data is disposable and its string is already in the vault; production gets a role that can read, record a run and prune, and nothing else, so a leaked ops secret cannot alter participant data. The grants are on the Neon page.
- **No real database on the laptop.** The script runs against stand-ins here and against the real database only in Actions, where the connection string is. The first real run is the verification; it waits for Marco's values.
- **The AWS command line with two checksum variables** rather than Backblaze's own tool: it is on every runner, and the two variables are the known adjustment for Backblaze.
- **`RESTORE_URL`, not `DATABASE_URL`, for the drill.** The restore's target has its own name, so a line copied from the job can never point a restore at a live database, and the script refuses a database that already holds tables. The guard is in the name and the refusal, not in the operator's attention.

### Open

- **Staging could not reach its database from about 16:00 UTC.** Resolved the same evening: the Neon branch behind staging had expired on the console's one-day default, not a password change. The evening entry below has the cause, the fix and the corrected pages.
- The first real run, once the five values exist. Then Friday's restore drill into a scratch Neon branch and the decrypt drill with the key from the vault, both scripted now (`runbook/restore-drill.md` in the ops repository).
- Marco's first phone test of staging, two observations, to act on in week two's UX pass:
  1. **A link that cleaned itself lost the wave.** He opened the wave link on the Mac without starting, then opened the same tab on the iPhone through Safari's tabs from other devices. The client had replaced the address with `/rural-manufacturing/` on the Mac (so a reload would not count a second open, and so an invite token never lingers in the address bar), and that cleaned address is what Safari carried over. On the phone there was no wave, no stored arrival and no code, so the welcome screen could only say "open the link you were sent". The same happens to anyone who shares the page from the browser after opening it. Fix to decide: keep the wave in the address bar (a wave is not a secret) and count an open once per device instead of per load; keep cleaning only invite links.
  2. **The code reads as a puzzle.** The session end shows the code with Copy, but the place to type it, "I have a code", exists only on a device that has none; on the device that already remembers, there is nothing to paste into, which is correct and still confusing. To decide: say on the session-end screen what the code is for ("only if you open this on another device"), keep "I have a code" reachable from the privacy panel, and word the welcome screen for the three cases (link, code, neither). The architecture plan's position stands: only something the participant carries can prove a second device is the same person, and the code is that thing; the work is in the wording and the placement.

---

## 2026-10-29, Thursday, late afternoon. The wave link survives sharing; an open is counted once per device

### What

- **The wave link stays in the address bar.** The client no longer replaces `/<slug>/join/<wave>` with `/<slug>/` after it loads. A wave is not a secret (it is in a newsletter), so a copied address, the share sheet and Safari's tabs from other devices all still carry a link that joins. Only an invite link is still replaced, because its token works once and must not linger or travel.
- **An open is counted once per device.** The client asks the API to count the open only the first time this device arrives through this wave. The guard is the `arrival` the device's store already kept (the wave or invite of the first link opened): when the stored arrival is this wave, the open is not posted again. A reload, a later visit, or a returning participant following the newsletter link again adds nothing; a cleared browser, a "delete me", a second device, or a different wave counts as new. The wave's `opened_count` therefore means "devices that opened the link". Still no cookie and no address; still approximate.
- Where: `apps/web/src/lib/route.ts` gets the stored arrival's shape, `parseArrival` (reads the stored text back, and anything that is not what we wrote as no arrival) and `countsAsOpen` (the rule, one line, named so it can be tested and pointed at); `apps/web/src/App.svelte`, `onMount`, uses them. The comment on `waves.openedCount` in the schema, the funnel paragraph in the architecture plan (6.3), the screen map's two landing rows, the runbook's confirm line for `JOIN_WAVE_UNKNOWN`, and ADR 0006 (an amendment; the accepted text stays) now say what the number means.
- The API is untouched: the route, the rate budget and the query are the same; what changed is when the client calls it. No new error code. 122 tests (3 new, in `apps/web/test/deck-and-route.test.ts`).

### Why

Marco's first phone test of staging, this afternoon: he opened the wave link on the Mac without starting, then opened the same tab on the iPhone through Safari's tabs from other devices. Safari carried the cleaned address, which has no wave; the phone had no stored arrival and no code, so the welcome screen could only say "open the link you were sent". The rewrite existed so a reload would not count a second open and so an invite token never lingers. Counting per device keeps the first purpose without the rewrite; the second purpose only ever applied to invites.

### How to verify

```
npm run check                                   # 122 tests
npx vitest run apps/web/test/deck-and-route.test.ts   # the rule and the stored arrival
```

On the pull request's deploy preview (its API runs against the staging database):

1. Open `/rural-manufacturing/join/wave-1` in a fresh browser without starting. The address bar keeps the link. The browser's network tab shows one `POST /api/rural-manufacturing/waves/wave-1/opened`. Reload: no second post.
2. Copy the address from the address bar and open it on a phone, or in a private window. It shows "New here" and can join, and that device posts its own open.
3. On a device that has a code, open the wave link again: it lands on the next card, with no post.
4. An invite link still works once, and the address becomes `/rural-manufacturing/` as before.

The wave's `opened_count` is in the `waves` table, visible through the export tool or a query against staging. `/api/health`'s `eventsToday` counts events (answers and the like), not opens, so it does not move with this.

### Decisions made on the way

- **The guard is memory the device already had, not a new cookie or a new stored value.** The store already kept the arrival so the welcome screen knows which wave to join through; the same record answers "has this device opened this wave before". Nothing new is written to the device.
- **The rule is one line and still a named, tested function.** `countsAsOpen` is where the next person looks when the number surprises them; the test says in words what counts and what does not.
- **The stored arrival is read defensively.** `parseArrival` returns no arrival for damaged or foreign text instead of throwing inside `onMount`, which would have left the screen on "Loading…".
- **A device that arrived through an invite and later opens a wave link counts as an open for that wave**, and its arrival becomes the wave. Rare, and the number is approximate by design.
- **A failed post is not retried.** If the API is unreachable or the wave's budget is spent at that moment, the arrival is stored anyway and the open is lost. The counter is a rough funnel, and a retry queue for it would be more machinery than the number is worth.
- **ADR 0006 is amended, not rewritten**, in the style of the amendment to ADR 0011. The comment on `ROUTES.waveOpened` in `packages/contracts/src/api.ts` ("Called by the join page when it loads") is the integrator's to change; proposed in the pull request: "Called by the join page the first time a device opens this wave."

### Open

- Marco's second observation from the phone test, the wording of the code's screens, is a separate decision and is not touched here.
- This entry was written alongside the "Thursday afternoon" entry and merged after the evening and night entries; it sits here by its time of day.
- **The pull request's deploy preview did not build at first, and not because of this change.** The build's first step, `migrate.ts`, was refused by the staging database with `password authentication failed for user 'neondb_owner'`. The evening entry has the cause: the Neon branch behind staging had expired on the console's one-day default. Once it was recreated, an empty commit (20bf6f1) rebuilt the preview, which answered `dbReachable: true`. Before that, the four preview checks were run on the local stack instead: the worktree's client against `apps/api/dev.ts`, in the desktop app's browser. First open of the wave link: address kept, one `POST .../waves/wave-1/opened`, "New here". Reload: no post. Storage cleared (a second device): one post. After joining, the wave link again: "Card 1 of 4", no post. An invite link: address became `/rural-manufacturing/`.

---

## 2026-10-29, Thursday evening. Staging's database branch expired on a Neon timer; recreated

### What

- Found why staging lost its database at about 16:00 UTC: Neon's Create branch dialog ticks **Auto-delete: After 1 day** by default, and the `staging` branch of 28 October was created with that default in place. Neon deleted the branch, compute and all, a day later. From Netlify the vanished compute answered `password authentication failed for user 'neondb_owner'`, which is why the afternoon's diagnosis pointed at the password. Marco saw the default in the dialog, and the Branches page listed `production` alone.
- Ruled out before that: no secret in either repository, no workflow or script that talks to Neon's control plane, no Neon tool or key on the laptop. Neon's "new organization" email of 14:36 UTC is a lifecycle mail sent a day after the welcome mail of 14:34 UTC on 28 October; it changed nothing.
- Marco recreated `staging` (`br-muddy-pine-b58g7t0f`, parent `production`, Auto-delete set to never) and put the new string in the vault and in Netlify's `DATABASE_URL` under Deploy Previews and Branch deploys. Nothing was lost: staging held test data only, and the first deploy recreates the tables and reloads the workshop. The previews proved the Deploy Previews value at once: pull request 4's rebuilt preview answered `dbReachable: true` with the workshop loaded. The stable staging address stayed on the old deploy, because Netlify's Trigger deploy button builds the production branch, not `staging`; staging was rebuilt by fast-forwarding `staging` to `main` (1b74e9e), the documented way to refresh it.
- Docs corrected. `docs/account-setup.md` section 2 says to set Auto-delete to never. The runbook's Neon entry and the ops page `runbook/neon.md` give the real cause, the check (is the branch listed; Monitoring, System operations) and the fix, and the ops page carries the new branch id. `runbook/restore-drill.md` says to leave the one-day timer on the drill branch, where it is the right behaviour. Note 08 has the lesson under "What can go wrong".
- Pull request 4 got an empty commit (20bf6f1) so Netlify builds its preview again; pull request 3's preview rebuilt with this entry. Both previews build against the new branch and answer `dbReachable: true`.

### Why

A database branch with a timer is a new idea in this project: Neon treats a new branch as disposable unless told otherwise, and the console says so only in a dropdown. Production is the default branch, which Neon refuses to expire, so the real data was never exposed to this; every branch created by hand from now on needs the dropdown read.

### How to verify

- `https://staging--worldbuilder-uot.netlify.app/api/health` answers `dbReachable: true` and lists `rural-manufacturing` as open.
- The deploy previews of pull requests 3 and 4 build, and their `/api/health` says the same.
- In Neon, Branches, `staging` shows no expiry on its overview.

### Decisions made on the way

- **Auto-delete off for `staging`, on for `restore-drill`.** The drill branch is meant to vanish, and the timer is a second guarantee that it does. Staging and production are not.
- **An empty commit to retry a preview.** Netlify's Retry button lives in its console; a commit whose message says why is the same action, kept in the record.
- **Staging rebuilt by fast-forward, not from the Netlify console.** The morning entry already names fast-forwarding `staging` to `main` as the way to refresh the stable address; Netlify's Trigger deploy builds the production branch and cannot rebuild a branch deploy. Both runbook pages now say so.

### Open

- The compute id of the new `staging` branch, for `runbook/neon.md`: the `ep-` name on the branch's Computes tab, also the first label of the connection string's host.

---

## 2026-10-29, Thursday night. The first backup ran against staging; two fixes on the way; the backup key replaced

### What

- Marco completed section 6 of `docs/account-setup.md`: the backup key, the Backblaze writer key and the two bucket rules, Neon's direct string, the Better Stack heartbeat and monitor. Four secrets and one variable now exist in the ops repository.
- The first key pair was voided before use: the whole key file, secret line included, was pasted into the session, and a session transcript is not a vault. A new pair was generated with a command that shows only the public half (`age-keygen -o`), its public key set as `AGE_PUBLIC_KEY`, and the old file left for Marco to delete. Nothing had been sealed with the old pair.
- Three runs of `backup.yml` against staging, started by hand:
  1. Run 40963230115 failed in the dump: `pg_dump: error: aborting because of server version mismatch`, server 18.6, pg_dump 16.15. The install step had fetched client 18, but the runner's own PostgreSQL 16 answered through Ubuntu's `pg_wrapper`. Fix: the install step puts `/usr/lib/postgresql/18/bin` first on the path for the later steps and fails at once if the pg_dump there is not an 18.
  2. Run 40963527753 dumped and sealed both files, then Backblaze refused the upload: `Content-MD5 OR x-amz-checksum- HTTP header is required for Put Object requests with Object Lock parameters`. With the newer checksum types turned off, `aws s3 cp` sent neither. Fix: each file goes up with `aws s3api put-object --content-md5`, and the test's aws stand-in checks the MD5 against the body (`ok: 13 checks passed`).
  3. Run 40963927650, from the fix branch, went through: `dumping the database`, `sealed staging-database-20261029T221151Z.sql.gz.age, 2497 bytes`, `sealed staging-workshop-rural-manufacturing-20261029T221151Z.tar.gz.age, 0 events`, `uploading to world-builder-backups`, `recording the run`, `heartbeat sent`, `done: 2 sealed files`. Artifact `backup-staging-40963927650`, 3822 bytes, kept until 12 November. Staging's health now says `lastBackupAt: 2026-10-29 22:12:02`.
- Both fixes are ops pull request 2 (branch `pg-dump-18-on-path`, 9e1d1a0), with the runbook's two "what can go wrong" bullets rewritten to say what happened; note 08's bullets say the same.

### Why

The stubbed test proves the script's logic, not the runner or the vendors: the runner's path and Backblaze's Object Lock rule only show on a real run. Both failures stopped before anything was written, and the fix branch could be run with `--ref` before merging, so `main` never carried a job that was known to be broken.

### How to verify

- `https://staging--worldbuilder-uot.netlify.app/api/health` shows today's `lastBackupAt`.
- Actions in the ops repository: run 40963927650 green, with the seven log lines above; its artifact listed for 14 days.
- Backblaze, Browse Files, `world-builder-backups`: `staging/database/2026-10-29/` and `staging/workshops/rural-manufacturing/2026-10-29/` hold one `.age` file each.
- Better Stack: the heartbeat is up, after two failure pings from the first two runs.

### Decisions made on the way

- **MD5 in the request, not the newer checksums back on.** Backblaze's answer names both as acceptable; the MD5 is one line with `openssl`, works with the newer checksum types still off, and the service verifies the body against it.
- **Fix branch runs before the merge.** `gh workflow run --ref <branch>` runs the job from a branch with the repository's secrets, so a fix is proved on a real run before it reaches `main`. The schedule keeps running `main`, so ops pull request 2 should merge before the first night.

### Open

- Ops pull request 2 to merge before the nightly schedule, or the night's run fails the same way and the heartbeat alerts.
- Marco: delete `.secrets/backup.age.key` once the vault note and the two prints exist; confirm the Backblaze folders and the heartbeat; the compute id for `runbook/neon.md`.
- Friday: the restore drill from this backup, with the drill scripts of ops pull request 1; the decrypt drill from paper.

---

## 2026-10-30, Friday. Four pull requests merged; the restore drill, for real: staging deleted by mistake and brought back from the morning's backup

### What

- Morning: the four open pull requests merged with merge commits, in this order: ops 2 (the first-run fixes), ops 1 (the drill scripts), app 3 (the backup docs), app 4 (the wave fix; its build-log entry moved to its place by time of day on the way). The backup job then ran green from `main` (run 41074724799) and `staging` was fast-forwarded to the merged commit `a6b39f1`. The night's scheduled run had come at 14:18 UTC, seven hours after its 07:17 slot, and failed the first way, `main` not yet carrying the fix; the heartbeat alerted once.
- The drill, by hand, from `runbook/restore-drill.md` in the ops repository, now cloned at `~/Documents/Dev/world-builder-ops`. Step 1 from the bucket: Backblaze's browser download puts the folder path in front of the file name (`staging_database_2026-10-30_staging-database-20261030T144748Z.sql.gz.age`); the scripts read the suffix and did not mind. Step 2, the decrypt drill: the key typed from the printed copy, checked with `age-keygen -y` against `AGE_PUBLIC_KEY` (a match), then `opened ..., 7950 bytes` and `a database dump: 9 tables, 0 sealed answers`. Zero answers is right: staging had been recreated the evening before.
- Step 3 went wrong in the most useful direction. In Neon's branch list, meaning to create `restore-drill`, Marco deleted `staging`. Neon has no undo for a deleted branch. So the scratch database became the real thing: `staging` recreated from `production` with Auto-delete set to never, its direct string into `RESTORE_URL`, and `scripts/restore.sh` loaded the morning's dump: `loading 9 tables`, then `workshops 1`, `waves 1`, `participants 0`, `sessions 0`, `events 0`, `invites 0`, `backup_runs 2`, `rate_buckets 1007`, `events with a sealed body: 0; with any other body: 0`, `done: 9 tables restored`, five seconds from sealed file to counted tables. The comparison against the source could not run, the source being gone; the proof was the deploy and the health endpoint instead.
- The new string went into the vault, into Netlify's `DATABASE_URL` under Deploy Previews and Branch deploys, and into the ops secret `NEON_STAGING_URL`. The backup job run from `main` proved the secret at once (run 41084775381, the restored database dumped again). Staging's rebuild took three tries: the Trigger deploy button built production; the branch deploy's own Retry failed with `migrate: expected a postgres:// URL in this context`, the value under Branch deploys having been pasted in another shape than the plain string; pasted again as the plain `postgresql://` string, the retry built, and health answered `dbReachable: true` with the restored `lastBackupAt`.
- About an hour and a quarter from the first download to the green health line, the detour included.
- Docs: the runbook gains a Netlify entry for the `migrate: expected a postgres:// URL` message and the Trigger deploy button; note 08 records the drill. In the ops repository: `runbook/restore-drill.md` (the download's name, the "staging itself is gone" variant, the record of this drill), `runbook/netlify.md` (the same two lessons), `runbook/neon.md` (the new branch id).

### Why

A drill is for finding what the runbook got wrong before it matters, and this one found four things: the download's name, the Trigger deploy button, the shape of a pasted string, and that one wrong click in the branch list deletes a database with no undo. The restore itself was the part that could not be allowed to surprise anyone, and it did not.

### How to verify

- `https://staging--worldbuilder-uot.netlify.app/api/health`: `version a6b39f1`, `dbReachable: true`, `lastBackupAt` at 15:53 UTC on 30 October, `rural-manufacturing` open.
- Actions in the ops repository: runs 41074724799 and 41084775381 green; Backblaze holds two files under `staging/database/2026-10-30/`.
- Neon, Branches: `production` and `staging`, the latter with no expiry on its overview.

### Decisions made on the way

- **Restore into the recreated staging itself, not into a scratch branch.** The target was empty, the data disposable, and the point of the drill is "the database is gone". The drill page now describes this variant next to the scratch one.
- **The same click on `production` would be the same story**, with the day's answers since the last dump lost for real. Neon's protected branches prevent it and are on paid plans only; a decision for hardening week, with the price next to it.

### Open

- The heartbeat's grace period: the schedule drifted seven hours on its first night, which will trip a two-hour grace on an ordinary day. Suggested: about 12 hours. Marco's decision, one field in Better Stack and one line on `runbook/betterstack.md`.
- `rate_buckets` held 1007 rows after a day with no participants. What fills it, and whether the job's prune keeps it in check, is worth a look next week.
- Branch protection on `main`, and the walkthrough of the skeleton, still on today's list.
- The comparison run of the drill, against a live source, on the next drill day.

---

## 2026-10-30, Friday afternoon. The week-2 briefs, from an audit of the skeleton

### What

- `docs/briefs/`, new: a README with the rules every builder follows (from the plan's sections 3, 4 and 7), `week-2-plan.md` with the gap list, the file ownership table, the schedule as planned and a shortened variant, and the eight decisions Marco must take before Monday; and four briefs, one per stream: the deck engine (`packages/deck`, one day, first), the client (`apps/web`, the long pole, ten items in order), the API and database (done by Tuesday, six items), and operations (tools, runbook, scans, drills, eight items).
- The gap list comes from a read-only audit of `main` at df4a9cb against the plan's "ships by 15 November" list and the screen map, done by a separate agent so the briefs are not written from memory. The short version: the skeleton has the whole path and 122 tests; what is missing is the first-session screens, the deck rules, the wording (every string is hard-coded and errors show as raw codes), the trust page and policy pages, the failure behaviour for an unknown code and for offline join, a set of thin spots in the API's tests, and a runbook that still describes the plan in places rather than the code.
- The README map gains the `docs/briefs/` row.

### Why

The plan's week 2 is the parallel build, and its cohesion rules say the briefs are what keep parallel work coherent: one owner per file, contracts through the integrator, a test that defines done. Writing them from an audit rather than from the plan's list means they say what is actually missing, including things the plan did not foresee (the byte cap measuring the wrong unit, `JOIN_WAVE_CLOSED` unreachable, `rate_buckets` growing by the minute).

### How to verify

- Read `docs/briefs/README.md`, then `week-2-plan.md`, then the four briefs; the plan's section 4 lists the decisions.
- Check the gap list against the code where it makes a claim: `grep -rn "JOIN_WAVE_CLOSED" apps/api/src` finds no return; `apps/web/src/App.svelte` is the only component; `packages/deck` does not exist.

### Decisions made on the way

- **The deck engine is its own brief and package**, not part of the UI brief: pure logic with a contract and tests, one day, and the UI builder consumes it on Tuesday. The README has said `packages/deck` since the planning sprint.
- **The wording pass is the UI builder's first item**, before any new screen: once every string comes from `copy.md`, the partner can change words without a code change, and raw error codes stop reaching participants.
- **The briefs are written for the planned schedule** and mark what to cut if the timeline shortens, in order and with the cost of each cut; the decision stays with Marco and the partner.

### Open

- The eight decisions in `week-2-plan.md`, section 4, before Monday: timeline, `JOIN_WAVE_CLOSED`, the join limit, the look, who writes the policy texts, HSTS preload, the heartbeat grace, branch protection.
- The two contract changes the API brief relies on (`JOIN_WAVE_CLOSED` removed, the join comment corrected) are the integrator's and wait for decision 2.

---

## 2026-11-02, Monday. The eight decisions; the week starts

### What

- Marco answered the eight decisions of `docs/briefs/week-2-plan.md`; they are recorded in its section 4. In short: a complete working version for a demo on Friday 6 November, the week after for UX and UI with Marco and the partner, launch unchanged; `JOIN_WAVE_CLOSED` removed (pull request 7); the join limit raised to 120 per minute with a client retry; a designer's pass, warm, creative, informal, with the Impeccable design skills for the UI builder; the integrator drafts consent, terms and the privacy policy for Mechanism's legal review; no HSTS preload; the heartbeat grace at 12 hours (ops pull request 4); branch protection on.
- Branch protection on `main` in the app repository: pull requests only, the `check` workflow must pass, no force pushes, no deletion, no exception for administrators. GitHub's free plan refuses it on the private ops repository ("Upgrade to GitHub Pro or make this repository public"); the ops repository keeps the habit without the rule.
- The Impeccable design skills (`docs/services.md`) are installed per working copy, never committed: `.gitignore` and `.prettierignore` learn `.claude/skills` and `.claude/agents`. The UI brief carries the design direction and the commands to use.
- Better Stack paused the staging health monitor over the weekend "because it was down for too long" while staging answered `"ok":true` throughout and the nightly job ran on both days (six to seven hours late, as every day). The monitor's definition is the suspect, an inverted condition or a keyword that does not match `{"ok":true,`; Marco checks it in the console and unpauses it. The ops brief's Better Stack page gets the lesson once the cause is seen.
- The four builder sessions start today from the briefs: the deck engine first, the API, operations, and the client on the wording pass.

### Why

HSTS, for the record, since decision 6 asked for the explanation. The `Strict-Transport-Security` header tells a browser that has visited the site once to use HTTPS only for that host for the next year, so a later `http://` link or a downgrade attempt on a public network goes nowhere. That already holds for everyone after their first visit. `preload` goes one step further: the domain is submitted to a list compiled into browsers, so even the very first visit is HTTPS only. The price is that the list takes the registrable domain, `under-over-through.co`, with `includeSubDomains` required, so every present and future subdomain of the company's domain would be bound to HTTPS, and leaving the list takes months. Our app is one subdomain; the newsletter links are `https://` to begin with; so the gain is a first visit from a typed `http://` address, and the cost is a decision about the whole domain. Not worth it for this app. `includeSubDomains` on our own host is free (the app has no subdomains of its own) and goes in.

### How to verify

- `gh api repos/m-under-over-through/world-builder/branches/main/protection` answers with the rules; a push to `main` without a pull request is refused.
- `docs/briefs/week-2-plan.md`, section 4, has the eight answers.
- `git status` in a working copy after `npx -y impeccable@4.8.0 install --project --providers=claude-code --no-hooks -y` shows nothing to commit.

### Decisions made on the way

- **The design tooling is not committed.** It is a 60-kilobyte package plus a native binary per platform; each working copy installs it with one command, and the repository stays the app and its docs.
- **The policy texts are drafted by the integrator, not the UI builder**, in `docs/participant-texts.md`, so that the legal review has one file and the UI lays out whatever that file says.

### Open

- Merging during the week: with branch protection on, every pull request waits for the `check` workflow; the integrator merges after the independent review.
- The Better Stack monitor's definition, to be read in the console.

---

## 2026-11-02, Monday, late afternoon. Ops 2: pepper, migrate and workshop sync, tested

### What

- Twelve tests across three files, each running the tool as a separate process the way the build or the operator runs it, with a clean environment so the laptop's own variables never leak in.
- `tools/ops/test/pepper.test.ts`: the file holds 32 bytes in canonical base64 and a newline, mode 600 in a folder of mode 700; two runs give two peppers; the value is never on the terminal; a second run for the same name is refused with `refusing to overwrite` and the file is as it was; an unknown flag, a missing value, a stray word or a bad name is refused with the usage line and nothing written. The tool gains `--out <dir>` for the tests, the way `keygen` has it.
- `tools/ops/test/migrate.test.ts`: without `DATABASE_URL` it says `nothing to do` and exits 0; the eight wrong shapes (a `psql '...'` command, a `DATABASE_URL='...'` line, single or double quotes, a leading space, `pglite://`, another scheme, a bare word) are refused with the runbook's line `migrate: expected a postgres:// URL in this context`, a second line that says what shape is wanted, exit code 1, and the password in the test string never reaches the terminal; anything on the command line is refused with exit code 2. The tool itself gains the argument check and the second line; the first line stays what the runbook's Netlify entry quotes.
- `tools/workshop/test/sync.test.ts`: against a Postgres on disk, the staging context stores the staging key, its fingerprint and the early opening day with the folder's closing day and cap, opens the workshop and creates `wave-1`; a second run leaves one row and one `wave-1`; the production context stores the production key and the real opening day; a workshop put back to `draft` becomes `open` again and a `closed` one stays `closed`; a connection string in the wrong shape is refused without printing it; anything on the command line is refused. The tool gains the argument check and a comment on the status rule.

### Why

The brief's item 2. These three run inside the Netlify build (`migrate`, `sync`) or make a secret (`pepper`), and none had a test. The migrate refusal is the one that cost a deploy on 30 October; now its eight shapes are a test, and the build command cannot grow an argument by mistake.

---

## 2026-11-02, Monday afternoon. Ops 1: the export tool, tested; the key checked first; today's file never replaced silently

### What

- `tools/workshop/export.ts` gains three behaviours and six tests (`tools/workshop/test/export.test.ts`). The key is checked against the workshop before any row is read: the tool seals a probe to the workshop's public key and opens it with the key given, so another workshop's key is refused with `CRYPTO_OPEN_FAILED` and the workshop's fingerprint, and a malformed key file with `CRYPTO_BAD_PRIVATE_KEY`; nothing is written either way. The CSV is created exclusively (`flag: 'wx'`): a second export on the same day is refused with a line that names `--overwrite`, the flag that replaces it on purpose. Pseudonyms are handed out in a random order on every run, so two exports of the same workshop cannot be lined up by them and neither the server's ids nor the order of joining can be read back from the file.
- Two flags: `--out <dir>` (the tests use it; the default stays `.secrets/exports`) and `--overwrite`. Unknown flags, a bad slug, a missing key and a missing key file are refused with the usage line and exit code 2 before anything is opened.
- The tests seed a Postgres on disk (PGlite, in a temporary folder) with the real workshop folder sealed to a key made for the test, two or seven participants, an answered and a dismissed event each, then run the tool as the operator would, as a separate process, and read the file back: the eleven columns, every answer opened (one holds a comma, a quote, a newline and an emoji), one pseudonym per participant, `via` as the wave or `invite`, mode 600 on the file and 700 on the folder, no participant id and no code hash anywhere in the file or on the terminal, and no plain answer on the terminal.

### Why

The brief's item 1: the operator's tools must be tested and must not overwrite what they should not. The export is the one place answers are ever readable (ADR 0003), so its mistakes are the expensive ones: an export of the wrong workshop would have been a file of `[could not open]` rows found after the fact; a second run on the same day would have replaced the morning's file, scrub log and all. Fresh pseudonyms are what the architecture plan's section 14 promises in the hand-off package.

---

## 2026-11-02, Monday, midday. The participant texts, drafted for the legal review

### What

- `docs/participant-texts.md`, new: the consent screen (under 80 words), the terms, the privacy policy, the trust page's seven sections and the one-paragraph data management plan, written for a phone screen from the architecture plan's sections 6.4, 9, 13 and 14. Square brackets mark the three things the reviewers decide: a minimum age, the contact address, a governing law. The UI builder's first pull request creates the `copy.md` sections and later items take these drafts as they are; the words change when the review lands.

### Why

Decision 5 of today: the integrator drafts, Marco reviews with Mechanism's legal team, and the UI never waits for the words. One file, so the review has one thing to read and the client has one place to take the text from.

### How to verify

Read the file against the plan's sections it cites; every claim in it is a fact of the system (what the schema holds, what the headers forbid, the dates), not an intention.

### Decisions made on the way

- **"Locked" and "scrambled" instead of "encrypted" and "hashed"** in the participant-facing text, with the real terms one tap away on the trust page.
- **No promise about hosting logs.** The policy says the hosts may keep technical records under their own policies and that we do not receive them; the trust page's honest limit says why that is the truthful version.

---

## 2026-11-02, Monday night. Ops 4: the headers held to the plan by a test and by a weekly scan; the shipped dependencies audited in CI

### What

- `apps/web/public/_headers`: `Strict-Transport-Security` gains `includeSubDomains` (decision 6 of 2 November; no `preload`), and `Cross-Origin-Embedder-Policy: require-corp` joins the opener and resource policies it completes: the first ZAP scan's one real finding (rule 90004). The app loads nothing cross-origin, so it changes nothing a participant sees.
- `tools/ops/test/headers.test.ts`, five tests that read the headers file: one rule for every path; every Content-Security-Policy directive is `'self'` or `'none'` and nothing else, with `img-src 'self' data:` as the one exception, the twelve directives all present and nothing unsafe anywhere; Permissions-Policy denies camera, microphone and geolocation; HSTS is a year or more with `includeSubDomains` and without `preload`; no referrer, no sniffing, no framing, origin isolation. A loosened directive now fails `npm run check` before it reaches a deploy.
- `.github/workflows/ci.yml` gains `npm audit --omit=dev --audit-level=high`: a high or critical advisory in a dependency that ships (the client bundle, the function bundle) blocks the merge. The development tools are not in the gate; the comment in the workflow and the ops page say why and what covers them.
- In the ops repository, on the branch `scans` (its pull request follows the first report): `scripts/scan-headers.sh` fetches a page with a GET, reads the response headers and holds them to the same rules as the test, one line per check, exit 1 on a finding; `scripts/test-scan-headers.sh` runs it with a curl stand-in, 22 checks (the good set clean, each of eighteen weakenings a finding and only that one, an unreachable host, the usage line); `.github/workflows/scan.yml` runs the headers scan against staging and production and the OWASP ZAP baseline scan against staging every Monday and on demand, the report kept as the run's artifact and never as an issue; `.zap/rules.tsv` lists the accepted findings; `checks.yml` runs the new test.
- Found on the way: Netlify sends `max-age=31536000; includeSubDomains; preload` on every `*.netlify.app` address (staging, the previews, the site's own `.netlify.app` name) whatever the headers file says, because `netlify.app` is on the browsers' preload list; on `worldbuilder.under-over-through.co` the header is exactly what the file says. So the scan notes `preload` on a netlify.app host as Netlify's and flags it on our own hostname, where decision 6 holds.

### Why

The brief's item 4 and section 12 of the architecture plan ("dependencies: audit in CI"; "pre-launch: OWASP ZAP baseline"). The headers are the checkable half of the trust page: a test on the file catches a change in a pull request, and a scan on the live site catches everything else (a Netlify setting, a redirect, a new path). The audit gate is on what ships because that is what a participant's browser runs; `npm audit` on the whole tree fails today on the test runner's advisories, which a breaking upgrade fixes on its own schedule, not on the day a fix to the app must merge.

### How to verify

- `npm test -- tools/ops/test/headers.test.ts`; then loosen one directive in `_headers` (say `img-src 'self' data: https:`) and watch it fail.
- `npm audit --omit=dev --audit-level=high` prints `found 0 vulnerabilities`; `npm audit` without the flag lists the development tools' advisories, which are the next entry's list.
- On the deploy preview: `curl -sI https://deploy-preview-<n>--worldbuilder-uot.netlify.app/ | grep -i strict` shows `includeSubDomains` (and Netlify's `preload`, see above); after the merge, the same on `https://worldbuilder.under-over-through.co/` shows `max-age=31536000; includeSubDomains` and nothing more.
- In the ops repository: `bash scripts/test-scan-headers.sh` prints `ok: 22 checks passed`; `bash scripts/scan-headers.sh https://staging--worldbuilder-uot.netlify.app/` prints the checks and, until this merges and deploys, one finding on production: `HSTS lacks includeSubDomains`.

### Decisions made on the way

- **Audit what ships, read the rest.** `--omit=dev` is the gate; Dependabot (proposed in the report; its configuration file is the integrator's) and a monthly `npm audit` by hand cover the tools. The alternative, the whole tree at high, would block every merge this week on vitest's advisories.
- **The scan runs against production too, for the headers only.** The headers are public and the check is one GET; ZAP's spider stays on staging, as the brief says.
- **ZAP writes no issue.** The action's default files the report as a GitHub issue; on a public repository that would describe the site's weak points to anyone. The report is the run's artifact in the private ops repository.
- **A WARN fails the scan.** Every finding is either fixed or accepted on the rules list with its reason; a scan that only warns is a report nobody reads.
- **`Cross-Origin-Embedder-Policy: require-corp` stays.** The first ZAP run's one real finding (rule 90004). With a CSP that allows nothing cross-origin it is harmless, it completes the opener and resource policies already set, and it closes the finding rather than accepting it.

### Open

- The first ZAP report, and the accepted list written from it, are the ops pull request of item 4.
- Dependabot: a proposal for the integrator, below.

## 2026-11-02, Monday, late. Ops 7: the small corrections

### What

- `docs/services.md`: the artifact copy of the backups is kept 14 days, not 30, as ADR 0011's amendment of 29 October decided and as the job does.
- In the ops repository: the README says that branch protection is on for the app repository's `main` and refused on the private ops repository by GitHub's free plan, so the ops repository keeps the habit without the rule (decision 8 of 2 November). The heartbeat's grace of 12 hours was already on the Better Stack page (ops pull request 4, merged).
- The README map's two tool rows are the integrator's; the proposal is below.

### Why

The brief's item 7: three sentences that were wrong or missing, each of which would have misled someone reading the documents instead of the code.

### How to verify

`grep -n "14 days" docs/services.md` finds the artifact row; `grep -n "30 days" docs/services.md` finds nothing. The ops README's paragraph on branch protection matches `gh api repos/m-under-over-through/world-builder/branches/main/protection` (rules present) and the message GitHub shows on the private repository's branch settings.

### Decisions made on the way

- **A proposal for the README map, for the integrator** (the README is not the ops builder's). Row `tools/workshop`: "`keygen`, `sync` (folders into the database at deploy), `export` (decrypt to CSV on your machine; refuses a wrong key and a second export of the day); each tested as the operator runs it; later `status`, `new`, `close`, `delete`". Row `tools/ops`: "`migrate` and `bundle-api` (at deploy) and `pepper`, each tested; the headers test that holds `apps/web/public/_headers` to the plan". And `docs/runbook.md`'s row could lose "per service" being aspirational: it is now true.

### Open

- Item 8, `workshop status`, starts only when items 1 to 7 are merged.

---

## 2026-11-02, Monday afternoon. UI item 1: the component test harness and the copy loader

### What

- **The client reads its words from `copy.md`.** `apps/web/src/lib/copy.ts` parses `workshops/<slug>/copy.md` at build time (a raw import in `lib/workshops.ts`, one `Copy` per workshop folder): one block per `## heading`, looked up by name; `- key: value` lines as the entries of a list; a `[placeholder]` line stripped and remembered; `<!-- notes -->` to the editor never shown; `[word]` slots filled by the app (`fill`). A block the file lacks shows as `[missing: <heading>]` on the screen, never as silence. `App.svelte` has no participant-facing string left in it; every error code reaches the screen through its `Error: <CODE>` line.
- **`copy.md` grew from 9 blocks to 59**, every one a screen or a row the screen map names: titles, buttons, the three welcome cases, enter code, the card's labels and states, the session end for session 1 and for later sessions, closed and not open yet, the privacy panel's rows and caveat, diagnostics, the data management plan, terms, the privacy policy, the trust page's seven blocks, and one line per error code (17 server, 3 client). Consent, terms, the privacy policy, the trust page and the plan carry the drafts of `docs/participant-texts.md` word for word; everything else is placeholder text. All 58 drafts are marked `[placeholder]`, so `grep -c '^\[placeholder\]' copy.md` says how many blocks still wait for words.
- **The component test harness.** `@testing-library/svelte`, `@testing-library/user-event` and `jsdom`, development dependencies of the client only (ADR 0012 names the client libraries; a test harness loads nothing at runtime). The root `vitest.config.ts` now runs two projects: `node` for the packages, the API and the tools, as before; `web` for the client, whose own `vite.config.ts` names the Svelte plugin, the DOM and `test/setup.ts` (an in-memory IndexedDB). `apps/web/test/app.test.ts` renders `App.svelte` the way a phone would: the address picks the route, the device store is in memory, the API is a stub.
- Tests: the parser (headings, notes, paragraphs, lists, placeholders, comments, slots, the missing-block marker); every workshop folder has every heading and list entry the client reads, and a line for every error code; the welcome for a device with no link, a device arriving through a wave link (one `opened` post, the address kept), a wrong address, a code too short (no request), `AUTH_CODE_UNKNOWN` and `RATE_LIMITED` shown in their wording and never as the code, "Not open yet" with the day before the opening day and "closed" after the close day. 144 tests (22 new).
- `PRODUCT.md` at the root, written from the brief and the two plans as the brief asked (the Impeccable `init` step), without an interview: the facts the design skills read before any visual work.

### Why

The first item of the UI brief, because every later screen is text in a file the partner can edit, and because nothing rendered `App.svelte` in a test until now. Raw error codes in front of participants were a trust failure named in the gap list; they are gone.

---

## 2026-11-02, Monday. API, 1 of 6: the byte cap counts bytes

### What

- `apps/api/src/body.ts`, new. `readBodyBytes` reads the request body as a stream, chunk by chunk, adds up the bytes, and stops at the first byte over `MAX_REQUEST_BYTES`: the rest of the body is never read, and nothing over the cap is ever held in memory. A `Content-Length` header over the cap is refused before a single byte is read; a header under the cap is not trusted, the count on the stream decides. `parseJsonBytes` decodes the bytes as UTF-8 with `fatal` on and parses JSON; bytes that are not UTF-8 are not JSON (RFC 8259) and answer `REQUEST_INVALID` like any other non-JSON body.
- `apps/api/src/app.ts`: `readJson` uses the two. The comparison of `text.length` with the cap is gone.
- Tests. `apps/api/test/body.test.ts`: exactly the cap passes and one byte more does not; three two-byte characters are six bytes; a stream that never ends is stopped at the chunk that crosses the cap; a `Content-Length` over the cap is refused with no read and one under the cap is not believed; a request without a body is zero bytes; chunks are joined in order; bytes that are not UTF-8 or not JSON parse to nothing; multi-byte characters survive. `apps/api/test/app.test.ts`, on join: a `Content-Length` over the cap is 413; a body of two-byte characters, half the cap in length and one byte over it on the wire, is 413; a body of exactly the cap is read and answered by the contract (400); a body larger than its declared `Content-Length` is 413.

### Why

The week-2 gap list: the skeleton compared `text.length` with `MAX_REQUEST_BYTES` after reading the whole body, and a string's length counts UTF-16 units, one to three bytes each on the wire. A body of 600,000 four-byte characters weighed 2.4 MB and passed. The API builder notes in `CLAUDE.md` say to cap the body in bytes before parsing, because a schema can only bound what is already parsed. Item 1 of `docs/briefs/week-2-api.md`.

### How to verify

- `npx vitest run apps/api/test/body.test.ts apps/api/test/app.test.ts`: 28 tests pass; `npm run check` is green.
- On the deploy preview of pull request 10, with `curl`. Make a body one byte over the cap, made of two-byte characters, and post it:

  ```
  node -e 'process.stdout.write(`{"code":"${"é".repeat(499995)}"}`)' > big.json
  wc -c big.json            # 1000001
  curl -s -w '\n%{http_code}\n' -X POST -H 'content-type: application/json' --data-binary @big.json \
    https://deploy-preview-10--worldbuilder-uot.netlify.app/api/rural-manufacturing/join
  ```

  Expected: `{"error":"REQUEST_TOO_LARGE",...}` and `413`. The same with `"a".repeat(999988)` (one byte each, 999,999 bytes) answers `REQUEST_INVALID` and `400`: under the cap, the contract answers, not the cap. The preview proves the `Content-Length` path, since `curl` sends the header and the function host hands the body over in one piece; the streamed path, where the header is absent or wrong, is proved by the tests.

### Decisions made on the way

- **The reader is its own file with its own tests.** The cap is the one place where the API handles bytes rather than parsed values, and it should be readable on its own: twenty lines, no Hono in them.
- **A `Content-Length` under the cap is not trusted.** The header is the sender's claim; the stream is what arrived. Refusing early on a header over the cap is a courtesy to the sender, not the guard.
- **The stream is cancelled, not drained.** Once the cap is crossed the reader tells the stream it wants no more, so an endless body does not keep the function busy.
- **A body that is not UTF-8 is `REQUEST_INVALID`, not a new code.** The decoder's `fatal` flag makes "not UTF-8" the same failure as "not JSON", which is what it is.

### Open

- The remaining five items of the API brief follow as pull requests, each stacked on the one before.

---

## 2026-11-02, Monday. API, 2 of 6: one log line when a body fails the contract

### What

- `apps/api/src/log.ts`, new. A `Logger` with `warn` and `error` that the app takes as a dependency: the console in deployment (`consoleLogger`), an array in tests, so a test can read what was written and prove what was not. `validationLine` builds the one line for a refused body: the route as written in `ROUTES` (`POST /api/:slug/join`, so never a slug or a wave), the error code, and where in the body the contract was not met, as paths of our own field names and array positions with Zod's issue code. Example: `SYNC_PAYLOAD_INVALID POST /api/:slug/sync: events.2.body (invalid_format), events.2 (unrecognized_keys)`. A body that is not JSON gives `body is not JSON`. More than 20 issues become ", and N more".
- `apps/api/src/app.ts`: join and sync write the line through `log.warn` before answering `REQUEST_INVALID` or `SYNC_PAYLOAD_INVALID`. `AppDeps.log` is optional; the function and `dev.ts` use the console.
- Tests. `apps/api/test/log.test.ts`: the line names the route, the code and the field paths with the issue kind and nothing else; an unknown key is pointed at by the object that holds it, never by name (a code hidden in a key and an email address stay out); array positions let the reader count to the bad event; the not-JSON line and the cap. `app.test.ts`: a refused join writes one line, equal to the expected text, carrying neither the code, its hash, the wave text, the extra field's name or value, nor the slug; a non-JSON body writes the one line that says so; a refused sync batch writes one line carrying none of the code, its hash, the session id or seed, the event id or body, the card id, the extra field or its value.

### Why

The runbook's `REQUEST_INVALID` and `SYNC_PAYLOAD_INVALID` entries tell the reader to look at "the validation issues in the log line", and the gap list found no line. The non-negotiable is that no log line carries a value from a request; the way to keep that true is to decide once what a line may contain (paths of our own names, positions, Zod's issue kinds) and to have a test read every line the app writes. Item 2 of `docs/briefs/week-2-api.md`.

### How to verify

- `npx vitest run apps/api/test`: 42 tests pass; `npm run check` is green.
- On the deploy preview of pull request 11: post a join with an extra field and read the function log.

  ```
  curl -s -X POST -H 'content-type: application/json' \
    -d '{"code":"1234567890123456","wave":"wave-1","emailAddress":"x@y.z"}' \
    https://deploy-preview-11--worldbuilder-uot.netlify.app/api/rural-manufacturing/join
  ```

  Expected: `{"error":"REQUEST_INVALID",...}`; in Netlify, Deploys, this preview, Functions, `api`: one WARN line `REQUEST_INVALID POST /api/:slug/join: (root) (unrecognized_keys)`, with nothing of the body in it.

### Decisions made on the way

- **Paths and issue kinds, not messages and not keys.** Zod's message for an unknown key quotes the key, and a key is text the client chose: `{"1234567890123456": 1}` would put a code in the log. The line points at the object that holds the unknown key and says `unrecognized_keys`; the reader opens the contract and sees which keys that object allows.
- **The route pattern, not the path.** `POST /api/:slug/join` is the same text for every workshop; the path would carry the slug and, on the wave route, the wave. Neither is personal, but a line that varies with the request invites a reader to grep for a participant.
- **The logger is a dependency, not a module import.** Tests that read `console` output are brittle and would see lines from other tests; an array passed in is exact. The function passes nothing and gets the console.
- **One line, capped.** A batch of 200 events with the same mistake is one line with 20 paths and "and 180 more"; the first path tells the reader what is wrong.

### Open

- Drizzle wraps a failed query in `DrizzleQueryError`, whose message is `Failed query: <sql> params: <params>`, and the params of a failed insert are code hashes and sealed bodies. The `SERVER_ERROR` line still logs the error object. Item 3 tests that line and will make it carry the error's name, the SQL with its placeholders and the stack, never the params.

---

## 2026-11-02, Monday. API, 3 of 6: every row of the error table tested over HTTP; the SERVER_ERROR line without query parameters

### What

- Tests for the rows the table lacked, each named as a behaviour, in `apps/api/test/app.test.ts`: the route table (every entry of `ROUTES` is served; twelve unlisted paths and wrong methods answer 404 with a contract body); a participant of a workshop past its close day gets `WORKSHOP_CLOSED` on sync, me, invites and delete, and the rows stay; `JOIN_WAVE_UNKNOWN`, `JOIN_WAVE_FULL` (a workshop with a cap of one) and `JOIN_INVITE_INVALID` on join; the same batch twice is accepted twice with the same ids and stored once; a sync body over the byte cap is `REQUEST_TOO_LARGE` and nothing of it is stored; a database failure mid-request answers `SERVER_ERROR` with an errorId that matches one log line. A last test reads the test sources and fails if any key of `ERROR_CODES` is asserted nowhere.
- `apps/api/test/limits.test.ts`, new: one test per bucket, each on its own database, with the 429 body checked against `errorResponseSchema`: health at 60 a minute for everyone; wave opens at 120 a minute per workshop; joins at 30 a minute per workshop, another workshop unaffected; unknown codes at 30 a minute per workshop, a real participant unaffected; an authenticated code at 60 a minute on its own, another code unaffected; the next minute allows again.
- `apps/api/test/helpers.ts`, new: the real workshop, the test pepper, a clock the test moves by day and by minute, a fresh database with the workshop open, and an app on it whose log lines land in an array.
- Two code changes. `GET /me` answers `WORKSHOP_CLOSED` past the close day, as sync, invites and delete already did. The `SERVER_ERROR` line is built by `serverErrorLine` in `log.ts` and goes through the Logger: the errorId, the error's class, the SQL with its `$1` placeholders, the cause's message and the stack frames; the parameters of a failed query and the stack's header are cut out.

### Why

The brief's "tests that define done": every row of the error-code table over HTTP. Writing them found the two code changes. The screen map shows a closing screen on `WORKSHOP_CLOSED` and the trust page says the rows can be seen and deleted "any time until 6 December", so `me` past the close day should say closed, as delete did; before, it kept answering the data. And Drizzle's query error carries the query's parameters in its message, which for our queries are code hashes, bucket keys built from them, and sealed bodies; the skeleton logged the error whole, so a database failure in the limiter would have put a hash in the function log. Item 3 of `docs/briefs/week-2-api.md`.

### How to verify

- `npx vitest run apps/api/test`: 58 tests; `npm run check` is green.
- On the deploy preview of pull request 15, `P=https://deploy-preview-15--worldbuilder-uot.netlify.app`:
  - `curl -s -w '\n%{http_code}\n' -H 'Authorization: Code 1234567890123456' $P/api/rural-manufacturing/me`: `AUTH_CODE_UNKNOWN`, 401, nothing else in the body.
  - `curl -s -w '\n%{http_code}\n' $P/api/rural-manufacturing/join`: `WORKSHOP_UNKNOWN`, 404; `GET` on join is not a route.
  - `curl -s $P/api/health`: `ok`, a seven-character `version`, `dbReachable`, `lastBackupAt`, `eventsToday`, `workshops` as slug and status.
  - A 429 without touching anyone else's bucket: join a test code on the preview, call `me` with it 61 times, read the body of the last call, then delete the code. The exact commands are in the pull request. Do not use health for this: a preview shares the staging database, so its buckets are staging's, and the monitor would see staging's health answer 429 for the rest of the minute.

### Decisions made on the way

- **Drop the table, do not mock the failure.** `db.execute('drop table rate_buckets')` under a running app makes the limiter's upsert fail with a real Drizzle error carrying real parameters, the bucket key built from the hash among them. The test then proves the line has the id and the SQL and not the hash. A mock would prove what the mock was told.
- **The SQL stays in the line, the parameters go.** The SQL is ours, with placeholders; it tells the reader which query failed. The cause's message stays too: a Postgres primary message names the relation or the constraint and keeps values for its detail field, which is not logged.
- **One database per limit test.** The clock is fixed inside a test file, so a bucket filled by one test would be full for the next; a fresh PGlite costs a third of a second.
- **Every code must be asserted somewhere.** The last test is a guard on the table itself: a code added to the contract without an HTTP test fails the suite, the way the runbook test fails on a code without a heading.
- **The test helpers are a file, not a copy.** Item 4's authorization tests need the same setup; one helpers file keeps the two files about behaviour.

### Open

- Whether `GET /me` should stay readable between the close day and the delete day, for the privacy panel's "what we store": the docs say no, the integrator confirms (pull request 15's report).
- "Today" is the UTC day, so the window closes at 7 pm Eastern on 6 December: accept, or set `closesDay` a day later. Marco's call; in the report.
- Two words for the glossary, bucket and budget; the runbook proposals for nine entries; in the report.

---

## 2026-11-02, Monday. API, 4 of 6: the authorization boundary between participants, over HTTP

### What

- `apps/api/test/authorization.test.ts`, new, eight tests on the helpers of item 3. Code A against participant B: A cannot write into B's session through `/sync` (nothing accepted, B unchanged, and the response does not say why); A cannot read B through `/me`; A cannot spend B's invites; A cannot delete B. Invites under replay: an invite spent twice at once is spent once, one join, one `JOIN_INVITE_USED`, one invite paid; a third try is still refused and the guest's rows carry nothing of the issuer. A code from one workshop in another: `AUTH_CODE_UNKNOWN` on me, sync, invites and delete, the home workshop untouched; the same code joined in two workshops is two participants, and deleting one leaves the other.
- No code changed. The queries already scope every read and write by participant and workshop; `packages/db/test/scoping.test.ts` proved it at the query level, and these tests prove it through the header, the hash and the routes.
- `main` merged in: the participant texts; the two build-log entries of the day sit in time order.
- The manual authorization test of the architecture plan, section 12, is written out as `curl` steps with expected answers in pull request 18, proposed for the runbook's Netlify entry.

### Why

Section 12's pre-launch list names "a manual authorization test (code A cannot read, write or delete participant B), invite replay and over-use tests". A test over HTTP is the manual test run on every push; the written sequence is for the day someone wants to see it with their own eyes on staging. Item 4 of `docs/briefs/week-2-api.md`.

### How to verify

- `npx vitest run apps/api/test/authorization.test.ts`: 8 tests; `npm run check` is green, 164 tests.
- By hand: the sequence in pull request 18, on staging or on its deploy preview (`https://deploy-preview-18--worldbuilder-uot.netlify.app`, which shares staging's database). In short: join A and B; B stores a session; A's sync into that session answers empty accepted lists; A's `me` shows nothing of it; A's delete leaves B's `me` intact; B's invite used twice gives one join and one `JOIN_INVITE_USED`.

### Decisions made on the way

- **Two joins in flight through `Promise.all`, not one after the other.** PGlite runs one statement at a time, but the two requests interleave at every `await`, so the test exercises the single-statement claim on the invite (`update ... where used = false returning`) that protects Neon too.
- **The response stays silent on why.** `syncBatch` accepts an id only if the row exists afterwards under this participant, and the response lists what was accepted and nothing more; a reason would tell A that B's session exists. The test asserts the empty lists and nothing else in the body.
- **The manual test is proposed for the runbook, not added to it.** `docs/runbook.md` is the ops builder's file this week.

### Open

- Whether the runbook gets the sequence as a paragraph in the Netlify entry or as its own heading (a heading with spaces does not trip the one-word-heading test).

---

## 2026-11-02, Monday. API, 5 of 6: the limiter prunes its own rows

### What

- `apps/api/src/app.ts`: every hundredth rate-limit check on a function instance (`PRUNE_EVERY_CHECKS`) deletes the buckets older than an hour in one statement, before the request is answered. A failed prune is logged as `rate_buckets prune failed: <error>` and never fails the request. The nightly job's prune stays as the backstop.
- `packages/db/src/queries.ts`: `pruneRateBuckets` returns how many rows it deleted; `countRateBuckets`, new, for the tests and later the status command.
- Tests. `packages/db/test/health-and-rate.test.ts`: pruning removes the buckets older than an hour, keeps the last hour's, says how many went; the pruned minute is allowed again while the kept one still counts. `apps/api/test/limits.test.ts`: every hundredth check deletes the old buckets, so one health call every two minutes for 200 minutes leaves 99 rows before the hundredth call and 31 after it; refused requests count towards the prune too, so a flood of 100 calls with one code (60 allowed, 40 refused) leaves one row and removes the join's rows from 90 minutes earlier.

### Why

The restore drill of 30 October counted 1007 `rate_buckets` rows after a day with no participants, and the build log asked what fills it. The answer: one row per route, subject and minute, from the monitor alone, deleted only at night. The brief offered two ways: prune on the way, or leave it to the job and document the bound. Pruning on the way was recommended and is what landed. **The bound:** a bucket busy for a whole hour owns 60 live rows, and at most 100 rows are written between prunes, so the table holds about 60 rows per bucket busy in the last hour, plus a hundred. A quiet night: about 60 to 160 rows, against 1007. Item 5 of `docs/briefs/week-2-api.md`.

### How to verify

- `npx vitest run apps/api/test/limits.test.ts packages/db/test/health-and-rate.test.ts`: 10 tests; `npm run check` is green, 166 tests.
- By hand, on the deploy preview of pull request 21, which shares the staging database: in Neon's SQL editor on the `staging` branch, `select count(*), min(window_start) from rate_buckets;` and note both. Join a test code on the preview and call `me` with it 100 times (60 answer 200, 40 answer 429, all count), then delete the code; the commands are in the pull request. The query again: `min(window_start)` is under an hour old and the count has dropped to the last hour's rows. If not, the hundred calls were spread over more than one function instance; run the loop again.

### Decisions made on the way

- **On the way, with the job as backstop.** The prune is one `delete` on rows the limiter itself wrote, bounded by the request rate, and it keeps the table legible on Neon at any hour. The job still runs because a function instance that handles fewer than a hundred checks before it is recycled never prunes.
- **Count checks, not requests.** The counter sits in `limited`, which every route calls once or twice; "every hundredth check" is "about every hundredth request" and one place in the code.
- **Refused requests count too.** A flood that trips the limiter is exactly when the table fills; it should also be when it is cleaned.
- **A failed prune is a log line, not a failure.** The participant's request has nothing to do with housekeeping; the line names the error and nothing from any request; the job catches up at night.
- **A count query rather than raw SQL in the test.** `countRateBuckets` is three lines and the operator's status command will want it too.

### Open

- The backup job in the ops repository prunes with its own SQL (`delete from rate_buckets where window_start < now() - interval '1 hour'` in `scripts/backup.sh`), not through `pruneRateBuckets`; the two agree on the hour. (Corrected by the integrator on 2 November: the earlier sentence here said the job called the function.)
- Whether the words "bucket" and "budget" enter the glossary (pull request 15's proposal).

---

## 2026-11-02, Monday. API, 6 of 6: joins at 120 a minute; a 429 says how long to wait

### What

- `apps/api/src/app.ts`: `LIMITS.join` is 120 a minute per workshop, with Marco's decision 3 and its reasoning in the comment above the table. Every `RATE_LIMITED` answer carries a `Retry-After` header with the seconds left in the current minute, 1 to 60; the body is unchanged.
- Tests in `apps/api/test/limits.test.ts`: the 121st join in a minute is refused and another workshop keeps its budget; a newsletter minute (the clock at 12:00:45, 120 readers join, the 121st is refused with `Retry-After: 15`, waits, and joins); 121 joins with the same code cost one participant row (200, 119 times 409, then 429); health's 61st call on the minute says `Retry-After: 60`; every bucket's 429 is checked for a `Retry-After` between 1 and 60.

### Why

Decision 3 of 2 November (`docs/briefs/week-2-plan.md`, section 4): with 30 a minute, the thirty-first reader to open the newsletter in the same minute would have seen an error on the consent screen and had to tap again; with 120 and one retry, nobody sees anything but a pause. The cap of 150 per wave stays the bound on how many join at all; the per-minute number sets the pace. The decision says the client retries "after the server's wait", and the standard way for a server to say how long that is (RFC 9110, `Retry-After`) costs one header and spares the client a guess: it waits until the minute turns, when every bucket starts again. Item 6 of `docs/briefs/week-2-api.md`.

### How to verify

- `npx vitest run apps/api/test/limits.test.ts`: 9 tests; `npm run check` is green, 168 tests.
- On the deploy preview of pull request 23: 121 joins with one made-up code within a minute answer `200`, then `409` 119 times (the limiter runs before the body is read, so a refused join counts), then `429` with `retry-after: <1 to 60>`; then `DELETE /me` with that code. The commands are in the pull request. The join budget is per workshop and the preview shares staging's database, so staging's own joins are refused for that minute too; do it when nobody is trying staging.

### Decisions made on the way

- **`Retry-After` on every 429, not only on join.** One line in `fail`, the same header for every bucket, and the sync and health clients can use it too. The value is the rest of the minute, because that is when the bucket resets; the client has nothing to compute.
- **The scenario is a test.** "120 readers join, the 121st waits 15 seconds and joins" is the sentence of the decision, run against the real app with a clock set to 12:00:45.
- **The by-hand check uses one code.** 121 joins with distinct codes would leave 120 participant rows on staging; with one code, the limiter still counts every request, and one row is deleted at the end.

### Open

- The UI brief names the silent retry on `JOIN_CODE_TAKEN` but not the one retry on `RATE_LIMITED` with `Retry-After`; the integrator relays it to the UI builder (in the report of pull request 23).
- The six API pull requests are open: 10, 11, 15, 18, 21, 23, each stacked on the one before. The runbook proposals from all six are in their reports, for the ops builder.

---

## 2026-11-02, Monday evening. Ops 3: the runbook describes the code; the services section written

### What

- Every one of the eighteen entries that said _Provisional_ was read against `apps/api/src/app.ts`, `netlify/functions/api.mts`, `apps/web/src` and `packages/crypto`, and rewritten to say what the code does today. Where the code does not yet do what the plan says, the entry says so and names the builder's item that changes it, so the runbook never describes a behaviour that cannot be seen. The mark is gone from the file; the introduction now says when the check was made.
- The six entries the brief singled out: `WORKSHOP_UNKNOWN` no longer points at a `/api/<slug>/health` route that does not exist (the health listing of slugs does the job, and any unknown path answers this code); `WORKSHOP_CLOSED` covers both ends of the window and the status, and the staging file's earlier day; `JOIN_WAVE_UNKNOWN` says the deploy creates `wave-1` only; `REQUEST_INVALID` and `SYNC_PAYLOAD_INVALID` say nothing is logged today and name the API builder's log line; `CLIENT_STORAGE_UNAVAILABLE` says the client does not produce it yet and names the UI builder's item 9.
- The rest: `REQUEST_TOO_LARGE` (the two checks, the unit the API builder changes), `JOIN_WAVE_FULL` (the cap can be exceeded by one or two), `JOIN_INVITE_INVALID` and `JOIN_INVITE_USED` (hashes compared as strings; one statement claims an invite), `JOIN_CODE_TAKEN` (no log line; the client's retry is the UI builder's item 4; an invite is spent by the collision), `AUTH_CODE_MISSING` (what the header must look like, which routes carry it), `AUTH_CODE_UNKNOWN` (after a reset or a restore; the per-workshop limit on unknown codes; what the client does today with a stored code), `SYNC_BATCH_TOO_LARGE` (the numbers, checked before validation), `INVITES_EXHAUSTED` (existing participants are not topped up), `RATE_LIMITED` (the five buckets with their numbers, decision 3 pending in the API builder's item 6, the rows in `rate_buckets`), `SERVER_ERROR` (the log line's shape and where to read it within the day), `CLIENT_SEAL_FAILED` (a crypto error shows its own code; this one is for everything else), `CLIENT_SYNC_FAILED` (`offline` against `error`, Netlify's own 502 page), `CRYPTO_BAD_PRIVATE_KEY` and `CRYPTO_OPEN_FAILED` (the export's key check of ops item 1). The Netlify build entry mentions migrate's second line (ops item 2).
- The services section replaces "To be written" with an introduction and one entry per service: Netlify and Neon lose their mark and gain their cost, login, failure and ops page; Backblaze, Better Stack, GitHub, Bitwarden and Google Workspace are new, each with where the login is, what it costs, what breaks without it, how to move off it, and its page in the ops repository. The three pages that did not exist, `runbook/github.md`, `runbook/bitwarden.md` and `runbook/google-workspace.md`, are an ops pull request of the same evening.

### Why

The brief's item 3: the runbook must describe the code as it is, not as it was planned. Half the entries were written on 23 October before any handler existed; four of them told the reader to look for a log line or a route that is not there. An operator following those on a bad night would have lost time on the runbook itself.

### How to verify

- `npm test -- packages/contracts/test/runbook.test.ts` (every code has a heading); `grep -c Provisional docs/runbook.md` prints 0.
- Pick an entry and check its claim against the file it names, for example `RATE_LIMITED` against `LIMITS` in `apps/api/src/app.ts`, or `CLIENT_SYNC_FAILED` against `apps/web/src/lib/api.ts` and `sync.ts`.
- On the deploy preview: `curl -s https://deploy-preview-<n>--worldbuilder-uot.netlify.app/api/nope` answers `WORKSHOP_UNKNOWN`, as the entry now says; `curl -s -X POST .../api/rural-manufacturing/join -H 'content-type: application/json' -d '{}'` answers `REQUEST_INVALID` with no log line in the function's log.

### Decisions made on the way

- **An entry names the builder's item when the code lags the plan**, instead of describing the plan as if it were built or leaving the behaviour out. Three such places: the validation log line (API item 2), the byte cap's unit (API item 1), the storage fallback and the stored-code behaviour (UI item 9). When those land, the sentence is removed; the API and UI builders' reports propose the wording and the ops builder applies it.
- **The join limit is written as the code has it (30) with decision 3 next to it (120)**, because the number in the file is the number participants meet until the API builder's change merges.
- **Vendor pages for GitHub, the vault and the mail** rather than longer runbook entries: the public runbook says what and why, the private page names the identifiers, as the other vendors already do.
- **Three forward references** (`runbook/scans.md`, `runbook/staging-reset.md`, `runbook/laptop-is-gone.md` in the ops repository) are left in, since items 4, 5 and 6 create them this week; the pull request says so.

### Open

- The API builder's and UI builder's runbook proposals, from their reports, are applied when the integrator passes them on.
- Better Stack's paused staging monitor: the cause goes on `runbook/betterstack.md` once seen in the console.

---

## 2026-11-02, Monday, early afternoon. The deck engine, item 1: the session plan and the seeded shuffle

### What

- **`packages/deck` exists**, the package the README has listed since the skeleton. It is pure functions, no I/O: plain data in, a plan out. This pull request is item 1 of the deck brief (`docs/briefs/week-2-deck.md`): `planSession` and the seeded shuffle. Item 2, `applyDismiss` and `isSessionOver`, follows in the next pull request.
- **`planSession(input)`** takes the deck, `warmupsPerSession`, `checkpointsPerSession`, the session's seed, the set of card ids ever answered and the list of card ids deferred in the previous session, and returns `{ queue }`: the card ids of the session, in order. The rules of the architecture plan, section 8: deferred cards first, in the order they were deferred, each counted against its set; then warm-ups up to W, then checkpoints up to C, each set shuffled by the seed, never-answered cards before answered ones, answered ones only when the set's unanswered cards have run out; never the same card twice in a session; a small deck gives what it has.
- **The seeded shuffle**, in `packages/deck/src/random.ts`: FNV-1a turns the seed string into a 32-bit number, mulberry32 turns that into a stream of numbers, and Fisher-Yates turns the stream into an order. Written in the package, no dependency, about thirty lines in all. Learning note 09 explains the idea and the three steps.
- 32 tests in `packages/deck/test/`, named as behaviours: same seed same order; different seeds differ; warm-ups before checkpoints; counts respected; unanswered preferred; cycling when a set is exhausted; deferred first, in order, counted against the set, more than the count all shown, unknown ids skipped, duplicates once; small deck; empty history; counts of zero and counts that are not whole numbers; file order irrelevant; no repeat over forty seeds and three histories; inputs untouched; the real workshop deck; the published answers for the hash and the generator; a fairness check over three thousand seeds; the worked example. 154 tests in the repository.
- Outside the brief's files: the lock file gains the workspace link for the new package (`npm ci` in CI refuses a lock that does not match), `docs/learn/09-seeded-shuffle.md` and its row in the notes' index, because `CLAUDE.md` asks for a note when a change brings an idea the operator has not met here, and this entry.

### Why

The skeleton picks cards in file order, so every participant sees the same first four cards and a resumed session cannot know where it was. Section 8 asks for a seeded shuffle so that a stored seed replays a session, and for the three rules about deferred, unanswered and answered cards. The UI builder picks the package up on Tuesday and replaces `apps/web/src/lib/deck.ts` with it; until then the client is untouched.

### How to verify

```
npm run check                                  # 144 tests, svelte-check included
npx vitest run --project web                   # the client's 41 tests alone
grep -c '^\[placeholder\]' workshops/rural-manufacturing/copy.md   # 58
```

On the pull request's deploy preview, in a fresh browser: open `/rural-manufacturing/join/wave-1`; "New here" and "I have a code" are there. Tap "I have a code", type 15 digits, Continue: "That is not a 16-digit code yet." Type a sixteenth digit, Continue: "That code is not ours. Check the digits." (no code anywhere on the screen). Back, New here: the consent screen carries the draft from `docs/participant-texts.md`. I understand, answer one card, set aside three: the session end, the masked code, "Come back another day for the next cards.", "Everything is synced." Your privacy: every row's label is from `copy.md`. Open `/nowhere/`: "This address is not a workshop. Use the link you were sent."

### Decisions made on the way

- **Blocks are looked up by heading, and the headings are the client's.** `COPY_TEXT` and `COPY_LISTS` in `lib/copy.ts` are the list of what the client reads; a test fails for any workshop folder that lacks one. Renaming a heading is a code change; rewording a block is not, and no test breaks on it, because the tests read the wording through the same loader.
- **Notes to the editor are HTML comments**, so the file can say under a heading when a block is shown without the app ever showing that sentence.
- **The "three cases" on Welcome are read as three blocks of wording**: next to "New here" when a link is remembered; next to "I have a code", always; in place of "New here" when nothing is remembered. A fourth block, "code not accepted", waits for item 9.
- **Before a workshop is known** ("Loading…", "not a workshop") the first workshop folder's copy serves; those words are the same in every folder.
- **The root `vitest.config.ts` is edited**, outside the brief's file list, because the Svelte plugin and the DOM have to reach the test runner somewhere; the change is the two-project split and nothing else.
- **`apps/web/test/deck-and-route.test.ts` reads files by path, not URL**: the client's tests now run in a DOM whose `URL` class is not the one `node:fs` accepts.

### Open

- **The local API refuses joins before 16 November.** `apps/api/dev.ts` does not pass `workshop.staging.json`'s opening day to `syncWorkshop`, so a join on the laptop answers `WORKSHOP_CLOSED` today while the client, which reads the staging day, shows the welcome. The by-hand check above was run against a copy of `dev.ts` with `opensDay: staging.opensDay` added; the file is the API builder's, so the fix is proposed in the pull request's report.
- The session-end text under "Session end: your code" begins with "That is a session.", which is also the screen's title, so the words appear twice. A wording question for Marco, not a code change.
- The buttons' labels sit in a `<span>` inside the primary button (a styling habit of the skeleton); the visual pass of item 10 removes it.
  npm test -- tools/ops tools/workshop/test/sync.test.ts # 12 tests
  DATABASE_URL="psql 'postgresql://x:y@h/db'" node tools/ops/migrate.ts # refused, exit 1, nothing printed but the two lines
  node tools/ops/pepper.ts demo --out /tmp/wb-pepper && node tools/ops/pepper.ts demo --out /tmp/wb-pepper # second run refused

```

### Decisions made on the way

- **A new workshop reports `draft -> open`, not `new -> open`.** The tool reads the row after the upsert, so the row is already there in `draft`; the test says what happens rather than changing the tool to say `new`.
- **`migrate` prints a second line, not the value.** The shape of a pasted string was the whole diagnosis on 30 October; the line now says "nothing in front of postgresql://, no quotes around it" and nothing else.
- **Clean environment in the tests.** The tools read `DATABASE_URL` and `VITE_WB_ENV`; a test that inherited the laptop's environment could pass or fail for reasons outside the repository.

### Open

- Nothing from this item.
  npm test -- tools/workshop/test/export.test.ts # 6 tests
  npm run dev:api # once, so .secrets/local-db exists with the workshop loaded
  node tools/workshop/export.ts rural-manufacturing --key .secrets/dev-rural-manufacturing.private-key
  node tools/workshop/export.ts rural-manufacturing --key .secrets/dev-rural-manufacturing.private-key

```

The first run prints the counts and `written to: .../.secrets/exports/rural-manufacturing-<today>.csv`; the second ends with `refusing to overwrite ... pass --overwrite if you mean to replace today's export` and exit code 1, and the file is as it was. With `--key` pointing at any other key file: `CRYPTO_OPEN_FAILED: this key does not open answers sealed to rural-manufacturing (workshop key de7f-523e-d6db-ad50) ...`, exit code 1, no file.

### Decisions made on the way

- **The key check uses the crypto package's public functions only.** Sealing a probe to the workshop's public key and opening it proves the pair without a "public key from private key" helper, which `@wb/crypto` does not export and which this builder does not add.
- **Pseudonyms in random order, rows grouped by pseudonym.** The earlier export numbered participants in the order of their server ids, so two exports gave the same mapping. `joined_day` stays a column, so nothing the partner needs is lost; what is lost is the link between exports, on purpose.
- **`--overwrite` removes the old file and still writes exclusively**, so a symlink planted at the path is removed rather than followed.
- **Per-row failures stay non-fatal.** Once the key is proved, a single envelope that will not open is a corrupt row, reported in the file and counted on the terminal, not a reason to stop the export.

### Open

- The runbook's `CRYPTO_OPEN_FAILED` and `CRYPTO_BAD_PRIVATE_KEY` entries describe the export's old behaviour (a `[could not open]` row per envelope). They are rewritten in ops item 3 with the rest of the runbook.
- The README's `tools/workshop` row names `keygen`, `sync` and `export`; the `--out` and `--overwrite` flags change nothing there. A proposal for the integrator comes with item 7.
  npm run check # typecheck, 154 tests, formatting
  npx vitest run packages/deck # the 32 tests of the engine alone

```

The worked example, which the last test pins: a deck of six cards, four warm-ups (`tuesday-night`, `on-tv`, `embarrassing`, `cool`) and two checkpoints (`immigrants`, `rich-poor`), counts 3 and 1, seed `example`, no history. The plan is `cool, on-tv, embarrassing, immigrants`. The same call gives the same plan every time; seed `other` gives `cool, embarrassing, on-tv, rich-poor`. With `tuesday-night`, `on-tv` and `embarrassing` already answered, the plan is `cool` first, then two of the answered three in the seed's order, then the checkpoint. With `cool` and `rich-poor` deferred in the previous session, the plan is `cool, rich-poor, on-tv, embarrassing`: both deferred cards first, and the deferred checkpoint has taken the one checkpoint place.

Nothing to see in the browser yet; the client still uses the skeleton's file order until the UI builder's item 5.

### Decisions made on the way

- **mulberry32 over xoshiro.** Both were named in the brief. mulberry32 is one 32-bit number of state and five lines; xoshiro128 is four numbers and needs a second generator to spread the seed into them. For a deck of a few dozen cards, the smaller one is as good and far easier to read, and the operator can hold the whole recipe in mind. Pinned in the tests against the published outputs, because a change to the generator would reorder every stored session.
- **FNV-1a for the seed string.** The seed the client makes is already 64 random bits as hex; the hash exists so that any string, `example` included, works as a seed, and so that each set can have its own sub-seed. 32 bits of generator state means two different seeds give the same order about once in four billion pairs, which is harmless: it is an order, not a secret.
- **One sub-seed per set, and the set's ids sorted before the shuffle.** The order of a set then depends on the seed and on which ids the set holds, not on the other set's size or on the order of the cards in the file. Reordering `deck.json` by hand changes nothing; adding or removing a card changes that set's order, which a deck version bump records anyway.
- **Deferred cards are never capped.** The brief says they come first and count against their set; it does not say "up to the count". A deferred card was promised a future session, and the Later pile that would otherwise catch it is a later tier, so the engine shows every deferred card and adds nothing fresh from a set whose count is spent. In practice a previous session can only defer as many as it showed, so this matters only if the counts are lowered between sessions.
- **The caller's list of deferred cards is trusted, not filtered against the answered set.** A card answered in session 1, back in session 5 because the set had run out, and deferred there is in both lists and is still owed a showing. The caller is the one who knows "not answered since the deferral".
- **The engine never throws.** There is no failure path and therefore no error code: an unknown deferred id is skipped, a duplicate is shown once, a count that is not a whole number is read towards zero and never below. The counts come from `workshop.json`, where the schema already bounds them.
- **Types only from `@wb/contracts`.** The engine imports `Deck`, `Card` and `CardSet` as types, so nothing of the contracts package runs inside it and the client bundle grows by the engine alone.
- **The word "queue".** Section 8 and the brief both say "the queue" for the session's ordered cards; the plan's field is `queue`. The glossary does not have the word yet; proposed in the report.

### Open

- For the integrator: the reading of "counted against the set" when the deferred cards outnumber the count (all shown, nothing fresh added), the field name `queue` and its glossary line, and the README row, all proposed in the pull request's report.
- The UI builder's `deferredIds`: the ids with a `deferred` event in the previous session, in `seq` order, minus any answered since. The engine shows exactly that list first.

---

## 2026-11-02, Monday, afternoon. The deck engine, item 2: dismiss, defer and the end of a session

### What

- **`applyDismiss(plan, cardId, dismissedThisSession)`** returns `{ plan, event }`. The first dismissal of a card in this session moves it to the end of the queue and names the event `dismissed`. The second dismissal of the same card in the same session takes it out of the queue and names the event `deferred`. A card that is not in the queue gives the same plan back and no event. The input plan is never changed. `dismissedThisSession` is the set of card ids already dismissed in this session, kept by the caller.
- **`isSessionOver(plan, answeredOrDeferredThisSession)`** is true when every card in the queue is in the set: the queue is exhausted. With warm-ups then checkpoints that is after the last checkpoint; a card dismissed once is still owed its second showing and keeps the session open.
- `DismissEvent` is `Extract<EventKind, 'dismissed' | 'deferred'>`, so the names the engine returns are, by type, names the event contract knows. The header of `packages/deck/src/index.ts` now describes all three functions. This is item 2 of the deck brief; the package is complete as the brief specifies it.
- 21 tests in `packages/deck/test/dismiss-and-session-over.test.ts`: first dismissal to the end; second removes and defers; not in the queue, no-op and no event; a card already deferred cannot be dismissed again; middle of the queue; last card stays last; input untouched; only this session's dismissals count; set or array; the names are contract kinds; the session is not over before the last checkpoint and is over after it; over when the last card is deferred instead; a once-dismissed card keeps it open; order of answering irrelevant; ids outside the queue do not count; an empty queue is over; a resumed session rebuilds its queue by replaying its dismissals; feeding this session's answers back as history changes the plan; the worked example continued. 175 tests in the repository.

### Why

Section 8: "Dismiss moves the card to the end of this session's queue. A second dismiss defers it to a future session", and "A session ends after the checkpoints". The skeleton's "Set aside" writes `dismissed` and moves on, so a set-aside card is gone for the session and never comes back. The UI builder's item 5 replaces that with these two functions.

### How to verify

```

npm run check # typecheck, 175 tests, formatting
npx vitest run packages/deck # the 53 tests of the engine alone

```

The worked example continued, pinned by the last test. Same deck of six, counts 3 and 1, seed `example`: the plan is `cool, on-tv, embarrassing, immigrants`.

| Step                                                                   | Queue after                             | Event       |
| ---------------------------------------------------------------------- | --------------------------------------- | ----------- |
| the participant sets `cool` aside                                      | `on-tv, embarrassing, immigrants, cool` | `dismissed` |
| they answer the other three; `isSessionOver` with those three answered | the same                                | not over    |
| `cool` comes round again and they set it aside a second time           | `on-tv, embarrassing, immigrants`       | `deferred`  |
| `isSessionOver` with the three answered                                |                                         | over        |
| next session, with `cool` in the deferred list                         | `cool` first, then three more           |             |

### Decisions made on the way

- **The engine names the event, it does not build it.** An event has an id, a session id, a seq, a day and a deck version, all of which belong to the client; the engine answers "which kind", `dismissed` or `deferred`, typed from the contract, and the client builds the event the way it already builds `answered`.
- **The engine is stateless; the caller keeps `dismissedThisSession`.** The set is this session's `dismissed` events, so a resumed session remembers which cards have had their first chance. A dismissal in an earlier session does not count: a deferred card that comes back starts fresh and gets its two chances again.
- **"After the last checkpoint" is read as "the queue is exhausted"**, as the brief says in so many words. The two agree unless a warm-up was dismissed once, in which case it sits after the checkpoint and the session waits for it. The alternative, ending the session at the checkpoint and leaving the dismissed card unresolved, would lose the second dismissal that makes a card `deferred`.
- **A deferred card leaves the queue, and `isSessionOver` also accepts its id in the done set.** The client can hold the latest plan or the first plan plus the done set; both give the same answer. Nothing depends on which bookkeeping the UI builder picks.
- **The no-op returns the same plan object**, so a caller can see by identity that nothing changed.
- **Resuming is replay, not storage.** The client stores the seed and the events, never the queue. On resume it calls `planSession` with the history as it stood when the session started, which is every answer from other sessions and the previous session's deferrals, then replays this session's `dismissed` and `deferred` events through `applyDismiss` in `seq` order. Two tests show the recipe and the pitfall: this session's own answers must not be fed back as history mid-session, or the plan changes under the participant.

### Open

- The Later pile and `revisited` are outside the brief's three functions; a later item would add a function for it, probably one that puts a card back at the front of the queue.
- For the UI builder: the resume recipe above, and which bookkeeping (latest plan, or first plan plus done set) the client keeps. Either works.

---

## 2026-11-02, Monday, late afternoon. The deck engine, item 3: deferred cards first within their own set

### What

- **`planSession` refined.** A deferred card now comes first within its own set: deferred warm-ups at the start of the warm-up block, deferred checkpoints at the start of the checkpoint block, still in the order they were deferred, still each taking one of the set's places. The queue is therefore always warm-ups then checkpoints, and a session ends after the checkpoints whatever was deferred. Before this, deferred cards of both sets led the queue, so a deferred checkpoint came before the fresh warm-ups and a session could end on a warm-up.
- **Tests.** Three renamed or rewritten and three new in `packages/deck/test/`: a deferred checkpoint is shown first among the checkpoints, after the warm-ups; deferred cards keep their order, each at the start of its set; a deferred checkpoint takes the C place, so the session still ends on a checkpoint; the last card of a session is a checkpoint whatever was deferred, over twenty seeds and four deferral patterns; the worked example gains its deferred case; and, from the reviewer's note on item 2, `dismissedThisSession` means "before this call": adding the id first turns a first dismissal into `deferred`. 178 tests in the repository.
- The comments on `planSession`, `deferredIds` and `applyDismiss` say the new rule and the sharp edge. Nothing else changes: the function names, the inputs and the shape of the plan are as in items 1 and 2.

### Why

The independent review of pull request 14 caught it: item 1 read "deferred cards come first" literally across sets, and the architecture plan's section 8 says "a session ends after the checkpoints". A deferred checkpoint shown first, then three warm-ups, ends a session on a warm-up, and the "come back another day" screen would follow a warm-up. The brief's own order, "deferred cards come first, counted against the set they belong to; then warm-ups up to the count, then checkpoints up to the count", reads naturally as first within the set, once the ending rule is held next to it. Item 1's report had flagged the literal reading as an ambiguity; this is the integrator's answer.

### How to verify

```

---

## 2026-11-02, Monday night, later. Ops 3, follow-up: the API builder's runbook proposals applied

### What

- The server entries of `docs/runbook.md` rewritten once more, from the reports of the API builder's six pull requests (10, 11, 15, 18, 21, 23), so they describe the code as those leave it: `REQUEST_TOO_LARGE` counts bytes on the wire; `REQUEST_INVALID` is join's alone (`/invites` has no body) and has its WARN line `REQUEST_INVALID POST /api/:slug/join: <field> (<what>)`, as `SYNC_PAYLOAD_INVALID` has its own with the event's index; `WORKSHOP_UNKNOWN` covers a wrong method and `/api` itself; `WORKSHOP_CLOSED` names every route that answers it, the UTC midnight edge on `closesDay` (7 pm Eastern on 6 December, Marco's decision whether to set the day one later), and what `workshop sync` does to the row; `JOIN_WAVE_FULL` says the count can end one or two over; `AUTH_CODE_UNKNOWN` says where the rate of guessing shows without naming anyone; `RATE_LIMITED` has the five budgets (join at 120), `Retry-After`, what a participant sees on join and on sync, and the two queries on `rate_buckets`; `SERVER_ERROR` has the shape of its log line with the parameters cut out. The Netlify entry gains the authorization check by hand, the sequence of pull request 18 with the point of each step. The Backups entry says the API prunes the buckets on the way and what a count in the thousands means. The introduction says when and against what the server entries were last checked.
- The two words the API builder proposed for the glossary, **bucket** and **budget**, are defined inside the `RATE_LIMITED` entry until the integrator decides on the glossary.

### Why

Item 3 of the ops brief says the builders' runbook proposals are applied here. They arrived in the reports of six pull requests that were open when the runbook pass merged; applying them in a pull request of their own keeps the runbook true to `main` at every merge, provided this one merges after the six.

### How to verify

`npm test -- packages/contracts/test/runbook.test.ts`. Then, once the six API pull requests are on staging: the `curl` sequence under "Authorization check, by hand" in the Netlify entry; a body over a million bytes on `/sync` answers 413; a 121st join in a minute answers 429 with `Retry-After`; a join with an unknown field writes one WARN line in the function log naming `(root) (unrecognized_keys)` and nothing else.

### Decisions made on the way

- **Merge after the API pull requests, not before.** The entries now describe the code those six introduce; merged earlier, the runbook would describe code not yet on `main`, the very thing item 3 removed.
- **The date edge is written down, not decided.** The API builder found it; the entry states the fact and that the decision is Marco's.

### Open

- The UI builder's proposals for `AUTH_CODE_UNKNOWN`, `RATE_LIMITED` on the consent screen and `CLIENT_STORAGE_UNAVAILABLE` come with its items 3 and 9; the entries name those items.
- Glossary: bucket, budget (the API builder's proposal, relayed).
  npm run check # typecheck, 178 tests, formatting
  npx vitest run packages/deck # the 56 tests of the engine alone

```

The worked example, pinned by the last test of `plan-session.test.ts`. Same deck of six (`tuesday-night`, `on-tv`, `embarrassing`, `cool`; `immigrants`, `rich-poor`), counts 3 and 1, seed `example`. No history: `cool, on-tv, embarrassing, immigrants`, unchanged. With `cool` and `rich-poor` deferred last session: now `cool, on-tv, embarrassing, rich-poor`. Before this change it was `cool, rich-poor, on-tv, embarrassing`, the last row of item 1's example above, which this supersedes. `cool` still leads the warm-ups, `rich-poor` takes the one checkpoint place and closes the session.

### Decisions made on the way

- **Within the set, not capped and not reordered.** Deferred cards still count against their set's places and still show in full when they outnumber the places; only where the checkpoint block starts moved. A session with a deferred checkpoint and C = 1 is still four cards.
- **The sharp edge is a test, not only a comment.** `dismissedThisSession` is the set as it stood before the call. A client that adds the card to the set and then calls `applyDismiss` gets `deferred` on the first tap. The test says so in words, next to the test that shows the right order, so the next reader of the recipe meets it.
- **Nothing changes for the client's calling recipe.** Same inputs, same plan shape, same replay on resume. What changes is where a deferred checkpoint appears on the screen.

### Open

- The README row for `packages/deck` and the glossary line for "queue", proposed in the reports of pull requests 12 and 14, are still the integrator's to write.
```

```

```

---

## 2026-11-02, Monday, late afternoon. The first merges of the parallel build, and what the reviews decided

### What

- Merged into `main` today, each after an independent review and with a merge commit naming the verdict: the deck engine (pull requests 12, 14 and 25, the last one refining "deferred first" to "deferred first within its own set"); the API stack (10, 11, 15, 18, 21, 23: the byte cap in bytes, the validation log line, every error-table row tested over HTTP, the authorization boundary, the limiter prune, joins at 120 a minute with `Retry-After`); the ops items 1 to 3 (9, 13, 16: the export tool and the other tools tested, the runbook checked against the code); and the client's item 1 (17: every word from `copy.md`, the component harness). Main carries 264 tests and `npm run check` is green.
- Three builders stopped at their sessions' usage limits during the afternoon with their next items open; the client's items 2 to 4 (20, 22, 24) wait for two review fixes before they merge, the ops item 4 (19) and the two failing ops-repository pages (6, 8) wait for theirs.
- Decisions from the reviews, by the integrator: `GET /me` and `DELETE /me` refuse `WORKSHOP_CLOSED` past the close day, as the API builder built them; the contract's meaning says so now (the participant texts already say that seeing and deleting end with collection). `Retry-After` on every 429 is kept and written into the contract's comments; the client retries a join once after it. The glossary gains **queue**, **bucket** and **budget**. The README's `packages/deck` row is true at last.
- The build-log entry of the limiter pull request said the backup job calls `pruneRateBuckets`; it runs its own SQL. Corrected in place.

### Why

Stacked pull requests from four streams all append to this file, so every merge made the next branch "conflicting" on GitHub while a local merge was clean. The integrator merges `main` into each branch in a scratch worktree with git's union driver on this file, runs Prettier, pushes, waits for the check, merges. One branch at a time; the order was deck, ops, API, client, so that the client's next item could build on the engine.

### How to verify

- `git log --merges --oneline -12 origin/main` lists the merge commits with their review verdicts.
- `npm run check` on `main`: green, 264 tests.
- `packages/contracts/src/api.ts`: the comments on `join`, `WORKSHOP_CLOSED` and `RATE_LIMITED`.

### Open

- The client's review fixes and items 5 to 10 (a second client session is proposed); the ops item 4 fixes and the two ops-repository pages; the API builder's three small follow-ups (`.returning` to a row count, the test that names a row count but asserts statuses, the `Retry-After` computed from a second clock).
- The Better Stack monitor's definition, still Marco's to read.

---

## 2026-11-02, Monday afternoon, later. UI item 2: one component per screen, the state in one place, the router

### What

- **`App.svelte` is split.** `apps/web/src/screens/` holds one component per screen of the map that the skeleton had: `NotAWorkshop`, `Welcome`, `EnterCode`, `Consent` (Intro 3), `Card`, `SessionEnd` (with the code reveal), `Closed` (closed and not open yet), `PrivacyPanel`. Each renders what it is given and calls one function; what is local to a screen (the digits being typed, the answer being written, whether the code is revealed) stays in the screen.
- **The state is one class, `AppState` in `apps/web/src/lib/state.svelte.ts`**, read top to bottom: which screen, the workshop and its copy, the code, the arrival, the session (cards, index, sync status), the panel's rows, and the functions that change them (`open`, `join`, `continueWithCode`, `save`, `setAside`, `openPanel`, `closePanel`, `deleteMe`). The fields are reactive, so a screen re-renders when one changes. `App.svelte` is now the frame: the nav, and the screen the state names.
- **The router knows the pages a participant can open directly.** `lib/route.ts` reads `/<slug>/continue`, `/<slug>/panel` and `/<slug>/trust` (`PAGES`), and `pageHref` writes them. `/continue` lands on enter code; `/panel` lands on the privacy panel, and Back from there goes where the device would have landed (the next card with a code, the welcome without); `/trust` is read and waits for item 8's screen. Nothing else changes: the tests of item 1 pass unchanged.
- Tests: every screen renders on its own from a state set up by hand (`test/screens.test.ts`, 14 tests: the three welcome cases, enter code with both lines, consent with an error, the card with its position, the nudge, each sync line and a sealing failure, the session end with and without answers waiting, closed, the panel with and without a code); the three pages and `pageHref` (`deck-and-route.test.ts`); `/continue`, `/panel` and Back from the panel in the rendered app (`app.test.ts`). 163 tests (19 new).

### Why

Item 2 of the UI brief: the next eight items each add a screen or a rule, and a 400-line component is not a place to add either. One class the operator can read answers "what does the app do when I tap this" for every tap.

### How to verify

```
npm run check                       # 163 tests
npx vitest run --project web        # the client's 60
```

On the deploy preview: the flow of item 1 behaves the same; `/rural-manufacturing/continue` opens on enter code; `/rural-manufacturing/panel` opens on the panel, and Back from it goes to the welcome (no code) or the next card (with one).

### Decisions made on the way

- **State in a class with reactive fields, not a Svelte store.** It reads like the plan: a named field per thing, a named function per action, and a test can set the fields by hand and render a screen.
- **The panel remembers the screen it was opened from** and goes back there; opened directly at `/panel`, it goes where the device lands.
- **The screen components keep the skeleton's markup and classes**; the look is item 10's.

### Open

- Every open of the app with a code creates a session row, with or without events (known since the skeleton; the panel on a much-reloaded laptop says "17 sessions, 4 events"). Item 5 can create the row at the first event instead; noted in the pull request's report.

---

## 2026-11-02, Monday, late afternoon. UI item 3: welcome's three cases, digits grouped as typed, /continue

### What

- **Welcome speaks to the three cases** decided in the phone-test entry of 29 October: next to "New here", when a wave or an invite is remembered, the block "Welcome: new here"; next to "I have a code", always, the block "Welcome: I have a code"; in place of "New here", when nothing is remembered, "Welcome: no link" ("To start, open the link you were sent."). The screen is `apps/web/src/screens/Welcome.svelte`.
- **"I have a code" is the address `/<slug>/continue`.** `AppState.navigate(page)` puts the page's address in the address bar (replaced, not pushed, so the browser's back goes to where the person came from, never to a stale screen) and shows its screen; Back from enter code is `/<slug>/` and where the device lands. The route itself was read since item 2.
- **Digits are grouped as typed, sixteen and no more.** `lib/code-input.ts`, `groupDigits`: digits only, in groups of four, cut at sixteen; a pasted `1234-5678-9012-3456` reads the same as the digits. The field keeps `inputmode="numeric"` (the keypad), gains `enterkeyhint="go"` and sits in a form, so the keypad's Enter is Continue. `RATE_LIMITED` and `AUTH_CODE_UNKNOWN` show their `copy.md` lines (tests since item 1).
- Tests: `groupDigits` (groups, the cap, pasted separators, letters); the three welcome blocks in both states; "I have a code" changes the address to `/continue` and Back changes it back; typing seventeen digits leaves `1234 5678 9012 3456` in the field. 168 tests (5 new).

### Why

Item 3 of the UI brief. The 29 October phone test: "the code reads as a puzzle"; the welcome now says in words what each button is for and what to do with neither.

### How to verify

```
npm run check            # 168 tests
```

On the deploy preview, in a fresh browser: open `/rural-manufacturing/` (no link): the welcome says to open the link you were sent, and under it "Been here before on another device?" with "I have a code". Tap it: the address is `/rural-manufacturing/continue`. Type `12345678901234567`: the field reads `1234 5678 9012 3456`. Press Enter on the keypad: "That code is not ours. Check the digits." Back: the address is `/rural-manufacturing/` again. Open `/rural-manufacturing/join/wave-1`: both "New here?" with its line and the code block.

### Decisions made on the way

- **The address is replaced, not pushed**, for moves inside the app. A pushed `/continue` would need the browser's back button handled on every screen; the brief's "/continue as its own route" is the address being openable and shown, which this is.
- **The grouping lives in one pure function** the field calls on every input, and the caret moves to the end: a code is typed, not edited in the middle.

### Open

- Nothing for the integrator. Item 4 (the intro, the demo card, the dictation hint) is next; item 5 waits for `packages/deck`.

---

## 2026-11-02, Monday evening. UI item 4: the first session

### What

- **The intro.** `apps/web/src/screens/Intro.svelte` shows Intro 1 and Intro 2 (copy, Back and Next) and Intro 3, the consent, with "I understand" and Back. Back on Intro 1 is the welcome. The consent-only screen of item 2 is folded in.
- **The join is sturdier.** `JOIN_CODE_TAKEN` is retried once, silently, with a fresh code; a second refusal is shown in its wording. Offline, the join is queued on the device (`pendingJoin` in the settings, the request as the contract spells it) and the session starts anyway; `syncNow` sends the queued join before anything else and forgets it once the server accepts it, so no event is ever sent for a code the server does not know. A queued join the server refuses later (a wave that filled meanwhile) stays queued and shows as the sync error.
- **The demo card** (`DemoCard.svelte`) opens the first session: the "Demo card" block in a card, "Got it", nothing recorded. Returning sessions skip it.
- **The dictation hint.** `lib/platform.ts` picks the platform from the browser's user agent string, on the device, for this one choice: iPhone and iPad (an iPad that calls itself a Mac is told apart by its touch points), Android, Mac, Windows, ChromeOS; nothing on Linux and unknown. On the first card of the first session the hint for that platform opens by itself, dismissible with "Got it"; "Prefer to talk?" on every card opens it again. On a platform with no hint neither appears.
- `copy.md`: five entries in the Titles list (intro 1, intro 2, demo card, dictation hint, and consent stays). Tests: platform detection (eight user agents); the queued join (sent first, kept while offline, refused, damaged); the intro's three screens, the demo card and the hint on their own; the first session end to end in the rendered app, with Back, the demo card, the hint, "Got it" and "Prefer to talk?"; the retry on a taken code (two joins, two codes, nothing shown); a second taken code and a full wave shown in their wording; offline: the session starts and the join goes out before the first sync with the same code. 186 tests (18 new).

### Why

Item 4 of the UI brief. The 8.1 intro of the architecture plan, and the two failure paths of the consent screen the gap list named: a taken code and no network.

### How to verify

```
npm run check            # 186 tests
```

On the deploy preview, in a fresh browser: open `/rural-manufacturing/join/wave-1`, "New here": Intro 1 with Next and Back; Next: Intro 2; Back and Next again; Next: the consent; "I understand": the demo card; "Got it": card 1 of 4 with the hint for your platform ("Press Windows + H" on Windows, "Tap the microphone on your keyboard" on a phone); "Got it" hides it; "Prefer to talk?" shows it again; set the card aside: the next card has no hint and still "Prefer to talk?". Offline (airplane mode after the intro loads): "I understand" still reaches the demo card; back online, the first Save or Set aside shows "Synced." and the privacy panel's "what we store" counts the session.

### Decisions made on the way

- **The queued join lives in the sync**, not in the join: the join only writes the record, and the first `syncNow` sends it, so one function owns the order "join, then events".
- **The platform is read from the user agent string on the device and forgotten.** Nothing of it is stored, sent or logged; the CSP and the non-negotiables are untouched.
- **The demo card and the hint key off the session number**, which the state already had to compute: session 1 and nothing else.
- **The hint closes when the card changes**, so it reads as "the first card's hint"; "Prefer to talk?" brings it back anywhere.

### Open

- The demo card's swipe (item 5) is only described; the card is tapped away with "Got it" until the swipe exists.
- When the server refuses a queued join after the fact, the participant sees the sync error line and the diagnostics; nothing else can be done on the device. Noted in the report.

---

## 2026-11-02, Monday, late evening. UI review fixes on items 1 to 4

### What

The independent reviewer's findings on the stack of pull requests 17, 20, 22 and 24, fixed on one branch on top of item 4, with a test for each. The build log of `main` and of the stack were merged by hand into one list in time order; no entry was lost.

- **The draft survives "Your privacy".** The answer being written is `app.draft` in `lib/state.svelte.ts`, not a variable of `Card.svelte`; opening the panel unmounts the card, and Back now finds the words where they were. Save clears it on success, Set aside clears it; a sealing failure keeps it.
- **The arrival address is restored.** `AppState` keeps `home`, the address the device arrived at (`/<slug>/join/<wave>` for a wave; `/<slug>/` otherwise, an invite having been replaced on purpose). `navigate()` without a page and Back from the panel put it back, so from a wave landing "I have a code" then Back leaves the wave in the address bar, as decided, and the page can still be shared. Back from the panel to enter code restores `/continue`; opened directly at `/panel`, Back restores the home, so a reload no longer reopens the panel.
- **The sync on open happens before any screen.** `syncOnOpen` in `lib/sync.ts` is the one order that works: the queued join first (the server answers `AUTH_CODE_UNKNOWN` to everything else for a code it has not met), then `GET /me` and the re-queue of what the server lacks, then the outbox. With a stored code it runs on every open, opened at `/panel` or `/continue` as much as at the home; before, it waited for Back, and `reconcile` ran before the queued join, so the first online open after an offline consent was refused. `GET /me` is now checked against the contract's schema before it is believed: an answer of another shape re-queues nothing.
- **A sealing failure is one thing to a participant.** `save` shows `CLIENT_SEAL_FAILED` and its wording whatever the crypto package threw; before, `CRYPTO_BAD_TEXT` reached the card as `[missing: Error: CRYPTO_BAD_TEXT]`.
- **A damaged queued join is forgotten**, not read and ignored on every open.
- **A join refused for the minute waits and tries once more.** `lib/api.ts` reads `Retry-After` on every 429 (seconds, read as 1 to 60; 5 when the header is missing); `join` waits that long, once, with the line "App labels: retrying" on the consent screen, then sends the join again. A second refusal is shown in `RATE_LIMITED`'s wording. The API builder's item 6 sends the header; until it merges the client waits its five seconds.
- **The hint says "Prefer to talk?" once.** Its title is a visible heading inside the hint; the five lines under "Dictation hint" in `copy.md` no longer start with it (placeholders, structure only).
- **Tests.** `test/helpers.ts` holds what the client's tests share, including `pretendUserAgent` and `restoreUserAgent`: the Windows test of item 4 redefined `navigator.userAgent` for every test after it; it is restored after each test, and a test proves the test DOM's own browser gets no hint. `test/setup.ts` makes Node's `TextEncoder` and the test DOM's `Uint8Array` agree, which they did not: sealing an answer failed in every test and nowhere else, which is why no test of the stack ever saved an answer. 21 tests new or extended; 266 in the repository.

### Why

The reviewer's findings on items 1 to 4, in order of weight: two medium (the draft, the address), the rest low. The integrator asked for one pull request for all of them on top of the stack.

### How to verify

```
npm run check                       # 266 tests
npx vitest run --project web        # the client's 104
```

On the deploy preview, in a fresh browser: open `/rural-manufacturing/join/wave-1`, "I have a code", Back: the address bar reads `/rural-manufacturing/join/wave-1` again. Through the intro to the first card, type half an answer, "Your privacy", Back: the words are still in the field. Open `/rural-manufacturing/panel` on a device with a code: "what we store" is filled without tapping Back; Back: the address is `/rural-manufacturing/join/wave-1` (or `/rural-manufacturing/`), and a reload shows the card, not the panel.

### Decisions made on the way

- **The address bar follows the screen, not the other way round.** `home` is set once on open from the route; every return to "no page" writes it. Pages (`/continue`, `/panel`) write their own address while they show.
- **The panel opened directly does not ask `GET /me` twice.** The sync on open has just read it; `showPanel` renders it. "Your privacy" from a screen still asks afresh, so the rows are live.
- **`GET /me` is validated before use** (Zod, as at every boundary). Treating a strange answer as "the server lacks everything" would have re-queued every retained event.
- **`CLIENT_SEAL_FAILED` for every sealing failure.** The crypto package's codes name the cause for the operator (they stay in the thrown error); the participant needs one sentence.

### Open

- The two `GET /me` calls on "I have a code" (one to check the code, one in the sync on open) could be one; left as is, it is one extra request per typed code.
- Without the API's `Retry-After` the five-second default usually falls in the same minute's budget, so the retry is refused too and shown; with the header (API item 6) it waits for the next minute.

---

## 2026-11-02, Monday, night. UI item 5: the core loop on the deck engine

### What

- **The session is the deck engine's.** `apps/web/src/lib/deck.ts` is gone; `lib/session.ts` feeds `@wb/deck` and keeps the bookkeeping around it. A session on the device is a `LiveSession`: the session row (its seed), the plan the engine made, and three sets for this session (answered, dismissed once, deferred), rebuilt from the stored rows and never stored itself. `replaySession` is the engine's resume recipe: `planSession` with the history as it stood when the session started (every answer from other sessions, never this session's own; the previous session's deferred cards in `seq` order), then this session's `dismissed` and `deferred` events through `applyDismiss` in `seq` order, each `dismissed` card joining the set after its own call. The history is the device's rows and the server's (`GET /me`) merged, a shared row counting once, so a second device with the same code continues the same session.
- **Resume, not restart.** On open with a code, the latest session (highest number, on this device or on the server) is replayed; if the engine says it is not over, it continues on the same card. A reload mid-session lands where it was and adds no session row, which closes the "17 sessions, 4 events" of item 2's report. A session that is over, or none, starts the next number.
- **`shown` on display.** Every time a card comes onto the screen, including a dismissed card coming round and a resumed session, a `shown` event is recorded first.
- **Set aside, by button and by swipe.** `withDismissal` calls `applyDismiss` with the set as it stood before the call and adds the card after, only on a first dismissal (the hand-over's sharp edge). The first time the card goes to the end of the queue (`dismissed`); the second time it leaves for the next session (`deferred`). The swipe is a Svelte action in `lib/swipe.ts`: the card follows the finger sideways and leaves past 80 pixels or 35% of its width, springs back short of it, leaves vertical movement to the scroll, and never starts in the answer field or on a button. The button makes the card leave the same way. With "reduce motion" on, nothing animates. The demo card swipes away too.
- **The states of a card, on the card.** `app.cardState`: `fresh`, then after Save `saving` (sealing, writing the outbox), `saved`, and `synced`, `offline` or `sync problem` once the sync answers; the line sits under the card that was answered, with its field and buttons off, and the next card comes after a beat (`SETTLE_MS`, 900 ms). A set-aside shows no line: the next card comes at once and the sync runs behind it. One sync runs at a time; a second request waits for the first.
- **The session ends when the engine says** (`isSessionOver`): after the last checkpoint, or later if a warm-up set aside once is still owed its second showing. "Card n of total" counts what is done plus one, out of the queue as it stands.
- **The demo card** shows once per device (`demoSeen`), and only while nothing has been done in the first session: a second device joining a first session under way goes straight to the card.
- **Boundaries.** The answer to `POST /sync` is checked against the contract before anything is marked accepted; an answer of another shape leaves the batch in the outbox. "I have a code" hands the `GET /me` that checked the code into the sync on open, so the server is asked once, not twice (item A's open point).
- `lib/text.ts` holds the code-point helpers that lived in `deck.ts`. `App.svelte` takes an optional state, so a test can hand in one with instant waits. Tests: `session.test.ts` (the replay, the deferred-first rule, own answers not history, the sharp edge, the merge, the latest session), `swipe.test.ts` (thresholds, where a swipe may start, left and right, spring back, vertical left alone, off while saving), the states on the card, and in the state and the rendered app: shown then dismissed then deferred with the seqs in order and the session end; a reload resumes the same card with no new session row and a `shown` recorded again; session 2 opens with the deferred card first; a second device continues from the server's rows; "Saved on this device." and "Synced." on the answered card before the next one; offline wording; the swipe. 291 tests (25 new, 2 moved).

### Why

Item 5 of the UI brief, on the deck engine of pull requests 12 and 14 and the hand-over in their reports.

### How to verify

```
npm run check                       # 291 tests
npx vitest run --project web        # the client's 129
```

On the deploy preview, in a fresh browser: the wave link, the intro, "I understand", the demo card: swipe it away. Card 1 of 4: set it aside with the button; card 2 shows at once and the panel's "what we store" counts `shown` and `dismissed`. Answer cards 2, 3 and 4 (each shows "Saved on this device." then "Synced." on the card, then the next). Card 1 comes round again as "Card 4 of 4"; swipe it away: "That is a session." Reload mid-session at any point: the same card, and the panel still says one session.

### Decisions made on the way

- **The plan is never stored, only replayed**, as the hand-over asked. The cost is a replay on every open, which for a four-card session is nothing.
- **Resume over restart** is what makes "no empty sessions" true, rather than creating the row at the first event: with `shown` recorded on display, the first event comes at once anyway.
- **Save keeps the card until the sync answers**, so the line always speaks of the answer under it; a slow network holds the card in "Saved on this device." until then. If that proves too long on a phone, a cap on the wait is one line.
- **The demo card is per device and only for an untouched first session**; nothing in the map said what a second device should see, and a participant who has answered has seen it.
- **A session on two devices at once** can produce two events with the same `seq` (each device counts on from what it knew); ids stay unique, nothing is lost, and the replay is in `seq` order with ties in store order. Rare enough to note, not to design for.

### Open

- The map's "the session ends after the last checkpoint" and the engine's "when the queue is exhausted" differ only when a warm-up set aside once comes round after the checkpoint; the engine's reading is kept (the deck builder's item 2 says why).
- The `shown` events double the rows per session; the sync batches and the panel's counts take them in their stride, and the research gets "shown but not answered" for free. Say if the count on the panel should read answers only.

---

## 2026-11-03, Tuesday, small hours. UI item 6: session end and install

### What

- **The session end in steps** (`apps/web/src/screens/SessionEnd.svelte`, `app.endStep`). Session 1: the code first, in groups of four, masked, with reveal, copy and Next; then the install prompt while it is due; then "Come back another day" with what still waits to sync. Every later session goes straight to the last step, with the words of "Session end: another session". The order is section 8.1's: the code before the install, so the installed app can be given it.
- **The install prompt** (`lib/install.ts`): the "Session end: install" words with the steps for this platform from the new "Install steps" list (iPhone and iPad, Android, Mac, Windows, ChromeOS; none on Linux and unknown, so no prompt there). "Not now" counts a dismissal in the device's settings; after two the prompt is never shown again; an app opened from the home screen (`display-mode: standalone`) never shows it. Where the browser makes its own install offer (`beforeinstallprompt`, Chrome on Android and desktops), an "Install" button opens the browser's dialog, once.
- **The installable app** (`apps/web/pwa.ts`, vite-plugin-pwa 2.0.0 as ADR 0012 names it, with its workbox peers): the web app manifest, the icons (drawn by a script into `public/icons/`: a dark card on warm paper, 192, 512, a maskable 512, the Apple touch icon, an SVG favicon) and a service worker that keeps the client's own files, so an installed app opens offline. `/api/*` is never cached: no runtime caching at all, and a navigation to `/api/*` is never answered with the client's page (the deny list). The worker is registered from `main.ts` through the plugin's module, not an inline script, so the Content Security Policy (`script-src 'self'`) holds.
- **The root address.** One deployment serves many workshops, so the manifest starts at `/`; the client remembers the last workshop opened on this device (`localStorage`, the slug only) and sends `/` on to it. With nothing remembered, `/` is "not a workshop", as before.
- Tests: the install rules (due until two dismissals, never installed, never without steps; the stored count); the PWA options (starts at the root; no runtime caching, the deny list, the registration not inline); the three steps of the session end rendered; in the state: code then install then done on session 1, the prompt once more after one "Not now" and never after two, straight to "come back" without steps or when installed, "Install" using the offer once; `/` going on to the last workshop. 142 client tests, 365 in the repository (13 new).

### Why

Item 6 of the UI brief; architecture plan 8.1 (the order of the code and the install) and 6.2 (the installed app on iOS has its own storage, so the code must be seen before installing).

### How to verify

```
npm run check                       # 365 tests
npm run build:web                   # dist/sw.js, dist/manifest.webmanifest, dist/icons/
```

On the deploy preview on a phone: finish the first session (four cards). "That is a session." with the masked code, Reveal, Copy, Next. "Keep it close" with the steps for your phone, "Not now". "Come back another day", "Everything is synced". Safari's Share, "Add to Home Screen": the icon is a dark card on paper; opening it lands on the welcome (type the code) or the next card. In a browser's developer tools, Application, Service workers: `sw.js` active; the Network tab shows `/api/...` requests going to the network, never "from ServiceWorker".

### Decisions made on the way

- **"Never again after two dismissals" is read across sessions**: the prompt comes at the end of session 1 and, after one "Not now", once more at the end of the next session; the code reveal stays session 1 only. Two "Not now" and it is gone.
- **The manifest starts at `/` and the client redirects**, rather than one manifest per workshop: the plugin writes one manifest, and the redirect is three lines and needs no build step. A device that has opened two workshops lands on the last one.
- **No runtime caching.** The precache is the client's files; everything else goes to the network. Offline, an installed app opens, and the outbox carries the answers until the network is back, as before.
- **Icons drawn by a script** (`python3`, no image library), so the files are reproducible and the repository has no binary of unknown origin. The partner's mark replaces them when it arrives.

### Open

- `theme_color` and the icon's colours are the visual pass's first tokens (item 10); the manifest and the icons will follow them.
- The worker's own update: `registerType: 'autoUpdate'` swaps the files on the next open after a deploy. No "a new version is ready" line yet; the panel's version row says which commit is running.

---

## 2026-11-03, Tuesday, small hours, later. UI item 7: the privacy panel in full

### What

- **What we store, row by row** (`apps/web/src/screens/PrivacyPanel.svelte`). The rows of `GET /me` as they are, in plain words: the participant (joined on which day, came through which wave or an invite, invites left), every session (number and day), every event (kind in the words of the new "Event kinds" list, the card, the number in the session, the day, the deck version), and a sealed body shown as "sealed answer, N characters, unreadable here and on the server", never its text (ADR 0007). The summary line stays; the rows open under "Show every row". A code the server could not be asked about reads "could not be read from the server just now".
- **Diagnostics.** The last sync result with the day of the last sync the server accepted (`lastSyncDay` in the device's settings, set by every successful push); what waits in the outbox as events in sessions; the last error code of any kind, server or client, with its one-line wording from `copy.md`. `AppState.lastError` is set wherever an error is shown or a sync or `GET /me` fails; it is the one place the code itself is shown to a participant, as the map says.
- **The code** with Reveal, Hide and Copy (groups of four) and the line "this is the only thing that identifies you to us"; **the version** with a link to the source at the running commit; **the data management plan** and **the caveat** from section 13; **"I have a code"** from the panel, to `/continue`.
- **Delete in two steps.** "Delete everything about me" shows the question on the screen with "Yes, delete everything" and "Keep my answers"; nothing is sent until "yes". Then `DELETE /me`, the device wiped, the workshop's home. The browser's `confirm()` dialog is gone.
- `copy.md`: the "Privacy panel" list grows to 33 labels (rows, the summary, the outbox, the source, the plan, "another device"), a new "Event kinds" list, and `source` under "Trust page variables". `SyncStatus` counts sessions as well as events. Tests: every row from a `GET /me` fixture, the body shown as sealed and never its text; the last error with its line; the last sync day; the outbox counts; the source link at the version; "could not be read"; the two-step delete on the screen and in the rendered app (the first tap sends nothing, "keep" cancels, "yes" sends `DELETE /me` and wipes the device); "I have a code" from the panel; the copy button; a failed `GET /me` as the last error. 150 client tests, 373 in the repository (8 new).

### Why

Item 7 of the UI brief; architecture plan, section 13 (the panel is the live version of the trust page) and ADR 0007 (sealed bodies shown as sealed).

### How to verify

```
npm run check                       # 373 tests
```

On the deploy preview with a code: "Your privacy". Reveal shows the digits, Copy puts them on the clipboard. "Show every row" lists the participant, the sessions and the events, each answer as "sealed answer, N characters". "Last sync: ok, on <today>"; "Waiting to sync: 0 events in 0 sessions"; "Last error: none" (turn on airplane mode, answer a card, open the panel again: `CLIENT_SYNC_FAILED` with its line). The version links to the commit on GitHub. "Delete": the question, "Keep my answers" closes it; "Delete", "Yes, delete everything": the welcome, and "I have a code" with the old code says it is not ours.

### Decisions made on the way

- **The rows are listed, not tabulated.** A phone is narrow; one line per row with the fields in words reads better than a table and needs no horizontal scroll. The summary line comes first and the rows open on request.
- **The error code is shown as a code only here**, with its participant wording beside it, so the runbook lookup and the plain meaning sit together.
- **`lastError` is separate from the screen's `error`.** A screen's error clears when the screen changes; the diagnostics remember the last one until the next.
- **The two steps live on the panel**, not in a browser dialog: a dialog's words cannot come from `copy.md`, and the installed app on iOS shows system dialogs poorly.

### Open

- The runbook's `CLIENT_SEAL_FAILED` entry says the client shows the crypto package's own code; since the review fixes it shows `CLIENT_SEAL_FAILED` for every sealing failure. The ops builder's file; a line for the integrator.
- A participant with hundreds of events gets a long list under "Show every row"; fine for this workshop's four cards a session, worth a page size the week after launch.

---

## 2026-11-03, Tuesday morning. UI item 8: the trust page, the terms and the privacy policy

### What

- **The trust page** (`apps/web/src/screens/Trust.svelte`, at `/<slug>/trust`): the seven sections of section 13 from `copy.md`, under the headings of the new "Trust page headings" list, with `[key fingerprint]` filled from the workshop file and `[source]` from "Trust page variables", so the page cannot drift from the key it describes. Under them the links that need no trust in us: the source at the running commit, Webbkoll's and Blacklight's reports on the production address (the two new variables `webbkoll` and `blacklight`); then the terms, the policy and Back.
- **The terms and the privacy policy** (`TextPage.svelte`, at `/<slug>/terms` and `/<slug>/privacy`): the drafts paragraph by paragraph, their `**lead-ins**` shown in bold through `inline()` in `lib/copy.ts`, which splits a paragraph into plain and bold runs; no HTML from the file is ever rendered.
- **Reachable from everywhere.** A footer on every screen but the three pages links to them; the closed screen has the trust page button, as the map asks. `openPage` puts the page's address in the bar and remembers the screen it came from; Back is the panel's rule (`closePanel`), so a page opened directly lands where the device lands.
- `copy.md`: "Trust page headings" (seven), "Trust page links" (five), two variables. Dropped: the unused "Privacy panel: delete" key the review named. Tests: `inline`; the two routes; the trust page (the seven headings in order, the fingerprint and the source filled, the three links' addresses, no slot left); the terms and the policy (every paragraph, bold lead-ins, no stars on the screen); the closed screen's button; in the rendered app: `/terms` and `/privacy`, Back from `/trust` opened directly, the footer to the terms and the policy and Back to the welcome with the wave address kept. 156 client tests, 379 in the repository (6 new).

### Why

Item 8 of the UI brief; architecture plan, section 13 (the checkable tier and its links); `docs/participant-texts.md` for the words.

### How to verify

```
npm run check                       # 379 tests
```

On the deploy preview: the footer's "How your answers are protected": seven numbered sections, section 3 ending with `de7f-523e-d6db-ad50` (staging's fingerprint), section 4 naming the GitHub address; the three links open the source at this commit and the two scanners' pages; "Terms" and "Privacy policy" open the drafts with their lead-ins in bold and the reviewers' square brackets visible; Back returns to where you were, with the address you arrived at. `/rural-manufacturing/trust` opened directly: the page; Back: the welcome.

### Decisions made on the way

- **Bold is the one piece of formatting the drafts use**, so `inline()` handles only `**`; anything else in the file shows as typed.
- **The scanner links point at the production address**, not at the preview, since a scan of a preview says nothing about what participants use; the pages are the scanners' own result pages.
- **Links are buttons for the in-app pages** (they change the state, the address follows) and anchors for the outside pages.

### Open

- The scanner reports do not exist until someone runs the scans on the production address; the links will show "no result yet" until then. The ops item 4 runs them.

---

## 2026-11-03, Tuesday morning, later. UI item 9: the failure behaviour

### What

- **A stored code the server no longer knows.** `AUTH_CODE_UNKNOWN` from the sync on open forgets the code on the device and shows the welcome with the words of "Welcome: code not accepted"; never while a join is still queued, since then the server has simply not met the code yet (`AppState.syncOnOpen`).
- **A browser that refuses storage** (`CLIENT_STORAGE_UNAVAILABLE`): `lib/store.ts` now has a `Store` interface, kept in IndexedDB by `WorkshopStore` and, for one open, in memory by `MemoryStore`. On open the first read of the store is tried; when it throws, the memory store takes over, the app warns with the code's one line on every screen, and the session runs as usual: the code is shown at its end, as session 1 always does, so it can be written down. Nothing survives the tab.
- **Sync retries.** While anything waits in the outbox and the last sync did not succeed, the outbox is tried again after 5 seconds, then doubling up to 5 minutes, until it is empty or the workshop is closed; and at once when the browser says the network is back (`online`, from `App.svelte`). One loop at a time; the join's own `Retry-After` wait is untouched.
- **After a restore**, sessions the server lacks are queued again with their events (`reconcile` compares both lists with `GET /me`; `Store.accepted` and `markUnsynced` take sessions too). **A re-queued event is never pruned**: prune deletes only rows the server has accepted, however old the day they were first accepted.
- **`WORKSHOP_CLOSED` from a sync** shows the closed screen and no session is started; no new events are created.
- **Review findings.** (a) `shown` is recorded once per card per session: `LiveSession.shown` is replayed from the events, and a resumed session or a card coming round again records nothing. (b) "Delete everything about me" also forgets `wb:lastWorkshop`. (e) `SERVER_ERROR` and `JOIN_WAVE_UNKNOWN` on the consent screen and `WORKSHOP_CLOSED` at join have screen tests.
- The `RATE_LIMITED` join retry was built with the review fixes (pull request 29). Tests: the refused code forgotten, and kept while a join is queued; the closed screen from a sync; the retry with its waits of 5 and 10 seconds; `online`; the memory store (a session in memory, the warning, nothing kept); the last workshop forgotten; sessions re-queued; the prune rule; the memory store's rows; `shown` once; the three error wordings. 169 client tests, 392 in the repository (13 new).

### Why

Item 9 of the UI brief; docs/screen-map.md, "Offline and failure behaviour"; the runbook's client codes; the review of the client stack (findings a, b, e).

### How to verify

```
npm run check                       # 392 tests
```

On the deploy preview: delete yourself from the privacy panel on one device while a second device holds the same code; open the second: the welcome with "The code this device remembered is no longer ours". Airplane mode on, answer a card, off: within five seconds "Waiting to sync" reads 0 without a tap. Safari, private browsing with "Block all cookies" on: the link opens with the warning line, a session runs, the code is shown at the end; the next open starts fresh. Reload mid-session: the panel's event count does not grow.

### Decisions made on the way

- **One interface for the store**, rather than a fake IndexedDB in the browser: the memory store is forty lines, and the test DOM keeps using the real one.
- **The retry is a loop over `wait`**, the same hook the join and the card use, so a test runs it instantly; the stub answers every unlisted sync with the contract's shape so no test loops forever.
- **`WORKSHOP_CLOSED` is remembered for the open** (`closedByServer`), so landing after the sync does not start a session on a closed workshop.

### Open

- The runbook's `CLIENT_STORAGE_UNAVAILABLE` entry says the client does not produce the code yet; it does now. The ops builder's file.

---

## 2026-11-03, Tuesday, late morning. UI item 10: the visual pass

### What

- **One stylesheet of tokens** (`apps/web/src/app.css`): warm paper, dark ink, one accent for the one action on a screen, one green for the two saved states, every colour, size, radius and shadow a custom property on `:root`, with a dark scheme on the same roles. The partner's colours replace `--accent` and `--accent-deep` in two lines. Fonts are the system stacks, as the brief allows: a humanist sans for reading at 18 pixels, a serif with character (Iowan Old Style, Palatino, Charter, Georgia) for the question and the headings, a monospace with tabular numerals for the code.
- **Cards that read as cards**: the card on paper with a soft offset shadow and the next card hinted behind it, a little tilted; the question in the serif at 26 pixels; the answer field as paper on the card; the saved and synced lines in green with a drawn tick (an SVG, not a glyph). "Card n of total" and the words stay on the answered card until the next one comes.
- **Controls** 44 pixels tall at least; one accent button per screen, the rest hairlines; link buttons for the foot; a visible focus ring, a themed caret and selection; sections spaced; the panel's rows in two columns, one under 360 pixels; the warning box in the accent's hairline.
- **Motion**: the card leaving and the tick appearing; everything off under `prefers-reduced-motion`.
- **Checked** on the dev server at 375 and 320 pixels wide, light and dark: no horizontal scroll at 320, the smallest control 44 pixels, the welcome, the consent, the card in each state, the panel and the trust page. The bundled detector (`impeccable detect`) reports nothing. `DESIGN.md` at the root records the tokens and the rules in the DESIGN.md format, as the brief's `document` step.
- Tests unchanged in number: 392; the screen tests gained the card's number.

### Why

Item 10 of the UI brief, by its design direction of 2 November 2026: warm, creative, informal; a conversation on paper, not a form; not the look of an AI product.

### How to verify

```
npm run check                       # 392 tests
.claude/skills/impeccable/scripts/impeccable detect --json apps/web/src   # []
```

On the deploy preview on a phone, and once with the system font at its largest and once with "reduce motion" on: the welcome's title in the serif and one orange button; the card with the stack behind it; Save shows the tick and "Synced." in green on the same card; the panel's rows readable at 320 pixels; the trust page's seven headings.

### Decisions made on the way

- **System fonts, not a bundled file.** The brief allows either; a bundled face would be a download of unknown provenance made without Marco, and the serif stack already gives the question its character. One line replaces it.
- **The critique and the polish ran in one context**, reading the sources and the rendered screens, with the detector as the mechanical check; the skill's two-agent critique was not run, to keep the day's budget for the items. The snapshot is this entry.
- **The words on the answered card stay greyed** until the next card, so the saved line speaks of something visible; nothing readable is stored.

### Open

- The trust page's first section shows the draft's backticks around `v1.` as typed; the words are the reviewers'.
- `theme_color` and the icons' colours now match the tokens by hand; they are not derived from the stylesheet.

## 2026-11-03, Tuesday afternoon. Marco's first try: the installed app opened "not a workshop"

### What

Marco added the staging app to his iPhone's home screen and opened it: "This address is not a workshop. Use the link you were sent." The manifest started every installed app at `/`. The client was trusted to send `/` on to the workshop the device last opened. On an iPhone a home-screen app has its own storage, apart from Safari's. Nothing is remembered there, so `/` had nowhere to go.

Now there is one manifest per workshop folder, written into the build at `/<slug>/manifest.webmanifest`, starting and staying at `/<slug>/`. The page points its manifest link at the workshop it opened before anything else runs (`apps/web/src/main.ts`). The root manifest stays for a page without a workshop. The workshop manifests are precached with the rest, so the installed app still opens offline. The idea is in [docs/learn/10-the-installed-app.md](learn/10-the-installed-app.md).

### Why

An installed app must open where it was installed from, on every platform. Storage cannot carry that on iOS; the address can. The code, too, is not carried into an iPhone's home-screen app: it asks for it once, which is what the screen map's order (the code before the install prompt) was for. The screen-map row says so now.

### How to verify

1. `npm run check`: `apps/web/test/install.test.ts` has the manifest per workshop, the plugin writing each at its address, and the page's manifest link.
2. `npm run build:web`, then `ls apps/web/dist/rural-manufacturing/manifest.webmanifest` and `grep -c rural-manufacturing/manifest.webmanifest apps/web/dist/sw.js` (1: precached).
3. On staging, open the workshop's join link in Safari, Share, Add to Home Screen, open the icon: the workshop's welcome, not "not a workshop". The installed app asks for the code once (its own storage); on Android it continues where Chrome was.

### Decisions made on the way

- Manifests are written by a small Vite plugin in `apps/web/pwa.ts` from the folders under `workshops/`, the same folders `src/lib/workshops.ts` bundles; no manifest is served by the API.
- The root manifest and the `/` fallback stay, so an address without a workshop still answers as before.

### Open

- Whether to offer the install prompt on iPhone at all, given that the installed app starts without the code: Marco's call (his notes of 2 November).
- An app installed before this change keeps its old start address. Remove it from the home screen and add it again.
- A fresh iPhone app has no stored arrival, so it joins through the first wave rather than the one the newsletter link named. The wave is lost for that device.
- The reviewer's two nits left as they are: the plugin test checks names and contents, not the order against the service worker (the build step in "How to verify" does); the rule "only a known workshop gets its own manifest" lives in two lines of `main.ts` without a test of its own.

## 2026-11-03, Tuesday evening. The second day's merges, Marco's first try, and what is open

### What

Every item of the four week-2 briefs is on `main`, each after an independent reviewer and a green check, with a merge commit that names the verdict.

- Deck engine: pull requests 12, 14 and 25.
- API: 10, 11, 15, 18, 21 and 23.
- Ops, app side: 9, 13, 16, 19, 26 and 27. Ops repository: 5, 6, 7, 8 and 9.
- Client: 17, 20, 22, 24, 29, 30, 31 and 32, merged at the top of their stack through 32; then 33, 34 and 35 through 35.
- Integrator: 6 (the briefs), 7 and 8 (contracts and the participant texts), 28 (corrections), 36 (the installed app's start address).

`main` is at the merge of pull request 36 with 400 tests. Staging is a fast-forward of `main`.

Marco tried the app on staging on the evening of 2 November and sent four notes. One was a bug, fixed in pull request 36 (its own entry above). The other three are a pass on the client, running as its own builder session from a brief: privacy on one page instead of a button on every screen, a plain session end with no sentence twice, the code shown once in a sentence, the install offer kept on both platforms and worded honestly, and a "Remind me" calendar file served from our origin. Push notifications were considered and set aside for this workshop: a permission prompt most people decline, a device token on our server, two push services and a sender for little gain.

A reading recorded on the way: after sealing, the plain answer stays in memory, greyed, until the card settles after the sync. ADR 0007 is about storage, and nothing readable is stored; this holds.

### Why

The log of each merge is the builder's own entry; this one is the integrator's view of the day, so a reader can find every merge in one place. The stacked pull requests all append to this file, so each merge made the next branch "conflicting" on GitHub while a local merge was clean; each branch was refreshed by merging `main` into it with git's union driver on `docs/build-log.md`, which keeps both sides of the file in time order. That is why the entries above sit in the order they were written, not the order they were merged.

### How to verify

1. `git log --merges --since=2026-11-02 --format='%h %s%n%b'` lists the merges with their verdicts.
2. `npm run check`: 400 tests.
3. `gh pr list --state all --limit 40` in both repositories: every number above is merged, nothing is open.

### Decisions made on the way

- Section 6.2 of the architecture plan had already said that Safari may purge a site's storage after about a week of browsing without a visit, and that an iPhone's home-screen app has its own storage apart from Safari's. The installed app's start address at `/` was the deviation from it, corrected in pull request 36. The plan needs no change.
- The two workbox packages that `vite-plugin-pwa` asks for are now named in `docs/services.md`, section 6.

### Open

- Reviewer lows deferred to the week of 9 November: the trust page opened from the privacy panel returns to the landing screen rather than the panel; a permanent sync refusal other than `WORKSHOP_CLOSED` is retried every five minutes; the API's three nits (a row count instead of `.returning`, a test name, `Retry-After` read from a second clock). The first two may fall to the client pass.
- The two ops rehearsals that need Marco's consoles: the staging reset as one piece, and the laptop drill in a fresh user account.
- The Better Stack lesson, once the paused monitor's cause is known.

---

## 2026-11-03, Tuesday evening. Privacy in one place, a plain session end, and a calendar reminder (pull request 38)

### What

Marco's notes from his first try of the whole app on staging, 2 November: "repeating privacy privacy privacy everywhere almost results in the opposite", the session end "very surreal", the code "highly complicated", and "people will open it once and then forget". The app stays as it is built; what it says, and where, changes. The decision record is [docs/adr/0013-privacy-in-one-place-and-the-way-back.md](adr/0013-privacy-in-one-place-and-the-way-back.md).

- **One page, "About this app"** (`apps/web/src/screens/About.svelte`), from one small link at the foot of every screen. The "Your privacy" button is gone from the header, which is now the workshop's name alone; the foot's three links are now one. The page, in order: what this is in two sentences; how answers are protected, which is the trust page's six paragraphs, shortened, without their numbered headings and without "your controls" (the page itself is the controls now); your code in one sentence, shown plainly, with Copy; the facts the privacy panel showed, as a plain list of label and value, with the caveat under them; "Delete everything I sent", only once the phone has a code, in two steps; the terms and the privacy policy; Back. `PrivacyPanel.svelte` and `Trust.svelte` are gone. `/about` is the address; `/panel` and `/trust` still work, since a newsletter may carry them, and open the page scrolled to the facts and to "how answers are protected" (`aboutSectionFor` in `lib/state.svelte.ts`); the address becomes `/about`. The terms and the policy opened from the page go back to the page, and the page goes back to the screen it was opened from: a small trail of screens in the state replaces the one "before" field, which also closes the reviewer's low from the last entry (the trust page opened from the panel used to return to the landing screen).
- **Delete-me is two taps from any screen**: the link at the foot, then the button at the end of the page; the third tap is the confirmation. A test walks it from a card.
- **The code is shown, not masked.** No dots, no Reveal: the sixteen digits in four groups and one button, Copy, on the page and at the session end. `MASKED_CODE` is gone. The code is sized to stay on one line at 320 pixels.
- **The welcome**: one button, "New here", and under it one quiet line, "Been here before on another phone? I have a code", with the link in the line. The forgotten-code line (`AUTH_CODE_UNKNOWN` on a stored code, from the failure behaviour) is one calm sentence with `role="status"`, no box, and shows only then.
- **The session end** is one screen, one heading, "Thank you", nothing said twice. Session 1: "If you ever want to continue on another phone, this is you:" with the code on its own line and Copy; then "Keep it close", the install offer, where it is due; then "The next cards wait for you another day. Remind me". Every later session: the heading, that line once, the reminder. The line about answers waiting to sync shows only while something waits; "Everything is synced" is gone. The steps (`endStep`, "Next", "Not now") are gone with it.
- **The install offer**, once, at the end of session 1, on both platforms, as a note with the steps for this platform; nothing has to be tapped, nothing is stored (`installDismissals` and the two-dismissals rule are gone; `installDue` takes the platform and whether the app runs installed). On an iPhone the steps say "The app asks for your code once". It stays on iPhone: Safari deletes everything a site stored after seven days of Safari use without a visit to the site, and a home-screen app is exempt, so it is the one way an iPhone keeps a participant for the three weeks. Dropping it there is one line in `lib/install.ts` if Marco decides so.
- **"Remind me"**: `/<slug>/reminder.ics`, a file in the iCalendar format (RFC 5545) the phone's own calendar reads. One event, Wednesday and Sunday at 18:00 in the phone's own time, from the day after the opening day until the close day inclusive, fifteen minutes, with an alarm at the time, and the workshop's home address as the one link. Written into the build, one per workshop folder, by `workshopReminders` in `apps/web/pwa.ts` the way the manifests are, from the workshop's days and the "Reminder" block in its `copy.md`; `apps/web/vite.config.ts` reads those and takes the absolute address from Netlify's build environment (`URL` in the production context, `DEPLOY_PRIME_URL` on a branch deploy or a preview), `http://localhost:5173` on a laptop. The dev server serves the same bytes, so it can be tried without a build. Netlify serves it as `text/calendar` (`apps/web/public/_headers`); the service worker keeps it with the client's files and never answers a tap on it with the client's page (`REMINDER_PATH` on the deny list). Nothing about the person is in it: the same bytes go to everyone, no code, no wave, no invite, and the required stamp is the opening day at midnight, not the moment of the build. The format is written by hand in `apps/web/src/lib/reminder.ts` (escaping, folding at 75 octets, CRLF), sixty lines with the RFC's sections named; no dependency. The idea is in [docs/learn/11-the-calendar-file.md](learn/11-the-calendar-file.md).
- **The words.** Every block touched in `workshops/rural-manufacturing/copy.md` reads as a facilitator would say it, in the glossary's words, no heading repeated in a body. "That is a session" is gone, and a copy test keeps it gone. The consent block is untouched. Gone from the file: "Trust page headings", "Trust page: your controls", "Data management plan" (its facts are said once in "who, where, until when"), the "come back" and "all synced" lines, the "reveal", "hide", "not now", "privacy" and "trust page" buttons, the panel's "plan" and "another device" rows. New: "About: what this is", "About: delete", "Reminder", "Session end: come back", the "about" and "remind me" buttons, the "about" title. The terms and the policy say "About this app" where they said "Your privacy".
- **A small guard found on the way**: a sync is never sent without a code. After a refused code was forgotten on open, the retry loop that the failed sync had scheduled sent one more sync with no code, and the diagnostics showed `AUTH_CODE_MISSING`. One condition in `requestSync`.
- **The screen map** is updated row by row: the shell, the welcome, the session end as three rows (session end, install offer, remind me), "Always reachable" as the one page and its sections, the two failure lines.
- Tests: 416 in the repository (402 before, with 24 client tests new or rewritten and 7 in the new `reminder.test.ts`). The screen tests hold the order of the page's sections and of the session end, that nothing on the session end appears twice, that no screen says "privacy" in a button or a heading, the one-tap welcome, the calm line; the state tests hold the trail (page, text, back, back), `/panel` and `/trust` at their section, the install offer once; the reminder test reads the file's rules back (the repeat ends on the close day, the alarm, the link without a code, CRLF and 75 octets, the fold on multi-byte characters).

### Why

Marco's notes of 2 November, item by item; the brief of 3 November. Privacy is said once, in full, where someone who wants it finds it, and nowhere else.

### How to verify

```
npm run check                                                  # 416 tests
npm run build:web
cat apps/web/dist/rural-manufacturing/reminder.ics
grep -c rural-manufacturing/reminder.ics apps/web/dist/sw.js      # 1: kept offline
.claude/skills/impeccable/scripts/impeccable detect --json apps/web/src   # []
```

On a phone, on the deploy preview (`deploy-preview-38--worldbuilder-uot.netlify.app`), with nothing stored:

1. The wave link: the workshop's name in the top bar and no button there; "New here"; under it "Been here before on another phone? I have a code" with the link in the line; at the foot one small link, "About this app".
2. "About this app": the two sentences; "How your answers are protected", six paragraphs and three links; "Your code" ("You have no code yet"); "Right now, from this phone" as rows; the terms and the policy; Back. `/rural-manufacturing/trust` opens it at "How your answers are protected", `/rural-manufacturing/panel` at "Right now"; the address bar says `/about`.
3. A session to its end: "Thank you"; the code on one line with Copy; "Keep it close" with this phone's steps (an iPhone: "The app asks for your code once"); "The next cards wait for you another day. Remind me". Nothing appears twice.
4. "Remind me": an iPhone shows the add-to-calendar sheet; Android downloads the file and offers the calendar. The event repeats Wednesdays and Sundays at 18:00 until 6 December 2026 with a notice; its link is the preview's `/rural-manufacturing/`.
5. "About this app" now shows the code with Copy and, at the end, "Delete everything I sent": two taps from the card, the third confirms.
6. The next session's end: "Thank you", the come-back line with "Remind me", no code, no offer.
7. Delete yourself from another device and open this one: the welcome with one quiet line about the forgotten code, no box.

### What was seen

- On the dev server at 375 and 320 pixels wide, light and dark: the welcome, the page (opened from the foot and at `/trust`, which lands on the heading), the intro, the demo card, four cards, the session end with the code on one line, the install note (Android's steps on the laptop's browser), "Remind me" serving the file as `text/calendar`; no horizontal scroll at 320; every button, link and summary 44 pixels tall or more.
- On the deploy preview (`deploy-preview-38`), in the desktop app's browser with a phone-sized viewport: the welcome with no button in the top bar and "About this app" as the only link at the foot; `curl -sI .../rural-manufacturing/reminder.ics` answers `content-type: text/calendar; charset=utf-8` with the full security headers beside it; the file carries the preview's own address as its link, `UNTIL=20261206T180000` and the alarm; with the service worker in control of the page, a fetch of the file returns the calendar text, and a navigation to it gets a 200 that the browser hands to its download handler while the page stays where it was: the client page did not answer in its place.
- **Not seen on a phone.** No iPhone or Android device was at hand for this session, and the iOS Simulator tool needs a full Xcode install that this Mac does not have. The add-to-calendar sheet on an iPhone and the download-then-open on Android are what the format and the header promise, not what was watched. Marco's try on the preview is the test; the entry will be amended with what he sees.

### Decisions made on the way

- **The trust page's seven blocks became six paragraphs under one heading**, keeping their names in `copy.md` so the legal reviewers' drafts in `docs/participant-texts.md` still map block by block. "Your controls" went: on this page the controls are the next two sections.
- **The code is shown plainly.** A masked code with "Reveal" was a second thing to understand about a thing Marco already found too hard; shoulder surfing is not in the threat model of a reflection exercise, forgetting the code is.
- **The install offer is a note, not a step.** With nothing to tap there is no "Not now", so no dismiss count, so nothing to store.
- **The calendar file is one for everyone**, so it cannot start the day after a participant's first session; it starts the day after the workshop opens, and earlier dates sit in the past where alarms never ring. A file made on the phone would know the day, but a `blob:` address does not open the add-to-calendar sheet on an iPhone, and the service worker could not keep it.
- **Wednesday and Sunday at six.** Two evenings, one in the week and one at the weekend, a day after the Monday the newsletter goes out. Two constants in `lib/reminder.ts`; the test reads them back from the file.
- **The ops headers test** (`tools/ops/test/headers.test.ts`, not in the brief's files) held `_headers` to a single `/*` rule; it now allows another path rule that sets only a content type, which the calendar file needs. Netlify applies every matching rule, so the security headers still reach the file. The integrator accepts or reverts both together.
- **A learning note** (`docs/learn/11-the-calendar-file.md`) is outside the brief's files too, per `CLAUDE.md`'s rule on an idea the operator has not met.

### Open

- **The consent block is 85 words** by a whitespace count against its own "under 80" note; it was not touched, since it is the reviewers' draft. Marco's and the reviewers' call.
- **`docs/participant-texts.md`** still says "Your privacy" in the terms, the policy and the trust page's "your controls"; `copy.md` says "About this app". The integrator's file.
- **`DESIGN.md`** still names "Your privacy" in the top bar and the three links at the foot (Layout); two lines, the next documenter's.
- **The glossary** defines the privacy panel as "one tap away"; it is now a section of the page, one link away at the foot of every screen. A line to propose: "about page: the one page about the app, from the foot of every screen, holding the trust page, the code, the privacy panel and delete-me."
- **Whether to drop the install offer on iPhone** stays Marco's call (his notes of 2 November, the last entry's open point). It stays, and says what it asks.
- **The reminder's phone checks** are owed, on an iPhone and on Android, as "What was seen" says.
- `apps/api/dev.ts` loads the production opening day (16 November), so the local API refuses joins before then; the deploy contexts use `workshop.staging.json`'s day. The browser walk ran the same server from a scratch script with the staging day. One line in `dev.ts`, the API builder's file.
- Review nits applied by the integrator before the merge: the semicolon escape in `apps/web/src/lib/reminder.ts` was a no-op and its test encoded the same mistake, both fixed; the terms and the policy opened by their address are three taps from delete-me, said in ADR 0013; the glossary gains "about page", and `DESIGN.md` and the participant texts say "About this app".

## 2026-11-04, Wednesday, small hours. Deck 0.2 from the cards sheet, and the design handoff folder

### What

- **Deck 0.2.** The 42 cards of the "Shortlist" tab of Marco's cards sheet (a private Google Sheet, draft 1 of the deck, the source of truth for the cards from now on), replacing the 13 placeholders: 12 checkpoints and 30 warm-ups, each with its area from the sheet's taxonomy. Every id, set and text was checked against the deck contract before writing `workshops/rural-manufacturing/deck.json`; nothing had to change. The version goes from 0.1 to 0.2, so events recorded against the placeholders stay readable as such.
- **A card may carry an area.** `cardSchema` in `packages/contracts` gains an optional `area` (1 to 40 characters), the theme the card probes, for the label on the card ("03 of 4 · Everyday life" in the new design). The glossary's card entry says so.
- **The design handoff folder.** Marco's `design/` folder, from the design canvas: `DESIGN.md` is the spec (tokens, layout, components, states, deck logic, motion, accessibility); `artboards/*.dc.html` are prototype sources, read for exact values and copy, never copied into the app. The root `DESIGN.md` of the first visual pass is gone with it; the README row says where the design lives now.

### Why

The cards are Marco's and Mechanism's to write, in a sheet they can both edit; the app takes a copy when Marco says so, in the shape the deck contract asks for. The import is a script run by the integrator, not a build step: the sheet is private, and a copy in the repository is what the deck version is for.

### How to verify

1. `npm run check`: the contracts test "the workshop deck" parses the real deck and checks every card has an area.
2. `python3 -c "import json;d=json.load(open('workshops/rural-manufacturing/deck.json'));print(d['version'],len(d['cards']))"` prints `0.2 42`.
3. Open the sheet's Shortlist tab next to `deck.json`: same ids, same texts, same order.

### Decisions made on the way

- The Shortlist tab is the deck, not the Cards tab: the Cards tab holds every idea with its wording variants (`-v2`, `-v3`), which must not sit in the same deck as their originals.
- Nothing from the sheet's other columns (tone, stakes, priority, risks, status) enters the app; they are working notes for the authors.
- Cards keep the sheet's order in the file; the deck engine shuffles within a set anyway (ADR 0009's seeded shuffle).

### Open

- The sheet's own open questions, for Marco and Mechanism: with 12 checkpoints and 1 per session, a participant doing 4 sessions never meets a checkpoint twice, so no view moving over time is visible; the sheet suggests anchor checkpoints or 2 per session after session 2. That is Wednesday's deck tuning, in `workshop.json`, not in code.
- A hint line per card, which the sheet recommends for a few cards, is not in the contract; the new design carries one nudge for every card ("Please don't name real people.").
- Later imports: Marco says when; the integrator re-runs the same import and bumps the deck version.

## 2026-11-04, Wednesday, small hours, later. Decision: answers stay readable on the device

### What

Marco reversed the storage rule of ADR 0007 after reading the new design's "Your world so far". ADR 0014 records it: the device that wrote an answer keeps a readable copy for the participant; the server still holds sealed envelopes only; revising stays off; delete-me wipes the copies. `CLAUDE.md`'s non-negotiable is reworded to the guarantee that matters: nobody, operator and partner included, can ever attribute an answer to a person. The README's walk-through and the plan's sections 6.2, 10 and 12 carry the revision next to the original decision, so the history reads in order.

### Why

In Marco's words: participants are not worried that someone picks up their unlocked phone. They are worried that we record that a named person answered a card with a joke on a given day and that it surfaces a year later with their name. The app's guarantee is the second thing, and it does not depend on what the participant's own phone keeps.

### How to verify

Read ADR 0014 against ADR 0007; `grep -n "readable" CLAUDE.md README.md docs/architecture-and-risk-plan.md` shows every statement carrying the revision. No code changed: the client change comes with the card screen of the new design, whose brief now says to keep and show the answers.

### Decisions made on the way

- Revising is not reopened. The design has no editing and the exercise's rule, what is written is written, was not what Marco weighed.
- The readable copy stays on its device: a participant continuing on another phone sees the questions answered, not the words. Carrying the words over would mean sending them somewhere, which the architecture does not do.

### Open

- The about page's rows ("sealed body: unreadable here and on the server") and the trust text's "nothing readable stays behind" are the builder's to reword in the card-screen session, with a sentence that says what the phone keeps.

## 2026-11-04, Wednesday, early. The card screen of the new design: the stack, "Your world so far", the laptop page (pull request 41)

### What

- **The design's tokens and base**, in `apps/web/src/app.css`: every colour, size, radius and shadow of `design/DESIGN.md` as a custom property, the ground's dot grid, the top bar, the pills, the text link, the focus ring. Bricolage Grotesque and DM Sans served from this origin (`apps/web/public/fonts/`, four variable woff2 files, the Latin and Latin Extended subsets as Google Fonts serves them, their SIL Open Font License texts beside them, a line in `docs/services.md`), `font-display: swap`, precached by the service worker (`apps/web/pwa.ts`). The client still talks to one origin; the policy is unchanged.
- **The stack on a phone** (`apps/web/src/components/Stack.svelte`): the front card and the two behind it, tinted by card number; the label "NN of M · Area"; the front card one button, opened by a tap, a click or Enter into the answering card (the question as the field's label, the nudge, the counter by code points from 3,000, "Prefer to talk?", Save, ×); the toast under the top bar for saved, synced, set aside and set aside for another day; the swipe with the design's numbers (`apps/web/src/lib/swipe.ts`); Set aside and its hint; the motion of the spec's table, transforms dropped under reduced motion.
- **The readable copies** (ADR 0014): at save, after the sealed event goes to the outbox, the words go to a `copies` table next to it (`apps/web/src/lib/store.ts`, database version 2), which no sync reads. "Your world so far" (`components/World.svelte`) shows one tile per answer with the words where this device wrote them and a quiet line where another did; delete-me wipes the copies with the rest. The about page's sealed-body row and the trust text now say what the phone keeps.
- **The sheet** (`components/WorldSheet.svelte`): from the pill at the foot, a modal dialog over a scrim, focus to × and kept inside, closed by ×, Esc, the scrim or a swipe down, focus back on the pill. The set-aside chips carry the question and no button.
- **The laptop page** (`screens/Card.svelte`, `App.svelte`): from 600 pixels the stack left and the world right as a tile grid with the set-aside row, the progress strip and "n of M answered" in the top bar, the session end inline in place of the stack. Flex-basis columns as the spec says; nothing sticky.
- **Words**: the blocks "Card labels", "Card states" and "Your world" and the nudge in `copy.md`; `docs/screen-map.md`'s Card row rewritten, two rows added; ADR 0015; a root `DESIGN.md` that points the design tooling at `design/DESIGN.md`.

### Why

Marco replaced the first visual pass with the design canvas on 3 November and reversed the storage rule on 4 November (ADR 0014); the card screen is the core loop and the first screen built in the new design. The decisions the design left to the build are in ADR 0015: the screen map's states as a mode, a toast and an exit; a card's number as its place in the session as planned, so the tint stays with the card; the world read from the history with the words from the copies; the sheet as a dialog and the column as a region, switched by one media query since they are different documents.

### How to verify

1. `npm run check`: green, 444 tests. `apps/web/test/card.test.ts` is new: the states, the label and the tint, the counter's thresholds, the swipe's thresholds and click suppression, the sheet's focus and Esc, the laptop structure, and the two tests of ADR 0014: a saved answer's words are in the copies table and nowhere in the outbox rows or the sync body; delete-me empties the copies.
2. `npm run dev:web`, `/rural-manufacturing/join/wave-1` at 390 pixels wide (the browser's device mode). Through the intro and the demo card. The stack with "01 of 4 · Culture and pride" (the seed decides the card). Tap it: the field has focus, the hint is in the card. Type, Save: "Saved on this device", then "Synced" if the API answers; the next card is the front; the pill reads 1. Open "Your world so far": the tile with the words; Esc closes it, focus is back on the pill. Set aside by the button: "Set aside"; swipe the next card past 100 pixels: the same; when the first card comes round, set it aside again: "Set aside for another day", and the session ends after the fourth card.
3. Widen to 820 pixels: one column, the world under the stack, the progress strip in the top bar. Widen to 1280: two columns.
4. "About this app": the sealed-body row says the phone keeps the answer readable. Delete everything: the next open has an empty world.

What was seen: the dev server at 390, 820 and 1280 pixels in the app's browser pane, light scheme (the design has no dark one): the stack, the open card, Save with the toast and the promotion, the sheet with the tile and its focus, the page in two columns and in one. The Impeccable detector over the changed files reports nothing. Not tried: a real phone (the keyboard on iOS does not shrink the viewport, so the open card stays full height there and Safari scrolls the field into view; Chrome on Android shrinks it, `interactive-widget=resizes-content`), the motion in the hand, VoiceOver and TalkBack.

### Decisions made on the way

- The toast says "Synced" only while "Saved on this device" is still up; after that the sync is silent and the about page has the diagnostics. Nothing waits for the sync any more (`SETTLE_MS` is gone).
- M in "NN of M" is the session's planned length, so a deferral never makes the label read "04 of 3".
- The dictation hint sits inside the open card, where the field is, instead of under the stack.
- The second line of the top bar is the organizer from `workshop.json`, "Under Over Through x Mechanism"; the workshop's name stays on the welcome screen.
- `replaySession` plans a session from the sessions numbered before it, not from every other session: the same plan as before for the session being played, and the right one for a past session when its tiles are numbered.
- The subsets: Latin and Latin Extended, four files, 200 kB in all; Vietnamese left out.

### Open

- **Bring back**: the chips carry no button. The engine replays events and has no event for it; `revisited` exists in the contract without a rule. The deck builder's and the integrator's call (ADR 0015).
- The phone checks listed above, on an iPhone and on Android.
- The "x" against the design's "+" in the organizer line: one word in `workshop.json`.
- The welcome, the onboarding, the code screen and the session end are on the new base but not yet in the new design: the next session.
- Review fixes applied by the integrator before the merge: the empty world's style (`.empty`) also dressed the progress strip's untouched segments on the laptop page as dashed boxes; the class is now `world-empty`. The sheet's head takes `touch-action: none` so a touch browser does not claim the swipe down. A local name in `Stack.svelte` no longer shadows the component's `slots`. Confirmed with the reviewer: M in "NN of M" is the planned length of the session, so a deferral never shrinks it.

## 2026-11-04, Wednesday. Rounds instead of sessions: no end screen, no install offer (pull request 44)

### What

- **Rounds** (`apps/web/src/lib/state.svelte.ts`). Where the engine says a session is over, `showCard` now calls `startRound`: a new session row numbered one higher, a fresh seed, `putSession` for the sync, the replay, and the new round's first card as the front. `enterSession` uses the same `startRound` when there is nothing to resume. No screen and no toast between rounds. A reload resumes the current round by the replay that already existed. `roundDone` keeps a round that planned no cards from starting another for ever.
- **The session end and the install offer are gone**: `screens/SessionEnd.svelte`, the `session-end` screen, `endSession`, `install()`, `installOffered`, `installOffer`, the `beforeinstallprompt` listener in `App.svelte`, and `installDue`, `runsInstalled` and `InstallOffer` from `lib/install.ts`, which keeps `manifestHref` and `pointManifest` for `main.ts` and `pwa.ts` (so `pwa.ts` is untouched). The laptop page's left column always holds the stack; the phone's foot keeps the world pill and the about link. Three CSS rules that only the session end used went with it.
- **"Remind me" moved**: one quiet line with the link to `/rural-manufacturing/reminder.ics` at the foot of "Your world so far" (`components/World.svelte`, so the sheet and the laptop column both have it, under the tiles and the chips), and on the about page under "what this is" (`screens/About.svelte`). One block in `copy.md`, "Remind me", with a note naming both places.
- **Words** (`workshops/rural-manufacturing/copy.md`, `lib/copy.ts` together): the blocks "Session end: your code", "Session end: install", "Install steps" and "Session end" (waiting to sync) are gone, as are the titles "session end" and "install" and the button "install"; "Session end: come back" is now "Remind me", reworded since "the next cards wait for you another day" no longer holds. The toast "deferred" reads "Set aside for later". Three other texts that pointed at the session end now point at the page about the app: the demo card ("a session is only a few cards" became "stop whenever you like"), "Enter code" (where to find the 16 digits), and the `CLIENT_STORAGE_UNAVAILABLE` line.
- `docs/screen-map.md`: the Card row ends in the next round; the rows "Session end", "Install offer" and "Remind me" are one row "Remind me" where it now lives; the about row and the `CLIENT_STORAGE_UNAVAILABLE` line follow. ADR 0017.

### Why

Marco tried the card screen on his iPhone on 4 November and decided that a participant goes on as long as they want and stops when they want, and that nobody is asked to add the app to a home screen (`docs/briefs/rethink-2026-11-04.md`, sections 1 and 3). The deck engine already plans what that needs: the next session's queue, deferred cards first, and answered cards coming round again once a set's unanswered ones are done. So the change is the client's only. ADR 0017 has the reasoning and what it costs.

### How to verify

1. `npm run check`: green. The tests that carry the change: in `apps/web/test/state.test.ts`, "a round's end starts the next round at once in the same open, with the deferred card first and sessionNo 2; a reload resumes it", "with every card answered, the next round brings the answered cards round again: the deck has no end" (a two-card deck, three rounds), "a workshop that plans no cards shows an empty stack and starts no round after round", and the first engine test, which now ends in round 2. In `card.test.ts`, "the left column always holds the stack". In `screens.test.ts` and `app.test.ts`, the "Remind me" line at the foot of the world, in the column and in the sheet, with its link, and on the about page in order. In `copy.test.ts`, no block is left for the session end or the install offer.
2. By hand: `npm run dev:web`, `/rural-manufacturing/join/wave-1` at 390 pixels wide. Through the intro and the demo card. Answer three cards and set the fourth aside twice (it comes round at the end of the round): the toast says "Set aside for later", and the next card is at once "01 of 4" with that same card's question; no "Thank you", no code, no install steps. Open "Your world so far": the three tiles, then the line "Come back whenever you like..." with "Remind me" at the foot; tap it and the calendar offers the event. Reload: the same card. Close the tab and open the link again: the same card.
3. Widen to 1280 pixels: the left column holds the stack after any number of cards; the right column ends with the "Remind me" line. "About this app": the line is under the two sentences at the top.

### Decisions made on the way

- **No "That is every card" screen.** The brief proposed one for when every card is answered, but the engine brings answered cards round again once a set has run out, so that moment never comes. A screen for it would need the engine's rule changed, which the brief keeps.
- **`lib/install.ts` keeps its name** and its two manifest functions, so `pwa.ts` and `main.ts` stay as they are; its header now says the offer is gone and why the manifest stays.
- **The guard for an empty plan** (`roundDone`): a round is done only if it planned cards. Without it a `workshop.json` with no cards per session would start sessions in a loop.
- **The demo card, "Enter code" and the storage warning were reworded** although the brief named only the toast: each told the participant about a session or about the end of one, and those words were now untrue. The code itself stays on the about page, as the brief says.
- **The world's chips** stay "set aside in this round": a card deferred at the end of a round is first in the next one, so it is the front card, not a chip.

### Proposed for the glossary (the integrator's)

- **session**: replace "one sitting with the cards" by "one round of the cards, as the deck engine plans it: W warm-ups, then C checkpoints. When one is over the next starts at once (ADR 0017), so one sitting can hold several; the participant is shown no word for it." And add **round**, the word code and docs use for a session as it follows the last one without a pause.
- **about page**: "holding the trust page, the code, the privacy panel, delete-me and the 'Remind me' line".

### Open

- The label "NN of M" on the card and "n of M answered" on the laptop's strip still count within a round, so "04 of 4" is followed by "01 of 4", and the world's "n to go" counts the round's cards. Keep the rhythm, or show the card's number alone: Marco's call with the design (ADR 0017, Open).
- Outside this builder's files, still describing the session end or the install offer: `docs/runbook.md` (`CLIENT_STORAGE_UNAVAILABLE`, "shows the code at the end"), `docs/architecture-and-risk-plan.md` (section 8.1), `docs/learn/11-the-calendar-file.md` ("Remind me" at the session end), and `docs/adr/README.md`, whose index stops at 0014.
- The second phase, identity by the link (ADR 0018), after the newsletter tool's test send.
- Not tried on a real phone: the rounds in the hand, and the calendar sheet from the new place of "Remind me" on an iPhone.

## 2026-11-04, Wednesday. Identity by the link: no code typed or shown (pull request 45)

### What

- **The link's value** (`apps/web/src/lib/identity.ts`, new). `valueFromHash` reads `#p=<value>` from the fragment only: letters, digits, `-` and `_`, 4 to 80 of them; anything else is no value. `codeFromValue` makes the 16-digit code: SHA-256 of the value's UTF-8 bytes (`crypto.subtle.digest`), the digest read as one big decimal number, its last sixteen digits. `test/identity.test.ts` pins the rule with one vector: `test-link-value-0001` makes `1871948336772442`.
- **Open** (`lib/state.svelte.ts`, `open`). Any fragment is taken out of the address first (`history.replaceState`), so a share or a copy of the address does not carry the value on. With a value whose code the device does not hold, the code is kept under `linkCode` in the store (never the value) and `GET /me` is asked with it. Known: the code becomes the device's, the sync on open runs with that answer, and the device lands on the cards, no intro. `AUTH_CODE_UNKNOWN`, or no answer: the welcome, with "This link is yours" in the place of "New here"'s line, and the intro.
- **Join** (`join`). With a link's code the join carries that code. `JOIN_CODE_TAKEN` then means "this is me": the code is kept, the sync on open runs, the device lands. For a code the device makes (no value in the link), the one silent retry with a fresh code stays. A queued join answered `JOIN_CODE_TAKEN` is done too (`lib/sync.ts`, `sendPendingJoin`): the server knows the code.
- **The link wins** over a different stored code (`adopt`): the old code's outbox goes out with the old code, as far as the network allows, then the device's rows are wiped and the new code stored; the arrival is kept.
- **Gone**: `screens/EnterCode.svelte`, `lib/code-input.ts` and its test, `continueWithCode`, `copyCode`, `tooShort`, the `enter-code` screen, the `continue` page (an old `/continue` lands where the device lands), the "I have a code" line on the welcome, and the "Your code" section of the about page.
- **Words** (`workshops/rural-manufacturing/copy.md` and `lib/copy.ts` together, every block `[placeholder]`): new "Welcome: your link"; "Welcome: code not accepted" is now "Welcome: link not accepted"; a sentence each in "About: what this is", "Trust page: what we never collect" and "About: delete" ("Opening your link again starts you over from nothing."). Removed: "Welcome: I have a code", "Enter code", "Enter code: too short", the title "enter code", the buttons "i have a code", "continue", "copy", "copied", and the "Privacy panel" keys "code", "code note", "no code yet". Reworded because they told the participant to type or find a code: `AUTH_CODE_UNKNOWN`, `AUTH_CODE_MISSING`, `CLIENT_STORAGE_UNAVAILABLE`.
- `docs/screen-map.md`: the Entry table (the link with a value, the link without, `/continue` gone), the about page without "Your code", the privacy panel without a code line, the failure lines. `docs/adr/0018-identity-by-the-link.md`, proposed, verbatim from the integrator's draft.

### Why

On 4 November, typing the code on an iPhone offered Marco's credit card number as autofill, and the code was the one thing participants had to understand and keep. He decided that the newsletter's link itself carries who you are, after the `#`, which no server sees (`docs/briefs/rethink-2026-11-04.md`, section "2 and 4"; ADR 0018). The server sees what it saw before: a keyed hash of a code, a wave, days. No contract or API change.

### How to verify

1. `npm run check`: green. The tests that carry the change: `apps/web/test/identity.test.ts` (the vector, the fragment parsing); in `state.test.ts`, "identity by the link (ADR 0018)": the fragment leaves the address and the join carries the derived code; no request path, body or header carries the value and the store keeps only the code; a second open with the same value on a fresh device continues through `JOIN_CODE_TAKEN`; a known participant's link opens straight to the cards; the link wins over a different stored code; a deleted participant's link starts over; a link without a value makes a device code; a malformed value is ignored. In `sync.test.ts`, the queued join answered `JOIN_CODE_TAKEN`. In `screens.test.ts` and `app.test.ts`, the welcome without "I have a code", the about page without a code, `/continue` landing home.
2. By hand on a phone, against a preview or staging (the value is made up; any 4 to 80 letters, digits, `-` or `_`): open `/rural-manufacturing/join/wave-1#p=marco-test-0001`. The address bar shows `/rural-manufacturing/join/wave-1`, without the `#` part. The welcome says "This link is yours...". Go through the intro, answer one card.
3. Open the same address, with the `#p=` part, on a second device or in a private window: it lands on the cards, no welcome, no intro, and "Your world so far" shows the answer as written elsewhere.
4. Open `/rural-manufacturing/join/wave-1` without the `#` part in a fresh private window: the welcome says "New here..." with no "This link is yours", and the intro leads to a new participant, as before.
5. "About this app": no code anywhere, no "Copy". Delete everything, then open the `#p=` link again: the welcome and the intro, a new participant.
6. In the browser's network tab during steps 2 to 5: no request path or body contains `marco-test-0001`; the `Authorization` header carries a 16-digit code.

### Decisions made on the way

- **The code waits under `linkCode` until the server knows it**, not under `code`: a reload during the intro has lost the value from the address, and a stored `code` the server does not know would be read as a deleted participant and forgotten.
- **Without an answer from `GET /me`** (offline, a server error), a link's code is treated as new: welcome and intro, and the join, queued if need be, settles it. A queued join answered `JOIN_CODE_TAKEN` is therefore taken as done, for any code.
- **The link wins with a wipe.** When a different code is stored, its outbox is sent first, then the device's rows go, so one person's readable answers (ADR 0014) never show under another's link and nothing of theirs is synced under the new code. What the old code could not send (offline at that moment) is lost from this device.
- **A deleted participant's link** makes the same code, which the server no longer knows: the welcome shows "This link is yours", not the "link not accepted" line.
- **Any fragment is removed** from the address on open, not only a valid `p=`: the app uses none, and a malformed value is as personal as a good one.

### Open

- The partner's test send: whether the newsletter tool can put a value per recipient and spares in a link, and whether its click tracking keeps the part after `#`. ADR 0018 stays proposed until then.
- The wording: every new or changed block is a placeholder for Marco tomorrow; the terms, the privacy policy and the consent still speak of the 16-digit code and go through `docs/participant-texts.md` and the legal review.
- Outside this builder's files: `docs/glossary.md` ("code", "about page" and "privacy panel" still mention the code shown), `docs/adr/README.md` (index), `docs/runbook.md` (`AUTH_CODE_UNKNOWN`'s participant-facing advice).

## 2026-11-04, Wednesday. Marco's morning pass: one page before the cards, no numbers, no toasts (pull request 46)

### What

Fixes 1 to 18 of Marco's pass over every screen of the preview, in his numbering. Every fix applies to the phone and the laptop alike.

1. **"About this app" at the foot** is a 44-pixel box with 28 pixels each side, the pointer over the whole box (`.foot .about`).
2. and 4. **One page before the cards** (`screens/Welcome.svelte`, ADR 0019). The welcome takes the design's Welcome artboard: the fanned tinted cards (decoration, `aria-hidden`), the title, the purpose line, one paragraph, one full-width 54-pixel button, the foot link. The paragraph is the new block "Welcome": the old "Welcome: new here", "Intro 1", "Intro 2" and "Intro 3, consent" in a few sentences, the consent facts word for word, "Please don't name real people" said once, and a note in `copy.md` for the legal reviewers. The button reads "I understand" and does what it did on the consent screen: the link's code or a fresh one, the join, the first card; its errors and "trying again" show under the paragraph. "This link is yours", "open the link you were sent" and "the link this phone remembered is not in use any more" stay as the lines under the paragraph. Gone: `screens/Intro.svelte`, the screens `intro-1`, `intro-2`, `consent`, Back and Next, "New here".
3. **The title and the purpose are copy blocks**, "Welcome: title" ("The future of local production in America") and "Welcome: purpose", read by the welcome. `workshop.json`'s `name` carries the same words, and a test keeps the two equal.
4. and 6. **No demo screen.** On the first open the onboarding card is the front of the real stack (`components/Stack.svelte`, `app.demoFront`): lilac, "Try a card" in the small uppercase label, the "Demo card" words at 32 pixels, "Got it" as an ink pill at its foot, the first real cards behind it in their tints. "Got it", a swipe or Set aside sends it away and the first card comes forward one slot, recorded `shown` only then. `demoSeen` stays the one-time rule. Gone: the `demo` screen, `screens/DemoCard.svelte`, "Titles: demo card".
5. **The front card's affordance** is a pen (18 pixels, stroke 1.75) and "Write an answer" on every device. Gone: "Tap to answer", "Click to answer", `finePointer()`.
6. and 9. **No numbers anywhere.** A card's label and a tile's label are the area alone, and nothing for a card without one; the tint still follows the card's number in the round, never shown. The laptop's top bar shows the answers so far like a streak: a small card glyph, the figure at 24 pixels, "answered" small (new "Your world: answered so far", `[n] answered`), the same number as the phone's pill. The world's summary reads "1 answered · 1 set aside". Gone: the progress strip, `progress`, `queueLength`, `answeredCount`, the world's `left`, and the keys "position", "position with area", "tile label", "tile label without area", "progress".
7. **The nudge leaves the open card.** The row under the field holds the counter alone, right-aligned, from 3,000; `aria-describedby` names the counter only. Gone: the "Card nudge" block.
8. **"Prefer to talk?"** is the design's text link again: no box, a 1.5-pixel line under it, the mic level with the text, a 44-pixel hit area from a transparent `::before`.
9. **Every toast goes**: "Saved on this device", "Synced", the offline and problem wordings, "Set aside", "Set aside for later". Gone with them: the toast slot, `app.toast`, `flash`, `TOAST_MS`; "Card states" keeps only `saving`, the Save button's label.
10. **On the laptop the empty notice is one cell of the grid**, the width, padding and radius of a tile, with a dashed line, so the column does not jump when the first tile lands.
11. **A card set aside is a tile** like an answered one, white with the 1.5-pixel line instead of a tint, the area and the question, no answer; in the sheet and in the column alike, after the answered tiles, under "Set aside". `world.chips` is now `world.aside`. Gone: the chips, their scrolling row and their styles. The sheet's body now scrolls as one under its head.
12. **The delete button** reads "Delete everything and start over".
13. **The foot of the about page** has 40 pixels above it, a 1-pixel line, and the terms and the policy as quiet 14-pixel links 24 pixels apart. Every `button.link` is `inline-flex`, 44 pixels tall, with the hit area on its own text and no negative margins.
14. **Back at the top** of the about, terms and policy pages, above the title: a ghost pill with a left arrow (`components/TopBack.svelte`), doing what the Back at the bottom does.
15. **The about page, simplified.** Visible: Back, the lead, the "Remind me" line, a few plain sentences (new "About: in short"), one closed fold "The technical details" (new "Titles: technical details"), the delete section, Back, the foot. In the fold: the six trust paragraphs, the facts rows and the diagnostics. The microphone row has a note beside its value (new "Privacy panel: permissions note"). `/trust` and `/panel` open the page with the fold open, scrolled to their section.

Every new or changed string is a `[placeholder]` block or entry in `copy.md`, with `COPY_TEXT` and `COPY_LISTS` in step and the removed keys gone from both. `docs/screen-map.md`: the Entry, First session, Core loop, Always reachable and Offline tables. `docs/adr/0019-one-page-before-the-cards.md`, proposed.

### Why

Marco went through every screen of the preview on his phone and on a laptop and dictated these fixes. Five taps stood between the link and a first question, the same facts were spread over three screens, and numbers like "04 of 4" then "01 of 4" counted rounds nobody sees since ADR 0017. The toasts said things the card leaving already said. The about page led with paragraphs a participant does not need to read to trust it, and its foot links were hard to hit.

### How to verify

1. `npm run check`: green. The tests that carry the change: in `screens.test.ts`, the one-page welcome (title and purpose from `copy.md`, the paragraph, one wide "I understand", the fan as decoration), its errors and "trying again"; the area label and the pen; the counter alone under the field; the onboarding card as the front with the first card behind it; the about page's order, the closed fold and its opening at `/trust` and `/panel`, the microphone note, the delete words, the foot; Back at the top of the about, terms and policy pages. In `app.test.ts`, "I understand" joins with no intro screens; the onboarding card, then the first card with no toast; no toast or status line after a save, offline or a set aside; the top Back. In `card.test.ts`, the label and the pen on a phone and with a mouse, "Got it" and a swipe on the onboarding card, the set-aside tile, the empty cell in the grid and the count in the top bar. In `state.test.ts`, the onboarding card records nothing until it goes, and Set aside sends it away. In `copy.test.ts`, the removed blocks and keys are gone, and the welcome's title equals `workshop.json`'s name.
2. At 390 pixels wide, on the pull request's deploy preview, in a fresh private window: open `/rural-manufacturing/join/wave-1`. The welcome: the fanned cards, "The future of local production in America", the purpose line, one paragraph with the consent and "Please don't name real people", a full-width "I understand", "About this app" at the foot.
3. "I understand": the card screen, with a lilac card in front labelled "TRY A CARD", "Got it" at its foot, a yellow and a green card behind it. "Got it": the yellow card comes forward. No toast.
4. The front card's label is its area alone ("CULTURE AND PRIDE"), with a pen and "Write an answer" at its foot. Open it: no nudge under the field, the row under it empty until 3,000 characters; "Prefer to talk?" is an underlined text link with a mic, not a box. Write a line, Save: the card leaves, the next comes, nothing is said. Set aside the next one: the same.
5. The pill "Your world so far": "1 answered · 1 set aside"; the answer as a yellow tile with its area as the label; under "Set aside", a white tile with a line, its area and its question; "Remind me" at the end. Scroll the sheet's body; swipe down on its head to close it.
6. "About this app": a "Back" pill above the title; the two sentences, "Remind me", a few plain sentences, "The technical details" closed; "Delete everything and start over"; Back; a line, then "Terms" and "Privacy policy" as quiet links. Open the fold: the microphone row says the page cannot use them and that dictation is the keyboard's own. Open `/rural-manufacturing/panel`: the fold is open, at "Right now, from this phone". Open the terms: a Back pill above the title.
7. At 1280 pixels wide, in another fresh private window, through the welcome and "Got it": the top bar's right shows a card glyph, "0" large and "answered" small, no strip; the right column shows the empty notice as one cell the size of a tile. Answer one card: the figure is 1 and the tile takes the cell's place without the column moving. Set one aside: a white tile under "Set aside".

### Decisions made on the way

- **"Try a card" moved to "Card labels: demo label"**: the brief removes "Titles: demo card", and the words still needed a home.
- **No "area label" key.** The notes proposed one holding only `[area]`; the label is the deck's area itself, so there is nothing to word.
- **The onboarding card's tint is lilac**, `tintOf(0)`, the tint before the first card's sun, so it never matches the card right behind it.
- **The first card is recorded `shown` only when the onboarding card goes**: it is not shown while it is covered, and `untouched` stays true for the dictation hint.
- **Set aside sends the onboarding card away**, as a swipe does, so the row under the stack stays where it is; nothing is recorded.
- **The "Demo card" words were shortened** to fit 32 pixels in the card on a small phone: "Open a card to answer. Swipe it away to set it aside." (placeholder, under 15 words).
- **The set-aside list is read from the round's `dismissed` and `deferred` sets**, minus the answered cards, in the order they were set aside, never from the queue: the integrator's request, since fix 19 takes a card set aside out of its round's queue. The tests touched here no longer assume a card set aside comes round at the end of its round.
- **The set-aside tiles come after the answered ones in the sheet too** (the chips came first there): a tile is taller than a chip, and the answers are what the sheet is for. The sheet's body scrolls as one; a swipe down closes the sheet from its head only.
- **The terms and the policy got Back at the top but no foot links**: they had none, and the brief's foot is the about page's.
- **The consent sentences moved unchanged**, including "we cannot find out", which predates ADR 0018; the note in `copy.md` hands it to the reviewers.
- **`app.test.ts`'s `open` waits for the state to leave "loading"**, not for a heading: the phone's card screen has none now that the onboarding card is part of the stack.
- **Dated by the machine's clock**, 4 November; Marco's notes are dated 5 November.

### Open

- Fix 19, the deck rules, is the deck session's, after this one.
- The words are Marco's to adjust: every new or changed block is a placeholder ("Welcome", "Welcome: title", "Welcome: purpose", "Demo card", "About: in short", the "permissions note", "answered so far", "write an answer", "demo label", "technical details", the delete button). `docs/participant-texts.md` should carry the "Welcome" block for the legal review, next to the consent draft it replaces.
- Outside this builder's files: `design/DESIGN.md` still describes the toasts, the progress strip, "NN of 12" labels and the chips; `docs/adr/README.md`'s index.
- Not tried on a real phone.
- Taken by the integrator before the merge: the glossary's session sentence and the word round, the "Remind me" line in the about page entry, the decision records index up to 0017 (0016 not used), the runbook's `CLIENT_STORAGE_UNAVAILABLE` entry, the plan's section 8.1 and the calendar note, which all pointed at the session end; a stale comment in `reminder.ts`; the bound on rounds per open said in `showCard`'s comment. The reviewer's test gap (a round of warm-ups only) is left open: the deck contract requires a card of each set, so the case cannot arise from a valid deck.

## 2026-11-04, Wednesday. The deck rules of 5 November (pull request 47)

### What

- **The deck engine** (`packages/deck/src/index.ts`) follows Marco's five rules (ADR 0020). A round is still W warm-ups then C checkpoints from the seed, with no "deferred first". A card set aside once leaves the round at once (`dismissed`) and comes back in a later round, right after a fresh card and never after the same fresh card as another card coming back: never first, never next to another set-aside card. A card set aside a second time leaves the deck for good (`deferred`). An answered card never comes round again: the fallback that brought answered cards back is gone. When every card is answered or out for good, the new `isDeckDone(deck, answeredIds, deferredIds)` is true and `planSession` plans an empty queue.
- **The engine's shapes.** `SessionPlanInput` has a new field `dismissedIds` (set aside once in an earlier round, not answered or out since); `deferredIds` now means the cards out for good. `SessionPlan` gains `setAsideBefore`, the cards of the queue that came back, and `applyDismiss(plan, cardId)` reads the event from it, so it lost its third argument. `isSessionOver` is unchanged.
- **The replay** (`apps/web/src/lib/session.ts`): `planAsStarted` feeds the engine from every earlier round (`eventsBefore`), with `deferredBefore` (all earlier `deferred` cards, no longer the previous round's only) and the new `dismissedBefore`. `LiveSession` gains `deckDone`, worked out in `replaySession` with this round's events included; nothing else in it changes. `withDismissal` calls the new `applyDismiss`; `position` counts the answered cards of the queue, since a set-aside card now leaves it.
- **The thank-you card's words**: a block "Thank you card" in `workshops/rural-manufacturing/copy.md` (placeholder, two sentences) and its key in `COPY_TEXT` (`apps/web/src/lib/copy.ts`). The card itself is drawn by the screens' session.
- **Docs**: ADR 0020; a new section of `docs/learn/09-seeded-shuffle.md`, "How a card set aside finds its place".
- **Outside this builder's files, by the integrator's leave**: one line in `apps/web/src/lib/state.svelte.ts`, where the world's set-aside chips now come from the live session's `dismissed` and `deferred` sets, since a card set aside no longer stays in the queue; and eight client tests that stated the old rule, in `state.test.ts`, `app.test.ts` and `card.test.ts`, each changed as little as states the new one (listed in the pull request).

### Why

Marco's morning pass of 5 November (fix 19): the old rule shoved set-aside cards back in the same order, at the end of the round and then first in the next, which read as passive-aggressive; answered cards came round again, so the deck never ended. ADR 0020 has the rules, the reasoning and the alternatives.

### How to verify

1. `npm test -- packages/deck`: green. Three queues a reader can follow in the test names, all with the six cards of the worked example (four warm-ups, two checkpoints), counts 3 and 1:
   - "six cards, counts 3 and 1, seed "example"; then "cool" set aside once comes back second in round 2": round 1 is `cool, on-tv, embarrassing, immigrants`; set "cool" aside and answer the rest; round 2 (seed `next`) is `tuesday-night, cool, rich-poor`.
   - ""cool" set aside in round 1, back in round 2, set aside again: out of the deck for good": with `tuesday-night` answered and `rich-poor` left for later, round 3 (seed `third`) is `rich-poor` alone, and the deck is done once it is answered.
   - "with one fresh warm-up left and two coming back, they stand on either side of it": the choice made when fresh cards run short.
     The rules over many seeds: "it comes back in the next round when there is room, never first", "two cards coming back are never next to each other while there are enough fresh cards", "an answered card never comes round again, whatever the seed", "a card set aside twice never comes round again, whatever the seed", "with every card answered or out for good, the deck is done and the queue is empty", and two runs to the end of a deck with a coin per card.
2. `npx vitest run apps/web/test/session.test.ts`: the replay across two sessions, "deckDone turns true at the end", and "the queue of a resumed session is the same as before the reload".
3. By hand, from the repository root, round 2 of the worked example:

   ```
   node -e "import('./packages/deck/src/index.ts').then(m => console.log(m.planSession({deck:{version:'0.1',cards:[['tuesday-night','warmup'],['on-tv','warmup'],['embarrassing','warmup'],['cool','warmup'],['immigrants','checkpoint'],['rich-poor','checkpoint']].map(([id,set])=>({id,set,text:'?'}))},warmupsPerSession:3,checkpointsPerSession:1,seed:'next',answeredIds:['on-tv','embarrassing','immigrants'],deferredIds:[],dismissedIds:['cool']})))"
   ```

   It prints `queue: [ 'tuesday-night', 'cool', 'rich-poor' ]` and `setAsideBefore: [ 'cool' ]`.

4. In the app, `npm run dev:web`, `/rural-manufacturing/join/wave-1`: set the first card aside. It does not come back in this round; it comes back in the next, as the second or third card, and the toast for setting it aside again says "Set aside for later".

### Decisions made on the way

- **Apart wins over "never first" when fresh cards run short.** With one fresh warm-up and two coming back, the warm-ups read set-aside, fresh, set-aside. The other way would put two set-aside cards side by side. With no fresh card left in a set they stand side by side; nothing can go between them.
- **As many come back as a round has room for.** With 3 and 1 that is one warm-up (second or third) and one checkpoint (last). When a checkpoint is waiting, the warm-up takes the second place, so both fit; the seed picks which of several waiting cards come first.
- **"Never in the same order as before"** is met by the order of return coming from the seed, and by a returning card never standing beside the cards it stood beside before. Its place within the round (second or third) is not compared with its old one: no event records it, and a checkpoint has one place only. Left to Marco (ADR 0020, Open).
- **The plan carries `setAsideBefore`** so the client needs no new field in `LiveSession` to name the second set-aside; `applyDismiss` drops its third argument.
- **`deckDone` comes from the replay.** The client replays each round as it starts, so after the last card it starts one more round, which plans nothing and carries `deckDone`. That round is a session row with no events.

### Proposed for the glossary (the integrator's)

- **queue**: "the ordered card ids of one session, as the deck engine plans them: warm-ups then checkpoints, drawn from the seed, with the cards set aside once in an earlier round placed among fresh ones (ADR 0020). A card set aside leaves it."

### Open

- The thank-you card's rendering, and whether the client starts the empty last round or reads `isDeckDone` before it, are the screens' session's.
- The deck tuning in `workshop.json` (3 and 1) is Marco's. Whether a warm-up coming back should also avoid its old place in the round is his call (ADR 0020, Open).
- The architecture plan's section 8 still describes the old rule; the decision records index in `docs/adr/README.md` needs 0020. Both the integrator's.
- Review fixes applied by the integrator before the merge: the link's code is derived from the last sixteen digits of the digest, not the first (a 256-bit number's first digit is "1" far more often than any other); `adopt` no longer wipes the device while the old participant's outbox cannot go out, and returns whether the switch happened, so the old participant stays for that open and the link's code waits under `linkCode` (a test covers the offline case); a bare `#` is removed from the address too; the queued join's acceptance of `JOIN_CODE_TAKEN` for a device-made code is said to be on purpose; the trust text's "Your controls" speaks of the link, not the code; ADR 0018 is accepted with its two open items and names the `linkCode` setting.
- Review fixes applied by the integrator before the merge: with every toast gone nothing told a screen reader that a card was saved or set aside; a line drawn nowhere (`aria-live`) now says it from the "Announcements" block, with a test. The screen map's "Remind me" row no longer speaks of chips, the dead `--shadow-toast` token is gone, and the set-aside list's comment says its order. Left to Marco: the welcome's title says "local production in America" while the consent sentences, under legal review, say "local manufacturing in rural America".

## 2026-11-04, Wednesday afternoon, later. "Local production in America" everywhere

### What

Marco's wording for the workshop, "the future of local production in America", replaces "local manufacturing in rural America" (and "rural US communities") in every text a participant sees: the welcome's purpose line and paragraph, the terms, the consent and policy drafts in `docs/participant-texts.md`, `workshop.json`'s purpose, and the README's one line. The welcome's title already said it (pull request 46).

### Why

The title and the consent sentences no longer matched after the morning pass; Marco chose the title's words on 4 November.

### How to verify

`grep -rn "manufacturing in rural" workshops docs/participant-texts.md README.md` finds nothing. `npm run check`.

## 2026-11-04, Wednesday afternoon. The words that went stale with the link and the morning pass

### What

The integrator's sweep after pull requests 45 and 46: the glossary's code entry says where the code comes from now and gains **link value**; the about page and privacy panel entries match the one fold of ADR 0019; the decision records index runs to 0020; the runbook's `AUTH_CODE_UNKNOWN` entry no longer speaks of typing a code; the participant texts (consent, privacy policy, trust page drafts for the legal review) speak of the link instead of the code and state the shared-attribution limit of ADR 0018 in one sentence.

### Why

The glossary is law and the participant texts go to Mechanism's legal team this week; both must describe the app as it is.

### How to verify

`grep -n "16-digit code\|I have a code" docs/participant-texts.md docs/runbook.md docs/glossary.md` finds nothing but history. The index in `docs/adr/README.md` ends at 0020.

### Open

- The welcome's title says "local production in America" while the consent sentences say "local manufacturing in rural America": Marco's call, with the legal review.

## 2026-11-05, Thursday. The copy file, screen by screen

### What

`workshops/rural-manufacturing/copy.md` is now organised by screen, in the order a participant meets them: Welcome, Try a card, The card, Your world so far, About this app, The technical details, Delete everything, Terms, Privacy policy, Closed and not yet open, An address that is not a workshop, Error lines, and Everywhere for the words several screens share. Before, it was grouped by kind (one block of all titles, one of all buttons, the errors at the end). Not one word a participant sees changed. The guide at the top is rewritten for Marco in plain words.

Two rules in `parseCopy` (`apps/web/src/lib/copy.ts`) make that possible:

- A line starting with `# ` (one hash) is a screen heading for the person editing. It ends the current block and starts none; the lines after it, up to the next `## ` heading, are ignored like the preamble. Before, such a line would have been read as text of the block above it.
- Blocks with the same `## ` heading are one block. Their list entries merge, their texts join as paragraphs in file order, the note is the first one given, and the block is a placeholder if any part says so. Before, the first one won silently.

### Why

Marco edits this one file and wants to read it as the app is walked through, not hunt for a button in a list of every button. The app still looks blocks up by name, so the merge keeps "Titles" and "Buttons" whole for the client while the file splits them over the screens.

### How to verify by hand

1. `npm run check` is green; the copy test reads the real file and checks every heading, key and error line.
2. The proof that nothing was lost: a throwaway script parsed the old file (`git show main:workshops/rural-manufacturing/copy.md`) and the new one with the new `parseCopy`, and compared block by block: same set of headings, same note, same items with the same values, same text, same placeholder flag. Result: `blocks: old 59, new 59; differences: 0`. It also compared every `<!-- -->` note: 29 before, 29 after; the only two that differ are the "Titles" note (now says each title sits under its screen) and the guide's own line about notes.
3. Open the file: every `# ` heading is a screen; `grep -c '^# ' workshops/rural-manufacturing/copy.md` counts them (14, with the file's own title line).
4. Break it on purpose: give a key twice (say a second `- save:` under any `## Buttons`), and `npm test` fails with `Buttons: save (given twice)`.

### Decisions made on the way

- **A key given twice is a test failure, not a silent winner.** The last value is kept, the key is named in `duplicateKeys`, and `missingHeadings` reports it, so the copy test fails and names it.
- **Each part of a split block keeps its own heading line and its own `[placeholder]` line.** The note in brackets after the heading is repeated on each part, so every screen shows what it is; the editor note (`<!-- -->`) sits once. Marco deletes the marker part by part as each is final; the block stays a placeholder until the last is gone.
- **Words used on more than one screen are under "Everywhere".** That includes "Back", "About this app" (the foot of every screen), "Got it" (the demo card and the dictation hint), "Set aside" and "or swipe the card away" (the demo card and the real card share one row), "Remind me" with its line and the calendar "Reminder", and the loading and app name labels.
- **"Delete everything" is a heading of its own**, though it is the last part of the About page: the page runs the fold ("The technical details") and then the delete, and the file keeps that order.
- **No new error code, no new dependency, no decision record:** the change moves words and widens a parser for the person editing; nothing the participant sees or the server stores changes.

### Open

- The block "Thank you card" is in `COPY_TEXT` but no component reads it today (nothing in `apps/web/src` calls it). It sits under "The card", where its note says it appears. The screens' session should confirm whether the thank-you card is rendered.

## 2026-11-06, Friday morning. Marco's first pass on the words

### What

Marco edited `workshops/rural-manufacturing/copy.md` by hand for the first time, screen by screen: the welcome in four paragraphs, with the consent facts in his words; "detail by detail"; Mechanism named first; the trust page's three claims as "you can verify"; the thank-you card; eleven blocks out of draft. Three things followed from the integrator:

- The welcome's tests expected one paragraph and found four; they now check each paragraph, as the screen renders them.
- He emptied the privacy panel's quiet caveat line ("these numbers come from the same app that makes the claims"), which the parser reads as a missing block. The line is gone from the about page, the key list and the file; the screen map follows.
- "revist" is "revisit" on the thank-you card.

The paragraphs that also go to Mechanism's legal review (`docs/participant-texts.md`: the consent, the terms' first sentence, the trust page's sections 3, 4 and 6) now carry his words.

### Why

The words are Marco's and the partner's; the app follows them. Where a block disappears, the code that read it goes with it rather than a placeholder standing in.

### How to verify

`npm run check`; on staging, the welcome shows four paragraphs and "I understand"; the about page's fold ends with the diagnostics and no quiet line under them.

### Open

- One error line now reads "Auth code missing. Open the link from your email again." (`AUTH_CODE_MISSING`); "auth code" is a word participants have not met. Marco's call.
- The consent facts in the welcome are his wording now, not the legal draft's; the legal review reads the welcome paragraph.

## 2026-11-06, Friday, late morning. The thank-you card at the end of the deck

### What

When every card is answered or out (`LiveSession.deckDone`, ADR 0020), the stack shows one last card: the words of the "Thank you card" block in the first tint, nothing to tap, no Set aside row under it. Before, the stack was simply empty. `apps/web/src/components/Stack.svelte`, one style shared with the onboarding card, two tests, the screen map's row.

### Why

Marco is sending the preview to Mechanism; a reviewer who goes through all 42 cards should meet an ending, not a blank. The words are Marco's.

### How to verify

`npm run check`. In the app with a two-card deck, or on staging by answering every card: the thank-you card stands where the stack was; "Your world so far" still opens.

### Open

- The thank-you session started from the card-screen session on 4 November never ran; this closes its task.

## 2026-11-06, Friday afternoon. Deck 0.3 from the cards sheet, draft 2

### What

The 54 cards marked "shortlist" in Marco's new sheet ("World Builder cards, rural manufacturing, draft 2", one tab, built by the integrator from his two tabs on 6 November) replace deck 0.2's 42: 12 checkpoints and 42 warm-ups. Three cards are reworded ("What happens on typical Tuesday night?", "What does the street smell like?", "jobs went to machines"); twelve are new, added by Marco by hand, without an area yet (What worked?, What failed?, the busiest office at City Hall, two laws just passed, what people are preparing for, the newspaper headline, the latest gossip, what people are hiding, what is a crime, what people do with robots, and with their computers and AIs). Nothing was dropped. The contracts test that every card carries an area now asks that some do.

### Why

Marco's word on 6 November. The deck version goes to 0.3 so events recorded under 0.2 keep their meaning.

### How to verify

`npm run check`; `python3 -c "import json;d=json.load(open('workshops/rural-manufacturing/deck.json'));print(d['version'],len(d['cards']))"` prints `0.3 54`; the sheet's rows with shortlist = yes next to the file.

### Open

- Three of the new questions read as notes ("What people are preparing for?", "What people do with robots?", "What people do with their computers and AIs?"); Marco's to reword in the sheet, then re-import.
- The twelve new cards have no area, so their label on the card is blank; the sheet's area column fills it on the next import.

## 2026-11-06, Friday, late afternoon. Deck 0.4: the twelve new cards get their areas

### What

Marco filled the area, stakes and priority of the twelve cards he had added by hand; the same 54 shortlisted rows as 0.3, re-imported as deck 0.4. No text changed. The three questions that read as notes stand as he wrote them.

### How to verify

`npm run check`; `python3 -c "import json;d=json.load(open('workshops/rural-manufacturing/deck.json'));print(d['version'],len(d['cards']),sum('area' not in c for c in d['cards']))"` prints `0.4 54 0`.

## 2026-11-11, Wednesday. The security pass before launch

### What

The design plan's week 3 opens with a security pass: ten checks over the API, the database layer, the client's addresses and the headers, each fixed where it failed, with a test for each fix. Five fixes, seven tests for checks that passed without one, eight runbook entries brought up to date. No new error code, no new dependency.

1. **The database password could reach a log.** Neon's driver does not check a connection string when it is given one; it checks on the first query, and when the string does not parse as a URL its error quotes the whole string, password included. That error became the `cause:` of the `SERVER_ERROR` line on every workshop route, and the migrate step would have printed it in the build log. A password with a character that needs percent-encoding, or a stray character pasted with the string, is enough. Now `connectNeon` and `migrateNeonDatabase` do the same parse first and refuse with a message that names the variable and never the value (`packages/db/src/neon.ts`), so the function answers `SERVER_NOT_CONFIGURED` and logs that message; `tools/ops/migrate.ts` refuses such a string with its usual two lines. As a second line of defence, the server-error line cuts any `postgres://...` it meets, with the rest of its line, to `postgres://(not shown)` (`apps/api/src/log.ts`); to the end of the line rather than the next space or quote, since a password may hold either (found by the review of this change).
2. **The API's answers carried none of the page's security headers.** Netlify applies `apps/web/public/_headers` to the static files it serves and not to what a function returns. The scan of staging found `/api/health` without the Content Security Policy, the Permissions Policy, the referrer rule, the framing rule and the three cross-origin rules. The API now sets the `/*` block of `_headers` word for word on every answer the app makes, a route's, a refusal, a 404 and a server error alike, plus `Cache-Control: no-store`, since `/me` carries a participant's sealed rows and a phone is sometimes shared (`apps/api/src/headers.ts`). A test reads `_headers` and fails if the two sets drift apart.
3. **A guessed code left a row of its own.** The authenticated routes counted the per-code budget before looking the code up, so every well-formed guess wrote a `rate_buckets` row keyed by its hash, one row per guess until the prune. The lookup now comes first: a code nobody holds is counted only in its workshop's `unknown-code` bucket, and the buckets keyed by a hash are those of real participants. The budgets themselves are unchanged (ADR 0012).
4. **A sync refused for good was retried every five minutes, for ever.** The client's retry loop tried the outbox again on a timer until it was empty, whatever the server had said. A refusal that sending again cannot change (an event the contract refuses, a queued join through a full or unknown wave, a batch too large: any 4xx but `WORKSHOP_CLOSED`, `AUTH_CODE_UNKNOWN` and `RATE_LIMITED`, and but 408 and 429) now ends the loop and keeps the outbox: the next open, the next saved answer or the network coming back tries once more, so a fixed server or client still drains it, and a stuck device writes the server's WARN line about once per use rather than every five minutes (`refusedForGood` in `apps/web/src/lib/sync.ts`; the loop in `state.svelte.ts`). A failed sync's status now carries the HTTP status. Added to the brief by the integrator on 11 November.
5. **Tests for checks that passed without one:** a query value (`?p=`) makes no code; a reload without `#p=` keeps the device-made code and every request carries it; an invite token spelled differently but decoding to the same bytes is `JOIN_INVITE_INVALID`; a wave of one workshop is unknown in another; a burst of wave opens or guesses in one workshop leaves another its budgets; health answers exactly its six keys, and per workshop only slug and status; no file of the API or the database layer, and neither package's manifest, names the crypto package.

The ten checks:

| Check              | Result                                                                                                                                                                                                    |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. Logs and errors | Fixed (item 1). No route logs a code, a hash, a body, an address, a user agent or a time; `SERVER_ERROR` carries an `errorId` only.                                                                       |
| 2. Addresses       | Pass. The value is read from the fragment only and the fragment leaves the address before any request; the manifest and the calendar file carry the workshop's home only. Open: the invite landing below. |
| 3. Scope           | Pass. Every lookup filters on the workshop; sessions and events reach it through their participant, as the plan's table list has it.                                                                      |
| 4. Input           | Pass. Bytes capped before parsing on both routes with a body; strict schemas; tokens compared as strings. Open: two numbers without a ceiling, below.                                                     |
| 5. Rate limits     | Fixed (item 3). Per workshop or per code, never per address; `Retry-After` on every 429.                                                                                                                  |
| 6. Headers         | Fixed (item 2). `_headers` already passed.                                                                                                                                                                |
| 7. Dependencies    | Pass. `npm audit --omit=dev --audit-level=high`: 0 vulnerabilities; none added.                                                                                                                           |
| 8. Sealing         | Pass, and now tested over every file, not only the function's import graph.                                                                                                                               |
| 9. Identity flow   | Pass. The queued join still takes `JOIN_CODE_TAKEN` as done for any code, on purpose: an earlier try may have landed with its answer lost (`apps/web/src/lib/sync.ts`).                                   |
| 10. Health         | Pass. Nothing per workshop beyond the status; nothing about secrets.                                                                                                                                      |

### Why

Launch is 16 November and the plan puts the security pass at the start of week 3 (design and development plan, week 3; architecture plan, section 12). Item 1 breaks the rule that secrets never leave the vault and the environment; item 2 breaks the promise of section 12 that the headers hold for the whole origin; item 3 kept rows nobody needed.

### How to verify

- `npm run check`. The new tests: `apps/api/test/headers.test.ts`, `packages/db/test/neon.test.ts`, and new cases in `apps/api/test/bundle.test.ts`, `log.test.ts`, `limits.test.ts`, `authorization.test.ts`, `app.test.ts`, `packages/db/test/scoping.test.ts`, `tools/ops/test/migrate.test.ts`, `apps/web/test/state.test.ts`, `sync.test.ts` and `identity.test.ts`.
- The leak, by hand, with the bundled function and a made-up password:

  ```
  node tools/ops/bundle-api.ts
  DATABASE_URL='postgresql://owner:hunter2@[bad/neondb' WB_PEPPER=ZGV2ZWxvcG1lbnQtcGVwcGVyLW5vdC1mb3ItcHJvZCE= node --input-type=module -e "const m = await import('./netlify/functions-build/api.mjs'); const r = await m.default(new Request('http://x/api/rural-manufacturing/me')); console.log(r.status, await r.text())"
  ```

  Before: a `SERVER_ERROR` line whose `cause:` reads `NeonDbError: ... (connection string: postgresql://owner:hunter2@[bad/neondb)`. After: `SERVER_NOT_CONFIGURED DATABASE_URL must be a postgres:// URL with a user, a host and a database (the value is not shown)`, then `503` and the contract body. The bundle test does the same.

- The headers, live: in the ops repository, `bash scripts/scan-headers.sh <deploy>/ <deploy>/api/health`. On staging before this change: the page clean, `/api/health` seven findings. On this pull request's deploy preview: no findings on either (runbook, Netlify site, "Headers check").
- `npm audit --omit=dev --audit-level=high` prints `found 0 vulnerabilities`.

### Decisions made on the way

- The API sends the page's own Content Security Policy rather than a stricter one for JSON (`default-src 'none'`). One set for the whole origin is what the trust page says and what the weekly scan checks; for a JSON answer the two make no difference a browser acts on.
- `Cache-Control: no-store` on every API answer, health included. Nothing an API route says is worth keeping, and the service worker already never caches `/api`.

### Open

- **For Marco: the invite landing.** The client still accepts `/<slug>/join/i/<token>`, which puts a token in a path the host sees. No token can reach it today: ADR 0018 retired the in-app invites and the client never asks for one. Retiring the landing, or moving a future token after a `#`, changes the screen map and ADR 0006, so it is his call.
- **For Marco: `rate_buckets` holds a participant's code hash next to the minute of their requests**, for about an hour, as ADR 0012 decided. A nightly backup taken in that hour keeps it. It needs the pepper and the database together to mean anything, and it is the one place a minute sits next to a participant. Options: key the per-code budget by something that dies with the function instance, or leave `rate_buckets` out of the backup.
- **For the integrator, contracts:** `seq` (`packages/contracts/src/events.ts`) and `sessionNo` (`session.ts`) have no ceiling. A value over 2,147,483,647 passes the schema and fails the database's integer column, so a crafted batch gets `SERVER_ERROR` instead of `SYNC_PAYLOAD_INVALID`. No real client sends one. One `.max(2_147_483_647)` each.
- **For the integrator, the function entry:** `netlify/functions/api.mts`, `notConfigured()`, answers before the app exists and so carries none of the security headers; `applySecurityHeaders(response.headers)` from `apps/api/src/headers.ts` is the one line.
- A batch the server refuses for good holds back the batches behind it: the outbox goes out in order, so one event the contract refuses keeps every later answer on the device until a fixed client or server takes it. Nothing is lost, and the panel shows the code; dropping the refused event would lose an answer, so that is a decision, not a fix.
- Not changed, noted: `/api/health` publishes `lastBackupAt` to the second (a system time, not a participant's); `Content-Type` is not required on the two routes with a body, which lets another site make a simple cross-site POST to join, which is rate-limited and gives that site nothing it could not do itself.
- A learning note on what the CDN's header file covers and what a function must set itself would help; `docs/learn/` was outside this pass's files.
- Applied by the integrator before the merge, from the independent review (approve with nits; the new order of the checks on a guessed code is safe, and costs less than before): `seq` and `sessionNo` take the ceiling of their 32-bit columns in the contracts, so a crafted value is `SYNC_PAYLOAD_INVALID` and not a `SERVER_ERROR`; the function's `SERVER_NOT_CONFIGURED` answer carries the security headers. Its log line stays as it was: both messages it can print are fixed strings, and the general redaction would cut the explanation out of them.

## 2026-11-11, Wednesday. The terms and the policy in the app say the link, not the code

### What

Three sentences of the Terms and the Privacy policy in `workshops/rural-manufacturing/copy.md` still spoke of a 16-digit code the participant keeps and must not share. Since ADR 0018 nobody sees or types a code. They now carry the words `docs/participant-texts.md` has had since 4 November: the link is the key, the spare links are for forwarding, and neither Under Over Through nor Mechanism alone can connect an answer to a person. Found by the go or no-go page's author on 11 November.

### Why

What a participant agrees to must describe the app they are using. The legal review reads these words; they are still marked as drafts.

### How to verify

`grep -n "16-digit" workshops/rural-manufacturing/copy.md` finds the one sentence that says the phone makes the code from the link. `npm run check`.

## 2026-11-11, Wednesday. The status command (pull request 55)

### What

`npm run workshop:status -- <slug> [--days <n>]` (`tools/workshop/status.ts`): one workshop's numbers from one database, in plain text. Status and days (opens, closes, today, which day of the window); per wave the opens, joins, participants still in and the cap; participants in all, through a wave and through an invite, and joins per day; sessions; events in all and by kind; answers per day; how many participants have answered, with the median and the largest number of answers among them; invites created and spent; the day of the newest backup of the database and of this workshop, and of a failed run if one is newer. The per-day lines cover the last 7 days, or `--days`. Thirteen tests in `tools/workshop/test/status.test.ts`. A section "Watching a workshop" at the top of the runbook; the `tools/workshop` row of the README.

### Why

The newsletter goes out on Monday 16 November, and Marco watches that evening and every day of the first week how many people opened the link, joined and answered (design plan, section 5, week 4; section 6, "A status command"). The health endpoint says whether the system is up; this says what participants did. The design plan named the tool and left it for hardening week.

### How to verify

1. `npm run check`.
2. The tool's refusals, with no database needed: `npm run workshop:status -- rural-manufacturing` ends with `DATABASE_URL is not set` and exit 2; `DATABASE_URL=pglite://memory npm run workshop:status -- rural-manufacturing` ends with `no workshop "rural-manufacturing" in this database` (an empty database) and exit 1; `npm run workshop:status -- rural-manufacturing --verbose` ends with the usage and exit 2.
3. Against staging, from the runbook's section: `( read -rs DATABASE_URL && export DATABASE_URL && npm run workshop:status -- rural-manufacturing )`, paste the staging address at the hidden prompt. Expected: the waves table with wave-1 and the counts from the pilot, the backup line showing staging's last good night (a staging run that failed without writing its row shows only as an older day), and nothing in the output that is not a count, a day, a slug, a wave label or the workshop's name.
4. After the command, `echo $DATABASE_URL` prints an empty line: the address lived in the subshell only.

### Decisions on the way

- **Read-only, with a tripwire.** Every statement is a select. A test reads the file and fails on an insert, update, delete or execute: a tripwire for a write added to this file, not a proof about the functions it imports. On Neon the tool sends only those selects; a `pglite://` address migrates its local folder, which is why it is for development and tests only.
- **Counts only, cut in the database.** The per-participant answer counts are grouped by participant in the query and only the numbers come back; the backup's time becomes a day inside the query (`to_char(... at time zone 'UTC', 'YYYY-MM-DD')`), so no finer time reaches the process. The tests seed real-shaped 16-digit codes and their keyed hashes and check that no 16-digit run, no hash, no id, no card text and no time of day appears in the output, and that a second workshop's rows never change the first one's numbers.
- **"Joined" is the wave's counter, "still in" counts rows.** The two differ when someone uses "delete me": the counter counts joins, the rows count who has not left. Both are shown so the difference reads as what it is; the joins-per-day lines count rows too, and say so.
- **The median is among participants who answered,** not among everyone who joined; early on most joiners have answered nothing and a median of 0 would say nothing. How many answered is on the same line.
- **Backups: this database's run and this workshop's, never another workshop's.** `backup_runs` has no workshop id; its kind (`database`, `workshop:<slug>`) is the filter.
- **The address never shows.** It comes from the environment only; an argument that is not a flag name is never echoed in an error, in case it is a pasted address. A database failure prints a fixed line naming the step (opening with the address, or the queries) and the error's class and code; the driver's message, which quotes the query and its parameters, appears only with `--debug`, with the address and its password taken out. The runbook's line reads it at a hidden prompt inside a subshell, so it stays out of shell history and is gone when the command ends: an exported production address left in a terminal could otherwise reach `sync`, which writes.
- **Days are UTC days,** as the API counts them (`todayDay` in `apps/api/src/app.ts`). A day after today in the answers (a device whose clock runs ahead) is listed at the end, not dropped.
- **One file, with the command at the bottom.** `readStatus` and `formatStatus` are exported so the counts are tested on the in-memory database without a process; the command runs only when the file is started as a program. The refusals and one full run are tested as a process, as Marco runs it.

### After the review

The independent review approved with five nits, all applied on the same branch: the fixed error line and `--debug` above, with a test for each step; "here now" became "still in", with a legend on the joins-per-day line; the runbook says the output is for the operator's eyes, since a count of 1 or 2 can single out one person, and that the `read -rs` line assumes zsh or bash and a `DATABASE_URL` not already exported; the header calls the source-reading test a tripwire, not a proof, and says a `pglite://` address migrates its folder and is never for Neon.

### Open

- Production's `backup` role (account-setup, hardening week) is the address to prefer here; the runbook says so. Until it exists the owner's address works.
- A status line for the whole system (health endpoint, monitor states, rate buckets) is not in this command; it reads one workshop. `countRateBuckets` in `packages/db` was written with a status command in mind and is left for that.

## 2026-11-11, Wednesday afternoon. The accessibility pass, and the script for real phones

### What

Two pieces of week 3 of the design plan. First, the client checked against the accessibility section of `design/DESIGN.md` and WCAG 2.1 AA, in code, with what failed fixed and a test for each fix in `apps/web/test/accessibility.test.ts`. Second, `docs/device-tests.md`: the script Marco runs next week on his iPhone (Safari, and Gmail's built-in browser), his Android, a laptop in Chrome and in Safari, then with VoiceOver, with TalkBack and on a low-end Android, each section about ten minutes. The screen map gains a short "Accessibility" section with the rules that now hold on every screen.

The pass, check by check:

- **Every interactive element is a real button or link with a name.** Pass. The front card is one `<button>`; the stack's back cards, the fanned cards and the card on its way out are `aria-hidden`; the scrim is a mouse shortcut beside ×, Esc and the swipe. `App.svelte`, `Stack.svelte`, `WorldSheet.svelte`, `About.svelte`, `TopBack.svelte`.
- **The answer field is labelled by the question, the counter is its description.** Pass. Fixed on the way: when Save fails, the error line is an alert and joins the field's description. `Stack.svelte`.
- **Icon-only controls have a name.** Pass: × on an open card is "Close without saving", × on the sheet "Close". `Stack.svelte`, `WorldSheet.svelte`.
- **The sheet is a modal dialog: focus moved in, kept in, Esc, focus returned.** Pass. Fixed: the page behind it (top bar, card screen, foot) is now `inert` while it is open, because not every screen reader honours `aria-modal` and a swipe could leave the dialog; the focus goes back to the pill once the pill is no longer inert. `App.svelte`, `WorldSheet.svelte`.
- **The onboarding card and the thank-you card read in order.** Pass: "Try a card", its words, "Got it", then Set aside; the cards behind say nothing. Fixed: when the last card goes, the button that sent it goes too, so the thank-you card now takes the focus and is read. `Stack.svelte`.
- **The fold on the about page is a real disclosure.** Pass: `<details>` and `<summary>`. `About.svelte`.
- **The welcome's one button comes after the consent paragraph.** Pass. `Welcome.svelte`.
- **The hidden line for the screen reader is on the card screen.** Pass. `App.svelte`.
- **A focus ring on every control.** Pass: 2 pixels of ink, 3 out, on `:focus-visible`. Fixed: the one rule that took the outline away (`input.code:focus`, for the code inputs that left with ADR 0018) is deleted with the other styles of that page. `app.css`.
- **Targets of 44 pixels.** Fixed four: the three links in the fold (40.7 pixels, now 44), "Prefer to talk?" (43.3, now 45.3), "Got it" in the dictation hint (36, now 44 with a pad around the pill) and "Remind me" (about 40, now 45). Pass elsewhere: every button has `min-height: 44px`, the two × circles sit in 44-pixel pads. `app.css`.
- **Contrast of every text on every ground at least 4.5:1.** Computed from the tokens on `:root` with the WCAG formula. Ink: 16.1 on the ground, 17.9 on white, 10.2 to 13.0 on the tints. Ink-soft: 9.7 on the ground, 10.8 on white, 6.2 to 7.8 on the tints. Muted: 5.7 on the ground, 6.3 on white; on the tints 4.6 (sun), 4.3 (mint), 3.8 (sky), 3.6 (lilac), so muted never goes on a card. White on ink: 17.9. Ink on the dictation hint (white at 72% over a tint): 15.4 or more. Fixed: "Prefer to talk?" turned muted on hover, on the card's tint (3.6:1 on lilac); it now turns ink-soft. Muted on a dot of the ground is 4.4:1, but a dot is 2 pixels across every 22: the ground is what the text sits on. `app.css`.
- **Reduced motion honoured.** Pass for the stack, the card leaving, the answered card, the tiles and the sheet: the fades stay, the movement goes. Fixed: the fold's arrow still turned. A dead selector for the scrim (`.sheet.closing + .scrim`, which never matched) is replaced by the rule that was doing the work. `app.css`.
- **No information carried by colour alone.** Pass: the set-aside tiles sit under their own heading and carry a line; links in sentences are underlined; Save off is `disabled` as well as faded.
- **The document language.** Pass: `<html lang="en">`. `index.html`.
- **Headings in order on every screen.** Fixed: the card screen had no h1, on a phone or on a laptop, so its first heading was the sheet's or the hint's h2. The app's name in the top bar is now the h1 of the card screen, drawn exactly as before; on every other screen it stays a plain line and the screen's title is the h1. `App.svelte`, `app.css`. Pass elsewhere.
- **Beyond the list (WCAG 2.4.3 and 4.1.3).** Fixed three. When a screen replaced another ("I understand", "About this app", Back, the end of delete), the focus fell to the top of the document; it now goes to the new screen's h1, unless the screen put it somewhere itself (an open card puts it in its field). Delete in two steps swapped its buttons under the focus; the question now takes it, and "Keep my answers" gives it back to the first button. A refused join on the welcome and a failed delete were shown but not said; they are alerts now, and the wait before a retried join is a quiet status. `App.svelte`, `About.svelte`, `Welcome.svelte`.

### Why

The design plan's week 3 asks for the VoiceOver and TalkBack pass and a device matrix on real hardware. The integrator has no devices, so the code is put right first, with what a test can prove, and Marco gets a script for what only a phone can show.

### How to verify

1. `npm run check`. The new tests are in `apps/web/test/accessibility.test.ts`: the contrast computed from the tokens, the targets, the reduced-motion block read rule by rule, the language, the headings on every screen, the focus after each screen change, the sheet's inert page, the alerts, the reading order.
2. By hand, `npm run dev:web`, `/rural-manufacturing/join/wave-1#p=a11y-check-01` at 390 pixels wide. "I understand": the focus is on "World Builder" in the top bar (in the browser's tools, `document.activeElement`). "Got it", then "Your world so far": in the console, `document.querySelector('main').inert` is `true`; Esc, and it is `false` with the focus on the pill. "About this app": the focus is on the page's title. "Delete everything and start over": the focus is on the question; "Keep my answers": back on the button.
3. On real phones: `docs/device-tests.md`, section by section, with the results in its table.

### Decisions made on the way

- The card screen's h1 is the app's name, not a hidden title: it adds no words to `copy.md`, and a screen reader that lands on the card screen hears where it is.
- The focus goes to the title after a screen change, not back to the control that opened the page: one rule for every screen, the pattern screen-reader users expect from a page that changes in place.
- `inert` on the page behind the sheet, on top of `aria-modal`: both say the same, and the attribute is what Chrome on Android and older Safari obey.
- No decision record: each fix carries out a rule already written in `design/DESIGN.md` (Accessibility) or WCAG 2.1 AA; nothing changes what is stored, sent or shown.

### Open

- **Found by writing the script, not fixed: "Open in Safari" from Gmail's built-in browser starts a new participant.** The page drops the `#` part from its address once read (ADR 0018), so the address Gmail hands to Safari has no value. A participant moving to Safari that way starts over; opening the email's link in Safari continues. Section 2, step 9 checks it. Keeping the value in the address bar would fix it at a cost to what ADR 0018 chose; Marco's call.
- **Android's Back with the sheet open leaves the page** instead of closing the sheet: the sheet adds nothing to the browser's history. Section 3, step 7 checks it. A history entry for the open sheet would fix it; a small change if Marco wants it.
- **The page's title is "World Builder" on every screen.** WCAG 2.4.2 passes (the title names the app); a title per screen would help someone switching tabs with a screen reader. Not done: it needs a word per screen in `copy.md`.
- **A half-written answer lives in memory only**, so a phone that reloads a page left in the background loses it. Section 8, step 7 checks how often that happens on a low-end phone.
- Only real devices can say whether VoiceOver and TalkBack speak "Saved" when the focus moves to the next card at the same moment, whether the fold is read as collapsed and expanded, whether the keyboard leaves the open card's Save visible on iOS (Safari ignores `interactive-widget`), and whether the 44-pixel pads, worked out from the fonts' measures, hold on glass.
- A learning note on focus, `inert`, live regions and contrast would suit `docs/learn/`; it is outside this change's files.
- Applied by the integrator before the merge, from the independent review of the accessibility pass (approve with nits): the device script says ten to fifteen minutes per device and about twenty for each screen-reader section, and names the organizer line as such. Left for the real devices, as the review says: whether focus lands on the heading after a screen change in VoiceOver and TalkBack, whether a failed save is read twice, and the "Remind me" row's height at 320 pixels.

## 2026-11-12, Thursday. The invitation page (pull request 60)

### What

A page at `/<slug>/join/<wave>/invitations` for the person at Mechanism who sends the invitations by hand (ADR 0021). "New set" makes one link set, one own link and two spare links, and shows the text of one invitation in a read-only field. "Copy the text" puts it on the clipboard; the text then leaves the page, and one line says it was copied. If the browser refuses the clipboard, the page shows `CLIENT_COPY_FAILED` with its line, and the text stays, selected, to copy by hand.

- `apps/web/src/lib/invitations.ts`: the alphabet (32 characters), the length (20), `newValue`, `newLinkSet`, `invitationText`. A value takes one random byte per character, modulo 32, from `crypto.getRandomValues`.
- `apps/web/src/lib/route.ts`: the address is read as the wave plus the flag `invitations`.
- `apps/web/src/lib/state.svelte.ts`: in `open`, the invitation page is decided right after the workshop is found. No store, no code, no sync, no `POST .../opened`, no remembered workshop.
- `apps/web/src/components/Invitations.svelte`, and `App.svelte`: the page counts as a page, with no foot.
- `workshops/rural-manufacturing/copy.md`: the screen "Invitation page" with its six blocks, and their names in `lib/copy.ts`.
- `docs/screen-map.md`: one row in Entry.

### Why

Mechanism writes each invitation in Gmail, with a personal note, so no tool puts a value in each link. Made by hand, a value can be guessed or used twice. A list of links would be a file that exists and that the operator has seen. The page makes one set at a time and forgets it once copied. Learning note 12, [unique without a list](learn/12-unique-without-a-list.md), says why no list is needed, with the sums.

### How to verify

1. `npm run check`. The new tests: `apps/web/test/invitations.test.ts` (the alphabet, a value from fixed bytes, a value through `valueFromHash`, a link set, the text and the copy file's slots), the route test, five tests under "the invitation page" in `apps/web/test/app.test.ts` (no request, no store, no remembered workshop; New set; Copy; a refused clipboard; an unknown workshop), and the invitation page in the heading and 44-pixel tests of `apps/web/test/accessibility.test.ts`.
2. By hand: `npm run dev --workspace=apps/web`, then `/rural-manufacturing/join/wave-1/invitations`. Press "New set": three links on the page's own origin. Press it again: three other links. Press "Copy the text" and paste it in a note: the text is gone from the page. In the browser's tools, Network shows no request to `/api`, and Application shows no IndexedDB and no local storage for the page.
3. Open the own link from the pasted text in a private window: the welcome says "This link is yours".

### Decisions made on the way

- The field takes its name from the page's title (`aria-labelledby`), so no new words were needed for a label.
- After a good copy the focus goes to "New set", the next thing to do, since the button pressed is gone.
- The text lives in the component only, not in `AppState`. "Gone from memory" means no reference is kept; the browser frees the string when it likes, which no page can force.
- The copied line sits in a `role="status"` paragraph that is on the page from the start, so a screen reader says it when it fills. The failure is an alert, written as on the about page's diagnostics: the code, then its line.
- A fragment on the invitation address (`#p=...`) is removed as on every other address, and never read as a link value.
- The page works before the opening day and after the close day: it returns before any day check.
- The copy blocks follow the file's conventions: a note in parentheses for the length, a comment above each block saying who sees it and where. The title and the buttons carry no `[placeholder]`, as in the brief.

### Open questions

- The welcome's line "Welcome: your link" says to use "the links at the foot of the email". In the invitation text the spare links follow the own link at the end of the block; whether they are at the foot depends on where Mechanism puts the personal note. Marco's words to align, in `copy.md`.
- The in-app browser used for the look refused the clipboard, so the good copy was seen in the tests and, in the browser, only with the clipboard replaced from the console. A real copy and paste on a Mac and on a phone is still to do.

## 2026-11-18, Wednesday. Deck 0.5, every card of the sheet; the invitation's opening line (pull request 61)

### What

- `workshops/rural-manufacturing/deck.json`: version 0.5, 120 cards, from the one tab ("Cards") of Marco's sheet, read on 18 November. Every row is in: Marco and Mechanism dropped the shortlist. 84 warm-ups, 36 checkpoints, twelve areas.
- Against deck 0.4 (54 cards): 74 cards are new; 8 are gone (`grows-for-factory`, `town-known-for`, `what-town-makes`, `through-the-plant`, `how-goods-leave`, `lunch-break`, `town-meeting`, `town-celebrates`); 9 have new words; `trash-now-valuable` moved from the warm-ups to the checkpoints.
- `workshops/rural-manufacturing/copy.md`, block "Invitation: text": the first line is now Marco's, "This is your link, you can reopen it until the end of November:".

### Why

The cards are Marco's and Mechanism's to write, in the sheet; the app takes a copy with a version when Marco says so. This is the copy they want to launch with.

### How to verify

1. `npm run check`: 525 tests. "the real workshop deck plays to its end under the rules" runs on this file.
2. On staging, open the join link with a new value after `#p=` and go through a round: three warm-ups, then a checkpoint.
3. On staging, the invitation page: "New set" gives a text that starts with the new line.

### Decisions made on the way

- The rows are taken as they are. Nothing was reworded, and the ids are the sheet's, also where an id no longer says what its card asks.
- The import script reads the rows, trims the cells, checks each card against the schema (the id's shape, the set, the lengths), refuses a repeated id, and prints what changed against the deck in the repository before it writes. It stays in the session's scratch folder, as before.
- A phone that answered one of the eight removed cards on staging keeps working: "Your world so far" leaves out a tile whose card is no longer in the deck. A round in progress is planned again from the new deck.

### Open questions

- Three rows look like slips and were reported to Marco, not changed: the card `failed` now asks about the busiest local government office, almost the words of `busiest-office`, and "What failed?" is gone; `tuesday-night` reads "on typical Tuesday night"; `plant-sound` reads "walk around in during the day".
- The new line says "until the end of November". The welcome, the about page, the terms and the policy say 6 December 2026, and `closesDay` is `2026-12-06`. One of the two has to change before the invitations go out.
- With warm-ups three to a round and checkpoints one, the 84 warm-ups last 28 rounds and use 28 of the 36 checkpoints; the last rounds are checkpoints only.

## 2026-11-18, Wednesday. The blank card: write your own card (pull request 62, draft)

### What

- `apps/web/src/lib/own-card.ts`: `newOwnCardId`, `own-` and the first eight characters of a link value (lib/invitations.ts), so one generator makes both.
- `apps/web/src/lib/state.svelte.ts`: `ownCardOffered`, `openOwnCard`, `closeOwnCard`, `saveOwnCard`, and the draft in memory. `record` takes a card id. `world` adds a tile for each blank card, after the round's card tiles, in seq order.
- `apps/web/src/components/OwnCard.svelte`: the place to write. A sheet on a phone (the `.sheet` style), a wide card over the desk on a laptop. A modal dialog: focus into the field, kept inside, back to the button on closing; Esc, "Not now" and the scrim close it.
- `Stack.svelte`: "Write your own card", a quiet text button under Set aside; under the thank-you card once the deck is done. The counter constants moved to its module script so the blank card shares them.
- `World.svelte`: a blank card's tile, white with an ink line, labelled "Your own card", with no question.
- `App.svelte`: the page behind is `inert` while the blank card is open, on a laptop too.
- `workshops/rural-manufacturing/copy.md`: the screen "Your own card", seven blocks; their names in `lib/copy.ts`.
- `docs/screen-map.md`: one row under "Always reachable".

### Why

Marco asked for a place for a story that no card asks for. ADR 0022 (proposed) says what it is: a card with no question, saved as an `answered` event like any other, with an id that no deck may use. The server already stores any card id, so nothing changes there.

### How to verify

1. `npm run check`: 541 tests. The new ones are in `apps/web/test/own-card.test.ts` (the id, the place to write, what saving records and leaves alone, the deck done, the tile on another device) and in `apps/web/test/accessibility.test.ts` (focus, Esc, inert, headings, 44 pixels, the alert).
2. On the preview, open the join link with a new value after `#p=`, press "I understand", then "Got it". Press "Write your own card", write, press "Not now", press it again: the words are there. Press "Save": the same card is in front, and "Your world so far" has a white tile "Your own card".
3. The same at laptop width: a wide card over the desk, and the tile in the right column.

### Decisions made on the way

- The id reuses `newValue` and keeps its first eight characters, rather than a second loop over random bytes.
- The blank card's tile and its writing card are white, not tinted: it has no number in the round, and white reads as an empty index card. The tile has an ink line so it is not taken for a card set aside, which has a light line.
- Saving a blank card adds its id to the round's answered ids, as a replay of the round would do; the deck engine ignores ids it does not hold. A reload lands on the same card.
- The screen reader hears "Saved", the word a card's save already uses; no new copy.
- The button is not shown while a card is open, as Set aside is not.
- The scrim closes the blank card, as on the world sheet. The words stay, so nothing is lost.
- No swipe down and no grabber on the phone sheet: a swipe in a large text field is a scroll.
- The line about names stands above the field, under the hint, as the brief orders them.
- The count of answers on the laptop's top bar and on the pill includes blank cards, since they are tiles.

### Open questions

- `sealAnswer` (packages/crypto) checks the length in UTF-16 units; the client cuts by code points. A text of 4,000 code points with an emoji in it is refused with `CLIENT_SEAL_FAILED`. This is already so for a card; a long free text makes it likelier. The fix is in `packages/crypto`, which this change does not touch.
- Everything in ADR 0022's "Open, for Marco on the preview": the name, the button's place and how quiet it is, one or several, the limit, the words of the hint.
- The privacy policy's "What we store" should gain a few words for a card the participant writes (ADR 0022). Marco's file.

### Second round, after Marco's look and the first review

What changed:

- The button reads "Write your own story", Marco's words. The title and the tile stay "Your own card".
- The line "Please leave out the names of people." is gone, at Marco's word: its block in `copy.md`, its name in `lib/copy.ts`, the paragraph, and the field's `aria-describedby`. The field keeps its name and the hint.
- A blank card is no longer a touch of the round. `replaySession` skips blank cards when it decides `untouched`, and `saveOwnCard` no longer calls `withAnswer`. Before, a blank card written before any card took away the dictation hint of the first card after a reload.
- `screen` is now a getter and a setter. Leaving the card screen closes the blank card, so a sync that finds the workshop closed does not leave it open for the way back. The draft stays.
- New tests: the seq across card, blank, card, blank, and two saves started together; the hint after a blank card; the blank card closing when the screen changes; the scrim; "Delete everything"; a second device replaying the server's rows. The limit test now saves a full-length text that holds an emoji, since pull request 63 made sealing count characters.

How to verify: `npm run check`. On the preview, the button under Set aside reads "Write your own story", and the place to write has no line about names.

Decision: the open flag is cleared in the setter of `screen`, the one place every way off the cards passes through. `live` and the onboarding card are not watched: no path brings the onboarding card in front, or empties `live`, while the cards are showing and the blank card is open.

Still open, not for this branch: a save whose readable copy cannot be written after its event is stored (the review's last note). An ordinary card's save has the same gap.

## 2026-11-18, Wednesday. The answer limit is counted in characters when sealing (pull request 63)

### What

- `packages/crypto/src/index.ts`: `sealAnswer` counts the text in code points before it compares it with `MAX_ANSWER_CHARS`. It counted UTF-16 units.
- `packages/crypto/test/seal.test.ts`: one test. 4,000 emoji are sealed, pass the envelope's schema and open again; a text of 3,999 letters and one emoji is sealed; 4,001 emoji are refused.
- `packages/contracts/src/events.ts`: the comment above `MAX_BODY_CHARS` does the sum for code points. No value changes.
- `docs/runbook.md`: the entry for `CRYPTO_BAD_TEXT`.

### Why

The client counts and cuts an answer by code points: an emoji is one character, as it is to the person typing. `sealAnswer` counted UTF-16 units, where an emoji is two. A text that the field accepted as 4,000 characters, with one emoji in it, was 4,001 units long and was refused at sealing. The person saw `CLIENT_SEAL_FAILED` and could not save, with nothing to tell them why. It needs a text at the limit, so it is rare on a card. The blank card (ADR 0022) invites long texts, and its builder found it.

### How to verify

1. `npm run check`: 526 tests.
2. By hand, on staging or a preview: paste 3,999 letters and one emoji into a card's field and save. Before the change it failed with `CLIENT_SEAL_FAILED`; now it saves.

### Decisions made on the way

- The fix is in the sealing, not in the client. One meaning of "4,000 characters" everywhere is easier to reason about than a field that counts one way and a seal that counts another.
- The stored size was checked before the change. The widest text is 4,000 characters of four bytes each: 16,000 bytes, 16,048 sealed, 21,400 in base64, 21,403 with the prefix. `MAX_BODY_CHARS` is 24,000, so the server accepts it as it is.

### Open questions

- None.

## 2026-11-18, Wednesday. Deck 0.6, 6 December everywhere, "email" for "newsletter", no hint in the field (pull request 64)

### What

- `workshops/rural-manufacturing/deck.json`: version 0.6. Three texts change against 0.5, after Marco corrected the sheet: `tuesday-night`, `failed` and `busiest-office`. `plant-sound` stays as it is in the sheet.
- `workshops/rural-manufacturing/copy.md`:
  - "Invitation: text" opens with "This is your link, you can reopen it until December 6th:".
  - The welcome's link line and the terms speak of "the two other links in the email", not of links "at the foot of the email".
  - The terms, the policy and one error line no longer say "newsletter". The policy's "What we store" says: "Mechanism, which sends the emails, knows which link went to which address and we never see that list", and "which round of emails they came through".
  - The line "placeholder" of "Card labels" is gone.
- `docs/participant-texts.md`: the same three sentences of the terms and the policy.
- `apps/web/src/components/Stack.svelte` and `apps/web/src/lib/copy.ts`: the open card's field has no `placeholder`.
- `apps/web/test/card.test.ts`: the open card's field is empty, has no hint text and is named by the card's question.

### Why

Marco, 18 November: the closing day is 6 December, and the invitation line was his slip. "No hint is more elegant", and the keyboard is already open when a card opens. The newsletter is gone since Mechanism sends each invitation by hand (ADR 0021), so texts that named it were no longer true.

### How to verify

1. `npm run check`: 527 tests.
2. On staging: open a card, the field is empty. The invitation page's text gives December 6th. The about page's fold, the terms and the policy have no "newsletter".

### Decisions made on the way

- The policy could not just swap one word: there is no tool that "knows which link went to which address", there is Mechanism. The sentence says so.
- "Which newsletter link they came through" is the wave. It reads "which round of emails they came through".
- These texts keep their draft marks. Marco is reading the whole copy file again.

### Open questions

- `plant-sound` reads "when you walk around in during the day". Marco confirmed the card; the extra "in" was pointed out to him once more.

## 2026-11-18, Wednesday evening. A short phone screen: one row under the cards (pull request 65)

### What

- `apps/web/src/app.css`: one media rule. Below 620 pixels of height, on the phone's card screen, "Set aside" and "Write your own story" share a row and the swipe hint is not shown.
- `apps/web/test/accessibility.test.ts`: a test that pins the rule.
- `docs/device-tests.md`: part 7b, a short screen.

### Why

Marco tried the blank card and reported that the foot's controls were hard to hit and that he could not open the cards he had saved or set aside. Three different things were behind that report:

1. **A real fault, from the blank card.** Its button is a third row under the stack. The stack's height is the screen's height minus 330 pixels, with a floor of 280. The 330 happened to cover the third row, so tall screens were fine. Below 610 pixels the stack is at its floor and the rows have nowhere to go: the block is centred, so it pushed the cards up over the top bar and the last row down under the world pill. At 375 by 553 (an iPhone SE or 8 in Safari, with its bars) "Write your own story" lay 15 pixels under the pill and a tap on its middle hit the foot.
2. **Netlify's toolbar on preview links.** A pull request's preview carries a bar of Netlify's own, fixed at the bottom centre of the page, above everything. On a laptop it covers the lower two thirds of "About this app": a tap on the middle of the link lands on the bar. Staging and production do not have it. The blank card was tried on its preview, so this was there the whole time.
3. **Not a fault: tiles do nothing when tapped.** An answer cannot be reopened (ADR 0014) and a card set aside comes back by itself in a later round (ADR 0020). Bringing one back by hand was put off to a second stage on 4 November (ADR 0015).

### How to verify

1. `npm run check`: 550 tests.
2. In a browser's phone view at 375 by 553: "World Builder" is readable at the top, "Set aside" and "Write your own story" are side by side, and nothing overlaps "Your world so far". At 375 by 667 and 390 by 844 the three rows are one under the other, as before. At 320 by 568 the two controls wrap to two rows and still fit.
3. On a real short phone: part 7b of `docs/device-tests.md`.

### Decisions made on the way

- The row gives way, not the card. Making the card lower than 280 pixels cuts into the longest questions.
- The swipe hint is the thing left out on a short screen. It says what the button next to it already does.
- The integrator tried the blank card in a browser at laptop width and at 375 by 812 only, and merged it. A short screen is now part of the look before a merge that adds anything to the card screen: 375 by 553.
- A first measurement for this entry was taken a moment after resizing, while the stack was still changing height, and showed overlaps that were not there. The numbers above were taken twice, after the layout had settled.

### Open questions

- Below about 560 pixels of height the card screen was already too tall before the blank card, by a few pixels. At 375 by 500 the row now touches the world pill by 4 pixels. No phone in the test script is that short.
- Whether a tap on a set-aside tile should bring the card back, and whether a saved answer should open, is Marco's call. Both need a new kind of event, so both are a change to the server.

## 2026-11-18, Wednesday night. The header with a "?", air over the cards, the open card above the keyboard (pull request 66)

### What

- `apps/web/src/App.svelte`, `apps/web/src/app.css`: one header on every screen and at every width. The name and the organizer on the left; a round "?" on the right, named "About this app", which opens the about page. On the laptop's card screen the count of answers sits to its left. No "?" on the about page, the terms and the policy, which have Back. The link in the foot is gone: only a phone's card screen has a foot, the world pill alone.
- `apps/web/src/app.css`: the card screen's budget, 330 pixels, is now 348, with 60 pixels over the stack for the back cards and 12 under the last row. The short-screen line moves from 620 to 630 pixels of height.
- `apps/web/src/lib/viewport.ts` (new): follows `window.visualViewport` while a card or the blank card is open on a phone, and keeps its height and top on the app's root as `--vv-height` and `--vv-top`. It says when the keyboard is up.
- `apps/web/src/components/Stack.svelte`, `OwnCard.svelte`: the field grows with the text; while typing at the end, the last line stays in sight.
- `apps/web/src/lib/state.svelte.ts`: the about page opens from the invitation page, with no store and no request, and Back returns there.
- Tests: `apps/web/test/viewport.test.ts` (new), and the header, the foot and the budget in `accessibility.test.ts`, `app.test.ts`, `card.test.ts`. 567 tests in all.
- `docs/screen-map.md`, `docs/device-tests.md`: the "?" instead of the foot's link, and the keyboard steps on the iPhone (part 1, step 4) and the Android (part 3, step 3).

### Why

Marco tried staging on his iPhone and sent three pictures (ADR 0023). The blank card's row had taken the last of the card screen's height, so the back cards touched the organizer's line. And an open card did not fit above the keyboard: on an iPhone the keyboard does not make the page shorter, it covers it, and Safari scrolls the page up to show the field. The question slid out at the top and Save landed under Safari's floating address bar.

How the fix works on an iPhone. The page has two boxes. The layout viewport is the page's own box, and `100dvh` is its height: the keyboard does not change it. The visual viewport is the part you can see: the keyboard makes it shorter, and when Safari scrolls the page for the field, `visualViewport.offsetTop` says by how much. A `position: fixed` element stays fixed to the layout viewport. So while a card is open, the frame is fixed, moved down by `offsetTop` and made as tall as `visualViewport.height`, and the card fits inside it. On Android Chrome the page's viewport line (`interactive-widget=resizes-content`) shrinks the layout viewport for the keyboard, and the visual viewport then has the same box, so the same rule serves both.

### How to verify

1. `npm run check`: 567 tests, exit 0.
2. Local API and dev server, a phone view, the card screen with one card set aside and one answered. At each size, wait over a second after resizing (the stack animates its height) and measure twice. The gaps measured for this entry, in pixels:

| Size      | Header to the front card's box top | Header to the highest back card (two back cards) | Stack to the first row | Last row to the foot |
| --------- | ---------------------------------- | ------------------------------------------------ | ---------------------- | -------------------- |
| 375 × 553 | 37.9                               | 18.3                                             | 30                     | 12.5                 |
| 375 × 667 | 38.8                               | 20.4                                             | 30                     | 12.2                 |
| 390 × 844 | 74.9                               | 59.8                                             | 30                     | 45.2                 |
| 393 × 760 | 41.3                               | 25.7                                             | 30                     | 12.2                 |
| 320 × 568 | 46.3                               | 27.1                                             | 30                     | 20.0                 |

The second column counts the bounding boxes of the back slots, which are turned and moved up. In this state the round had one card behind the front, so a second back card was added for the moment of the measurement to find the worst case; the first column is with the one real back card. Nothing overlapped anything, and the page did not scroll at any size. 3. The keyboard, stood in for (no desktop browser shows one): at 393 × 760, a card open, `--vv-height: 410px` and `--vv-top: 0px` set by hand on `.app`, with `keyboard-up`. The × at 24 to 56, the question 66 to 124, the field 145 to 280 (five lines), Save 300 to 344, and 66 free under Save inside the 410 (52 of strip and the card's own 14). With a three-line question the field is at its three-line floor and nothing scrolls. With fourteen lines of text the card scrolls by 230, the line being typed stays in sight, and Save is at the end, above the strip. With `--vv-top: 300px` the whole frame moves down by 300. The blank card: title 26 to 53, hint 63 to 129, field 143 to 278, "Not now" and Save 314 to 358, 52 free under them. 4. On a real phone: `docs/device-tests.md`, part 1 step 4 and part 7b on the iPhone, part 3 step 3 on an Android.

### Decisions made on the way

- **The "?" is not on an address that is not a workshop, and not while loading.** The brief listed "not a workshop" among the screens with the "?", but the about page belongs to a workshop and there is none there to open. A button that does nothing would be worse than none.
- **The about page opens from the invitation page.** It needed two lines in `state.svelte.ts`: `openAbout` no longer needs a store (it only asks the server when there is a code), and the invitation page remembers its own address for Back. Nothing is stored and nothing is sent.
- **The open card covers the header and the foot on a phone** while the frame is on, and both are `inert` meanwhile. The about page is then one tap further: × first, then "?".
- **The card is what scrolls**, inside the frame; the frame itself stays still. Save is at the card's end.
- **The keyboard counts as up from 150 pixels** of difference between the page's height (`document.documentElement.clientHeight`) and the visible part. Safari's bars move by less than 120; a phone keyboard takes 250 or more.
- **The ring of the "?" is 36 pixels** in a target of 44, like the sheet's ×; a 44-pixel ring next to a 15-pixel name looked heavy.
- **On a short screen the one row may reach 8 pixels from the screen's edges.** At 320 wide the two controls need 288 pixels and the stack's column has 256; on two rows they ran 0.5 pixels into the foot.
- **The field measures its text by script**, not with CSS `field-sizing`, which older iPhones do not have.

### Open questions

- Pinch zoom with a card open: the frame follows the visual viewport's height and top, not its left edge or scale. Not tried.
- At 320 wide and the stack's floor, the front card's "Write an answer" sits under the card's edge for a long question. It was so before this change.
- With the dictation hint open on the first card, the open card is taller than the space above the keyboard: the field shows, and Save is reached by scrolling.
- The visual viewport is a new idea in this project. A note in `docs/learn/` would explain it better than this entry; that folder was not in this brief.
- Only a real iPhone and a real Android phone can show whether the frame follows the keyboard without a jump, and whether Safari's address bar stays inside the strip.

## 2026-11-18, Wednesday night. Tiles open: a card set aside can be answered, an answer changed (pull request 67)

### What

- `apps/web/src/lib/session.ts`: `latestAnswers` and `firstAnswers`, the latest and the first `answered` event for each card id, by the round's number and then `seq`; and `setAsideCards`, every card set aside in any round and never answered, oldest first.
- `apps/web/src/lib/state.svelte.ts`: the world has one tile per card, where its first answer put it, with the words of its latest answer where this device holds them, and a flag `opens`. The set-aside tiles come from the whole history. The place to write has one piece of state, `writing`: null when closed, `NEW_OWN_CARD` for a new blank card, else the card id of a tile. `openTile` opens it; `saveOwnCard` saves for whichever card it is open for, sealed first, then replays the round from its events.
- `apps/web/src/components/World.svelte`: a tile that opens is a button with a small pen in its top right corner, inside its padding. A tile written on another device stays a plain list item.
- `apps/web/src/components/OwnCard.svelte`: for a card of the deck, its area and its question on top, the question naming the field. The blank card keeps its title and hint. The focus goes back to the tile on a laptop and to the world pill on a phone. The visual-viewport code is untouched.
- `apps/web/src/components/WorldSheet.svelte`: when a tile closes the sheet, the sheet does not take the focus back to the pill; the place to write has it.
- `apps/web/src/App.svelte`, `Stack.svelte`: the world pill has an id, `world-pill`, so focus can come back to it.
- `tools/workshop/export.ts`: one row per participant and card for the answers, the latest; a "versions:" line in the summary; `--all-versions` with a last column `latest`.
- `workshops/rural-manufacturing/copy.md`, `apps/web/src/lib/copy.ts`: "open answer: Change your answer" and "open aside: Answer this card".
- Tests: `apps/web/test/tiles.test.ts` (new, 14 behaviours), two in `session.test.ts`, one in `accessibility.test.ts`, two in the export's tests. Two older tests changed with the rule: the set-aside tiles of every round (`state.test.ts`) and the set-aside tile being a button (`card.test.ts`). 586 tests in all.
- `docs/screen-map.md`, `docs/device-tests.md` (parts 1b and 4b, and lines in part 6).

### Why

Marco, on 18 November: "we need to have set asides and saved cards clickable and editable. There is no point in showing something if you cannot open it or edit." ADR 0024 decided how, without a change on the server: a change is one more event, and the latest one is the answer.

How "the latest" works. Every event has the id of its round and its place in the round, `seq`. Rounds are numbered 1, 2, 3 on every device. So for each card the device looks at all its `answered` events, keeps the one with the highest round number, and among those the highest `seq`. A reload, a second phone and the export all get the same answer from the same rows, whatever order the rows arrive in.

How the round stays the same after a reload. A round is never stored: it is replayed from its seed and its events (learning note 09). Before this change, saving a blank card updated the live round by hand, in a way meant to match the replay. Now, after a save in the place to write, the live round is replayed from the history itself. So the round on the screen is by construction the one a reload would find.

### How to verify

1. `npm run check`: 586 tests, exit 0.
2. Local API and dev server, `/rural-manufacturing/join/wave-1`. Answer one card, set one aside, write a blank card. Open the pill, then each tile in turn: the set-aside card empty, the answer with its words, the blank card with its title, hint and words. Change, answer, save. Reload: the same front card and tiles.
3. What was seen, each after waiting for the layout to settle:
   - 390 × 844: the sheet with three tiles, each with the pen in its corner; "2 answered · 1 set aside", then "3 answered · 0 set aside" after answering the set-aside card. The place to write for a card: area, question, field, "Not now" and "Save". After Save the focus is on the world pill and the front card has not moved.
   - 375 × 553: the card screen is unchanged (no new row). The place to write for an answer fills the screen from 8 pixels under the top to the bottom, "Save" ending 16 pixels above the bottom edge.
   - 1280 × 800: the right column's grid with the pen in each tile; a click opens the card over the desk with the words in the field; Esc returns the focus to the same tile.
   - Each button tile measured against a plain list item with the same content, at 390 and at 1280 wide: the same height to the pixel.
4. On real phones: `docs/device-tests.md`, parts 1b and 4b.

### Decisions made on the way

- **The pen sits inside the tile's padding**, 12 pixels at 8 from the top right corner. A first version kept the label clear of the pen with 20 pixels of padding; on the laptop grid that wrapped "Physical AI and automation" onto a second line and made the tile 13 pixels taller.
- **A tile's spoken name is what it shows, then the pen's words**: "Making, What happens when something breaks?, the words, Change your answer". The brief named both; this is one name with both in it.
- **One draft per card id, shared with the stack.** A card set aside with words half written opens from its tile with those words; if the card is the front card, its draft is the stack's own. A tile's "Not now" puts the words where the stack would find them when the card comes round. The brief says a card set aside opens with the field empty; it does when nothing was written.
- **An answer's words left unchanged are not a draft.** "Not now" with the field emptied, or as it was, opens with the answer the next time.
- **A tap on a tile while the front card is open on a laptop** closes the front card, keeping its draft, and opens the tile.
- **No leaving animation** when the front card is answered from its tile: the stack is behind the place to write, and the next card is simply in front when it closes. A screen reader hears "Saved".
- **In the export, the other events stay.** "One row per participant and card" applies to the answers; the rows for shown and set aside are kept as before. With `--all-versions`, `latest` is empty on a row that is not an answer.
- **After a save in the place to write the round is replayed**, rather than updated by hand. It costs one replay of one round per save.

### Open questions

- The readable copy is keyed by round and card (ADR 0014). If two phones of one participant change the same card in the same round, the phone that wrote first would show its own words although the latest answer is the other phone's. Telling them apart needs the event's id next to the copy, a change to `lib/store.ts`, which was not in this brief.
- The ADR's sentence for the privacy policy ("a changed answer adds to what is kept") is still Marco's to write.
- Whether the pen in the corner reads as "tap me" on a phone is for Marco's eye. It is small on purpose: the tiles must not grow.

### After the review

The reviewer's verdict was to fix one thing first, and it is fixed in this pull request:

- **The card jumped to its top on a keystroke.** To measure a field's text the field is made low for a moment. A scrolled frame around it then has nothing to scroll, so the browser puts it back at its top and leaves it there. Typing a letter in the middle of a long answer threw the card to its top. `growField` now takes the frame, reads where it is scrolled before measuring and puts it back after.
- **Typing at the end keeps "Save" in sight.** The frame goes to its end, not just to the last line.
- **A page pinched in is not a keyboard.** The visual viewport is lower then too; no strip is kept for it.
- **A phone turned on its side** wraps the text anew, so the open field is measured again on a resize.

Three tests pin the first three with stand-ins. No test DOM lays anything out, so the real proof of all four is a phone.

### After the review

The reviewer's verdict was to fix one thing first. Both of its findings are fixed in this pull request.

- **A tile could open with words that were not the latest.** The readable copy is kept by round and card. Two phones on one link share the round, so when the second phone changed an answer, the first phone still found its own earlier words under the very same key, showed them as the answer, and offered to change them. A Save there would have replaced words that phone had never shown. A copy now names the `answered` event it is the words of (`eventId` in `lib/store.ts`), and a tile shows words and opens only when that event is the latest one. A copy written before this change has no event named: it counts only when the round holds a single answer to the card.
- **The phone and the export could pick different answers on a tie.** Two phones on one round each count places from their own next one, so two answers can share a round and a place. The phone took the first it held, the export the last the database returned. Both now order by the round, the place, then the event's id.
- Not changed: a card set aside opens with the words left in it when it was set aside, if there were any. The record says "opens empty"; one draft per card is what "Not now keeps the words" needs, and the log says so here.
- Not changed: after saving a set-aside card from its tile on a laptop, the focus is not put on the new tile.

## 2026-11-18, Wednesday evening. The open card starts at the size the keyboard will leave (pull request 68)

### What

- `apps/web/src/lib/viewport.ts`: `followViewport` takes `expectKeyboard`. With it, the frame starts at `expectedHeight`: what the last keyboard left on a page this wide (`remembered`, in memory), or `KEYBOARD_GUESS`, half the page. The real height is taken when the visual viewport says the keyboard is up, and remembered. After `KEYBOARD_WAIT_MS`, one second, with no keyboard, the frame is the whole visible part. `touchScreen()` asks the browser for `pointer: coarse`.
- `apps/web/src/App.svelte`: passes `expectKeyboard: touchScreen()`.
- `apps/web/src/app.css`: `.app.framed .stack` and `.app.framed .slot` have no transition.
- `apps/web/test/viewport.test.ts`: three tests.

### Why

Marco tried pull request 66 on his iPhone: "it fits. the animation is very weird and janky". The cause is in the order of things on an iPhone. The card opens and the field takes the focus. The keyboard starts to rise. The browser says nothing about the visible part until the keyboard has stopped. So for that half second the card was as tall as the whole page, with its field and Save under the rising keyboard; then the visual viewport reported, and the card jumped to half its height. The stack's own 220 ms change of width, and the back cards fading, ran on top of that.

The page cannot ask where the keyboard will stop. It can guess, and it can remember.

### How to verify

1. `npm run check`: 573 tests.
2. On an iPhone, staging: tap a card. It opens at about half the screen and the keyboard rises under it. Close it, open another: it opens at exactly the height of the first and does not move.
3. On a laptop, and in a narrow desktop window: nothing is expected, the open card is as before.

### Decisions made on the way

- The first guess is low on purpose. A card that grows by a few pixels once the keyboard has settled reads better than one whose foot is cut and jumps up.
- The strip under Save is kept from the start of the wait, so the last row does not move when the keyboard lands.
- What a keyboard left is remembered by the page's width, in memory only: a phone on its side has another keyboard. Nothing is stored on the device.
- A second's wait before believing there is no keyboard. A phone with a keyboard attached sees the card half high for that second.
- No separate reviewer: the change is one function and three tests, and the judge of it is a phone.

### Open questions

- The first card opened after a page load still moves once, by the difference between the guess and the real height. Marco's phone will say whether that is small enough.
- Android Chrome reports the visible part while the keyboard moves. The guess is replaced earlier there; not seen on a device.

## 2026-11-18, Wednesday night. Deck 0.7: one card loses an extra word (pull request 69)

### What

- `workshops/rural-manufacturing/deck.json`: version 0.7. One text changes against 0.6, after Marco corrected the sheet: `plant-sound` reads "when you walk around during the day", without the "in" that stood after "walk around".

### Why

The extra "in" was the last of the three slips reported with deck 0.5. Marco fixed it in the sheet on 18 November, before the production link goes to Mechanism.

### How to verify

1. `npm run check`: 596 tests.
2. `git diff 4fede27 -- workshops/rural-manufacturing/deck.json` shows two lines: the version and the one text.
3. On staging, the card that asks what you can hear from the street reads without the "in".

### Decisions made on the way

- The whole sheet was read and compared again, not only the one row. Nothing else differs: 120 cards, 84 warm-ups and 36 checkpoints, the same ids in the same order.
- No separate reviewer: the change is one word of one card, taken from the sheet.

### Open questions

- None. The open question of pull request 64 about this card is closed.

## 2026-11-18, Wednesday night. While a card is open on a phone, only the card scrolls (pull request 70)

### What

- `apps/web/src/lib/page-lock.ts` (new): `lockPage(root)` holds the page and returns the function that lets it go. It listens to `touchstart` and `touchmove` on the document, the second with `passive: false`. A one-finger move goes through only when an element under the finger, up to the app's root, scrolls up and down and has more to show in the direction the finger went from where it went down. Otherwise it is cancelled, when it can be. How far sideways a move also went does not count; a move that is sideways only goes through when an element has more to show both ways. Two fingers are left alone. A finger the guard did not see go down is stopped at its first move and judged from there on. Both listeners are in the capture phase. The arithmetic is in `hasMore` and `stopsMove`, which take numbers.
- `apps/web/src/App.svelte`: `framed` is now derived from `writing` (a phone, and a card open or the place to write shown) and from whether the browser has a visual viewport, so its class is on the root in the same render that shows the card. The page is locked while `framed`. `followViewport` still runs in an effect, and marks the root `low` while the frame is under 260 pixels (`LOW_FRAME`).
- `apps/web/src/components/Stack.svelte`: a new `.scrolls` element in the open card around the question, the rule, the field and the dictation hint. The hint now sits under the field, before the counter.
- `apps/web/src/components/OwnCard.svelte`: the same `.scrolls` around the title and the hint, or the area and the question, and the field. The field takes the focus after `tick()`.
- `apps/web/src/app.css`: while framed, the open card and the place to write do not scroll (`overflow: hidden`); `.scrolls` is a column that takes the space left (`flex: 1 1 0`, `min-height: 0`, `overflow-y: auto`, `overscroll-behavior: contain`); the field fills it (`flex: 1 1 0`, at least three lines) and scrolls its own text. The head, the counter, the row with the buttons and the scrim carry `touch-action: pinch-zoom`. The place to write fades in and out on a phone. Off the frame and on a laptop, `.scrolls` is `display: contents`. Under `low` the whole card, or the whole sheet, scrolls again and `.scrolls` is no box of its own. In the framed card the dictation hint is one row, its words beside "Got it", and the field may be two lines while it is open.
- `apps/web/src/lib/viewport.ts`: `growField`, `keepEndInView` and `FIELD_TEXT` are gone; `hasVisualViewport` and `LOW_FRAME` are new.
- Tests: `apps/web/test/page-lock.test.ts` (new, 17 tests); in `viewport.test.ts` the tests of the growing field go, and two focus tests and one of the low frame come; five stylesheet tests in `accessibility.test.ts`; `tiles.test.ts` waits for the focus. 618 tests in all.
- `docs/learn/13-the-keyboard-and-the-page.md` (new), and its line in the learning notes' index. `docs/device-tests.md`: the steps of ADR 0025 in part 1 step 4 (iPhone) and part 3 step 3 (Android), a long question in part 7b, and no more "the field grows". `docs/screen-map.md`: the card and the place to write.

### Why

Marco tried pull requests 66 and 68 on his iPhone (ADR 0025). With a card open and the keyboard up, a finger could still drag the page behind the card, and the card followed a moment late: flicker. Opening the blank card pushed the cards behind it. And a long text meant the field, the card and the page could all scroll at once. His rule: "when a card is in focus, only the content inside that card scrolls."

Why the page could be dragged: on an iPhone the keyboard covers the page instead of making it shorter, so the page is taller than what is visible, and Safari lets a finger drag it. Hiding its overflow does not stop that. Only cancelling the touch does, and only from a listener that is not passive. Learning note 13 tells it step by step: [the keyboard and the page](learn/13-the-keyboard-and-the-page.md).

Why the blank card pushed the cards, read from the code: its sheet slid up from the bottom and its field took the focus in `onMount`, at the first frame of the slide and before the frame's class was on the root. The field was at the bottom of the screen, under where the keyboard would be, so Safari scrolled the page up for it.

### How to verify

1. `npm run check`: 618 tests, exit 0.
2. On an iPhone, staging: `docs/device-tests.md`, part 1 step 4. With a card open and the keyboard up, drag the question, the "Save" row and the grey around the card: nothing moves. Type more lines than the field shows: the text scrolls in the field, the question and "Save" stay. Turn the phone on its side: the whole card scrolls, with "Save" at its end, and the page still does not move. Close the card, tap "Write your own story": it fades in and the cards do not move.
3. On an Android: part 3 step 3, the same.
4. On a laptop: nothing has changed.

### Decisions made on the way

- **One finger on a page pinched in is left alone.** The brief did not say. A person who zoomed in to read needs one finger to move around the zoomed page; holding it would leave only two-finger panning. The guard reads `visualViewport.scale` for this, with the same line as `frameOf` (more than 1.01). Without a visual viewport the scale is taken as 1.
- **A move that has not gone anywhere is left alone.** It has no direction to judge, and it moves nothing.
- **The part that scrolls keeps 8 pixels around the field.** A box that scrolls cuts off what pokes out of it, and the field's focus ring sits 6 pixels outside the field. `.scrolls` has 8 pixels of padding on its sides and bottom, given back to the card with negative margins, so the layout does not change.
- **The fade of the place to write is on every phone**, framed or not: the rule sits on `.own-card.sheet`. "Your world so far" still slides up.
- **The touches are made up in the tests** as plain events with a `touches` list; jsdom has no `Touch` to build them with.
- **The dictation hint moves in the open card's order on a laptop too.** It now comes right after the field and before the counter, where it came after the counter and the error. With `display: contents` the boxes are the same; only that order differs, and the counter is empty below 3,000 characters.

### Review, and what the integrator changed before the merge

A separate reviewer read the pull request. The integrator looked at it at phone size, with the two custom properties set by hand to stand in for a keyboard. Changed before the merge:

- **A very low box left a card nobody could scroll** (reviewer). On a phone on its side the close button and the row with "Save" fill the box, the part that scrolls gets no height, and the card cut "Save" off. Under 260 pixels the whole card scrolls again (`low`), and its parts let a finger drag. ADR 0025 says so now. The line is under 277, the first guess on a phone whose page is 553 pixels tall, so that a card does not open one way and settle the other.
- **The page was held where the card has no box** (reviewer). A browser with no visual viewport lays the card out the old way, and the page is all that scrolls there. The page is held only while `framed`.
- **The sideways rule would have refused real scrolls** (integrator). An iPhone decides on the first move of a drag whether it may scroll, and that move is a pixel or two, often more sideways than not. The rule "more sideways than up or down is stopped" came from the brief and was wrong for this. The direction is still taken from where the finger went down, not from its last step as the reviewer proposed: one pixel back against a drag would let it through, and the page would follow.
- **A finger the guard did not see go down** (reviewer) had a start point left over from another finger. It is now followed by its identifier.
- **The claim that a pinch zooms on the card was not true** (reviewer). The card allows a finger only up and down, for the swipe, and always has. The record, the note and the device script no longer say it; nothing about pinching changed.
- **A second read by the reviewer** of these changes found nothing to fix. Its notes: a drag on a long text that starts exactly sideways, at the top or the end of the text, is refused and has to be tried again (the device script has a step for it); and whether an iPhone follows later moves of a drag whose first move was refused is not known without a phone.
- **On the first card the dictation hint was cut off at its button** (integrator, seen at 390 by 844 with 410 pixels left above the keyboard). The hint is one row in the framed card, and the field may be two lines while it is open.

### Open questions

- Only a real iPhone can show whether Safari keeps the page still with the guard, whether a drag in the field at the end of its text hands on to the part around it, whether the caret stays in sight while typing in a field that scrolls, and whether Safari still scrolls the page when the field takes the focus in its box.
- Selecting text in the field by dragging, and moving the caret by holding the space bar, were not tried with the guard. Neither should be a `touchmove` the page sees, but only a phone can tell.
- Android Chrome cancels touches the same way, by the standard, but it was not tried.

## 2026-11-18, Wednesday night. An answer reopened from its tile keeps its colour (pull request 71)

### What

- `apps/web/src/lib/state.svelte.ts`: `writingTint`, the tint of the tile the place to write was opened from. An answer has the tint of its tile. A card set aside and a blank card have none.
- `apps/web/src/components/OwnCard.svelte`: the place to write takes that tint as the class `tinted` and the property `--tint`, and shows a rule under the question. It asks for the tint once for each card opened.
- `apps/web/src/app.css`: five rules for `.own-card.tinted`, and one for its field in the framed box. On a tint the place to write is drawn as the open card is: the question, a rule, the words, no box around the field. The counter is in soft ink there.
- Tests: two in `tiles.test.ts`, one in `accessibility.test.ts`. 621 tests in all.
- `docs/adr/0024-tiles-open.md` gains a line. `docs/screen-map.md` and `docs/device-tests.md` (part 1b step 4, part 4b step 1) say what to see.

### Why

Marco reopened a saved card on his phone: "It loses the original color. all saved cards open to white now."

A tile opens in the place to write that was built for the blank card (ADR 0024, pull request 67). The blank card is white, so the place was white, and nothing told it which tile it was opened from beyond the card's id. It was so from the first day tiles opened. Pull request 70 did not cause it.

A card keeps its tint everywhere it appears: in the stack, as it leaves, and on its tile. The place to write was the one spot where it did not.

### How to verify

1. `npm run check`: 621 tests, exit 0.
2. On a phone, staging: answer two cards, tap "Your world so far", tap a tile. The place to write has the colour of that tile, a thin line under the question, and no box around the words.
3. Tap a white tile under "Set aside": white, with the boxed field, as before. Save it: its tile is now tinted.
4. On a laptop: click a tile on the right. The card over the desk has the tile's colour.

### Decisions made on the way

- **The colour is that of the tile tapped, not of the card in the stack.** For an answer the two are the same. A card set aside has a tint in the stack and a white tile; it opens white, so nothing changes colour under the finger. Marco can turn this round: it is one condition in `writingTint`.
- **On a tint the field has no box.** The boxed field is ground grey with a light line, made for white paper. On yellow or lilac it would be a grey patch. The open card already has a way to draw a field on a tint (a rule, then the words), so the place to write uses it, and a reopened answer looks like the card that was answered.
- **The tint is asked once, when the place opens.** A card set aside becomes a tinted tile the moment its answer is recorded, and the place closes a moment later, after the readable copy is written. Asked again in between, the place would flash from white to a tint as it closes. A test holds the write of the copy and checks the place is still white.
- **Muted is never drawn on a tint** (an older rule of the stylesheet tests: under 4.5:1 on mint, sky and lilac). The counter of the place to write is muted on white and soft ink on a tint. A test checks that every muted rule of the place to write has its soft-ink twin.
- **No new decision record.** ADR 0024 decided that tiles open in the place to write and did not say in what colour. It gains the line, with its date.

### Seen before the pull request

At 375 by 553 and at 1280 by 800, against a local server: an answer in mint on the phone and in sky on the laptop; a text of fourteen lines scrolling inside the field with the question and "Save" in place; a card set aside in white with its boxed field. The focus ring could not be seen there: the browser pane does not hold the focus, so no ring is drawn. Its distance is the open card's, and a stylesheet test ties the two.

### Review

A separate reviewer read the pull request and ran the two test files. Verdict: merge, nothing to fix. It traced each case by hand: an answer from an earlier round changed now, an answer written on another phone, a blank card, a card set aside and answered later, the front card that is also a white tile, one tile opened after another, and the moment of the save. It worked out the contrast of each colour on the four tints: ink is at least 10.2 to 1, soft ink at least 6.2, and muted fails on three of them, which is why it is not used. Its one note is in the open questions below. Its list of what no test covers: the tint of an answer from an earlier round, and the tint on the phone's sheet (the test opens the laptop's card; the component is the same).

### Open questions

- Whether a card set aside should open on the tint it had in the stack. It opens white now, as its tile is.
- From the review: while "Save" is working the field is disabled, and Safari draws the words of a disabled field in its own grey. On a tint that grey was not measured. It lasts as long as two writes to the phone's own store, and the open card has always done the same. Left as it is.
- The focus ring of the field on a tint, on a real phone and with a keyboard on a laptop.
- Closed here: the first open question of pull request 70. Marco tried it on his iPhone on 18 November: with a card open, the page behind holds.

## 2026-11-18, Wednesday night. A card set aside opens in its colour too (pull request 72)

### What

- `apps/web/src/lib/state.svelte.ts`: `writingTint` gives a tint to every card of the deck. An answer has the tint of its tile, as since pull request 71. A card set aside has the tint its tile will have once it is answered: its number in the round in progress. A blank card has none.
- `apps/web/src/components/OwnCard.svelte`: the tint is read the plain way. The rule of pull request 71 that asked for it only once is gone.
- `apps/web/src/app.css`: one comment. No rule changed.
- Tests: two in `tiles.test.ts` rewritten, one added, and a third now checks the tint. 622 tests in all.
- `docs/adr/0024-tiles-open.md`: the line of pull request 71 is rewritten. `docs/screen-map.md`, `docs/device-tests.md` (part 1b steps 3 to 5, part 4b step 1).

### Why

Pull request 71 left one choice open: a card set aside has a tint in the stack and a white tile, so which does it open in? It opened white, like the tile tapped. Marco was asked and chose: "Give it colour."

### How to verify

1. `npm run check`: 622 tests, exit 0.
2. On a phone, staging: answer a card, set the next one aside and note its colour. Tap "Your world so far" and the white tile. The place to write has that colour, a thin line under the question, and no box around the field. Type, tap "Save": the tile now has the same colour.
3. Tap "Write your own story": white, with the boxed field, as before.

### Decisions made on the way

- **Which tint.** The one the card's tile will have once it is answered. A tile's tint comes from the card's number in the round of its first answer, and a card answered from its tile is answered in the round in progress. So the place to write asks for the card's number in that round. For a card set aside in this round, that is the tint it had in the stack a moment ago.
- **A card set aside in an earlier round that this round does not plan has no number in it.** Its number is 0, and 0 gives lilac. That was already the tint of its tile after the save (pull request 67); now the place to write shows it before. Every such card is lilac.
- **The white tile stays white.** In "Your world so far", white still means "not answered yet". Only the place to write changed.
- **The once-only rule of pull request 71 is removed, not kept in case.** It was there because a white place could turn tinted in the moment between the answer being recorded and the place closing. Now the tint before and the tint after are the same reckoning, in the same getter and in `world`. A test holds the save in that moment and checks the tint has not changed, and that the tile has it afterwards.
- **Only the blank card keeps the boxed field.** It is in no deck, has no number, and its tile is white with an ink line.

### Seen before the pull request

At 375 by 553 against a local server: a card that was mint in the stack opened mint from its white tile, and its tile was mint after the save. The blank card was white. In the 277 pixels a keyboard leaves on that phone, the question, the rule and the field scroll as one part, and "Not now" and "Save" stay in place (ADR 0025). The field without its box is 31 pixels lower than the boxed one, so more fits than before.

### Review, and what the integrator changed before the merge

The reviewer of pull request 71 read this one too. Verdict: merge after fixes. The code was right; the words were not.

- **"The tint it had in the stack" was said of every card set aside** (reviewer). It is true only of a card set aside in the round in progress. A card set aside in an earlier round takes its number in this round, and one this round does not plan is lilac. The name of the test, the comment on `writingTint`, the line in ADR 0024, the screen map and the device script now say which case they mean.
- **A check that could not fail** (reviewer). The test of a card set aside twice asked only that the tint was not empty, and it never is for a card of the deck. It now asks for the tint the card had in the stack before it was set aside the second time.
- **No test of the earlier-round case** (reviewer). Added: a card set aside twice, then rounds answered until one does not plan it; it opens on the tint of number 0 and its tile takes the same.
- The reviewer traced the claim the simpler code rests on, step by step through the save, and found it holds: before the answer is recorded the tint comes from the card's number in the round in progress, and after, from the tile, whose number is that same number.
- Two cases it could not rule out, both left as they are: an answer to the same card arriving from a second phone while the place is open, and a new round starting while it is open. In either, the tint could change once. Neither can be reached by one person on one phone: the place to write covers the stack.

### Open questions

- An empty field with no box: on the open card of the stack it is the same, a rule and then the cursor. Whether a person sees at once where to write, on a real phone, is for Marco's look.
- The focus ring on a tint is still not seen on a real device (pull request 71).

## 2026-11-18, Wednesday night. The copy is final (pull request 73)

### What

- `workshops/rural-manufacturing/copy.md`: Marco's read and edit of the whole file. All 74 draft marks are gone; `grep -c '^\[placeholder\]'` gives 0.
- `docs/participant-texts.md`: the same terms and privacy policy, and a note of how the bracketed places were decided.
- `apps/web/test/copy.test.ts`: the test of the words a screen fills now asks that "Not open yet" has its `[day]` slot.

### Why

The words were the last thing between the app and the production address going to Mechanism's staff. Marco read the file on the evening of 18 November and edited it where it lies, in the main folder. By the file's own rule, a block whose draft mark is deleted is final.

### Marco's changes to the words

- The page for a phone with no link: "To start, open the link you were sent." The second sentence is gone.
- The line under the welcome for a phone with no link no longer says "The link in your email is yours."
- Terms. "Who can take part" has no age line. "Questions" is the address info@under-over-through.co. No governing law is named.
- Privacy policy. The opening is one sentence. "Changes" ends with the date 18 November 2026. "Contact" is the same address.
- An address that is not a workshop: "This address is not valid. Use the link you were sent."

These answer the four notes in square brackets that the terms and the policy were showing to participants (build log, pull request 70's night, and the ops page).

### What the integrator changed in Marco's file

Three things, and nothing else. The copy as Marco left it is compared with the copy merged, blank lines aside, and these are the only lines that differ.

- **"Not open yet" keeps its slot.** Marco typed a date over `[day]`: "This opens on Friday November 19th 2026." `[day]` is not a note for a reviewer: the app fills it with the opening day from `workshop.json`, written in the phone's own language (`Closed.svelte`). A typed date would stay when the day moves. And 19 November 2026 is a Thursday. The slot is back; a test now asks for it. In production the opening day is 16 November, already past, so nobody sees this page today either way.
- **The two editor notes** above the terms and the policy said "Draft of 2 November 2026, awaiting the legal review". They say "Final on 18 November 2026". The app never shows a note.
- **Blank lines.** Where a draft mark was deleted, two blank lines were left. Prettier makes them one.

### How to verify

1. `npm run check`: 622 tests, exit 0.
2. On staging, tap "?", then "Terms" and "Privacy policy": no square brackets, and the contact address at the end of each.
3. Open the staging address with a made-up name in place of `rural-manufacturing`: "This address is not valid. Use the link you were sent."

### Decisions made on the way

- **No separate reviewer.** The words are the operator's, and the integrator's part is three lines, listed above. As for pull request 69.
- **The opening-day slot was put back without asking first.** It is a slot the file's own instructions say to keep, the typed date was wrong by a day of the week, and the page is not shown in production. Marco is told in the same breath and can say otherwise.
- **No test pins a sentence of the copy.** All 622 tests passed with the file as Marco left it: the tests read their words from the file. Only the formatting check failed, on the blank lines.

### Open questions

- **"What we store" in the privacy policy does not mention two things that are true.** A blank card is stored the same way, as one more answer. And an answer that is changed keeps its earlier version, locked, until everything is deleted (ADR 0024, Consequences). Two sentences were proposed to Marco before his read. He did not add them. The policy is his file; he is asked once more.
- The policy is about 510 words under a heading that says "under 400 words". The heading is a note to the editor, and nothing checks it.
- The date at the end of "Changes" stands alone: "... and the date it changed. 18 November 2026." It may read better as "This version: 18 November 2026."
- If the day participants are let in is to be a day still to come, that is `opensDay` in `workshop.json`, a decision for the production walk-through, not a sentence in the copy.

## 2026-11-18, Wednesday night. The privacy policy says what is stored for your own card and a changed answer (pull request 74)

### What

- `workshops/rural-manufacturing/copy.md`, the privacy policy, "What we store": two sentences at its end. "A card you write yourself is stored the same way, as one more answer. If you change an answer, the earlier version is kept, locked, next to the new one until everything is deleted."
- `docs/participant-texts.md`: the same paragraph.

### Why

Two things became true on 18 November that the policy did not say. A participant can write a card of their own (ADR 0022). And an answer can be changed from its tile (ADR 0024): the app never edits what is stored, so the earlier version stays on the server, sealed, until the deletion day. ADR 0024's consequences asked for the sentence.

The second one matters to a person. Someone who rewrites an answer to take something back, a name for example, would think the first words are gone. They are held until 5 February 2027, or until "Delete everything".

The sentences were proposed to Marco before his read of the copy file. He missed them, asked what they were, and said: "Yes, add both."

### How to verify

1. `npm run check`: 622 tests, exit 0.
2. On staging, tap "?" and open "Privacy policy": "What we store" ends with the two sentences.

### Decisions made on the way

- **No promise that only the latest version is read.** The export gives the latest answer to each card, and gives the earlier ones too when run with `--all-versions`. A policy sentence has to hold without an "unless", so it says what is kept and stops there.
- **No separate reviewer and no new test.** Words only, approved by the operator. No test pins a sentence of the copy.

### Open questions

- None about the words. This closes the open question of pull request 73 and the consequence of ADR 0024 about the policy.
- The policy is now about 545 words under a heading that says "under 400 words". Nothing checks the heading.

## 2026-11-18, Wednesday night. The welcome no longer says "This link is yours" (pull request 75)

### What

- `workshops/rural-manufacturing/copy.md`: the block "Welcome: your link" is deleted, with its heading and its note.
- `apps/web/src/lib/copy.ts`: the block is out of `COPY_TEXT`, the list of blocks the client reads. The type of a block's name comes from that list, so the compiler found the one place that read it.
- `apps/web/src/screens/Welcome.svelte`: the line is no longer drawn. Whether a person can join is worked out as before.
- `apps/web/test/screens.test.ts`: one test rewritten. Still 622 tests.
- `docs/adr/0019-one-page-before-the-cards.md`, `docs/screen-map.md`, `docs/device-tests.md`.

### Why

Marco, while testing staging: "you can remove this line from the onboarding: This link is yours. It opens your cards on any phone. To bring someone in, use the two other links in the email, not this one. It is redundant."

The line was shown under the welcome's paragraph to a person who arrived through a link with a value of its own (ADR 0018). The same three things are said elsewhere: the invitation's text, above the link, says it is theirs and that the two other links are for forwarding; the terms say "Do not forward your own link: it is the key to what you wrote"; and the welcome's own paragraph says the same link brings them back to the cards.

### How to verify

1. `npm run check`: 622 tests, exit 0.
2. On staging, open a join link with a new word after `#p=`. The welcome ends with "We do not ask who you are..." and then "I understand".
3. In a private window, open the workshop's address with no link: "To start, open the link you were sent." and no button, as before.

### Decisions made on the way

- **The block is deleted, not left empty.** An empty block would be drawn as an empty paragraph, and a block nothing reads is a block nobody keeps up to date.
- **No new decision record.** ADR 0019 listed the three lines of the welcome; its sentence now lists two and says when and why the third went.
- **The device script loses its sign.** Inside the Gmail app's browser, the script asked the tester to look for "This link is yours" to know that the part after `#` had reached the page. The welcome now looks the same with and without it. The script checks by what happens next, in two steps: opening the email's link again must land on the same cards, and the laptop, opened with the same link, must show the phone's answer as "Written on another phone." A participant never had use for the sign: nobody notices a line that is not there.

### Seen before the pull request

At 375 by 553 against a local server, through a link with a value: the title, the purpose, five paragraphs, no line under them, and "I understand".

### Review, and what the integrator changed before the merge

The same reviewer read this one. Verdict: merge after one fix to the device script.

- **One step promised more than it shows** (reviewer). The script said that opening the link a second time inside Gmail was the check that the part after `#` had arrived. It is only half of it. If Gmail kept its storage and the part was lost on the first open, the phone joined under a code of its own, and the second open brings the same cards back from the phone itself: nothing looks wrong. The loss shows only on the laptop, which then opens on the welcome, as for a link the server has not met. Steps 1, 8 and 10 of part 2 now say so, and step 10 says to stop there.
- Found right: whether a person can join is worked out by the same expression as before; in each of the five cases (a link with a value, one without, an invite, no link, a refused code) the welcome shows what it should; nothing else read the block; the spacing above the button is the same; and it is still said where a participant reads it, in the invitation and in the terms, that their own link is not for forwarding.
- One long comment line is wrapped.

### Open questions

- None.

## 2026-11-18, Wednesday night. After "Delete everything", the same tab starts over (pull request 76)

### What

- `apps/web/src/lib/start-over.ts` (new): the note the delete leaves for the page load that follows it, and the two functions that write it and take it.
- `apps/web/src/lib/state.svelte.ts`: `deleteMe` leaves the note. `open` takes it first thing and, when nothing else says who this device is, keeps the code and the wave in memory.
- `apps/web/test/start-over.test.ts` (new, 15 tests). 637 tests in all.
- `docs/adr/0026-after-delete-everything-the-same-tab-starts-over.md` (new), and its row in the index.
- `docs/learn/14-what-a-tab-remembers.md` (new), and its row in the index: [what a tab remembers](learn/14-what-a-tab-remembers.md).
- `docs/screen-map.md` and `docs/device-tests.md` (part 1 step 11, part 2 step 11, part 3 step 11).

### Why

Marco tried "Delete everything" on staging and landed on "To start, open the link you were sent." His words: "I get why technically, but as a user my expectation would be to go back to the beginning of the experience since I haven't closed the tab or the browser."

Why it happened. The delete wipes the device's store, then loads the workshop's home afresh, so that nothing of the participant stays in the page's memory. A fresh page with an empty store does not know which link the phone came through. With no link, the welcome has no button.

### How it works now, step by step

1. `DELETE /me`. If the server refuses, the app says so and nothing else happens.
2. The device's store is wiped.
3. The page writes one note into the tab's session storage: the workshop, the code, and the wave the server recorded for the participant. Only a participant who came through a wave gets one.
4. The page loads the workshop's home afresh.
5. The new page takes the note and erases it, before anything else.
6. The new page checks the note: this workshop, a code of 16 digits, a wave that is a name.
7. If the device holds no code, and the address names no wave and no invite, the code and the wave are kept in memory, and the welcome shows "I understand".
8. "I understand" joins with that code. The server deleted the participant, so this is a new one under the same link, with the onboarding card first.

### How to verify

1. `npm run check`: 637 tests, exit 0.
2. On staging: join through a link, answer a card, "?", "Delete everything and start over", "Yes, delete everything". The welcome, with "I understand".
3. Tap it: the first card with "Got it" comes first again, and "Your world so far" is empty.
4. Delete once more and reload the welcome: no button, "To start, open the link you were sent."
5. In the browser's developer tools, Application, Session storage: no `wb:startOver` entry on that welcome. IndexedDB: no `code` row.

### Decisions made on the way

- **The same code, not a fresh one.** A fresh code would be tidier to explain and wrong for the person. The email's link makes one code, always. If the device joined under another, the next open of the email's link would switch the device to the link's participant, and what was written in between would be out of sight. ADR 0026 has the reasoning.
- **Session storage, not the device's store.** The store was just wiped and is meant to stay empty. Session storage gets across one reload, belongs to one tab, and is erased on the next load.
- **The page still loads afresh.** A reload is the one sure way to leave nothing of the old participant in memory. Resetting the app's memory by hand, field by field, would trade that for one saved note.
- **No note for a device that came through an invite.** Its token works once. It is told to open its link, as before.
- **A link opened in that tab, and a stored code, both win over the note.**
- **No new words.** The question before the delete already says "Opening your link again starts you over from nothing." Nothing on the welcome says "Everything is deleted"; see the open questions.

### Tried before the pull request

In a browser against a local server: joined through a link, answered a card, deleted. The address was the workshop's home; the welcome had "I understand"; session storage had no note; the store's settings table was empty. "I understand" then showed the onboarding card and no tile. The requests, in order: `DELETE /me`, then one `POST /join`. No second "wave opened".

### Review, and what the integrator changed before the merge

The reviewer was asked to read this one as an adversary, since it touches who a device is. Verdict: merge after fixes. It found no way for the code to reach an address, a log, a request other than the join, or the device's store.

- **The note could carry the wrong wave** (reviewer). The delete took the wave from what the device last arrived through. A device that joined through one wave and later opened another wave's link would have started over through the second. The wave is now the one the server recorded for the participant, from `GET /me`; the device's own memory of it is used only when the server has not said.
- **The note could be used at another link** (reviewer). If the page load after the delete never happened, the note waited in the tab, and an invite or a wave link opened there next would have joined under the old code. The note is now used only at an address that names no wave and no invite. Opened anywhere else, it is erased and not used.
- **Sentences that said too much** (reviewer). "Delete everything leaves nothing on the device" left out the note's one page load, and the workshop's name, which the home writes back into local storage as it always has. The record and the learning note now say exactly what is where and for how long. The record also says what is new: while that welcome is on the screen, the phone alone is enough to start as that link.
- **A test with a name too big** (reviewer). "Another tab has no note" emptied the storage by hand. It is now named for what it shows, and says why.
- Four tests added: the true wave; a wave link or an invite opened in that tab; offline at "I understand"; the same link joined from another phone in between.
- **A second read by the reviewer** of these changes: merge, both edges closed and no new one. Its one note, a test that named the queued join without checking it, is fixed.
- Found right: every way through the open with a note (no code, a link with the same code, one with another, a stored code, a stored link code); the join through a 200, a taken code, a rate limit and no network; and the reasoning that a fresh code would be wrong for anyone whose code came from their link.

### Open questions

- **After the delete the welcome says nothing about it.** A person who deleted everything sees the first page again and has to trust that it worked. One calm line would help, for example "Everything you sent is deleted." The words would be Marco's.
- **The code stays in the tab** until the tab is closed or reloaded. This is a choice about what stays on the device, and those are Marco's to weigh. The pull request is not merged until he has said yes.

---

## 2026-11-18, Wednesday, night. One open card for every card (pull request 77)

### What and why

Marco tried staging on a laptop and found that the card in front of the stack opened on the left, in place, and flew off when saved, while a tile or a blank card opened in the centre and faded. He said the centre is better and that every card must behave the same (ADR 0027). This is the first of two pull requests: the structure, with fades. The second adds the travelling motions.

Before, there were two pieces. `Stack.svelte` drew its own open card, with `app.cardState` and `app.save()`. `OwnCard.svelte` drew the dialog for tiles and the blank card, with `app.writing` and `app.saveOwnCard()`. Each change since had been checked against one piece and not the other.

### What exists now

- **One component**, `apps/web/src/components/OpenCard.svelte` (the old `OwnCard.svelte`, renamed). Every card opens in it. The parts, in order: the head (the card's area, or an empty label, and the ×); the part that may scroll on a phone (the question or the blank card's title and hint, a rule on a tint, the field, the dictation hint); the counter; a failed save; the row with "Prefer to talk?" and Save. "Not now" is gone.
- **One path in the state** (`apps/web/src/lib/state.svelte.ts`). Three ways in, one way through: `openCard()` for the card in front, `openTile(id)` for a tile, `openOwnCard()` for a new blank card, all through a private `openFor(id, from)`. One way out, `closeCard()`, and one save, `save()`. `app.writing` is the id of the open card, for the card in front too. `app.openedFrom` says what was tapped.
- **What was tapped is lifted.** The card in front, or the tile, gets the class `lifted` (`visibility: hidden`): its place is kept, so nothing moves, and it takes no tap and no focus.
- **The page behind is `inert` for every open card**, on a phone and on a laptop. It used to stay reachable behind the stack's own card.
- **Fades only.** The open card fades in and out where it stands. The state waits the length of the fade (`CLOSE_MS`, 280 ms) before it lets the card go, on a close and after a save; under reduced motion it does not wait. After a save from the stack, the next card comes forward in the stack first, behind the open card, which then fades out. Nothing flies off: `card-exit`, `.slot.exit`, `app.exiting` and `EXIT_MS` are gone.
- **One set of rules** in `app.css` under "the open card". Every `.card.open`, `.stack.answering`, `.loop.answering` rule is gone.
- **The copy file** lost the block "Own card: buttons" and nothing else. Save is "Buttons", "save".

### The two saves, side by side

The brief asked for the differences between the stack's `save()` and `saveOwnCard()`, and what was done with each.

| What                        | `save()` (the stack)                       | `saveOwnCard()` (the dialog)                      | Now                                                                    |
| --------------------------- | ------------------------------------------ | ------------------------------------------------- | ---------------------------------------------------------------------- |
| Which card                  | always the card in front                   | the open one; with nothing open, a new blank card | the open one only; with nothing open, nothing is saved                 |
| Empty text                  | not checked (the button was off)           | refused                                           | refused                                                                |
| Sealing failure             | `CLIENT_SEAL_FAILED`, the draft kept       | the same                                          | the same; the card stays open with its words                           |
| The event and its seq       | `record('answered')`, the round's next seq | the same                                          | the same                                                               |
| The readable copy           | `keepCopy` with the event's id             | the same                                          | the same                                                               |
| The round after             | `withAnswer`                               | `replaySession` from the events                   | `replaySession`; a test proves it equals `withAnswer` card by card     |
| The draft                   | `draft` and `drafts` cleared               | the same, for the card's id                       | the same                                                               |
| "Saved" for a screen reader | through `leave()`                          | directly                                          | directly                                                               |
| The next card and its shown | `showCard()`                               | `showCard()` only when it was the card in front   | `showCard()` when it was the card in front, before the open card fades |
| A store that throws         | `cardState` stuck on `saving`              | `ownSaving` reset in `finally`                    | `saving` reset in `finally`                                            |
| The sync                    | in the background                          | the same                                          | the same: it starts before the open card fades                         |
| The answered card           | drawn flying off (`exiting`)               | none                                              | none: the open card fades                                              |

Why `replaySession` gives the same round as `withAnswer`: both add the card to the answered set and move the seq on by one; a card of the queue is a touch of the round either way; and `deckDone`, which `withAnswer` carries over and the replay works out again, can only differ when the deck is done, and then the round is over too and the next one is replayed from scratch.

### How to verify

1. `npm run check`: 655 tests, exit 0.
2. `npx vitest run apps/web/test/state.test.ts -t withAnswer`: the round after each save equals what `withAnswer` gave.
3. On a laptop at 1280 by 800: Tab to the card in front, Enter. The open card is in the centre over the dimmed page, the card's slot is empty. Esc: the ring is back on the card. Enter, type, Save: the next card has the ring and the tile is on the right.
4. On a phone (staging, not a preview): tap the card in front. It opens in the same framed box as a tile's card, the area and × at the top. `docs/device-tests.md` parts 1, 1b, 3, 4, 4b, 6 and 7b have the steps.

### Decisions made on the way

- **The fade is waited for in the state**, not in the component, so a close and a save go out the same way. Before, the dialog faded on a close and vanished at once on a save.
- **The dictation hint keeps a flag of its own for the card in front** (`frontHint`), set by `showCard`. `hintOpen` is now what the open card shows: on opening it is the card in front's flag, and closed for any other card. "Got it" on the first card holds for it the next time it opens.
- **Set aside does nothing while a card is open.** The page behind is inert anyway; the state says it too.
- **Opening a tile while a card is open does nothing.** It used to close the stack's card first. The page behind cannot be reached now.
- **The open desk may scroll as a whole** (`overflow-y: auto` on `.open-desk`), because the hint is on every card now and a short laptop window might not fit the field, the hint and the row.
- **The open card on a phone keeps the class `sheet`**, as the place to write did, and its own rules come after the sheet's in the stylesheet. A test checks the order, since the two weigh the same.

### Looked at in a browser

A local development server with no API, a code written into the browser's storage by hand, the browser pane's emulation (which counts as a touch phone below 768 pixels): the card in front open at 375 by 667, at 375 by 553 with the hint open, at 1280 by 800 with the hint open, and a blank card at 390 by 844. The layout is as described above. A desktop browser has no keyboard, so nothing here says how it sits above a real one. Marco's phone is the proof.

### Review, and what the integrator changed before the merge

A separate reviewer read the pull request against ADR 0027 and the brief, and compared the one save line by line with both saves on `main`. Verdict: merge after fixes; the one save is sound. The integrator looked at it in a browser against a local server at 1280 by 800 and at 375 by 553: on the laptop every kind of card (the card in front, an answer, a card set aside, a blank card) opened in the same box in the centre with × and "Save", and ×, Esc and the dimmed page each closed it and kept the words.

Changed before the merge:

- **The field was switched off while a card faded** (reviewer). A field that is switched off loses the focus. On a phone the keyboard would have gone down under the card as it faded, and the frame would have jumped. The field is never switched off now; what is typed during a save or a fade is not taken. × and "Save" are off meanwhile.
- **Esc and Tab stopped working after "Prefer to talk?"** (builder and reviewer). The button takes itself off the card when pressed, the focus fell to the page, and the keys were heard on the card only. Now "Prefer to talk?" and "Got it" put the focus in the field in the same press, which also keeps a phone's keyboard up, and the keys are heard on the window: Esc closes from anywhere and Tab comes back into the card.
- **The sync started after the fade** (reviewer), 280 milliseconds later than on `main`. It starts before the fade again.
- **A card set aside that has come round was drawn twice** (reviewer) when opened from its tile: in the open card and in the stack. What is lifted is now decided by which card is open, not by where it was opened from, so the tile and the card in front are both lifted. After a save from the stack this also means the next card is drawn at once, behind the open card as it fades, and no longer pops in after it.
- **A tap during a set-aside could undo it** (reviewer). While the card in front is on its way out, a card opened on a laptop left the set-aside unrecorded. Nothing opens during that third of a second now.
- **A save that failed half-way left the card standing** (reviewer). Once the event is written the card is answered, and the open card goes whatever happens after; left standing, a second "Save" would have recorded the answer twice.
- **A blank card could keep its words as a draft** (reviewer) when the screen changed under its save. The words of a card being saved are never kept for the next time.
- **The thank-you card's focus** (reviewer). Saved from a tile, the last card of the deck left the focus on the tile. The thank-you card takes it, from the stack and from a tile alike.
- **A test's name said more than it showed** (reviewer): "the same round" is checked for every card of a round but its last, whose save starts the next round. The name says so.
- Eight tests added for the above, and one corrected.
- **A second read by the reviewer** of these fixes found one of them wrong. To let the thank-you card take the focus, the open card had stopped giving the focus back whenever the deck was done; so with the thank-you card already standing, a blank card closed left the focus on nothing. It now steps aside only when the thank-you card has come while it was open. The second read also asked for the swipe to tell the stack while its card is on its way out, as the button does, and for the Tab test to send its key in a way only the app's handler can answer. All three are in, with a test each. 655 tests in all.
- Comments in `lib/viewport.ts`, `lib/page-lock.ts` and three editor's notes in the copy file said "place to write". They say "open card".

After the fixes the integrator tried them in the same browser: "Prefer to talk?" and "Got it" left the cursor in the field; Esc closed the card with the focus on nothing; and during the fade after "Save" the field was still on, the next card was already drawn in the stack, and the focus then landed on it.

Left as they are, and named here so nobody has to find them again:

- **× on the card in front now takes 280 milliseconds**, the length of the fade. It was instant. And "Saving…" stays on the button through the fade.
- **On an Android phone a tap on × or "Save" takes the focus from the field**, as a tap on any button does there, so the keyboard goes down as the card fades. It did before this change too. Only a phone can show how it looks.
- **Nothing was seen with a real keyboard.** The rules of ADR 0025 for the framed box rest on the stylesheet tests and on the reviewer's reading.

### Open questions

- **`design/DESIGN.md`** still describes the stack's own open card and the answered card flying off. It is an export of the design canvas and is not edited here.
- **The sizes of the open card are the stack's for every card now**: the question at 27 or 28 pixels where a tile's card had 24, the area at 12 where it had 11. For Marco's eye.
- **The motions of ADR 0027** are the second pull request: opening from what was tapped, closing back to it, and a saved card going to "Your world so far".

## 2026-11-18, Wednesday, night. A motion says where the card went (pull request 78)

### What and why

Marco asked that "the animation should either move the card to the saved list, back to the card stack, or away if dismissed" (ADR 0027). Pull request 77 gave every card one open card, which fades in and out where it stands. This is the second pull request: the motions. Learning note 15 explains the idea, [a motion drawn on top](learn/15-a-motion-drawn-on-top.md).

### What exists now

- **The travelling card**, `apps/web/src/components/TravellingCard.svelte`, mounted in `App.svelte` after the open card and outside it. A fixed box with the card's tint (white with the ink line for a blank card), its corners and a shadow, and nothing inside. `aria-hidden`, `pointer-events: none`, no focus, in the page only while it travels. Over the page and the scrim, under the open card.
- **Which place to which**, `apps/web/src/lib/travel.ts`, plain values in, two rectangles or nothing out:
  - opening from the card in front or a tile: from it to the open card;
  - a new blank card opening or closing: nothing travels;
  - closing without saving: to the card in front, to its tile from 600 pixels, to the pill on a phone (its tile is in the closed sheet);
  - saving: to its tile from 600 pixels, to the pill on a phone. A new blank card too, to its new tile.
  - Set aside is unchanged.
- **The open card never moves.** No rule of the stylesheet moves `.open-card`, `.open-desk` or `.scrim`. The open desk was centred with a `translate`; it is centred by its margins now, in the same place (measured at 1280 by 800: 320, 100, 640 by 600).
- **One plain fact in the state**, `app.savedAs`: the card id a save is recorded under, until the open card has gone. A new blank card has no id until it is saved, so without it neither the tile to land on nor the tile to lift could be found. `World.svelte` lifts that tile while the card fades, as it already lifted the tile of every other card saved.

### How it moves, and what my eye chose

- Position, size and corners in 280 milliseconds (`CLOSE_MS`), with a curve of its own (see the review below), inside the wait the state already makes for the fade. Nothing waits for it, and nothing waits longer than before.
- **Under the open card, not over it.** Over it, an empty coloured box slid across the question and the field. Under it, the open card fades in over the box and out from over it.
- **Its fade** (as changed in the review below): whole from its first frame on every way. Opening, it fades over the last four tenths, as the open card's words come in on it. Closing to the card in front or a tile, it is whole all the way and lands as that shows. Going to the pill, it fades over the last part, since a pill is not a card.
- A tile is measured by the list item that holds it: a tile just added rises 8 pixels into place (`tile-in`), and the travelling card landed 8 pixels low before this.
- The box never stays longer than twice its way (560 ms), in case a page in the background holds its animations.

### How to verify

1. `npm run check`: 686 tests, exit 0.
2. `npx vitest run apps/web/test/travel.test.ts`: the table at both widths; reduced motion; missing rectangles; in the page with `element.animate` and a layout given by hand.
3. Laptop and phones: `docs/device-tests.md`, parts 1, 1b, 3, 4 and 4b, and the Reduce Motion steps.

### Looked at in a browser

A local Vite server on this branch and the local API, in the browser pane, which was hidden the whole time. A hidden pane holds its frames, so the motion was never watched playing. Instead, every animation on the page was paused by script at chosen moments and the travelling card's rectangle and opacity were read, with a few screenshots of the paused frames at 1280 by 800.

- 1280 by 800: the card in front opened (from 46, 105, 400 by 520 to the open desk, 320, 100, 640 by 600), closed by Esc (back to the card in front, which showed again with the focus on it), saved (to the first tile, lifted until the end, then shown with the focus on the next card); a tile opened and closed (from it and back to it, the focus back on it); a blank card opened (nothing travelled) and saved (a white box with the ink line to its new tile, lifted until the end).
- 375 by 667: the card in front opened (to the frame's first guess, 0, 8, 375 by 326), closed by × (back to it), saved (to the pill, 80, 609, 215 by 48, opacity near 0 at the end); a blank card's tile opened from the sheet (from where the tile was, the sheet already gone) and closed (to the pill, the focus on the pill).
- 375 by 553 and 390 by 844: the card in front opened to the frame, the field with the focus; at 390 by 844 closed by the dimmed page, back to the card. A blank card opened and closed: nothing travelled.
- Not seen: reduced motion (the pane cannot ask for it; the tests do), a real keyboard, a real phone, the motion at its real speed.

### Decisions made on the way

- The press is heard on the window in the capture phase, so it is measured before the tile's or the card's own handler opens the card.
- The open card's rectangle is taken after `tick()`, as the field takes the focus: the root has the frame by then. On a phone that is the first guess of what the keyboard will leave; the box lands there, and the open card then follows the keyboard as before.

### Open questions

- **On an iPhone, a saved card goes to the pill while the keyboard is still up**, and the pill is under the keyboard: the box may go behind the keyboard. Marco's phone will show it; the device script asks him to note it.
- **On Android the keyboard shortens the page**, so the card in front can be smaller while the keyboard is up than once it has gone down. A card closed may land on the smaller card and the card then grows. Only a phone can show it.
- **The word**: "travelling card" is in the glossary now.

### Review, and what the integrator changed before the merge

A separate reviewer read the pull request as an adversary and traced every row of the brief's table. Verdict: merge, with two small fixes. It found the layer well kept apart: hidden from a screen reader, taking no touch, adding no wait, and doing nothing where a place cannot be measured.

The integrator looked at it in a browser against a local server, stopping the animations at chosen moments and reading where the travelling card was.

- **The motion could hardly be seen** (integrator, and the reviewer's first question). The travelling card and the open card both used the fades' curve, which does nine tenths of its way in the first third of its time. Measured on a laptop, opening: after 60 milliseconds the travelling card had gone 71 hundredths of its way and the open card was already 71 hundredths there, on top of it. The eye got a card popping up in the centre with a shadow sliding in under it. Closing was the same the other way round, with the travelling card half see-through for the part where it moved most.
  - The travelling card now has a curve of its own that spreads the way over the 280 milliseconds.
  - The open card comes in late and goes early: clear for the first 45 hundredths of an opening, gone after the first 40 of a closing. It still only fades; it never moves.
  - The travelling card is whole from its first frame.
  - Measured again, opening: at 100 milliseconds the travelling card is half way and nothing is on top of it; at 160 it is nearly there and the words begin to come; at 240 it has landed and is fading under them. Closing: the words are gone by 110 milliseconds and the card is seen going back. On a phone the same, from the card in the stack up to the box above the keyboard, and on a save down to the pill.
  - With reduced motion nothing travels, so the open card has nothing to wait for: it keeps the plain fades.
- **A card could fly off the bottom of the window** (reviewer). On a laptop the column "Your world so far" can be longer than the window, and a tile far down it is under the fold. Where either place is wholly off the screen, nothing travels now.
- **A scrollbar that takes room** (reviewer; Windows and Linux). The page stops scrolling under an open card, the scrollbar goes, and the page grows 15 pixels wider, so a card landed beside its place. The room for the scrollbar is now kept (`scrollbar-gutter: stable`). Not seen on Windows; a Mac's scrollbars take no room.
- **"To the first tile on the right"** in the device script was true of a first answer only. It says "its tile".
- Left as they are: pressing Esc within a quarter of a second of opening replaces one travelling card with the next, and may show a pop for a frame; and whether the last frame of a landing ever shows the card twice or not at all can only be seen at real speed.
- Tests: the fade's test rewritten for the new rule (whole from the first frame, never dimmer then brighter), one added for a place off the screen, the stylesheet test of the open card's two keyframes (opacity only, and when).
- **A second read by the reviewer** of the retiming: merge, no defect. It traced that the card is never nowhere: what was tapped is lifted and the travelling card is drawn before the next frame, and on a closing the travelling card covers the time between the open card's words going and the card showing again. It asked for one more test, that a tile under the fold really sends nothing travelling in the page, which is in. 688 tests in all.
- Named by the second read, and left: where a scrollbar takes room, the strip kept for it is not dimmed while a card is open. And a new blank card, which nothing travels to, now shows the dimmed page alone for the first eighth of a second before it fades in.

### Closed here

Pull request 79's open question. Marco opened "What does the street smell like?" on his iPhone after the field lost the question as its name, and Safari no longer offered his address: "No, it is gone."

## 2026-11-18, Wednesday night. The field is not named by the question; "Prefer to talk?" stays put (pull request 79)

### What

- `apps/web/src/components/OpenCard.svelte`: the field of a card of the deck is named "Write an answer", not by the question. It carries `autocomplete="off"`, `data-1p-ignore` and `data-lpignore="true"`. "Prefer to talk?" is always in the row and opens and closes its hint. The hint has no title of its own.
- `apps/web/src/app.css`: three rules for the hint's title are gone.
- Seven tests changed. Still 655.
- `docs/adr/0027-one-open-card.md` gains the two points. `docs/screen-map.md`, `docs/device-tests.md` (part 1, step 4, a new check; part 6, what VoiceOver says), and one editor's note in the copy file.

### Why

Marco tried the open card on his iPhone, the first time on a real phone, and sent a picture.

**Safari offered to fill the answer with his address.** The card was "What does the street smell like?". The bar above the keyboard said "AutoFill Contact" and showed his home address. One tap would have put it in the answer. An answer must never hold a name or an address by accident: that is the first rule of this project.

**"Prefer to talk?" went away when its hint opened.** The button gave way to the hint, by design. Marco read it as the button disappearing.

### How Safari decides, as far as is known

Safari looks at the words that label a field and guesses what belongs in it. "Street" reads as an address. The field's label was the question itself, because that was good for a screen reader.

The standard switch, `autocomplete="off"`, does not help: Apple's own page says Safari ignores it and leaves the choice to the person's settings ("Improving AutoFill experiences for your forms", developer.apple.com). The same page says Safari reads the label a field is tied to.

So the fix takes the question out of the field's label. The question is still the name of the dialog, which a screen reader says first.

### How to verify

1. `npm run check`: 655 tests, exit 0.
2. On an iPhone, staging: open the card "What does the street smell like?" (area Making). The bar above the keyboard offers no "AutoFill Contact", no address and no name. Try "What do the neighbors complain about?" too.
3. Tap "Prefer to talk?": the hint opens above it, the button stays. Tap it again, or "Got it": the hint closes.

### Decisions made on the way

- **The field's name is "Write an answer".** The words are already in the copy, as the line on the closed card. No new words in Marco's file.
- **`autocomplete="off"` is set all the same.** Other browsers honour it, and it costs nothing.
- **Two marks for password managers.** 1Password and LastPass each read an attribute that says "leave this field alone". They fill names and addresses too.
- **The hint lost its title.** With the button staying, "Prefer to talk?" would have been on the screen twice. The button is the title now, and the hint is one line shorter above the keyboard.
- **No new decision record.** ADR 0027 lists the parts of the open card; it gains the two points with their date.

### What nobody here could verify

Whether Safari now keeps quiet. There is no iPhone and no simulator on this machine. If Safari still offers, it is reading the heading above the field, not the field's own label, and the next step is larger: it would mean changing how the question sits next to the field.

Nine of the 120 questions hold a word a contact card has: street (twice), job (three times), home, company, neighbors, and "too old for the job".

### Review, and what the integrator changed before the merge

The reviewer of the open card read this one. Verdict: merge after fixes.

- **Two sentences in the docs were left untrue** (reviewer): the screen map's row for the open card, and TalkBack's step in the device script, still said the field is named by the question.
- **The hint was never read out when "Prefer to talk?" opened it** (reviewer). The press sends the focus to the field at once. The hint is now part of the field's description while it is open, so a screen reader says it after the field's name. It was so before this change too; a button that stays made it plain.
- **The hint is a named group, not a landmark** (reviewer). A landmark inside a dialog is noise for a screen reader.
- **The button points at its hint only while the hint is in the page.**
- **The test that pins the rule is wider** (reviewer): the field has no name, id, title, placeholder or label, and nothing it is described by holds the question.
- **Not done, and why.** The reviewer offered to put the question into the field's description, so a screen reader is sure to say it. That would tie the question to the field again, which is what Safari may read. Whether VoiceOver and TalkBack say the dialog's name when the focus lands in the field is for the phone test; the device script now asks to note it.

### Open questions

- Marco's phone, for the check above.
- A person can still turn the suggestion on or off for themselves: Settings, Safari, AutoFill, "Use Contact Info". The app cannot.
- The reading pass that removes names before anyone reads the answers (the privacy policy, "Who sees what") is the last line of defence, and stays.

## 2026-11-19, Thursday. The page is never empty, and no request waits for good (pull request 80)

### What and why

On 19 November the first open of a production link on Marco's phone gave a page with nothing on it until he reloaded. Once the app's script runs, the page always shows the header and "Loading", so the script did not run. The page as served had nothing in it until then: an empty `#app` and one script. If that script failed, stalled or threw, nothing showed, nothing said so, and nothing tried again. The cause is still not known. ADR 0028 makes the next one visible, and in the commonest case lets it mend itself. Learning note 16 explains the browser's side: [what a page shows before its script](learn/16-what-a-page-shows-before-its-script.md).

A second gap was found by reading: `api()` had no time limit, so "Loading" could stay as long as the browser waited.

### What exists now

- **The page's own first screen**, in `apps/web/index.html`, inside `#app`: `div.app.boot`, with `header.topbar`, `.lines` and `span.name` ("World Builder"), and `main.text` with `p.muted`, "Loading…", as the app's own loading screen draws it, and a second paragraph, `p.muted.late`, the text of `CLIENT_NOT_STARTED`. (Since the review: "Loading" and the second paragraph are new; at first there was one line, hidden eight seconds.) Only `div`, `header`, `main`, `span` and `p`. No inline script, no `style`, no `on...`.
- **The late line waits fifteen seconds** (eight before the review), by the stylesheet alone (`apps/web/src/app.css`): `visibility: hidden`, and an animation that starts after 15 seconds and ends on `visibility: visible`. A screen reader does not read the late line before it shows. The reduced-motion block leaves it alone on purpose: a delay is not motion. "Loading" shows from the start.
- **The name does not move.** The page's header uses the app's classes. Two rules more: on a phone the room of the organizer's line is kept empty, since the app's first frame at a workshop's address has the organizer under the name and the header centres its lines; from 600 pixels the laptop header, which the app switches to before its first paint, with the room of the laptop's larger organizer.
- **`apps/web/public/boot.js`**, loaded `<script async src="/boot.js">`. At the window's `load` (or at once, if the page has already loaded) it looks for `.boot` in `#app`. Gone: the app started. Still there: if the tab's session storage has no `wb:reloaded`, it sets it and calls `location.reload()`. Storage refused on read or write: no reload. It asks the network for nothing and logs nothing.
- **`apps/web/src/lib/boot.ts`**, called by `main.ts`: takes the page's screen out of `#app`, mounts the app, then forgets `wb:reloaded`. If the mount throws, `#app` is put back as the page had it, the mark is kept, and the error goes on: `boot.js` then still finds the screen at `load`, and the reload happens once and not in a loop.
- **A time limit on every request**, `apps/web/src/lib/api.ts`: `REQUEST_TIMEOUT_MS` (15 seconds), with an `AbortController` and a timer, cleared once the body has been read. The sync request that carries the outbox passes `SYNC_TIMEOUT_MS` (60 seconds), for its body of up to `MAX_REQUEST_BYTES` on a small phone line. A request over its limit returns `CLIENT_SYNC_FAILED` with status 0, exactly as a request the network refused.
- **The new client code** `CLIENT_NOT_STARTED` (in `packages/contracts`, from the integrator), with its line in `copy.md` and its entry in `docs/runbook.md`. `CLIENT_SYNC_FAILED` in the runbook names the limits.
- **"Delete everything" after a lost answer** (from the review): `AUTH_CODE_UNKNOWN` on the delete wipes the device as a delete that worked does, in `deleteMe`, `apps/web/src/lib/state.svelte.ts`.
- 32 tests more, 720 in all: `apps/web/test/boot.test.ts` (the page, the stylesheet read as text, `boot.js` run against a stand-in window, the module, `main.ts` read as text), five in `api.test.ts`, two in `sync.test.ts`, six in `start-over.test.ts`. No existing test changed.

### How to verify by hand

1. `npm run check`: 720 tests, exit 0.
2. `VITE_WB_ENV=staging npm run build --workspace=apps/web`. In `apps/web/dist/index.html` the module script is in the head, the page's screen in `#app`, and `<script async src="/boot.js"></script>` at the end of the body. `dist/boot.js` is the file in `public/` as it is, and `dist/sw.js` lists `boot.js` in its precache.
3. On staging, in Chrome on a laptop: `docs/device-tests.md`, part 9. Block the app's script in the developer tools and reload: the name and "Loading", one more load of the page, then the line after fifteen seconds.
4. On a phone: an ordinary open looks as before (part 9, the first two steps).

### What the builder saw on the built page

A throwaway static server (not in the repository) served `apps/web/dist` with the single-page fallback and the site's Content Security Policy, and could answer the app's script with the page itself, with a 404, or never. Chrome without a window was driven over its debugging protocol. No warning of the policy in any run.

- **The script answered with the page once, then normally**: the page was asked for twice, then the app started (the welcome); the second load kept `#p=...` in the address until the app read it; the mark was gone after the start. The same with a 404 in place of the page.
- **The script answered with the page every time**: the page was asked for exactly twice, never a third time. The name alone; the line hidden at 7.5 seconds and shown at 10. The mark set, the address still with its `#p=...`.
- **The script never answered**: the page was asked for once and did not reload, since `load` never came. The line hidden at 7.5 seconds and shown at 10.
- **An ordinary open**: the page loaded once, the welcome.
- **The name's place**, measured on the page's screen and on the app's "Loading" (an API held open): 24 by 19.4 at 375 and 390 wide, 36 by 22 at 756 wide, the same on both. Before the organizer's room was kept, the name sat 7.6 pixels lower on a phone than in the app.
- **A request held open**: "Loading" for 15 seconds, then the browser closed the request and the app went on to the welcome.
- **Blocking the script in the developer tools**, with the service worker already installed: one reload, then the line. So part 9 of the device tests works on a laptop that has opened staging before.

### Decisions made on the way

- **The organizer's room is kept on a phone.** The brief asked for no organizer line and a name that does not move. On a phone the two disagreed: the header centres its lines, and the app's first frame at a workshop's address has two. The page keeps the second line's room empty, with padding; no tag and no word added. At an address that is not a workshop the name moves the other way, by the same amount; that page has no organizer, and no participant link goes there.
- **The laptop header from 600 pixels**, for the same reason: the app is the laptop page before its first paint.
- **A body stopped by the limit is the request stopped.** A body that is not JSON still reads as no body, as before; only a read the limit stopped goes to the failure. A stub that ignores the signal, as the tests' stubs do, is never failed by a timer, so no existing test changed meaning.
- **The new section of `copy.md` carries a draft mark**, `[placeholder]`, as the file's own rules say for words that are still a draft, and an editor's note that the words are in `index.html` too. Marco deletes the mark when the words are final. (He approved the words of the review round on 19 November 2026, "Yes, final", and the mark is gone; see below.)
- **The build log entry is at the bottom**, as this log's own first lines say ("Newest entry at the bottom"); the brief said the top.

### Open questions

From ADR 0028, "What this does not do":

- A stylesheet that stalls: nothing is drawn until it arrives. A stylesheet that fails shows the page unstyled, with the line at once (seen on the built page, with the stylesheet answered 404 and the script failing).
- A script that stalls without failing: no reload; the line after fifteen seconds.
- A browser that draws nothing at all. From now on, a blank page without the app's name means that.
- A device store that never answers: `openStore` still waits with no limit.
- The service worker's reload a moment after a deploy: unchanged.

And from here:

- **"Loading", the sum.** The open waits for its requests before the first screen (`syncOnOpen` in `lib/sync.ts`): a queued join (15 seconds), then GET /me (15), then each batch of the outbox (60 each), one after the other. On a line that answers each just inside its limit that is 15 + 15 + 60 for one batch, 90 seconds of "Loading", and 60 more for each further batch. On a line that answers nothing it is less, since a failure stops the rest: a queued join that fails ends the open's requests at 15 seconds; without one, GET /me fails at 15 and the first batch is still tried, so 75 seconds with an outbox waiting, 15 without. Open: whether the open should give the outbox a short first try, or send it after the first screen.
- The cause of the blank page of 19 November is still not known.

### Review, and what changed before the merge

An independent reviewer read the pull request, and the integrator looked at all three failure cases and two ordinary opens in a browser: they behaved as reported.

- **Nothing tied `main.ts` to `startApp`** (reviewer). With a plain `mount(App, { target })` every test still passed, and the built app would then have sat beside the page's screen and reloaded on every open. A test now reads `main.ts` as text: it imports `startApp`, mounts the app inside it, and calls `mount(` nowhere else. Tried with the plain mount put back: the test failed. Put back as it was: it passes.
- **Eight seconds was too short** (reviewer). The app's script is about 400 kB before compression; on a weak rural line it can take more than eight seconds while nothing is wrong, and a line that says "reload" then makes people throw away a download about to finish. The late line now waits fifteen seconds and its words are conditional: "This is taking longer than it should. If it stays like this, reload the page or open your link again." `docs/device-tests.md` says that on a very slow line the line can still show while the app arrives, and that this is expected.
- **A bare name for many seconds** (integrator). On a weak line the page showed the name alone. The page's screen now carries "Loading…" too, from the start, in the place and with the classes of the app's own loading line, and its words are held equal to "loading" under "App labels" in every workshop's `copy.md`. The page's screen and the app's loading screen are now the same picture. The late line is a second paragraph with a class of its own, `late`, so nothing hides "Loading".
- **From 600 pixels the page's header was 1.2 pixels shorter** than the app's (integrator): the organizer there is 12 pixels, not 11. The wide rule keeps its own room, and the stylesheet test reads both sizes from the organizer's rules.
- **The delete and the new time limit** (reviewer). If the server deleted the participant and the answer was lost or cut off at fifteen seconds, the person saw `CLIENT_SYNC_FAILED`; pressed again, the server answered `AUTH_CODE_UNKNOWN` for a code it no longer knows, that was shown, and the device was never wiped. In the API, `DELETE /me` goes through the same check as every authenticated route: a code that matches no participant of the workshop gets 401 `AUTH_CODE_UNKNOWN` before anything else (or 429 `RATE_LIMITED` once the workshop's minute budget for unknown codes is spent), and the open-workshop check comes after it. So `AUTH_CODE_UNKNOWN` on the delete means the server holds nothing for this code: deleted a moment ago, or never met because the join is still queued on the device. That is what the person asked for, so the device now goes on as after a delete that worked: wipe, forget the workshop, leave the start-over note, load the home. Every other failure shows its line and wipes nothing. The runbook's `AUTH_CODE_UNKNOWN` and the screen map's failure list say so.
- The build log entry has its number, 80.
- **The words are final.** Marco read the new line on 19 November 2026 and approved it: "Yes, final". The draft mark in `copy.md` is gone, the words exactly as above; `grep -c '^\[placeholder\]'` on the copy file gives 0 again.

### What the builder saw after the review

The rebuilt page, the same throwaway server and Chrome without a window.

- **The name and "Loading" do not move** when the app takes over. Measured on the page's screen (the app's script held) and on the app's own loading screen (GET /me held): at 375 wide the name at 24 by 19.4 and "Loading" at 28 by 68 on both; at 800 wide the name at 36 by 22 and "Loading" at 122 by 73.6 on both.
- **An ordinary open** loads the page once, then the welcome.
- **The script held**: one request for the page, no reload. The late line hidden at 14 seconds and shown at 16. "Loading" shown throughout.
- **The script answered with the page every time**: the page asked for exactly twice. The late line hidden at 14 seconds and shown at 16.

### The second read, the integrator's own look, and Marco's devices

- **The second independent read** (after the fixes): nothing to fix before the merge. Each fix was taken out once in a copy and a test noticed each time: `main.ts` without `startApp`, the delete without its new condition, the late line's rule and its fifteen seconds. On the delete it looked for a case where the device is wiped while the server still holds the answers and found one: a changed or mistyped pepper, which makes every code unknown. The runbook's `AUTH_CODE_UNKNOWN` entry says so now. The list of participant texts no longer calls the line a draft.
- **The integrator's look**, in the desktop app's browser against the built page and a throwaway server that can fail the app's script. The first version: the script failing every time, the page asked for exactly twice, the link's value kept, the name shown, the line shown after its wait; the script failing once, one reload and then the welcome, with GET /me sent under the code the link's value makes; the script never answering, no reload. An ordinary open, first and later: one load, no reload. After the fixes, at 375 wide with the script held: the name at 24 by 19.4, "Loading…" shown, the late line hidden with a delay of 15000. One thing learned about the tool: a browser pane that is not shown draws no frames, and a stylesheet animation does not advance without frames, so the wait had to be read after a screenshot had forced one.
- **On staging** (the branch pushed to `staging` before the merge, since `main` now deploys to production): the operations repository's scan passes on the served page, with two scripts and six addresses.
- **Marco, on staging, 19 November.** His first report: "it loads, but it still does the second jump. both on laptop and phone". Then, opening again: iPhone Safari, private and not, no jump; laptop Chrome, no jump; laptop Safari private, no jump; laptop Safari not private, a jump. That is the service worker's update: a device that has opened the app before reloads the page once on its first open after a deploy (ADR 0028, "What this does not do"), and every test of his came minutes after a deploy. The devices that had already taken the update did not jump again; the one that had not, did. No open without an earlier copy jumped, so the page's own reload did not fire on a page whose app started.
- **Open, and asked of Marco the same day:** make that update quiet, so that the new version waits for the next open and no page is reloaded under someone who is writing. A draft is kept in memory only, so on a slow line the reload can take a half-written answer with it.

## 2026-11-19, Thursday, evening. An update waits for the next open (pull request 81)

### What and why

Marco on staging: "it loads, but it still does the second jump". After every deploy, a device that had opened the app before showed the page, then showed it again a moment later. The registration code that comes with `vite-plugin-pwa` reloaded the page the moment a new service worker took over. On a slow line that reload came many seconds in and took a half-written answer with it. ADR 0029: the page registers the worker itself and does nothing when a new one takes over; the new version is what the next open gets. Learning note 10 now explains the update: [the installed app](learn/10-the-installed-app.md).

### What exists now

- **`apps/web/src/lib/offline-copy.ts`**: one function, `keepOfflineCopy`, that calls `navigator.serviceWorker.register('/sw.js', { scope: '/' })`. Nothing where the browser has no worker. A refusal is swallowed. No listener of any kind, no reload.
- **`apps/web/src/main.ts`** calls it where `registerSW({ immediate: true })` was, at the same moment, and no longer imports `virtual:pwa-register`. Not in development, as before: the plugin's development code registered nothing there.
- **`apps/web/pwa.ts`**: the worker's settings are unchanged. The comments say who registers it now, and that `registerType: 'autoUpdate'` is what makes `dist/sw.js` start with `self.skipWaiting(), e.clientsClaim()`, read in the build.
- **The build** no longer has `assets/workbox-window.prod.es5-*.js`, and the worker's precache no longer lists it: one request and one file fewer.
- 7 tests more, 727 in all, in `apps/web/test/offline-copy.test.ts`: the module (registers `/sw.js` at `/`; nothing without a worker; a refusal throws nothing and leaves no unhandled rejection; no listener), `main.ts` read as text, no reload anywhere in `src` and exactly one in `public/boot.js`, no dynamic `import(` in `src`.

### How to verify by hand, on staging: two deploys in a row

`docs/device-tests.md`, part 10. After this change is deployed, each device that had staging before jumps once more, for the last time: its copy still holds the old code. After the next deploy, of any commit, the first open shows no jump and the page keeps working; the page about the app still names the previous commit. The open after that names the new one. A new private tab always gets the newest.

### What the builder saw

Three builds into a folder outside the repository: **old** is `a0ab58e` as on `main` (extracted with `git archive`, built with this worktree's `node_modules`, `VITE_WB_ENV=staging`; script `index-YmhcF-eX.js`, with `workbox-window`); **new-1** is this branch with `VITE_WB_ENV=staging` (`index-lUBfQ5lz.js`); **new-2** is this branch with `VITE_WB_ENV=production` (`index-DCh0_Bf5.js`; the production key makes a different script). A throwaway server served the build named in a file it reads on every request, so a deploy was one word written to that file. It sent Netlify's `cache-control` and the site's Content Security Policy, and refused `/api/*` at the socket, so the app took the API as no network. Chrome 157 without a window, driven over its debugging protocol; a mark set on `window` after the first load tells a reload from none.

1. **new-1, first open**: the page from the network, once (`navigate`); the worker installed and in control at 122 ms; no reload in 10 seconds. "I understand", "Got it": the cards.
2. **new-1, open again**: `navigate`, the page from the copy (the server saw only `/sw.js`), one load, no reload.
3. **Switch to new-2, open.** `/sw.js` held 8 seconds by the server, to leave time to type. The page ran new-1's script. At 3 seconds a card opened and "The street smells of bread" typed. At 10.05 seconds the worker in control changed; the copy then held new-2's script and no longer new-1's. The page was not reloaded (one load, the mark still there at 20 seconds), and the field still held the words.
4. **Open again**: new-2's script, `navigate`, one load, no reload.
5. **A fresh profile, old, then new-1.** The old build's first open: no reload (nothing to update). Switch to new-1 and open: the page ran old's script, and at 3.07 seconds it reloaded itself (`reload`, the mark gone), now with new-1's script. That is the last reload ADR 0029 expects. Then new-2 (step 3 again, `/sw.js` held 5 seconds): new-1's script, "Bread" typed at 2 seconds, the worker changed at 7.05 seconds, no reload, the words still there. Open again: new-2's script, no reload.
6. **The server off**, with the worker from step 4 in control: the workshop's address opened from the copy, new-2's script, the cards.

And one more, not asked: after a deploy, with the old files already dropped, Save on the page left open worked ("1 answered", no error).

### Decisions made on the way

- **Registered at once, not at `load`**, as `registerSW({ immediate: true })` did.
- **`scope: '/'` is written out**, as the plugin's code did; it is also the default for `/sw.js`.
- **Nothing in development**, matched by reading the plugin: its development `registerSW` does nothing at all.
- **`vite-plugin-pwa/client` stays in `apps/web/tsconfig.json`**, and `workbox-window` in the dependencies: nothing fails with them, and the brief says to leave them. Neither is imported any more.

### Open questions

From ADR 0029, "What this does not do":

- A device that holds a copy from before this change reloads one last time, on its first open after this change is deployed. Only testers' devices hold one.
- A fix reaches a device one open later than before.
- Testing a deploy takes two opens, or a private tab.
- The first open ever is as it was.

And from here:

- Between a deploy and a device's next open, the old client talks to the new server. Every deploy during the collection has to accept what the previous client sends.
- `workbox-window` is still a dependency of the package and nothing imports it. Removing it is a separate change, as the brief says.

### The review, and the integrator's own look

- **The independent review** found nothing to fix before the merge. It read the plugin's registration code that the page no longer uses: in this mode it registers, reloads on an update, and does nothing else, so nothing but the reload is lost. It built the client and read the worker: `skipWaiting` and `clientsClaim` run inside the worker, whatever the page does. It looked for a way to leave a device on an old version and found none: an install that fails half-way on a weak line leaves the old worker in control, and the browser asks again on the next open.
- **What an open page may still ask for after an update**: only a typeface, which the browser fetches when it first needs one. The four typefaces keep their names from build to build and are in the new copy. The decision record's point 3 now gives that reason; it said "one script and one stylesheet", which was not the whole of it.
- **Two loose spots in the tests, named by the review.** "Reloads nowhere" looked for `.reload(` only; it now also refuses `history.go(`, `location.assign(` and an assignment to `location.href`. "Adds no listener" looks at the worker container and would not see a listener put on the registration that `register` returns; today's code has none, and the test is left as it is.
- **The integrator's look**, in the desktop app's browser, with two of the builder's builds and a server that swaps them. With the first build's copy on the device, the server was switched to the second build and the workshop's address opened: the page ran the first build's script; ten seconds later the same page was still there, not reloaded (a mark set on `window` right after the open was still set), while the copy on the device held the second build's script. The open after that ran the second build's script. Chrome's engine again, so not a second kind of browser.
- **On staging**, after the first deploy: the served script contains no `location.reload` at all, the worker still starts with `self.skipWaiting(), e.clientsClaim()`, and `workbox-window` is gone from the copy's list.
- **Marco, on staging, the same evening**, on iPhone Safari, laptop Chrome and laptop Safari, in ordinary tabs that had opened staging before. After the first deploy (`7885af8`): "yes, one jump and then nothing", the last reload of the old code on each. After the second deploy (`7e3627b`, a different script): two more opens on each, and "No jump at all". So the update was seen to wait in Safari and on an iPhone as well, by the one who asked for it. What he did not look at, and nobody has on a phone: that the second of those opens ran the new script. The integrator saw that step in Chrome's engine only.

## 2026-12-08, Tuesday. Collection reopened until 9 December (pull request 82)

### What and why

Collection closed by itself after 6 December, on the device and on the server, as built. Two days later one participant wrote to say they had not finished in time, and Marco decided: "reopen it for 24 hours". A closing day is the same for everybody: the app does not know who anyone is, so it cannot be opened for one person.

Looking at how it had closed turned up a fault in the design. The server counts its day in UTC (`todayDay` in `apps/api/src/app.ts`), and a device counts in its own time. So the server stopped accepting at midnight UTC, which was 7 pm Eastern and 4 pm Pacific on 6 December, while devices showed the cards until their own midnight. Answers written in those hours were refused with `WORKSHOP_CLOSED`. The device then showed "This workshop has closed. Thank you. The answers are being read now." and kept the answers. The server never saw them, so nobody can say how many there are. The runbook's entry for `WORKSHOP_CLOSED` had named this very case, an evening in Ohio, and the way out, a `closesDay` one day later than the announced day, as Marco's decision. The notes do not show that the question was ever put to him, and the integrator did not raise it at the go or no-go, where the dates were checked and the hour was not.

### What exists now

- `workshops/rural-manufacturing/workshop.json`: `closesDay` is `2026-12-09`. The build's sync writes it into the workshop's row (`syncWorkshop` updates the row it finds), so the server accepts again once the deploy is through, until midnight UTC at the end of 9 December: 7 pm Eastern that day.
- The words say the same day. In `workshops/rural-manufacturing/copy.md`, nine places: the welcome ("until December 9th 2026"), the paragraph of "About this app" about deleting, the line above the delete button, the trust page's sentence and its variable, the terms' "Ending", the policy's "Until when", the invitation text ("until December 9th"), and one editor's note; and the policy's "Changes" line now ends "8 December 2026", since the policy says a change shows its date. `docs/participant-texts.md` carries the same texts and the same changes. No other word was touched.
- Three tests held the old day and now hold the new one: the reminder built from the workshop folder, the status tool's summary, and the API test that sets its clock to the day after the closing day.
- `docs/runbook.md`, `WORKSHOP_CLOSED`: what "the UTC day" means for a participant, and what was seen on 6 December.

### How to verify by hand

1. `npm run check`: 727 tests.
2. Before the deploy, an empty join is refused as closed, and after it as invalid, which only an open workshop answers: `curl -s -X POST -H 'content-type: application/json' -d '' https://worldbuilder.under-over-through.co/api/rural-manufacturing/join` gives `WORKSHOP_CLOSED`, then `REQUEST_INVALID`. It stores nothing about anyone.
3. In a new private tab, a link opens the welcome again, with "until December 9th 2026".
4. A device that used the app before shows the closing screen once more on its first open, and the cards on the next (ADR 0029): its copy still has the old day. Whatever it had waiting is sent on that first open all the same, because the sync comes before the screen.

### Decisions made on the way

- **The whole of 9 December, not 24 hours to the minute.** The app knows days, not hours. Today, 8 December, would have ended at 7 pm Eastern, under half a day away.
- **The words follow the day.** The terms and the policy promise deleting "until" the closing day; with the workshop open, the delete works again, so the words say 9 December. The right to delete is longer by three days, which is in the participants' favour.
- **The server's hour is not changed in this pull request.** Making the closing day end when it has ended for every participant is a change to the API and wants its own decision. For this window the hour is told to the person: 7 pm Eastern on 9 December.
- **No link is made by the operator for a named person.** Marco asked for a new link to send. A link he sends is a link he knows, and with the database in his hands he could then tie that person to their answers, which the three rules of the invitations exist to prevent. The person's own link from their invitation opens their cards where they left them. If it is lost, Mechanism makes a new set on the invitation page, or the person uses the wave's plain address, which carries nothing personal.

### The review, and what the integrator saw

- **The independent review** found nothing that damages or exposes what is stored, and nothing to fix before the merge. It read the upsert: the build's sync writes the workshop's own settings from the files, of which only `closesDay` differs; it leaves the status alone when it is already open, never touches participants, sessions, events or waves, and deletes nothing. It confirmed that a device with the old day still sends what it has waiting before it shows the closing screen.
- **Its one point for a decision:** this window ends the same way the first did. At 7 pm Eastern on 9 December the server refuses, while a device with the new day shows the cards until its own midnight. Kept as it is, because Marco asked for one day: the person is told the hour, and the other way, `closesDay` on the 10th with the 9th in the words, is put to him.
- **On staging**, with the branch deployed: an empty join answered `WORKSHOP_CLOSED` before the deploy and `REQUEST_INVALID` after it; a link opened the welcome with "until December 9th 2026"; a join, an answer and its sync went through, the page about the app said "until 9 December 2026" above the delete button, and the delete removed the test participant. What was not seen: a device with the old copy showing the closing screen once more; the desktop app's browser had no copy left.

### Open questions

- The answers refused on the evening of 6 December are on their writers' devices. They arrive only if those people open the app again before the window ends. Nobody has been told; that is Mechanism's and Marco's decision.
- For the next workshop: the closing day should end when it has ended everywhere a participant lives, or the words should give the hour.
- After 9 December the words keep saying 9 December, which is then the true last day.
