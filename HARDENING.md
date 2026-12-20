<!-- markdownlint-disable -->

# Hardening Report: plengauer--Thoth/v5.70.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **plengauer--Thoth/v5.70.0** was hardened automatically. 7 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Push' step in the deploy composite action puts an input expression straight into a run: script: `git commit -m "${{ inputs.commit_message }}"` (line 202). The 'Enable auto-merge' step does the same with a step output: `run: gh pr merge --squash --auto ${{ steps.open-pr.outputs.pull-request-number }}` (line 227). Move both values into env: variables and expand them double-quoted.

Locations:

- `actions/instrument/deploy/action.yml:202`
- `actions/instrument/deploy/action.yml:227`

### script-injection (severity: high)

Rule (a): almost every run: step in the deploy-local composite action puts ${{ }} expressions straight into the shell script. Examples: `if [ -r '${{ inputs.__repository_level_instrumentation_file_name_override }}' ]` and `echo path="${{ github.workflow }}"` (Find self). `if [ -n "${{ inputs.action_repository }}" ]; then echo '${{ inputs.action_repository }}'` (Determine repository). `sed -i 's~...~${{ steps.determine-repository.outputs.repository }}~g'` (Canonicalize). `echo '${{ inputs.action_version }}'` (Determine version). `echo 'name: ${{ inputs.workflow_level_instrumentation_workflow_name }}` (Deploy workflow-level observability). `curl ... --header "Authorization: Bearer ${{ inputs.github_token }}" .../users/${{ github.repository_owner }}/...` (the startup optimization steps). `job_level_instrumentation_secret_redaction_strategy="${{ inputs.job_level_instrumentation_secret_redaction_strategy }}"` (secret redaction). `case "${{ inputs.job_level_trace_detail_level }}"` (trace detail level). `version='${{ steps.determine-instrumentation-version.outputs.version }}'` (Annotate). `ls "${{ inputs.workflows_directory }}"/*.yaml` also appears in nearly every step. Move every inputs.*, github.* and steps.*.outputs.* value into step env: variables and expand them double-quoted.

Locations:

- `actions/instrument/deploy-local/action.yml:102`
- `actions/instrument/deploy-local/action.yml:105`
- `actions/instrument/deploy-local/action.yml:107`
- `actions/instrument/deploy-local/action.yml:131`
- `actions/instrument/deploy-local/action.yml:147`
- `actions/instrument/deploy-local/action.yml:158`
- `actions/instrument/deploy-local/action.yml:164`
- `actions/instrument/deploy-local/action.yml:181`
- `actions/instrument/deploy-local/action.yml:202`
- `actions/instrument/deploy-local/action.yml:439`
- `actions/instrument/deploy-local/action.yml:533`

### github-env-injection (severity: high)

The 'Find self' step in deploy-local writes untrusted values to $GITHUB_OUTPUT without stripping newlines: `echo path="${{ inputs.__repository_level_instrumentation_file_name_override }}" >> "$GITHUB_OUTPUT"`, `echo path="${{ github.workflow }}" >> "$GITHUB_OUTPUT"`, and file paths found by listing inputs.workflows_directory. Sanitize each value with printf '%s' | tr -d '\n\r' before writing it.

Locations:

- `actions/instrument/deploy-local/action.yml:103`
- `actions/instrument/deploy-local/action.yml:105`
- `actions/instrument/deploy-local/action.yml:108`

### github-env-injection (severity: high)

The 'Determine repository' step in deploy-local takes a value from inputs.action_repository, GITHUB_ACTION_REPOSITORY or the contents of a workflow file and writes it to $GITHUB_OUTPUT with `xargs -I '{}' echo repository='{}' >> "$GITHUB_OUTPUT"`. Newlines are never stripped.

Locations:

- `actions/instrument/deploy-local/action.yml:130`

### github-env-injection (severity: high)

The 'Determine version' step in deploy-local writes inputs.action_version (or a value parsed from a workflow file) to $GITHUB_OUTPUT with `xargs -I '{}' echo version='{}' >> "$GITHUB_OUTPUT"`. Newlines are never stripped.

Locations:

- `actions/instrument/deploy-local/action.yml:147`

### github-env-injection (severity: high)

The 'Determine version comment' step in deploy-local writes $comment to $GITHUB_OUTPUT with `echo "comment=# $comment" >> "$GITHUB_OUTPUT"`. $comment comes from inputs.action_version or a workflow file, and no tr -d '\n\r' is applied first.

Locations:

- `actions/instrument/deploy-local/action.yml:158`

### github-env-injection (severity: high)

The 'Find workflow-level / check-suite-level / repository-level observability' steps in deploy-local write $workflow_file to $GITHUB_OUTPUT without stripping newlines (`echo path="$workflow_file" >> "$GITHUB_OUTPUT"`). The value is a file path found by listing the directory in inputs.workflows_directory.

Locations:

- `actions/instrument/deploy-local/action.yml:164`
- `actions/instrument/deploy-local/action.yml:171`
- `actions/instrument/deploy-local/action.yml:178`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection

**Notes:**

deploy/action.yml: moved inputs.commit_message (Push step) and steps.open-pr.outputs.pull-request-number (Enable auto-merge) into env vars, now expanded double-quoted. deploy-local/action.yml: took every inputs.*, github.* and steps.*.outputs.* expression out of the run: scripts and put each into its step's env: block (WORKFLOWS_DIRECTORY, SELF_PATH, REPOSITORY, INSTRUMENTATION_VERSION, *_PATH, *_FILE_NAME, INPUT_GITHUB_TOKEN, REPOSITORY_OWNER, GH_REPOSITORY, exclude lists, redaction strategy, trace detail level, version comment and so on). Where upstream pasted a value into a single-quoted yq, sed or echo template, the env var is now spliced in with '"$VAR"', so the generated text matches what upstream produced. Where upstream used a double-quoted context, it is a plain $VAR. GITHUB_OUTPUT writes: Find self and the three Find *-level steps strip \n and \r from each path with printf '%s' | tr -d '\n\r'. Determine repository and Determine version replace 'xargs -I {} echo key={}' with a while-read loop that strips \n and \r from each line before writing. Determine version comment strips the comment before writing it. Upstream behaviour is kept as written, including its reference to the undefined input check_suite_instrumentation_file_name, now mapped through env and still empty.

