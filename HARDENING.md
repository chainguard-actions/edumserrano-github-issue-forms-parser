<!-- markdownlint-disable -->

# Hardening Report: edumserrano--github-issue-forms-parser/v1.3.6

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **edumserrano--github-issue-forms-parser/v1.3.6** was hardened automatically. 1 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action points to its image with a changeable tag instead of a SHA digest: `image: 'docker://ghcr.io/edumserrano/github-issue-forms-parser:v1'`. Whoever controls the tag can repoint it to a different image. Pin it to a digest instead, e.g. `docker://ghcr.io/edumserrano/github-issue-forms-parser@sha256:<digest> # v1`.

Locations:

- `action.yml:18`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/edumserrano/github-issue-forms-parser:v1.3.6@sha256:b8548c7c3707e0f75f1be987de231f7d36b21c28ad962a1db3d6337a0c5f6048. I kept the docker:// scheme and wrote the tag inline. I used the v1.3.6 tag instead of the floating v1 because v1 now points to a different, newer image (sha256:6765a9c7...), and this mirror is built from upstream v1.3.6. The args were left as upstream had them (Docker argv, so nothing for a shell to inject into).

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

In entrypoint.ps1, the GITHUB_OUTPUT heredoc delimiter used to come from Get-Random, which is not a secure random source. It now comes from [guid]::NewGuid().ToString('N'), so it is random on every run and can't be guessed. The multi-line value is still written unchanged, so the JSON output keeps its format. Nothing was run to test this.

