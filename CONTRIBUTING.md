# Contributing to USUB

Thank you for helping. USUB is a format that many clients and panels implement independently, so every change has
to keep existing implementations working. This page explains how to propose a change and what a pull request
needs.

## Ways to contribute

| You want to | Do this |
|---|---|
| Ask what the spec means, or report a contradiction or typo | Open an issue. Quote the section (`§6.5`) and the sentence. |
| Add or change a field, a protocol, a status code or a rule | Open a **change proposal** issue first, then a pull request once the approach is agreed. |
| List your app's claimed https redirect URIs | Open a **redirect registry entry** issue, or send the pull request directly (see below). |
| Report what happened when you implemented USUB | Open an issue. Implementation reports are the most useful input a draft can get. |

Small fixes to wording, examples or typos can go straight to a pull request.

## Rules every change follows

These come from SPEC §7 and keep old clients and old panels working.

- **Additive only.** A revision may add optional fields, messages, enum values and oneof members. It never changes
  or removes a field's meaning.
- **Numbers and names are permanent.** A field's number is the binary contract and its name is the JSON contract.
  Neither is ever changed or reused. A removed field's number and name go into `reserved`.
- **Vendor range.** Numbers 1000–1999 belong to vendors in every message, and the standard never allocates them.
  Every new message carries `reserved 1000 to 1999;`.
- **Typed fields only.** There is no field for raw engine configuration or native config text (SPEC §5). A new
  engine option gets its own typed field.
- **`requires` tokens.** A new field whose absence would change what a client puts on the wire needs a token
  (SPEC §4.3). An old client that does not know the token then refuses the server.
- **Defaults are written down.** Every new field states its default in the `.proto` comment and in `DEFAULTS.md`,
  and the two agree.
- **No device identification.** Nothing may require a client to identify itself or the device (SPEC §2).
- **Engine facts are checked.** A field that mirrors an engine option names the engine and matches its current
  documentation or source.

## A pull request

1. Edit the schema in `proto/usub/v1/usub.proto` first. Its comments are normative: give each field its meaning,
   whether it is required, its default and its limits.
2. Update `SPEC.md` where the behaviour needs more than a comment, `DEFAULTS.md` for every new default, and
   `README.md` if a feature list or count changes.
3. Add or update an example in `examples/` when you add a message or a protocol.
4. Check that everything still compiles and parses (below).
5. Fill in the pull request template.

Keep the prose plain: short declarative sentences, one term per concept, and the RFC 2119 keywords (MUST, SHOULD,
MAY) only for requirements.

## Checking your change

The schema needs `protoc` (any 3.x or later version) and, for the JSON check, Python with the `protobuf` package.

```sh
protoc -I proto --descriptor_set_out=usub.pb usub/v1/usub.proto
protoc -I proto --python_out=gen usub/v1/usub.proto
```

```python
import json, sys
sys.path.insert(0, "gen")
from google.protobuf import json_format
from usub.v1 import usub_pb2

for name in ("examples/full.json", "examples/partial.json"):
    json_format.Parse(open(name, encoding="utf-8").read(), usub_pb2.Subscription())
json.load(open("examples/oauth-authorization-server.json", encoding="utf-8"))
json.load(open("registry/redirect-uris.json", encoding="utf-8"))
```

`json_format.Parse` rejects unknown fields by default, which catches misspelled keys in the examples. Delete the
`usub.pb` file and the `gen` folder afterwards; they are not part of the repository.

## Redirect registry entries

`registry/redirect-uris.json` lists claimed https redirect URIs (Android App Links, Apple Universal Links) that
panels accept for login (SPEC §10.3). Loopback and private-use-scheme redirects need no entry.

An entry looks like this:

```json
{
  "client_id": "com.example.vpnapp",
  "name": "Example VPN App",
  "redirect_uris": ["https://app.example.com/oauth/callback"],
  "proof_domain": "app.example.com"
}
```

- `client_id` is the reverse-DNS id your app sends.
- Every redirect URI is https, on `proof_domain`, without a query or a fragment.
- `https://<proof_domain>/.well-known/assetlinks.json` and `https://<proof_domain>/.well-known/apple-app-site-association`
  must name your app. A maintainer checks both files before merging.
- An entry only makes your https redirect work. It is not a client registration, and no panel may require one.

## Licence

USUB is published under the [MIT licence](LICENSE). By contributing, you agree that your contribution is licensed
under it too.
