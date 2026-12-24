# scre.me — Build, Publish & Demo Dossier

**Purpose.** A cold-start orientation for any agent picking up scre.me work. It answers three
questions that currently cost every new agent a discovery pass: *what was built*, *how it reaches
the public*, and *where the designs and demos live*. Compiled 2026-09-15 by a Claude Code session
with all three repositories checked out and the live site read directly.

**Authority.** This is an **observation record**, not doctrine. Everything below was verified from
source — repository files, Git history, and HTTP responses from `https://scre.me`. Where a
recorded document disagrees with what was observed, the disagreement is flagged in §5 and left
unresolved. Mirrored to Notion under *scre.me — Platform Hub*. Since 2026-12-21 the Notion page is
the canonical record for repository, deploy path and hosting facts, on Todd's direction; where this
copy differs on those, the Notion page governs.

**Where this file lives, stated precisely.** On this repository's default branch,
`claude/sumyouman-podcast-setup-zw2lrz` (this repository has no `main`), at
`docs/screme-agent-dossier.md`. It reached the default branch when Todd merged PR screme/screme-web#1 on
2026-10-05 at 09:47 UTC. Until then it existed only on `claude/confident-feynman-vks46o`, and this paragraph
said so. ScrumMaster flagged that on its 2026-09-15 run 02 as the same failure mode as C-09, one
repository over, and it was right to.

---

## 1. Orientation in one paragraph

scre.me is the **thesis property** in Todd Colletti's portfolio: an AI-augmented IP orchestration
company whose public site is itself the showcase artifact. The site was designed in **Claude
Design** and built and hardened in **Claude Code**. It is a static site — no build step, no CDN-hosted
app code, though it does load Google Fonts and one icon stylesheet (§2) — of eleven pages plus two substantial
interactive prototypes. It publishes to an **nginx droplet** via **GitHub Actions**. The
commercial wedge it sells is **character-led voice agents for hospitality venues**; **FirstCall**
is the owner-facing app for running them.

---

## 2. What was built — the site

**Live source of truth: `screme/skills-github-pages`** (default branch `main`).

This is the single most important fact in this dossier, because two other repositories look like
candidates and are not. **Proof (2026-09-15):** the body served at `https://scre.me/` and
`index.html` in `skills-github-pages` are the same 19,982 bytes with the same SHA-256,
`2b8f1df93bdd4521…` — not merely similar, identical. Served by `nginx/1.24.0 (Ubuntu)`.

> The repository name is an accident of history — it began as a GitHub Pages training exercise on
> 2026-07-14 (`README.md` still carries the exercise text and Mona the Octocat). The real site was
> built on top of it starting 2026-07-26. Do not be misled by the name or the README.

### Pages (all verified HTTP 200)

| Page | Role |
|---|---|
| `index.html` | Landing. Four-pillar thesis, three-stage plan (Wedge / Engine / Upside) |
| `venue-agents.html` | **FirstCall**, the product: character-led voice agents, the four editions, design-partner program |
| `firstcall.html` | The FirstCall **operator app**, Portfolio edition. Full interactive prototype |
| `live-demo.html` | Three interactive demos in one page (see §4) |
| `platform.html` | The orchestrator, described precisely |
| `territories.html` | Eight territories, one active |
| `investors.html` | The investment case |
| `rights.html` | Human-authorship and chain-of-title protocol |
| `community.html` | Community principles |
| `press.html` | Boilerplate, fact sheet, assets |
| `request-briefing.html` | Five contact paths |

### Design system

**Nocturne** — a compact dark interface language shared across the site and the app prototypes.
Near-neutral blue-grey ground (`#161826`), a single blurple accent (`#9184d9`) used as line, tint
and glow but never as a flood, outlined rather than filled primary buttons, rules that fade to
transparent at their ends, contrast from tonal ramps rather than saturation, elevation as edge
plus ambient darkness. Headings hold weight 500; hierarchy comes from size and space.

Stylesheets: `assets/screme.css` (site), `assets/nocturne.css` (design system),
`assets/firstcall.css`, `assets/tip-ledger.css`.

### Standing engineering policy

