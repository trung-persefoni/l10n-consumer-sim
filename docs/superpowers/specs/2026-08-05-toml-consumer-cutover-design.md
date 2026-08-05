# TOML Consumer Cutover Design

## Goal

Exercise the public localization action's TOML import/export path from the existing `trung-persefoni/l10n-consumer-sim` repository against a new PSFNI project dedicated to TOML. No new GitHub repository is created.

## Mirror synchronization

`trung-persefoni/localization-action` remains the standalone public mirror of `packages/github-action`. Synchronization starts from the mirror's remote `main`, preserving its mirror-only stale-lease fix. The TOML changes from eng-localization PR #56 are overlaid onto the mirror's source, then `dist/index.cjs` is rebuilt from that combined tree. After verification, mirror `main` is updated and the movable `v1` tag is advanced to the same commit.

## Consumer cutover

The existing consumer repository switches to a new PSFNI project named `TOML Consumer Sim`, with identifier `toml-consumer-sim`, source language `en`, and target languages `fr`, `de`, and `es`. Its catalog mapping becomes:

```yaml
project: toml-consumer-sim
base_path: .
files:
  - source: common/en.toml
    translation: '%two_letters_code%.toml'
```

All four local catalogs (`en`, `fr`, `de`, `es`) are represented as go-i18n TOML: one quoted table per dotted message identifier and an `other` string containing the message text. The JSON files are removed in the same commit, creating a clean format cutover in the repository.

The workflow first ensures `toml-consumer-sim` exists: list visible projects, create it only when absent, then run the action. This idempotent bootstrap uses the existing dispatch `api_url` and `PSFNI_TOKEN` secret, making a fresh staging environment reproducible without exposing credentials. The workflow also enables `upload_translations`, seeding the new project with the existing fr/de/es values before download and avoiding source-language fallbacks on the first run.

## Data flow

1. The workflow lists PSFNI projects and creates `toml-consumer-sim` only when its identifier is absent.
2. GitHub Actions resolves `localization-action@v1` to the synchronized mirror commit.
3. `upload_sources` infers `toml` from `common/en.toml`, uploads with `Content-Type: application/toml`, and creates/updates the TOML file in `toml-consumer-sim`.
4. `upload_translations` parses and uploads `common/{fr,de,es}.toml` against that source file.
5. `download_translations` builds each configured target from the TOML adapter and writes TOML bytes back to the same paths.
6. The existing action flow creates or refreshes `chore/update-translations` only when downloaded content differs.

## Error handling

- An unsupported catalog extension fails in the action before any API request and names the rejected path.
- TOML syntax errors fail the import rather than falling back to JSON.
- Missing target catalog files remain optional under the existing upload-translations behavior.
- Project bootstrap treats an existing `toml-consumer-sim` identifier as success and creates exactly one project when absent; an API or authorization failure stops the workflow before catalog uploads.
- The consumer workflow continues to receive its API URL by manual dispatch and its PAT from `PSFNI_TOKEN`; no credentials are added to the repository.

## Verification

- Mirror: build the standalone action bundle; verify `dist/index.cjs` contains TOML inference and the existing stale-lease fetch; compare mirrored TOML source files to PR #56; move `v1` only after the build succeeds.
- Catalogs: parse all four consumer TOML files with the production `parseToml` implementation and assert identifiers and decoded values match the previous JSON catalogs.
- End to end: dispatch `.github/workflows/l10n.yml` against `https://psfni-api-staging.quytu-nguyen.workers.dev`; require creation or reuse of `toml-consumer-sim`, successful action resolution of that project, one source upload, three translation uploads, and three TOML downloads.

## Non-goals

- Creating another GitHub repository.
- Reusing or modifying the existing PSFNI `sample` project.
- Creating more than the single dedicated `toml-consumer-sim` PSFNI project.
- Changing the action's generic `application/octet-stream` download response.
