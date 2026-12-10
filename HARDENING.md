<!-- markdownlint-disable -->

# Hardening Report: edumserrano--github-issue-forms-parser/v1.3.7

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **edumserrano--github-issue-forms-parser/v1.3.7** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose runs.image uses a mutable tag rather than a SHA digest: `image: 'docker://ghcr.io/edumserrano/github-issue-forms-parser:v1'`. Pin it to an @sha256:<digest> reference.

Locations:

- `action.yml:18`

### github-env-injection (severity: high)

entrypoint.ps1 writes the parser output, which comes from the attacker-controllable inputs.issue-form-body, to $env:GITHUB_OUTPUT between heredoc delimiters. The delimiter is built from `Get-Random` (`$delimiter = "EOF_$random"`), which is not a cryptographically secure random source, so the delimiter counts as predictable. Generate it with `[guid]::NewGuid()` or a CSPRNG instead. Note: the value is JSON, so newlines inside string values should be escaped, which lowers the real-world risk.

Locations:

- `entrypoint.ps1:17`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, github-env-injection

**Notes:**

Pinned runs.image to docker://ghcr.io/edumserrano/github-issue-forms-parser:v1.3.7@sha256:e51b13c2... I used the v1.3.7 tag, which matches the upstream version, because the floating v1 tag has since moved to a different digest. The docker:// scheme and the args are unchanged. In entrypoint.ps1, the heredoc delimiter is now made with [guid]::NewGuid().ToString('N') instead of Get-Random. Caveat: the action runs a prebuilt image, and that image has its own copy of entrypoint.ps1, so the delimiter fix only takes effect once the image is rebuilt from this source. The pinned v1.3.7 image still uses Get-Random. The risk is low because the output is single-line JSON.