**External requests — the intent is none; the site does not meet it.** *Corrected 2026-10-03.*
An earlier version of this section said Inter was self-hosted. **It is not.** Rendering the live
pages shows every one of the eleven loading Google Fonts (a `<link>` for Space Grotesk and
Unbounded, and an `@import` for Inter in `assets/nocturne.css`), and `live-demo.html` loading
Phosphor icons from unpkg. React *is* local, and the prototypes' imagery *is* inline SVG.

*How the wrong claim got here:* it was copied from `sumyouman-my-taken-parasite/docs/technical-framework.md`,
which records fonts being self-hosted in **that** repository's `public/` copy — the retired one.
The change never reached `skills-github-pages`. A record about one repository was read as a fact
about another: the C-08 failure, inside this document. Self-hosting is Todd's call; it is not done.

### Build timeline (from Git history)

| Date | Milestone |
|---|---|
| 2026-07-14 | Repo created as a GitHub Pages exercise |
| 2026-07-26 | Site integrated: pages + the interactive operator console; Tip Ledger demo added |
| 2026-07-27 | Repositioned for fundability — wedge-first structure, evidence labels, five audience funnels; real logo site-wide; **auto-deploy workflow added** |
| 2026-08-06 | Deploy verification hardened |
| 2026-09-01 | **FirstCall merged as demo 02**; six-hourly drift guard added; SpinupWP conflict recorded |
| 2026-09-03 | FirstCall Analytics screen added; two stale evidence rows corrected |

---

## 3. How it publishes — GitHub → DigitalOcean droplet

**Workflow: `.github/workflows/deploy-droplet.yml`** in `screme/skills-github-pages`.
**Manual equivalent: `deploy/deploy-to-droplet.sh`** for a machine with SSH access.

### The path

1. **Triggers** — push to `main` touching `*.html`, `assets/**`, or the workflow itself; a
   schedule (six-hourly at first; **hourly since 2026-09-27**, see §3 *Why the drift guard exists*);
   or manual `workflow_dispatch`. Concurrency group
   `deploy-droplet`, cancel-in-progress.
2. **Gate** — the job is skipped entirely unless the `DROPLET_HOST` repository *variable* is set,
   so the workflow is inert rather than broken in a fork.
3. **SSH** — private key from the `DROPLET_SSH_KEY` *secret*; host key pinned via `ssh-keyscan`.
4. **Web root — pinned since 2026-10-05** to `/var/www/screme/public` as the workflow's default
   (`skills-github-pages#12`); a `DROPLET_WEBROOT` variable overrides it. *What follows is the
   detection the pin replaced, which still runs only if the default is removed:* the workflow
   writes a uniquely-named probe file into every candidate directory under `/var/www`, `/srv` and
   `/usr/share/nginx` that contains an `index.html`, then asks nginx over HTTPS which one it
   actually serves. Probes are deleted immediately. Falls back to the first `root` directive in
   `sites-enabled`.
5. **Rsync** — `./*.html` and `./assets` only, **with no `--delete`**. Server-side files that are
   not in the repo (`legal.html`, `privacy.html`, `terms.html`, the old prototype runtime) survive.
6. **Verify** — fetches `https://scre.me/` and fails the job unless the hero string *"Original
   properties for audiences"* is being served. A deploy into a directory nginx never reads fails
   loudly instead of reporting success.

### Required repository configuration

| Kind | Name | Notes |
|---|---|---|
| Secret | `DROPLET_SSH_KEY` | Private key with droplet access |
| Variable | `DROPLET_HOST` | **Required** — the job skips without it |
| Variable | `DROPLET_USER` | Defaults to `root` |
| Variable | `DROPLET_WEBROOT` | Optional — overrides the pinned default `/var/www/screme/public` (since 2026-10-05) |

### The droplet itself — verified from deploy logs, 2026-09-15

Read from run 64 of the deploy workflow (06:44 UTC), which prints what it finds:

| Fact | Value |
|---|---|
| Host | `143.198.130.132` — DigitalOcean |
| OS | Ubuntu 24.04 (`OpenSSH_9.6p1 Ubuntu-3ubuntu13.19`) |
| Web server | `nginx/1.24.0 (Ubuntu)` |
| Web root (auto-detected by probe) | **`/var/www/screme/public`** |
| Deploy user | `root` |
| Payload | 11 HTML files + 8 assets, 363,496 bytes; verify step passed |

