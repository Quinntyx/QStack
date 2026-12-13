---
name: harness-verification
description: "Use when a skill names harness-verification or when testing a changed runtime in
  Codex after runtime-verification has selected the evidence tier."
metadata:
  type: procedure
---

# Contract

## Input Contract

- The user flow, revision, evidence tier and permitted effects from runtime-verification Stage 1.

## Output Contract

- Observations from the final build, the steps to repeat them and any boundary that remains
  untested. Return these to runtime-verification Stage 3.

# Entrypoint

1. Run the repository's checks and exercise the affected entrypoint with the user's input.
   Confirm which build and configuration the process loaded. For a Codex change, start a fresh
   session with the intended home and working directory.
2. Record the result and exit status. Capture a trace, screenshot or other evidence when the
   selected tier calls for it. Use only the browser access authorized for this request. If a
   sandbox, permission or missing service blocks the check, report where it stopped.
3. If the flow fails, trace the input to the first incorrect result. Test the suspected cause
   before changing it. When a repair is in scope, add a regression check where the repository
   tests this behavior, fix the cause and repeat the original flow against the new build.
4. Return the observed outcome to runtime-verification Stage 3. Distinguish a test fixture
   from a run against the actual service.
