<!-- markdownlint-disable -->

# Hardening Report: oxsecurity--megalinter/v10.2.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **oxsecurity--megalinter/v10.2.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action runs.image uses a mutable tag instead of a SHA digest: `image: "docker://ghcr.io/oxsecurity/megalinter:v10.2.0"`. Pin to an immutable digest, e.g. ghcr.io/oxsecurity/megalinter@sha256:<digest> # v10.2.0.

Locations:

- `action.yml:11`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/oxsecurity/megalinter:v10.2.0@sha256:408913d5de428a7a8a82a6dc9693d54dd213c87b4feac997c9288803227a3820, keeping the docker:// scheme and the inline tag.