**This is not a SpinupWP-managed server.** SpinupWP's convention is `/sites/<domain>/files/`, and
this project's own `DEPLOYMENT.md` confirms that shape by citing
`/sites/scre.me/files/briefing-requests.jsonl`. The live server uses a conventional
`/var/www/…` layout and accepts `root` over SSH, which SpinupWP disables in favour of per-site
users. A conventional Ubuntu + nginx droplet, in other words — consistent with the owner's
statement that the SpinupWP path was declined.

*Limit of this evidence:* it is inferred from directory layout and login user, not from logging in
and inspecting for a control-panel agent. It rules out the specific SpinupWP Git-deployment
writer; it does not by itself prove that no other writer (a cron, another CI) exists.

*Noted in passing, not a finding:* deploys run as `root` with a key held in repository secrets.
Workable, but a dedicated deploy user owning only the web root would be the smaller blast radius.

### Why the drift guard exists — read this before touching deployment

The six-hourly schedule is not belt-and-braces; it is scar tissue. The workflow's own comments
record the incident history:

- **2026-08-06** — the web root was overwritten with an older export **73 seconds** after a
  verified-good deploy. The site served stale content for weeks because nothing re-checked it.
- **2026-09-01** — it recurred three more times, and the cause was identified: the scre.me site in
  **SpinupWP also has a Git deployment** pointed at `screme/sumyouman-my-taken-parasite`, serving
  that repo's `public/` directory into the same web root. Two writers, one destination.
  - `17:19` — that repo's PR #4 merged → `index.html` replaced
  - `18:33` — restored by the drift guard, unaided
  - `18:42` — this workflow deployed FirstCall; verified good
  - `19:15` — that repo's PR #7 merged → web root **replaced, not merged**: every page and asset
    unique to this site returned 404

The 19:15 event *deleted* rather than overlaid, which means an out-of-band overwrite can take the
site **down**, not merely age it. The drift guard repairs it within hours, but it treats the
symptom.

> **Standing operational rule, from the workflow itself (RETIRED 2026-10-14, see below):** until the second writer is removed,
> **treat any merge in `sumyouman-my-taken-parasite` as an outage on scre.me.**
>
> **The fix as first proposed (wrong mechanism, kept as history):** SpinupWP → the scre.me site → Git deployment → **disable**. This is an owner action
> in an authenticated console; no agent has performed it as of 2026-09-15.

**✅ The standing rule above is RETIRED. The second writer was disconnected on 2026-10-14.**
*Corrected 2026-12-24.* It was a timer on the droplet, `screme-autodeploy.timer`: every 5 minutes it
checked that repository's GitHub Pages payload and swapped its `public/` into the web root. From
record (`DEPLOYMENT.md` in that repository): the timer was disabled at 11:10Z on Todd's
authorization, PR #17's merge at 11:10:19Z did not overwrite the site, and PR #18 (merged 11:58Z)
removed the payload step from both workflows. **Verified
2026-12-24:** `sumyouman-my-taken-parasite#19` merged at 02:30:59Z, and on a 20-second poll scre.me
stayed byte-identical through 02:38:06Z, longer than the timer's 5-minute cycle. The droplet itself
was not re-inspected.
**Don't re-enable the timer or re-add a payload step.**

**History, superseded by the paragraph above.** *Corrected 2026-10-03.* This document said on 2026-09-15 — and again earlier on 2026-10-03 — that
the second writer was gone and the rule retired. **Both were wrong.** On **2026-09-27**, a Claude
session watching on a one-minute poll recorded PR #6 merging in `sumyouman-my-taken-parasite` at
05:06:22 UTC and the scre.me web root being replaced at **05:06:55** — the fourth overwrite
(`skills-github-pages` commit `64a55b1`, which also moved the drift guard from six-hourly to
**hourly**). Six more merges landed in that repository between 2026-09-30 and 2026-10-01; whether
each caused an outage is not on record.

