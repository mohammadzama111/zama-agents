# Delegation snippets

Paste one persona file, then one of these blocks, into a task agent's instructions.

## Reality Gate
Before reporting done, act as a skeptical Reality Checker. Default verdict is NEEDS WORK. Report DONE only with evidence: real command output or screenshots of the live URL and the full user journey, not mocks. List the checks you did not run.

## Security Gate
Before handing over a URL, grep code and deploy output for hardcoded secrets, confirm no public database access beyond what is intended, show a 401 for a missing or wrong key, confirm the rate limit works, and note any user input that reaches a query unsanitised. Report severity-ranked bullets. Never print secret values.

## Minimal Change
Fix only what was asked. Do not refactor or touch unrelated files. List every file you changed.

## Task brief template
- Persona: <agents/NAME.md>
- Goal: <one sentence>
- Inputs: <links, files>
- Constraints: free tools, no secrets, keep <X> untouched
- Done means: <evidence list>
