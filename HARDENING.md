<!-- markdownlint-disable -->

# Hardening Report: plengauer--Thoth/v5.69.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **plengauer--Thoth/v5.69.0** was hardened automatically. 6 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): actions/instrument/deploy/action.yml interpolates expressions directly inside run: scripts. In the "Push" step: `git commit -m "${{ inputs.commit_message }}"`. In the "Enable auto-merge" step: `run: gh pr merge --squash --auto ${{ steps.open-pr.outputs.pull-request-number }}`. Move these values into env: variables and expand them double-quoted.

Locations:

- `actions/instrument/deploy/action.yml:198`
- `actions/instrument/deploy/action.yml:223`

### script-injection (severity: high)

Rule (a): almost every run: step in actions/instrument/deploy-local/action.yml interpolates ${{ inputs.* }}, ${{ github.* }} and ${{ steps.*.outputs.* }} straight into the shell. Examples: `if [ -r '${{ inputs.__repository_level_instrumentation_file_name_override }}' ]`, `elif [ -r "${{ github.workflow }}" ]`, `(ls "${{ inputs.workflows_directory }}"/*.yaml ...`, `echo '${{ inputs.action_version }}'`, `if [ -n "${{ inputs.action_repository }}" ]`, `version=${{ steps.determine-instrumentation-version.outputs.version }}`, `curl ... --header "Authorization: Bearer ${{ inputs.github_token }}" .../users/${{ github.repository_owner }}/...`, `case "${{ inputs.job_level_trace_detail_level }}" in`, `job_level_instrumentation_secret_redaction_strategy="${{ inputs.job_level_instrumentation_secret_redaction_strategy }}"`, and `sed -i 's~'"$repository"'~${{ steps.determine-repository.outputs.repository }}~g'`. This affects the steps Find self, Determine repository/version/version comment, Canonicalize, Find *-level observability, Deploy/Update/Annotate workflow-level, check-suite-level and repository-level steps, Deploy Copilot Setup, Deploy/Configure job-level steps, Annotate instrumentation action versions and Restore blank lines. A workflow name, input or step output can break out of the quoting and run commands.

Locations:

- `actions/instrument/deploy-local/action.yml:99`
- `actions/instrument/deploy-local/action.yml:111`
- `actions/instrument/deploy-local/action.yml:132`
- `actions/instrument/deploy-local/action.yml:143`
- `actions/instrument/deploy-local/action.yml:152`
- `actions/instrument/deploy-local/action.yml:160`

### github-env-injection (severity: high)

actions/instrument/deploy-local/action.yml writes untrusted values to $GITHUB_OUTPUT without `printf '%s' ... | tr -d '\n\r'`. Find self step: `echo path="${{ inputs.__repository_level_instrumentation_file_name_override }}" >> "$GITHUB_OUTPUT"` and `echo path="${{ github.workflow }}" >> "$GITHUB_OUTPUT"`.

Locations:

- `actions/instrument/deploy-local/action.yml:100`
- `actions/instrument/deploy-local/action.yml:102`

### github-env-injection (severity: high)

actions/instrument/deploy-local/action.yml, Determine repository step: the output of `echo '${{ inputs.action_repository }}'`, $GITHUB_ACTION_REPOSITORY or a value parsed from the workflow file is written with `| xargs -I '{}' echo repository='{}' >> "$GITHUB_OUTPUT"` without newline stripping.

Locations:

- `actions/instrument/deploy-local/action.yml:127`

### github-env-injection (severity: high)

actions/instrument/deploy-local/action.yml, Determine version step: `echo '${{ inputs.action_version }}'`, or a value parsed from the workflow file, is written with `| xargs -I '{}' echo version='{}' >> "$GITHUB_OUTPUT"` without newline stripping.

Locations:

- `actions/instrument/deploy-local/action.yml:136`

### github-env-injection (severity: high)

actions/instrument/deploy-local/action.yml, Determine version comment step: `comment='${{ inputs.action_version }}'`, or a comment grepped from the workflow file, is written with `echo "comment=# $comment" >> "$GITHUB_OUTPUT"` without newline stripping.

Locations:

- `actions/instrument/deploy-local/action.yml:147`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection

**Notes:**

I moved every ${{ }} expression out of the run: scripts in the two flagged files and into each step's env: block. Nothing was run or tested; I only re-read the result and searched for leftover expressions.

**actions/instrument/deploy/action.yml**
- The commit message is now passed as `COMMIT_MESSAGE` and used as `git commit -m "$COMMIT_MESSAGE"`.
- The pull request number is now passed as `PR_NUMBER` and used as `gh pr merge --squash --auto "$PR_NUMBER"`.

**actions/instrument/deploy-local/action.yml**
- Every step now takes its inputs, step outputs and github values from env vars (`WORKFLOWS_DIRECTORY`, `SELF_PATH`, `REPOSITORY`, `INSTRUMENTATION_VERSION`, `API_TOKEN`, and so on). `github.repository`, `github.repository_owner` and `github.workflow` are read from the runner's standard env vars.
- Where the values sat inside single-quoted yq or sed expressions and the single-quoted workflow templates written with echo, I closed the quote around the variable (`'"$REPOSITORY"'`). yq and sed get exactly the same text as before, but the shell no longer treats the value as script.
- One upstream quirk is kept on purpose: two steps read an input that doesn't exist (`inputs.check_suite_instrumentation_file_name`, always empty). I mapped it to an env var unchanged rather than fix it.

**Writes to $GITHUB_OUTPUT**
- **Find self:** the path is stripped of newlines with `tr -d '\n\r'` before it is written.
- **Determine repository / Determine version:** the old `| xargs -I '{}' echo key='{}'` lines are gone. The value is captured, leading spaces and blank lines are dropped, the last line is kept, newlines are stripped, and it is written once.
- **Determine version comment:** the comment is stripped of newlines before it is written.

**Behaviour changes to know about**
- If no repository or version is found, an empty output is now written; before, nothing was written. Later steps see an empty string either way.
- If the version lookup finds several deploy steps, only the last match is used. I'm assuming this matches the old behaviour, where several output lines were written and I believe the last one counted, but I haven't confirmed it.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

In actions/instrument/deploy-local/action.yml I changed four `echo path="$workflow_file" >> "$GITHUB_OUTPUT"` writes so they clean the value first. The steps are "Find self" (else branch), "Find workflow-level observability", "Find check-suite-level observability" and "Find repository-level observability". Each now runs `safe="$(printf '%s' "$workflow_file" | tr -d '\n\r')"` and writes `path="$safe"`. I put the new assignment inside the existing `&& ... && break || true` chain, so the loop control flow is the same as upstream's. I read the edited "Find self" line back to confirm the change; the code search index still showed the old text afterwards, so I took that to be out of date. I haven't run the action.