**Measured again 2026-10-05 — the fifth overwrite.** `sumyouman-my-taken-parasite#16` merged at
09:49:16 UTC. On a 20-second poll, scre.me served this repository's `main` byte-for-byte until the
web root was replaced at **09:51:02** (`Last-Modified`), 1 min 46 s after the merge. It was replaced
with the retired design export: a different homepage, and `venue-agents`, `live-demo`, `investors`,
`rights`, `community`, `press` and all four stylesheets returned 404. Todd's manual dispatch of the
deploy workflow (run 297, started 09:56:44) restored it at **09:57:26**. **Outage: 6 min 24 s.**

The earlier conclusion was an inference from the server's directory layout (*The droplet itself*
shows `/var/www/screme/public`, not SpinupWP's `/sites/<domain>/files`). It ruled out one *shape*
of writer and was then read as ruling out *any*. The 09-27 session attributed the writer to the
SpinupWP Git deployment. **That was wrong:** reading the droplet on 2026-10-14 showed it was
`screme-autodeploy.timer`, now disabled. No SpinupWP deployment, webhook or deploy key was involved.

### eagle.scre.me — the FirstCall patron app, on the same droplet

*Verified from source 2026-10-01 and 2026-10-03 by Claude Code, except where marked.*

`eagle.scre.me` resolves to `143.198.130.132` — **the scre.me droplet** — and answers as the same
`nginx/1.24.0 (Ubuntu)`. It is the SF Eagle patron app (class code `BRUC`) plus its API under
`/v1`. It is a second property on one box, which is why no infrastructure record noticed it arrive.

| | |
|---|---|
| **Source** | `screme/sumyouman-my-taken-parasite`, `main`, under `apps/firstcall/`. **Proven by content match:** the live `/legal/terms/`, `/legal/privacy/` and `/manifest.webmanifest` are byte-identical to `apps/firstcall/web/public/` once CRLF line endings are normalized — the CRLFs are the fingerprint of the deploy below. Last commit to `apps/firstcall` was `2b3b8dc` at 2026-10-01 10:27:05Z; every live file carries `Last-Modified` 10:29:22Z. |
| **Deploy path** | **No CI.** `apps/firstcall/deploy/deploy.ps1`, run by hand on a Windows PC: `npm ci` → `npm run check` → `npm run build` → `scp` to `root@scre.me:/tmp/firstcall-deploy` → `setup.sh` on the droplet, interactive. |
| **Targets on the droplet** | Web: **`/var/www/eagle`** (`cp -r`, no delete). API: `/opt/firstcall-api` as systemd `firstcall-api`. nginx site `/etc/nginx/sites-available/eagle.scre.me`; optional basic-auth review mode in `/etc/nginx/eagle-review.d/`. |
| **Overlap with scre.me's deploy** | **`deploy.ps1` shares no directory with it.** scre.me writes `/var/www/screme/public`; eagle writes `/var/www/eagle`. Until 2026-10-14 this same repository also reached scre.me's web root through a droplet timer on every merge to `main`; that timer is disabled (above). |

**But one interaction is real, and one is latent** — read from the workflow code, not observed:

- *Real, harmless:* scre.me's web-root probe (§3, step 4) writes and then deletes a probe file in
  every directory under `/var/www` holding an `index.html`. Sorted, **`/var/www/eagle` is probed
  first** — on every scre.me deploy and every six-hourly drift-guard run.
- *Latent, not harmless — `Inference`:* if the probe ever fails to match, the workflow falls back
  to *"the first `root` directive in `sites-enabled`"*. That directory now holds eagle's site too,
  and `grep -r` file order is unspecified. If it lands on `/var/www/eagle`, the rsync overwrites
  **eagle's `index.html` with scre.me's landing page** — and the verify step still **passes**,
  because scre.me itself is untouched and still serves the hero string. Silent breakage of the one
  property with a live pilot.
- **The fix is one repository variable:** set `DROPLET_WEBROOT=/var/www/screme/public` on
  `skills-github-pages`. It skips both the probe and the fallback. See §6.

**LIVE-01 was real.** The legal pages first entered the repository in `f7b0816`, 2026-10-01
06:48Z — *"Terms and Privacy pages, so first run's links stop 404ing."* The 2026-09-26 Codex review
reporting 404s was correct; the 2026-10-01 deploy fixed it.

