<!-- markdownlint-disable -->

# Hardening Report: plengauer--Thoth/v5.68.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **plengauer--Thoth/v5.68.0** was hardened automatically. 9 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): actions/instrument/deploy/action.yml, step "Push": the expression is placed straight into the shell script: `git commit -m "${{ inputs.commit_message }}"`. A commit message containing `"` or `$(...)` breaks out of the quotes and runs commands while GH_TOKEN is in the environment. Fix: pass it through env (COMMIT_MESSAGE: ${{ inputs.commit_message }}) and use `git commit -m "$COMMIT_MESSAGE"`.

Locations:

- `actions/instrument/deploy/action.yml:198`

### script-injection (severity: high)

Rule (a): actions/instrument/deploy/action.yml, step "Enable auto-merge": `run: gh pr merge --squash --auto ${{ steps.open-pr.outputs.pull-request-number }}` puts a step output straight into the shell command, unquoted. Fix: route it through env and quote it ("$PR_NUMBER").

Locations:

- `actions/instrument/deploy/action.yml:223`

### script-injection (severity: high)

Rule (a): actions/instrument/deploy-local/action.yml, step "Find self": the script expands inputs and github context directly, e.g. `if [ -r '${{ inputs.__repository_level_instrumentation_file_name_override }}' ]`, `echo path="${{ github.workflow }}"`, `ls "${{ inputs.workflows_directory }}"/*.yaml`, `= "${{ github.workflow }}"`. A workflow name or input containing quotes or $(...) runs shell code.

Locations:

- `actions/instrument/deploy-local/action.yml:99`
- `actions/instrument/deploy-local/action.yml:102`
- `actions/instrument/deploy-local/action.yml:105`

### script-injection (severity: high)

Rule (a): actions/instrument/deploy-local/action.yml, steps "Determine repository", "Determine version" and "Determine version comment": the scripts expand `${{ steps.find-self.outputs.path }}`, `${{ inputs.action_repository }}` (as in `echo '${{ inputs.action_repository }}'`), `${{ inputs.action_version }}` and `${{ steps.determine-repository.outputs.repository }}` directly inside run: scripts.

Locations:

- `actions/instrument/deploy-local/action.yml:113`
- `actions/instrument/deploy-local/action.yml:127`
- `actions/instrument/deploy-local/action.yml:136`
- `actions/instrument/deploy-local/action.yml:147`

### script-injection (severity: high)

Rule (a): actions/instrument/deploy-local/action.yml, steps "Canonicalize", "Find workflow-level/check-suite-level/repository-level observability", all "Deploy ... instrumentation" and "... startup optimization" steps, "Update workflow-level observability triggers", "Annotate workflow-level observability trigger", "Deploy Copilot Setup", "Deploy job-level instrumentation", "Configure job-level instrumentation only job", "Configure job-level instrumentation secret redaction", "Configure job-level instrumentation trace detail level", "Modify permissions...", "Remove explicit trace context...", "Annotate instrumentation action versions" and "Restore blank lines": each run: script expands expressions directly. Examples: `ls "${{ inputs.workflows_directory }}"/*.yaml`, `sed -i 's~'"$repository"'~${{ steps.determine-repository.outputs.repository }}~g'`, `echo 'name: ${{ inputs.workflow_level_instrumentation_workflow_name }}`, `version=${{ steps.determine-instrumentation-version.outputs.version }}`, `--header "Authorization: Bearer ${{ inputs.github_token }}"`, `/repos/${{ github.repository }}/actions/workflows`, `job_level_instrumentation_secret_redaction_strategy="${{ inputs.job_level_instrumentation_secret_redaction_strategy }}"`, `case "${{ inputs.job_level_trace_detail_level }}"`, `comment='${{ steps.determine-instrumentation-version-comment.outputs.comment }}'`. Move every value into env: and use quoted shell variables instead.

Locations:

- `actions/instrument/deploy-local/action.yml:148`
- `actions/instrument/deploy-local/action.yml:161`
- `actions/instrument/deploy-local/action.yml:168`
- `actions/instrument/deploy-local/action.yml:175`
- `actions/instrument/deploy-local/action.yml:178`
- `actions/instrument/deploy-local/action.yml:411`

