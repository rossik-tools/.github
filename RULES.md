# Rossik Tools - Organization Working Rules

> Applies to EVERY repo in github.com/rossik-tools. Changes to this document only via PR approved by Filip.
> Status: 2026-12-02, Version 1.6

## 0. Guiding principle

We work like a professional IT company: structured, traceable, clean.
**We never copy blindly. We build step by step and understand what we build.**
Existing systems (intranet, Lovable tools) are references and sources of ideas - not copy templates.

## Language policy

**Everything inside this organization is written in English**: code, comments, commits, PRs,
issues, READMEs, docs, migrations. No exceptions. Conversations outside GitHub may happen in
any language; the moment something lands in a repo, it is English.

## 1. WHERE - Structure

| Rule | Concrete |
|---|---|
| One module = one repo = one subdomain | orgchart -> orgchart.rossiktools.com, fleet -> fleet.rossiktools.com |
| Repo names | English, lowercase, short: `portal`, `orgchart`, `fleet-monitor` |
| Mandatory files per repo | `README.md` (what it is, how to deploy), `AGENTS.md` (rules for AI sessions), `docs/` for decisions |
| Database | Supabase. Each module touches ONLY its own table prefix. Foreign prefixes are off-limits - even read access only by agreement |
| Secrets | NEVER in code, commits, or chats. Vault (rossik-core) or function secrets. No exceptions |
| Hosting | Cloudflare (Pages/Workers). Deploys only from `main`, never from local working copies |

### Two things every new Worker gets wrong

Both have now cost time in more than one repo, so they belong here rather than
being rediscovered again.

- **Pin `wranglerVersion` in `cloudflare/wrangler-action`.** The action's
  default is 3.90, which predates `wrangler.jsonc` support and fails with
  `Missing entry-point` — which reads like a broken build, not an old tool.
  Hit on the first deploy of it-inventory (14.10.2026), rts-fleet-monitor
  (22.10.2026) and timekeeping (23.10.2026). Pin a version at least a day old:
  a release published that morning fails the supply-chain guard in
  `bunfig.toml`.

- **Set `workers_dev: false` and `preview_urls: false`.** Both default to on,
  and either one publishes a second copy of the app on a `*.workers.dev` or
  preview hostname — *outside* the Cloudflare Access application protecting the
  real domain. The module's own token check should still refuse those requests,
  but that is a second lock, not a reason to leave the door published.

## 2. HOW - Workflow

1. **`main` is sacred.** Always working, always the state that is live. No direct pushes: an organization
   ruleset blocks them (see "Enforcement" below for the one exception and the rollout).
2. **Everyone works on their own branch** (`filip`, `bogdan`, ...). Experiments belong there and are welcome.
3. **Code reaches main only via pull request.** The author may merge their own PR once it is green -
   except for the changes below, which need the approval of a second person, and you do not approve
   your own:
   - database migrations, and anything that changes grants, policies, roles or function rights
   - access control: Cloudflare Access configuration, the Access/auth check files of a module, how
     secrets are read
   - deploy workflows (`.github/workflows/`) and Worker/Pages configuration (`wrangler.*`)
   - this document

   These are the changes where a mistake is not visible on the screen and not caught by a test. For
   everything else, the pull request is the record and the CI gate is the check.
4. **Small PRs.** One PR = one topic. 200 changed lines are reviewable; 2,000 are not.
5. **DB migrations** travel as files inside the PR. They are applied to the database only AFTER the merge, by the module owner. Repo and database must always match.
6. **Commits in English**, format `type(scope): what` - e.g. `feat(leave): telegram webhook`, `fix(orgchart): mobile layout`.
7. **AI work (Claude Code, Lovable) follows the same rules.** The repo's AGENTS.md is binding for every AI session.
8. **Design changes cover every app in one go.** A change to the shared look (logo, tab icon, brand
   colors, anything asked for "across the whole app") goes into EVERY module repo in the same round:
   all of rossik-tools with a web UI, RTS and the intranet, whoever owns the module. Start from the
   full repo list, not from what happens to be cloned locally. Same title in every repo, one PR per repo.
   Module ownership covers logic and data, not the shared design. Legal pages stay with Filip (their
   content is a business matter); DNS needs a developer's GO (section 4).