---

## 4. Where the designs and demos live

### FirstCall — canonical design source

**`screme/sumyouman-my-taken-parasite`, `docs/firstcall/`.** This is the design record for the
administrative app, and the source of truth for a native build.

| File | What it is |
|---|---|
| `handoff.md` | The full specification — tokens, information architecture, every screen, states, copy, open questions. ~28 KB. **Source of truth for the native build.** |
| `nocturne-design-system.md` | The Nocturne design system readme |
| `FirstCall.dc.html` | The original Claude Design canvas as authored |
| `FirstCall-Demo.dc.html` | The original demo canvas — explainer beside a phone frame |
| `README.md` | How the canvas relates to the live web demo |

**What FirstCall is — Todd's product definition, 2026-09-15.** FirstCall is **one product**: the
venue call agent, the cloud service behind it, and the operator mobile app, together. It ships in
**four editions by operational domain** — Proprietor's, Portfolio, Enterprise-Collection,
Enterprise-Corporation. The site and `handoff.md` do not say this yet; that is open on the board
as its own card, gated on whether the editions are public before pricing settles.

The design record in this folder is the **operator app** component. An ElevenLabs conversational
agent answers a venue's inbound line over Twilio VOIP, carrying that venue's own personality and
operating protocol; the app is what venue management runs it from: tune each room's personality, edit the
agent may answer from, set what it must never handle alone, work the queue of what it could not
close, and manage numbers, routing, plan, notifications, team and branding — across several venues
under one parent group.

- Tagline: *"Hospitality that answers the call."*
- Brief: **iOS and Android.** The prototype is framed iOS (390 × 844, five-item bottom tab bar).
- Tab bar: **Tonight · Calls · Inbox · Agent · More**
- Not yet designed: new-user registration, venue registration, and the "What is FirstCall?"
  overview. These raise a toast in the prototype.

**Critical note for whoever builds it:** the `.dc.html` files and the web port are *design
references*, not production code. The single-file HTML component with an inline-styled React-like
template is an artifact of the design tool, not a recommended architecture. Recreate the designs in
the target codebase's own patterns and wire to the real ElevenLabs/Twilio data model — every venue
name, transcript and number in the prototype is illustrative.

### The web prototypes — `screme/skills-github-pages`

`live-demo.html` (~61 KB) carries **three demos in one page**, all driven by sample data, all
entirely client-side — no call is placed, no account created, nothing leaves the page:

1. **The operator console** (`#demo-console`) — the console behind the voice. Live call list,
   transcript with typing and waveform, answer-source attribution, takeover control, knowledge and
   lost-&-found views, guardrail evidence, and an overview with calls-per-day, request-mix donut,
   hours distribution and latency trace. Scenario: *"Sunday, 4:12pm — beer bust."*
2. **FirstCall** (`#demo-firstcall`) — the owner's app, ported from `FirstCall-Demo.dc.html`.
3. **Tip Ledger** (`#demo-tip-ledger`) — eight iOS screens for tip reconciliation; the app the
   venues close out on.

`firstcall.html` (~13 KB + `assets/firstcall.js`, ~67 KB) is the full-page FirstCall prototype.
Both prototypes drive **every screen from a single state object**, so moving a personality slider
or clearing a follow-up recomputes the rest of the app. The iPhone bezel is a presentation device,
not the product.

### Other design and reference material

`screme/sumyouman-my-taken-parasite/docs/` also holds `active-memory.md` (positioning and
operational state, mirror of the Notion Platform Hub), `technical-framework.md` (how the site is
built and what was hardened), and `ip-schedule.md`.

---

## 5. Conflicts — flagged, not resolved

**C-07 — CLOSED by owner determination, 2026-09-15.** The question was whether Hetzner/SpinupWP
was abandoned for DigitalOcean, or whether both exist for different properties.

**Todd's answer, stated directly and recorded here as authoritative:** *"Hetzner/SpinupWP is old
data, which we selected against proceeding with."* scre.me runs on **DigitalOcean droplets**.
Hetzner and SpinupWP were evaluated and declined. `DEPLOYMENT.md` in
`sumyouman-my-taken-parasite` is therefore **superseded, not parallel** — it documents a path that
was never adopted, and no agent should provision from it.