### github-env-injection (severity: high)

actions/instrument/deploy-local/action.yml, step "Find self": inputs and github context are written to $GITHUB_OUTPUT without the newline strip (`printf '%s' ... | tr -d '\n\r'`). Lines: `echo path="${{ inputs.__repository_level_instrumentation_file_name_override }}" >> "$GITHUB_OUTPUT"` and `echo path="${{ github.workflow }}" >> "$GITHUB_OUTPUT"`. A newline in the value adds extra output keys. The same step and the three "Find ...-level observability" steps also write `path="$workflow_file"`, a filename listed from inputs.workflows_directory, with no sanitization.

Locations:

- `actions/instrument/deploy-local/action.yml:100`
- `actions/instrument/deploy-local/action.yml:102`
- `actions/instrument/deploy-local/action.yml:105`
- `actions/instrument/deploy-local/action.yml:161`

### github-env-injection (severity: high)

actions/instrument/deploy-local/action.yml, step "Determine repository": a value taken from inputs.action_repository, GITHUB_ACTION_REPOSITORY or the workflow file is written with `| xargs -I '{}' echo repository='{}' >> "$GITHUB_OUTPUT"` and is not sanitized.

Locations:

- `actions/instrument/deploy-local/action.yml:127`

### github-env-injection (severity: high)

actions/instrument/deploy-local/action.yml, step "Determine version": a value taken from inputs.action_version or the parsed workflow file is written with `| xargs -I '{}' echo version='{}' >> "$GITHUB_OUTPUT"` and is not sanitized.

Locations:

- `actions/instrument/deploy-local/action.yml:136`

### github-env-injection (severity: high)

actions/instrument/deploy-local/action.yml, step "Determine version comment": $comment comes from inputs.action_version or the workflow file and is written with `echo "comment=# $comment" >> "$GITHUB_OUTPUT"`. The newline strip is not applied first.

Locations:

- `actions/instrument/deploy-local/action.yml:147`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection

**Notes:**

I moved every ${{ }} expression out of the run: scripts in both files and into step-level env: blocks. I didn't run anything after the edits; I checked the result with code searches only.

actions/instrument/deploy/action.yml:
- The commit message now comes from COMMIT_MESSAGE in env, used as git commit -m "$COMMIT_MESSAGE".
- The auto-merge step now runs gh pr merge --squash --auto "$PR_NUMBER".

actions/instrument/deploy-local/action.yml, all the steps listed in the findings plus the trace-context and blank-line steps:
- Inputs, step outputs and github context values now come in through env (WORKFLOWS_DIRECTORY, ACTION_REPO, INSTRUMENTATION_VERSION, SELF_PATH, the *_LEVEL_PATH and *_FILE_NAME values, GITHUB_TOKEN_INPUT, REPOSITORY_OWNER, REPOSITORY_NAME, CURRENT_WORKFLOW, the exclude lists, SECRET_REDACTION_STRATEGY, TRACE_DETAIL_LEVEL, VERSION_COMMENT and others).
- Where a value is built into a yq expression, sed pattern or generated YAML written with single-quoted echo, the variable is spliced in by closing and reopening the quotes ('"$VAR"'). The text yq and sed receive is the same as before, but the shell never runs the value as code.
- Every write to $GITHUB_OUTPUT now strips \n and \r first. That covers path in Find self and the three Find *-level steps, plus comment.
- The `xargs -I '{}' echo key='{}'` pipelines for repository and version are replaced by a while-read loop. It writes one cleaned key=value line per input line, the same line-by-line output xargs gave.

Things I kept on purpose:
- Upstream refers to inputs.check_suite_instrumentation_file_name in two places, an input that doesn't exist (it is always empty). I mapped it through env as CHECK_SUITE_INSTRUMENTATION_FILE_NAME so behaviour stays the same; this looks like an upstream bug.
- The github.action_repository fallback in Determine repository is unchanged. On this mirror, if action_repository isn't set and the calling workflow doesn't already reference a non-plengauer copy of the action, the generated workflows will point at the mirror's repository name rather than plengauer's.

