# UniHarness Frontend Research Branch Notes

This branch is used by UniHarness to study Hermes WebUI's layout and UX as a reference.

Source repo: `nesquena/hermes-webui`
Fork: `edcth/hermes-webui`
Branch: `research/uniharness-frontend-adaptation`

## Research conclusion

Hermes WebUI is a strong UX reference but should not become UniHarness' frontend codebase.

Use it for:

- three-zone cockpit layout
- rail/sidebar navigation model
- workspace drawer and preview interaction
- live tool/event cards
- approval / clarification cards
- first-run onboarding flow
- mobile/tunnel-first posture

Do not copy:

- Hermes API nouns: session/chat/profile/cron
- Hermes state model
- large monolithic route/UI files
- chat-first architecture for UniHarness v0.1

## UniHarness adaptation rule

UniHarness frontend must speak UniHarness nouns:

```text
workspace -> project -> run -> event -> artifact -> proof -> AAR -> curated memory
```

Not Hermes nouns:

```text
Hermes home -> session -> message -> profile -> tool -> cron
```

## Recommended first slice

Build a minimal v0.1 run-ledger viewer:

- list `projects/*`
- list `runs/*`
- render `run.json`
- render `events.jsonl`
- render `proof.md`
- render `aar.md`

Full dashboard comes later, after the ledger substrate is stable.

Canonical UniHarness research note:

`/Users/ez/UNI/UniHarness/codeStable/research/2026-05-15-hermes-webui-uniharness-frontend-adaptation.md`