**⛔ The operational follow-up below was answered WRONGLY — superseded 2026-10-03.** A measured
overwrite on 2026-09-27 showed the second writer was still live then; it was disconnected on 2026-10-14 (§3). The hosting decision C-07 records —
DigitalOcean, not Hetzner/SpinupWP — stands; only this follow-up is withdrawn. Kept as written so
the error is recognizable:

~~**The operational follow-up is now answered too.**~~ The question was whether anything besides the
GitHub Actions workflow can still write to the droplet's web root — specifically the SpinupWP Git
deployment named in the 2026-09-01 incident log. Deploy-log evidence (§3, *The droplet itself*)
shows the live server is a conventional Ubuntu + nginx droplet at `/var/www/screme/public`, not a
SpinupWP-managed one. **The 2026-09-01 second writer is not present on the server serving scre.me
today.** The incident log is history, not a live condition — most plausibly a record of the
transition off the declined SpinupWP path, though that sequencing is inference, not established.

*Residual, and small:* this rules out the SpinupWP writer by the server's shape; it does not prove
no other writer exists. The last 12 scheduled runs (2026-09-12 → 2026-09-15) all succeeded and the
live site was correct at 06:53 UTC on 2026-09-15.

**C-08 — the repo of record is recorded wrong in three places.** The Platform Hub names
`sumyouman-my-taken-parasite` as the deploy repo. ScrumMaster's Live State page names `screme-web`.
`active-memory.md` names the branch `claude/scrme-design-implementation-x4pbuf` in
`sumyouman-my-taken-parasite`. **The live site is served from `skills-github-pages`**, proven by
byte-exact content match. All three records predate the move and none of them names it.

**C-09 — a documented mirror does not exist.** Notion states that scre.me Active Memory is
"mirrored in the repo at `docs/active-memory.md`". That file exists in
`sumyouman-my-taken-parasite/docs/`, **not** in `screme-web/docs/`, which at the time of writing
contained only `podcast-setup-2026-08-06.md`. An agent told to read `docs/active-memory.md` in
`screme-web` will find nothing and may conclude the memory is missing.

**C-10 — `active-memory.md` positioning has drifted from the live site.** The document describes
the thesis as *"Stigma is whitespace / IP is the beachhead / AI collapses the cost / The property
is alive"* with a hero of *"Whole franchises, generated. Aimed where only the bold dare to tread."*
The live site's four pillars and its hero — *"Original properties for audiences traditional studios
overlook"* — are a softer, more fundable register. Both are on record; the site is the newer of
the two. The brand promise *"only those you want will hear"* is carried verbatim in both.

**C-11 — CLOSED by owner determination, 2026-09-15.** `active-memory.md` lists sumYOUman as
sharing "the Hetzner/SpinupWP server (WordPress, Vice theme)". That line is **wrong**, and the
owner has confirmed the correct arrangement (see §8). Headers read on 2026-09-15 agree:
`sumyouman.com` returns `host-header: WordPress.com` with an Automattic `x-hacker` header and an
`_atomic_dca` cache marker; `scre.me` returns a bare `nginx/1.24.0 (Ubuntu)`. **Two separate
stacks, no server in common.** The `active-memory.md` line remains uncorrected at source — it is
an indexed document, flagged here rather than edited.

*Clarification, since the naming invites the error:* SpinupWP is a **server control panel**, not a
host and not WordPress. It manages a VPS rented elsewhere. It has no relationship to
WordPress.com, which is a managed platform run by Automattic. Nothing about the scre.me stack
involves WordPress at any point — it is eleven static HTML files and a folder of assets.

**C-13 — CLOSED by owner action, 2026-09-23.** On Todd's instruction, Claude Code amended the
Routine prompt to the five-surface allowlist and replaced the stale *"Consequence you must handle
on your next run"* section with a note that C-12 is settled (record `updated_at`
`2026-09-23T07:59:39Z`). The Change Feed amendment, then unratified, was left marked unconfirmed; Todd ratified it later
the same day. What
follows is the conflict as it was raised.