9. **Before a repo gets a one-person gate, ask whether the other maintainer works on it.** When you set
   up a new repo, or add a rule that only one named person may do a step (approve, merge, enter a
   secret, deploy, run a migration, change production), the AI session pauses and asks the person it
   works for, in about these words:

   > "Will Bogdan be working on this repository as well? If so, on the design only, or on the
   > functionality too? If it is the functionality: with this rule in place, each of those steps
   > waits for you, so his work will take longer. Shall we keep the rule as it is, or give him the
   > same rights in this repository?"

   (In a repo Bogdan sets up, the same question is asked about Filip.) The answer goes into the repo's
   AGENTS.md. A step that needs a particular account, for example a Databricks workspace admin to
   create a service principal, is written as that, not as "only <person>". Both maintainers enter
   secrets and do production steps where they have the access (decided 2026-11-27).

### Enforcement

A rule that the tooling does not enforce is a wish. So:

- One organization ruleset covers every repo: pull request required for `main`, no bypass for admins.
- The second-person approval for the changes listed in rule 3 is enforced through `CODEOWNERS` (both
  maintainers own those paths, so either can approve the other's change).
- Exception: `intranet` receives direct pushes from the Lovable sync. It stays exempt until the
  intranet is retired; nothing else is.
- Until the ruleset and the `CODEOWNERS` files are in place in a repo, the rule applies by agreement.

## 3. WHAT - Definition of Done

A task is done when ALL of this holds - otherwise it is "in progress":

- [ ] Built and verified locally (build passes, core function tested)
- [ ] Security standard met (see section 5)
- [ ] Migrations exist as files in the repo, not only in the database
- [ ] README/docs updated if behavior or structure changed
- [ ] PR created, reviewed, merged
- [ ] Deployed from main and verified live (not just "should work")

## 4. WHEN - Approvals

| Action | Requires |
|---|---|
| Working on your own branch | nothing - full speed |
| Merge to main | PR. Approval of a second person for database, access control and deploy changes (section 2, rule 3) |
| Deploy / publish / DNS change | GO of either developer |
| New domain, new service, new cost | Filip's GO |
| Permission changes (GitHub, Supabase, Cloudflare, Access) | Filip's GO |
| Deleting data or infrastructure | Filip's GO, given explicitly |

Deploys, publishing and DNS: either developer can give the GO, and nobody waits for the other person,
unless the two agreed on it beforehand for a specific step and recorded it in the repo's AGENTS.md
(section 2, rule 9). New domains, services and costs, permission changes, deletions and changes to
this document need Filip's GO (decided by Filip on 2026-12-02, version 1.6).

## 5. Security - minimum standard for every PR touching the database

- RLS on every new table, tenant separation where applicable
- `REVOKE ALL ... FROM anon, PUBLIC` on new tables AND functions (the PUBLIC trap!)
- Role checks NULL-safe (`COALESCE(..., false)`, `IS DISTINCT FROM`)
- Permissions configurable instead of hardcoded, where sensible
- No production data in repos, tests, or chats (GDPR)
- Publicly reachable endpoints (webhooks) need their own auth mechanism, justified in the PR

## 6. WHO - Roles

| Person | Role |
|---|---|
| Filip | Owner and developer. Works on branch `filip` |
| Bogdan | Developer. Works on branch `bogdan` |
| Module owner | named per repo (in its README). Responsible for quality and DB state of the module |

Both developers have the same rights in day-to-day work: approvals, merges, deploys and secrets,
in every repo. New domains, services and costs, permission changes, deletions and changes to this
document need Filip's GO (section 4). Where only one account can do something (for example a Databricks workspace admin
creating a service principal), that is a property of the account, not a rule about the person.

Access for anyone else is granted per repo, never wholesale. New members start with read access.

## 7. Recording decisions

Significant architecture decisions (Why federation? Why Cloudflare?) are recorded as a short note
in the affected repo's `docs/`: what was decided, why, and what the alternative was.
Three sentences are enough. A year from now, nobody remembers otherwise.
