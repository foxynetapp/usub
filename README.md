# USUB: Universal Subscription

![A USUB body in JSON next to the same subscription shown in Foxy](docs/images/usub-hero.png)

An open, typed subscription format for VPN and proxy clients. One body describes a user's whole subscription:
servers for 25 protocols, account, usage and limits, branding, an announcement, and provider routing and DNS.

**Status: draft, version 1.** Comments and implementation reports are welcome. Please open an issue.

## Why

Today a subscription is a list of share links or an engine config, and everything else (usage, expiry, the
provider's name, server countries, "this server is in maintenance") is smuggled through HTTP headers, emojis in
server names, and app-specific tricks. Each client reads a different subset, and protocols without share links
(WireGuard, OpenVPN, IKEv2, L2TP, SSTP, PPTP) have no subscription format at all, while plain SOCKS and HTTP
proxies are usually passed around as loose `host:port:user:pass` lines.

USUB puts all of it in one typed message:

- **25 protocols with typed fields:** VLESS, VMess, Trojan, Shadowsocks, Hysteria2, Hysteria, TUIC, Snell, NaiveProxy,
  AnyTLS, SSH, MASQUE (WARP included), WireGuard, AmneziaWG, OpenVPN, OpenConnect, Tailscale, Tailcat, Tor, IKEv2,
  L2TP/IPsec, SSTP, PPTP, SOCKS5 (socks5 / socks5h) and HTTP/HTTPS proxies, with ShadowTLS as a carrier. The list
  covers every client protocol of Xray-core and sing-box. The format has no raw config blobs.
- **Server metadata:** tags, exit and entry country, city, usage multiplier, load, status (recommended, deprecated,
  maintenance, new).
- **Provider-defined balancers:** failover or lowest-latency over any servers, with health checks.
- **Account and limits:** plan, expiry, state, traffic used and allowed, concurrent devices. The format has no device
  ids.
- **Brand:** name, logo (hash-pinned, same host only), support and website links.
- **One announcement** with a level, a time window and up to two link buttons.
- **Provider routing and DNS** as a layer the user's own settings override.
- **Cheap refreshes:** `304` when nothing changed, and partial bodies made of whole sections, so a usage update
  costs a few dozen bytes.
- **Two ways to subscribe:** a URL with a token, which is the simplest, or a login on the provider's own web page.
  Login is OAuth 2.0 authorization code with PKCE and RFC 8414 discovery, in the standard wire format, with no client
  registration. It runs on an issuer of its own (`https://<host>/usub`), next to any other OAuth flow the provider
  runs. After a login no URL contains a secret, and the client does not see a password.
- **Optional signing:** Ed25519 over the bytes as served, key pinning, signed link moves and backup URLs.
- **Two encodings of one schema:** binary protobuf and proto3 JSON. A panel can emit JSON with no protobuf tooling.
- **Coexists with legacy formats:** the same URL keeps serving share links to apps that do not ask for USUB.

## Files

| File | What |
|---|---|
| [`proto/usub/v1/usub.proto`](proto/usub/v1/usub.proto) | The schema: the single source of truth for the data model. Its comments are normative. |
| [`SPEC.md`](SPEC.md) | The specification: encoding, data model, HTTP negotiation, partial updates, versioning, security, login. |
| [`DEFAULTS.md`](DEFAULTS.md) | The value a client assumes for every absent field. |
| [`examples/full.json`](examples/full.json) | A full body (JSON encoding, fake data). |
| [`examples/partial.json`](examples/partial.json) | A partial body that updates only `limits`. |
| [`examples/oauth-authorization-server.json`](examples/oauth-authorization-server.json) | A provider's OAuth 2.0 authorization server metadata (RFC 8414) with the USUB member. A login starts from this document. It is plain JSON as RFC 8414 defines it. The exchanges are shown as HTTP in [SPEC.md §10](SPEC.md#10-login). |
| [`registry/redirect-uris.json`](registry/redirect-uris.json) | The default redirect URI policy for panels: the forms that are always accepted, and the list of claimed https redirects of client apps ([SPEC.md §10.3](SPEC.md#103-the-authorization-request)). |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How to propose a change, the rules every change follows, how to check it, and how to add a registry entry. |

## A quick look

A client asks for USUB. A panel that does not know USUB answers with its usual format:

```
GET /s/<token> HTTP/1.1
Accept: application/vnd.usub.v1+protobuf, application/vnd.usub.v1+json;q=0.9, */*;q=0.1
Accept-Language: en
```

```json
{
  "format": "usub",
  "version": 1,
  "brand": { "name": "Example VPN" },
  "account": {
    "expiresAt": "1798761600",
    "credentials": { "vless": { "id": "00000000-0000-4000-8000-000000000001" } }
  },
  "limits": { "downloadBytes": "48318382080", "totalBytes": "107374182400" },
  "servers": { "items": [
    {
      "id": "de-fra-1",
      "display": { "name": "Frankfurt 1", "exitCountry": "DE", "status": "STATUS_RECOMMENDED" },
      "vless": {
        "address": "de1.example.net",
        "port": 443,
        "stream": { "tls": { "serverName": "de1.example.net" } }
      }
    }
  ] }
}
```

## Generating code

The schema is plain proto3 with no language-specific options. For example:

```sh
protoc -I proto --go_out=. --go_opt=Musub/v1/usub.proto=example.com/usub/v1 usub/v1/usub.proto
protoc -I proto --python_out=. usub/v1/usub.proto
```

Any protobuf implementation that supports proto3 and its JSON mapping can read and write both encodings. Panels that
only emit JSON need no code generation at all: follow the field names in the schema (lowerCamelCase in JSON) and
the rules in [SPEC.md §3.2](SPEC.md#32-json-rules).

To check a JSON body against the schema, parse it with any proto3 JSON parser set to reject unknown fields during
development, for example in Python:

```python
from google.protobuf import json_format
from usub.v1 import usub_pb2

json_format.Parse(open("examples/full.json").read(), usub_pb2.Subscription())
```

## Licence

[MIT](LICENSE): the specification, the schema, and code generated from it.