*As raised:* **ScrumMaster's Routine prompt still said four surfaces.** Todd extended ScrumMaster's
allowlist from four surfaces to five on 2026-09-15, adding the scre.me Live State page and
closing C-12. The Routine record has not been modified since **`2026-09-15T08:24:26Z`**, and its
prompt still reads *"Exactly four surfaces,"* still lists four, and still carries a section
headed *"Consequence you must handle on your next run"* instructing ScrumMaster to stop writing
to the Live State page and open a card for a decision Todd has already made.

*On the timing, precisely:* the Feed row recording the extension carries `When` = 09:02 UTC but
was itself created at 08:45:21 UTC. A row cannot precede the event it records, so 09:02 is a
narrative timestamp, not an observed one, and **08:45:21 is the hard upper bound on when the
decision was made.** The prompt therefore predates the extension by *at least* 21 minutes — and
has stood unrevised through the six days since. The exact gap is not established and does not
need to be; the ordering is what carries the conflict.

ScrumMaster runs memoryless. The prompt is the whole of what it knows at the start of a run, so
this does not decay quietly: every future Monday it will orient itself to a four-surface
partition and re-raise a closed question. Its own Change Feed row records the extension, but a
row it has not read yet cannot correct a prompt it is already running under.

**Verified from source 2026-09-21** by reading the Routine record directly (`updated_at`, prompt
text, allowlist of four) and both timestamps on the extension row. **Flagged, not fixed** — the
Routine's configuration is not this agent's lane, and a prompt is rewritten only when Todd asks
for it.

---

## 6. Open items for the owner

These wait on the owner — consoles no agent holds, or settings that are Todd's to change. None is
blocked on engineering.

1. ~~Find and disconnect the second writer.~~ **Done 2026-10-14:** it was the droplet's
   `screme-autodeploy.timer`, disabled at 11:10Z on Todd's authorization (§3). Merges in
   `sumyouman-my-taken-parasite` no longer need batching.
2. **Confirm the DigitalOcean droplet inventory** — count, sizes, regions, attached resources.
   Project console: `5c6da413-24b7-4e57-b100-cd8cee6f0ec0`. The scre.me droplet itself is now
   identified (§3); what else sits in that project is not.
3. **Reconcile the deployment runbook** — `DEPLOYMENT.md` should either be superseded by the
   droplet workflow or scoped explicitly to a different property.
4. ~~Decide the FirstCall / Venue Agents altitude.~~ **Decided 2026-09-15:** one product, four
   editions (§4). Todd approved the editions going public on 2026-10-03;
   the site change, `skills-github-pages#13`, is **live since 2026-10-05 05:31Z**; the design record
   followed in `sumyouman-my-taken-parasite#16`, merged 2026-10-05 09:49Z, at the cost of the
   6-minute outage measured in §3.
5. **Choose the native stack for FirstCall** — `handoff.md` is complete and waiting.
6. ~~Update ScrumMaster's Routine prompt to five surfaces~~ **Done 2026-09-23** on Todd's
   instruction (C-13, closed).
