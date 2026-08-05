# TOML Consumer Cutover Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Publish the action's TOML support to the public `v1` mirror, then switch the existing consumer repository to a new TOML-only PSFNI project and prove the full staging workflow.

**Architecture:** The public action mirror is updated from eng-localization PR #56 without overwriting the mirror-only stale-lease fix already on mirror `main`; its bundle is rebuilt from the combined source and the movable `v1` tag advances only after verification. The existing consumer repository creates/reuses `toml-consumer-sim` in its workflow, uploads one source plus three translation catalogs in go-i18n TOML, then downloads the same target catalogs.

**Tech Stack:** Bun, TypeScript, esbuild, GitHub Actions YAML, Bash/curl/jq, PSFNI `/api/v1` and `/api/v2`, go-i18n TOML.

## Global Constraints

- Keep the existing GitHub repositories; do not create another repository.
- Create exactly one new PSFNI project: name `TOML Consumer Sim`, identifier `toml-consumer-sim`, source `en`, targets `fr`, `de`, `es`.
- Preserve the mirror-only stale-lease fetch fix from mirror commit `4fe3182`.
- Mirror the action TOML sources from eng-localization commit `a1ed400` (PR #56).
- Do not expose `PSFNI_TOKEN`; project bootstrap runs inside GitHub Actions.
- Remove the consumer JSON catalogs in the same commit that adds TOML catalogs.
- Move `localization-action@v1` only after the combined mirror source builds successfully.

---

### Task 1: Publish TOML-capable public action mirror

**Files:**
- Create: `localization-action/src/file-type.ts`
- Modify: `localization-action/src/api-client.ts`
- Modify: `localization-action/src/flows.ts`
- Modify: `localization-action/src/index.ts`
- Modify: `localization-action/dist/index.cjs`

**Interfaces:**
- Consumes: eng-localization commit `a1ed400`, specifically the four source files above.
- Produces: `localization-action@v1` whose `importFile` accepts `ActionFileType = 'json' | 'csv' | 'toml' | 'xliff'` and whose uploads use format-specific media types.

- [ ] **Step 1: Synchronize source files while preserving the mirror hotfix**

Copy the four TOML-related source files exactly from eng-localization commit `a1ed400`. Do not replace `src/download-flow.ts`; mirror `main` contains commit `4fe3182`, whose pre-checkout fetch is intentionally ahead of the monorepo source.

Expected source seam in `src/file-type.ts`:

```ts
export type ActionFileType = 'json' | 'csv' | 'toml' | 'xliff';

export function inferFileType(pathOrName: string): ActionFileType | null {
  const lower = pathOrName.toLowerCase();
  if (lower.endsWith('.csv')) return 'csv';
  if (lower.endsWith('.json')) return 'json';
  if (lower.endsWith('.toml')) return 'toml';
  if (lower.endsWith('.xliff') || lower.endsWith('.xlf')) return 'xliff';
  return null;
}
```

- [ ] **Step 2: Build the combined standalone bundle**

Run:

```bash
bun run build:action
```

Expected: esbuild writes `dist/index.cjs` successfully. The mirror's standalone TypeScript baseline cannot run `tsc --noEmit` because its published package omits private `@psfni/config`; use the already-green eng-localization PR #56 typecheck plus the mirror bundle build as the source and packaging gates.

- [ ] **Step 3: Verify both changes exist in the bundle**

Run textual checks against `dist/index.cjs` for:

```text
function inferFileType(pathOrName)
return "application/toml"
git fetch origin branchName
```

Expected: TOML inference/media type and the stale-lease remote fetch are all present.

- [ ] **Step 4: Commit and publish mirror main**

```bash
git add src/file-type.ts src/api-client.ts src/flows.ts src/index.ts dist/index.cjs
git commit -m "feat: sync TOML file support from eng-localization"
git push origin HEAD:main
git tag -f v1 HEAD
git push --force origin v1
```

Expected: remote `main` and remote `v1` resolve to the same new commit.

---

### Task 2: Convert the existing consumer repository to TOML

**Files:**
- Create: `l10n-consumer-sim/common/en.toml`
- Create: `l10n-consumer-sim/common/fr.toml`
- Create: `l10n-consumer-sim/common/de.toml`
- Create: `l10n-consumer-sim/common/es.toml`
- Modify: `l10n-consumer-sim/psfni.yml`
- Modify: `l10n-consumer-sim/.github/workflows/l10n.yml`
- Delete: `l10n-consumer-sim/common/en.json`
- Delete: `l10n-consumer-sim/common/fr.json`
- Delete: `l10n-consumer-sim/common/de.json`
- Delete: `l10n-consumer-sim/common/es.json`

**Interfaces:**
- Consumes: `localization-action@v1` from Task 1; existing decoded JSON message identifiers and values.
- Produces: a workflow that idempotently creates/resolves `toml-consumer-sim`, uploads source and target TOML files, then downloads TOML files.

- [ ] **Step 1: Add go-i18n TOML catalogs preserving decoded values**

Represent every message as a quoted table with an `other` field. Example shape:

```toml
["app.welcome"]
other = "Welcome to {appName}"

["app.login.title"]
other = "Sign in to your account"
```

Preserve all eight identifiers and each JSON-decoded string in every locale. Escape embedded quote characters as TOML basic-string escapes; preserve ICU placeholders such as `{appName}`, `{name}`, and `{year}` verbatim.

- [ ] **Step 2: Point configuration at the new platform project and TOML paths**

Replace `psfni.yml` with:

```yaml
project: toml-consumer-sim
base_path: .
files:
  - source: common/en.toml
    translation: '%two_letters_code%.toml'
```

- [ ] **Step 3: Add idempotent project bootstrap and translation uploads**

Insert this step after checkout and before the localization action in `.github/workflows/l10n.yml`:

```yaml
      - name: Ensure TOML consumer project exists
        shell: bash
        env:
          PSFNI_API_URL: ${{ inputs.api_url }}
          PSFNI_TOKEN: ${{ secrets.PSFNI_TOKEN }}
        run: |
          set -euo pipefail
          projects="$(curl --fail-with-body --silent --show-error \
            -H "Authorization: Bearer ${PSFNI_TOKEN}" \
            "${PSFNI_API_URL}/api/v1/projects")"
          if jq -e '.projects | any(.identifier == "toml-consumer-sim")' \
            >/dev/null <<<"${projects}"; then
            echo "PSFNI project toml-consumer-sim already exists"
            exit 0
          fi
          curl --fail-with-body --silent --show-error \
            -X POST \
            -H "Authorization: Bearer ${PSFNI_TOKEN}" \
            -H 'Content-Type: application/json' \
            --data '{"name":"TOML Consumer Sim","identifier":"toml-consumer-sim","source_language_id":"en","target_language_ids":["fr","de","es"]}' \
            "${PSFNI_API_URL}/api/v1/projects"
```

Add this action input beside `upload_sources` and `download_translations`:

```yaml
          upload_translations: 'true'
```

- [ ] **Step 4: Remove the superseded JSON catalogs**

Delete `common/{en,fr,de,es}.json`. Expected repository catalog set: exactly `common/{en,fr,de,es}.toml`.

- [ ] **Step 5: Parse and compare all catalogs**

Use `parseToml` from the eng-localization production package to parse all four files. Compare the resulting identifier→text maps against the JSON maps from consumer `origin/main`.

Expected: eight entries per locale; no missing identifiers; decoded values byte-equal to the previous JSON strings.

- [ ] **Step 6: Commit and update consumer main**

```bash
git add .github/workflows/l10n.yml psfni.yml common docs/superpowers
git commit -m "feat: exercise localization action with TOML catalogs"
git push origin HEAD:main
```

Expected: consumer remote `main` contains the design, plan, workflow bootstrap, TOML catalogs, and no JSON catalogs.

---

### Task 3: Run the staging end-to-end proof

**Files:**
- Runtime verification only; the action may create or refresh remote branch `chore/update-translations` in `l10n-consumer-sim`.

**Interfaces:**
- Consumes: mirror `v1` and consumer `main` from Tasks 1–2, staging URL `https://psfni-api-staging.quytu-nguyen.workers.dev`, existing `PSFNI_TOKEN` repository secret.
- Produces: a successful GitHub Actions run proving project bootstrap plus TOML source/translation upload and TOML download.

- [ ] **Step 1: Dispatch the workflow**

```bash
gh workflow run l10n.yml \
  --repo trung-persefoni/l10n-consumer-sim \
  --ref main \
  -f api_url=https://psfni-api-staging.quytu-nguyen.workers.dev \
  -f dryrun=false
```

Expected: a new `workflow_dispatch` run appears for `main`.

- [ ] **Step 2: Watch the run to completion**

```bash
run_id="$(gh run list \
  --repo trung-persefoni/l10n-consumer-sim \
  --workflow l10n.yml \
  --branch main \
  --event workflow_dispatch \
  --limit 1 \
  --json databaseId \
  --jq '.[0].databaseId')"
gh run watch "${run_id}" \
  --repo trung-persefoni/l10n-consumer-sim \
  --exit-status
```

Expected logs:

```text
PSFNI project toml-consumer-sim already exists
```

or a successful create response on the first run, followed by:

```text
Resolved project "toml-consumer-sim"
upload_sources: 1 file(s)
upload_translations: 3 file(s)
download_translations: 3 file(s) written
```

- [ ] **Step 3: Verify remote refs and output format**

Confirm:

```text
trung-persefoni/localization-action main == v1
trung-persefoni/l10n-consumer-sim main contains common/en.toml
trung-persefoni/l10n-consumer-sim main does not contain common/en.json
```

If the action creates a translation PR, inspect its diff: it may normalize TOML formatting but must contain only `.toml` catalog changes and decoded message values must remain equivalent.
