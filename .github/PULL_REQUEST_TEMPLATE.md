## What this changes

<!-- One or two sentences. Link the change proposal issue if there is one: "Closes #12". -->

## Why

<!-- The problem it solves for clients, panels or users. For an engine option, link the engine's documentation or source. -->

## Checklist

- [ ] The change is additive: no field number or name is changed or reused (removed ones go into `reserved`).
- [ ] Every new message has `reserved 1000 to 1999;`.
- [ ] Every new field states its meaning, whether it is required, and its default in the `.proto` comment.
- [ ] `DEFAULTS.md` lists every new default, and it matches the `.proto`.
- [ ] `SPEC.md` and `README.md` are updated where the behaviour, a count or a list changed.
- [ ] A new field whose absence would change what a client sends defines a `requires` token (SPEC §4.3).
- [ ] Nothing requires a client to identify itself or its device.
- [ ] `protoc` compiles the schema, and the examples parse (see CONTRIBUTING.md).
- [ ] For a registry entry: both association files on `proof_domain` name the app.
