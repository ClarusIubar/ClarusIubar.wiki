# Profile Metrics Secrets

The scheduled **GitHub Metrics** workflow reads two optional repository secrets.
Open **Settings → Secrets and variables → Actions → New repository secret**, enter
one of the names below exactly, and paste the matching value. Secret values are
never committed to this repository or printed in the generated profile assets.

## `LANGUAGE_PRIVATE_EXCLUDED_REPOSITORIES`

Use this secret only to exclude specific **private** repositories from the
language card. Private repositories are otherwise included. Forks are excluded
separately and do not belong in this setting.

The value is a comma- or newline-separated list of **bare repository names**.

```text
private-repository-name
another-private-repository
```

The same value on one line is also valid:

```text
private-repository-name,another-private-repository
```

Do not use an owner prefix, GitHub URL, wildcard, path, or comment. These are
invalid and the workflow fails safely:

```text
owner/private-repository-name
https://github.com/owner/private-repository-name
private-*
```

If this secret is absent or empty, no private repositories are excluded. The
public `.metricsignore` file is for public `repo:` rules and file `path:` rules;
never place a private repository name there.

## `METRICS_TOKEN`

`METRICS_TOKEN` is the token used by the metrics workflow to read the GitHub
repository list and the tracked file trees. It is needed when language metrics
must include private repositories. When it is absent, the workflow falls back
to the repository `GITHUB_TOKEN`, whose visibility may be insufficient for
private repositories.

Create a fine-grained personal access token for the account that owns the
repositories being measured. Give it access to every repository intended for
the metric and grant **Contents: Read-only**. Keep the token value only in the
`METRICS_TOKEN` Actions secret; never put it in a workflow file, `.metricsignore`,
issue, PR, or Wiki page.

## Verify the configuration

1. Open **Actions → GitHub Metrics → Run workflow**.
2. After it finishes, open `metrics/metrics.languages.json` on the default
   branch.
3. Check `source.privateRepositoriesIncluded` is `true`.
4. Check `summary.privateRepositoriesExcluded` is the expected count.
5. Confirm the JSON contains aggregate counts only: it must not contain private
   repository names, owner/repository addresses, or token values.

For ordinary generated-file exclusions, update `.metricsignore` with a `path:`
rule instead of excluding the entire repository.

## Workflow publication and troubleshooting

The workflow verifies the metrics behavior, generates the JSON and SVG files,
and updates the README cache keys. When generated files change, it stages only
`README.md` and `metrics/`, pushes them to a run-specific branch, opens a pull
request to `main`, and merges the pull request. GitHub then deletes the temporary
branch. If the generated files do not change, the workflow does not create a
branch or pull request.

The `main` branch requires changes through a pull request. A `GH013` rejection
that says changes must be made through a pull request means that a workflow
attempted to push directly to `main`; it does not by itself show that metric
generation failed. Check the earlier **Generate profile metrics** step
separately. The workflow now publishes through a pull request.

If a metrics pull request is still open, the workflow stops and reports it rather
than creating a duplicate. If GitHub rejects pull request creation or merge, the
workflow fails. A merge failure leaves the pull request open for recovery; the
workflow does not report publication as successful.

Generated metrics remain tracked in this repository because the README links to
them. The workflow does not upload Actions artifacts or use Actions caches for
these outputs.

The repository-wide runtime requirement applies to every completed Actions run.
Measure the full run from `run_started_at` to `updated_at`; the elapsed time must
be less than 60 seconds. Do not use the metrics-generation step duration as a
replacement for the full run duration.

### Verified recovery

The failed run
[#41237425262](https://github.com/ClarusIubar/ClarusIubar/actions/runs/41237425262)
passed **Generate profile metrics** and then failed when it tried to push directly
to `main`. GitHub rejected that push because `main` requires a pull request.

On 2026-10-31 UTC, run
[#41238763145](https://github.com/ClarusIubar/ClarusIubar/actions/runs/41238763145)
completed successfully in 47 seconds. The run published its output through
[metrics PR #25](https://github.com/ClarusIubar/ClarusIubar/pull/25), which
merged as `ce5499d399bc1952ec1e6466f17b1957756e0e7b`.