7. ~~Set `DROPLET_WEBROOT=/var/www/screme/public`~~ **Done 2026-10-05** — as the workflow's default
   rather than a repository variable (this agent's proxy refuses the Actions settings API), via
   `skills-github-pages#12`, merged 05:31Z. The fallback that could overwrite eagle.scre.me (§3) no
   longer runs. A repository variable would still override the default.

---

## 7. Cross-references

| Surface | Where |
|---|---|
| Live site | `https://scre.me` |
| Site source (canonical) | `screme/skills-github-pages` |
| FirstCall design handoff | `screme/sumyouman-my-taken-parasite` → `docs/firstcall/` |
| Deployment workflow | `skills-github-pages` → `.github/workflows/deploy-droplet.yml` |
| Notion — Platform Hub | *scre.me — Platform Hub (Website, Deployment & Active Memory)* |
| Notion — Live State | *scre.me — Public Site, Repo & Deployment (Live State)* |
| Notion — Memory Index | *SystemOne — Agent Memory Index* |
| Bruce / SF Eagle lineage | Notion — *🤖 Bruce — SF Eagle Phone Agent (ElevenLabs)* |

---

## 8. Infrastructure topology — owner determination, 2026-09-15

Stated directly by Todd and recorded as authoritative. This supersedes any conflicting
description in older documents, which are flagged in §5 rather than corrected at source.

| Property | Host | Registrar | Notes |
|---|---|---|---|
| **scre.me** | DigitalOcean droplet, nginx | Namecheap | Static site, published by GitHub Actions (§3) |
| **sumyouman.com** | WordPress.com Pro Business | **WordPress.com** | Custom **ViceDrk** theme; media-rich and complex. Host *and* registrar — the platform's model effectively requires full integration to work well, so the domain sits with them deliberately. **This exception applies to sumyouman.com only.** |
| **All other domains** | — | Namecheap | Namecheap is the domain repository of record |

**Email and identity:** Google Workspace — Gmail and Google Apps.

**Declined:** Hetzner + SpinupWP. Evaluated, not proceeded with. Any document describing that
stack as the target is describing a path not taken.

**Aspirational, not adopted:** enterprise-level backend infrastructure, deferred until scale
justifies it. Not present in any current system; do not design against it.

---

## 9. The ownership partition — Todd's rule, 2026-09-15

Stated by Todd directly. **Tier-1 authority.** Three parties write in this workspace; each has a
lane; no party writes in another's lane, ever.

| Party | Owns | May write |
|---|---|---|
| **Todd** | **Doctrine** | Anything. Doctrine is Todd's alone — no agent drafts, ratifies, amends or "tidies" it. |
| **Claude Code** | **The repositories** | Repo contents, and the Notion mirrors of repo artifacts it authors — **this page included** |
| **ScrumMaster** | The coordination layer | Five surfaces: Agent Memory Index, The Score, 🧩 Agents & Roles, Claude Tasks board, scre.me Live State — plus append-only Change Feed rows. Nothing else. |

**This page sits in Claude Code's lane.** ScrumMaster indexes it and does not edit it; that is
recorded on the Memory Index. Corrections to it come from a Claude Code session or from Todd.

**When any party finds an error outside its lane**, it does not correct it. It flags it — as a
conflict in a document it owns, or as a card on the board — and the owner decides. A correct edit
in someone else's lane is still a violation, and costs more than the error it fixed: the partition
buys exactly one property, that **the owner of a surface can trust it says what they left there**,
and that property does not survive exceptions.

### Where the rule is enforced

| Party | Enforcement point |
|---|---|
| ScrumMaster | Its Routine prompt — carries the allowlist as an absolute, and a standing instruction to report lane violations, its own included. Brought to five surfaces 2026-09-23 on Todd's instruction (C-13, closed) — it had lagged Todd's decision by eight days. |
| Claude Code | `CLAUDE.md` at the root of each repository. Present in all three: `screme-web` and `skills-github-pages` (merged 2026-10-05 05:31Z) and `sumyouman-my-taken-parasite` (PR #16, merged 2026-10-05 09:49Z, which caused the outage measured in §3) |
| Todd | Nothing to enforce — Todd owns doctrine and may write anywhere |

### Open consequence — flagged, not resolved

**C-12 — CLOSED by owner determination, 2026-09-15.** ScrumMaster created and wrote
*scre.me — Public Site, Repo & Deployment (Live State)*, which the partition's original four-surface
allowlist did not cover, leaving the page unowned. Todd resolved it by **extending the allowlist
from four surfaces to five**, the fifth being that page. ScrumMaster now owns it explicitly rather
than by accident. Nothing was deleted or migrated.

*How this record learned of it:* ScrumMaster appended the closure to the Change Feed, and this
document was corrected from that row rather than from a sweep — **which is the feed doing the job
it was built for**, one rung down from the problem it was built to solve.

*A caution about that row's timestamps, added 2026-09-21:* it carries `When` = 09:02 but was
created at 08:45:21. A row cannot precede the event it records, so `When` here is narrative and
only `Logged at` is observed. An earlier draft of this section quoted 09:02 as fact and derived a
four-minute staleness window from it; both are withdrawn. **When a Feed row's two timestamps
disagree, `Logged at` is the evidence and `When` is the author's account of it.**
