# Universal Subscription (USUB), version 1

**Status: draft.** Schema: [`proto/usub/v1/usub.proto`](proto/usub/v1/usub.proto). Defaults:
[`DEFAULTS.md`](DEFAULTS.md). Examples: [`examples/`](examples/).

USUB is an open format for VPN and proxy subscriptions. One body describes everything a provider wants a client to
know about one user's subscription: servers for 25 protocols, the account, usage and limits, branding, an
announcement, provider routing and DNS. Every field is typed. Any client and any panel may implement it.

The key words MUST, MUST NOT, REQUIRED, SHOULD, SHOULD NOT, RECOMMENDED, MAY and OPTIONAL are to be interpreted as
described in RFC 2119 and RFC 8174 when, and only when, they appear in all capitals.

## Contents

1. [Terms](#1-terms)
2. [Goals and non-goals](#2-goals-and-non-goals)
3. [Encoding](#3-encoding)
4. [Data model](#4-data-model)
5. [No escape hatch](#5-no-escape-hatch)
6. [HTTP](#6-http)
7. [Versioning](#7-versioning)
8. [Security and privacy](#8-security-and-privacy)
9. [Notes for panel authors](#9-notes-for-panel-authors)
10. [Login](#10-login)
11. [Appendix: why two encodings](#11-appendix-why-two-encodings)

## 1. Terms

| Term | Meaning |
|---|---|
| **Provider** | The VPN service. |
| **Panel** | The provider's software that serves subscriptions (or a static host holding a file). |
| **Client** | The app on the user's device that imports and refreshes a subscription. |
| **Subscription URL** | The https URL the client fetches. With a URL token it contains the secret and is a bearer credential. After a login (§10) it holds no secret, and the client fetches it with an access token. |
| **Issuer** | The OAuth 2.0 issuer identifier of the provider's USUB authorization server: an https URL without query or fragment, usually `https://<host>/usub` (§10.2). |
| **USUB authorization server** | The authorization server at the issuer, with its two endpoints. The rules of §10 and §8.8 bind it, and no other OAuth server the provider runs (§10). |
| **Login URL** | The URL of the issuer's authorization server metadata (RFC 8414), usually `https://<host>/.well-known/oauth-authorization-server/usub`. A login starts there (§10.2). |
| **Login** | One authorization by the user on the provider's web page. It yields tokens of its own, which the provider can revoke alone (§10.1). |
| **Access token**, **refresh token** | OAuth 2.0 tokens. The client sends the access token with every fetch of a login's subscription, and uses the refresh token to obtain a new access token (§10.6). |
| **Body** | One `Subscription` message, in binary protobuf or proto3 JSON. |
| **Section** | A top-level field of `Subscription` that has message type (§4.2). Sections are replaced whole. |
| **Entry** | One item inside a section: a server, a routing rule, a DNS server. |
| **Engine** | The protocol implementation a client runs (for example Xray-core, sing-box, WireGuard, OpenVPN, the OS VPN stack). |

## 2. Goals and non-goals

Goals:

1. One body describes a whole subscription for all 25 protocols: VLESS, VMess, Trojan, Shadowsocks, Hysteria2,
   Hysteria, TUIC, Snell, NaiveProxy, AnyTLS, SSH, MASQUE, WireGuard, AmneziaWG, OpenVPN, OpenConnect, Tailscale,
   Tailcat, Tor, IKEv2, L2TP/IPsec, SSTP, PPTP, SOCKS, and HTTP/HTTPS proxies, with ShadowTLS as a carrier. Every
   field is typed.
2. It carries what today is spread over HTTP headers, emojis in server names and vendor tricks: per-server tags,
   exit and entry country, usage multiplier and status; provider-defined failover and balancing; usage, limits and
   expiry; brand; support, panel and renewal links; announcements; link moves and backup links.
3. It is open. Any client and any panel can implement it, and no field is specific to one of them.
4. It coexists with legacy formats. One subscription URL can keep serving base64 links or Xray JSON to other apps
   (§6.2).
5. It evolves without breaking old clients or old panels (§7).
6. A refresh in which nothing changed costs a `304`, and a refresh in which only usage changed costs a few dozen
   bytes (§6.5).
7. A user gets a subscription in the way the provider offers: by pasting its URL, or by logging in on the provider's
   own web page. After a login, no URL contains a secret (§10).

Non-goals:

- **An account API or a login form.** A login yields only tokens for the subscription. Passwords, one-time codes,
  two-step verification, sign-up and payment are handled by the provider's own pages in the browser.
- **Controlling the client.** No field hides settings, forces auto-connect or changes the client's behaviour beyond
  the subscription itself.
- **Device identification (HWID).** The client sends no device id, and the format has no field for one. A panel may
  limit concurrent devices by what it sees on its own servers and report the count in `limits` (§4.8). The client
  gives it no help in identifying a device.
- **Field-level patches.** Updates are a `304`, or a partial body made of whole sections (§6.5).
- **Raw engine configuration.** The format has no JSON passthrough and no native text payloads (`.ovpn`, wg-quick,
  share links). Every option is a typed field (§5).
- **Multi-language fields.** A body is in one language, chosen by `Accept-Language` (§6.6).
- **Theming.** The format carries no brand colours.

## 3. Encoding

### 3.1 Media types

The `.proto` file is the single source of truth. A body is one `Subscription` message in either encoding:

| Media type | Encoding |
|---|---|
| `application/vnd.usub.v1+protobuf` | Binary protobuf. |
| `application/vnd.usub.v1+json` | The proto3 canonical JSON mapping of the same message. |

A conforming client MUST read both. A conforming panel MUST serve at least one and SHOULD serve JSON, which can be
produced without protobuf tooling and read with `curl … | jq`. The major version is in the media type, so a panel can
choose with a substring test on `Accept`.

A login (§10) uses the wire formats of OAuth 2.0: metadata as plain JSON (RFC 8414, §10.2), a form-encoded token
request and a JSON token response (§10.4). These are OAuth documents. They are defined outside the `.proto` and exist
in JSON only.

Every rule in this document holds for both encodings.

### 3.2 JSON rules

proto3 defines the JSON mapping. Where that mapping leaves room, these rules apply:

| proto3 JSON fact | Rule |
|---|---|
| Keys are lowerCamelCase (`exitCountry`); parsers also accept the proto name (`exit_country`). | Emitters write lowerCamelCase. Clients accept both. |
| 64-bit integers are written as decimal strings (`"107374182400"`). | Clients accept a string or a number. Emitters MAY write a number below 2^53. |
| `bytes` are standard base64 with padding. | Clients also accept base64url and missing padding. |
| Enums are their names (`"STATUS_RECOMMENDED"`). | Clients also accept the number. An unknown name is treated as unset and does not fail the parse. |
| A oneof has no discriminator: the key that is present is the choice. | Two keys of one oneof make that entry invalid. |
| Default values are usually omitted. | Absent, `null` and the zero value all mean "not set". Inside a section, a message field that is absent takes the defaults of [`DEFAULTS.md`](DEFAULTS.md). |
| Protobuf JSON parsers reject unknown keys unless told otherwise. | Clients MUST ignore unknown keys. |
| A field rename breaks JSON; a renumber breaks binary. | Both are frozen (§7). |
| Neither encoding has a canonical byte form. | Signatures cover the bytes as served (§8.2). A verifier does not re-serialise the body. |

JSON bodies are UTF-8 without a byte order mark. Duplicate keys make the body invalid.

### 3.3 Sniffing

Binary emitters write fields in number order (every protobuf library does), so a binary body starts with the six
bytes `0A 04 75 73 75 62` (`format = "usub"`). A JSON body is an object whose `format` is `"usub"`. This lets a
client recognise a body served with a generic `Content-Type` (§6.3).

A client recognises authorization server metadata (§10.2) in the same way: it is a JSON object without a `format`
member that has the string members `issuer` and `usub_subscription_url`.

## 4. Data model

The `.proto` comments are normative and give every field's type, limits and default. This section describes the shape
of the data and the client behaviour that goes with it.

### 4.1 Envelope: `Subscription`

| Field | Required | Meaning |
|---|---|---|
| `format` | yes | Always `usub`. |
| `version` | yes | Major version: `1`. |
| `revision` | no | The minor revision the emitter was written against. Informational. |
| `id` | if signed | Stable opaque id of this user's subscription. Pinned with the signing key (§8.2). |
| `issued_at` | if signed | When the panel produced this body. Must not go backwards between signed bodies. |
| `lang` | no | The one language of the body's display strings (§6.6). |
| `base` | in partial bodies | The `USUB-Base` value a partial body was built against; empty in a full body (§6.5). |
| `refresh_interval_secs` | no | How often to refresh. Default 12 h, clamped to 10 min – 7 days. A user's own setting wins. |
| `brand` | no | Name, logo, provider-wide pages (§4.9). |
| `account` | no | The stable per-user part: label, plan, expiry, state, the user's own pages, moves and backups, default credentials (§4.7). |
| `limits` | no | The volatile per-user part: traffic used, allowances, concurrent devices (§4.8). |
| `announcement` | no | At most one message to the user (§4.11). |
| `signing` | no | Keys to pin (§8.2). |
| `servers` | no | `Servers { items }`: the server list, balancers included (§4.3). |
| `routing`, `dns` | no | Provider routing and DNS: the subscription's provider layer, below the user's own settings (§4.12, §4.13). |

A body that fails the `format` or `version` check, or exceeds a hard limit (§8.7), is rejected whole, and the client
keeps what it had. A bad entry is skipped with a note the user can see, and the rest of the body is used.

### 4.2 Scalars and sections

The scalars (`format`, `version`, `revision`, `id`, `issued_at`, `lang`, `base`, `refresh_interval_secs`) are in every
body. Every other top-level field is a section: `brand`, `account`, `limits`, `announcement`, `signing`, `servers`,
`routing`, `dns`.

Every section is a message, so "absent" and "present but empty" differ in both encodings. The server list is wrapped
(`Servers { items }`) for that reason, because a bare repeated field has no presence.

- A section that is present replaces that whole section.
- A section that is absent is unchanged from the state the body was built against (§6.5). For a full body that
  state is empty, so an absent section is empty.
- A section that is present but empty (`{}`) clears that section.

The sections are divided by how often they change: `limits` on most refreshes, `account` rarely, `brand` almost never.
A panel can therefore send only what changed.

### 4.3 `Server`

A server has an `id` (required; stable across refreshes; 1–64 characters of `[A-Za-z0-9._-]`; unique in the list), a
`display`, optional `requires` tokens, and exactly one config, which is a protocol message or a `balancer`.

The id preserves the user's selection, latency history and balancer membership across refreshes. Panels MUST keep it
stable for as long as the server is the same server.

#### `Display`

Every server has one, balancers included.

| Field | Shown as |
|---|---|
| `name` (required), `description` | Title, and one line under it. |
| `tags` | Labels; clients SHOULD let the user filter by them. |
| `exit_country` | The flag: where traffic leaves. |
| `entry_country` | Where the client connects first, when different (a relay): shown as entry → exit. |
| `city` | Next to the flag. |
| `traffic_multiplier` | A "×2" label that the user can sort and filter by. It is for display: the panel does the accounting, and a client MUST NOT estimate usage from it. |
| `load_percent` | Server load, 0 to 100 (a bar or "73%") that the user can sort by. Not set = nothing shown. It is a snapshot from the refresh; the client does not poll for it. |
| `status`, `status_message`, `status_until` | One of recommended, deprecated, maintenance or new. A server has one status; any other label is a tag. |

Countries are ISO 3166-1 alpha-2, upper case. The country fields carry the flag, so a name needs no flag emoji.

Status behaviour, for clients that select servers automatically:

- *recommended* is preferred when latencies are close;
- *deprecated* is used only when nothing else works;
- *maintenance* is skipped by automatic selection and by balancers;
- *new* is only a label: selection treats it as a server with no status.

The user MUST still be able to connect to any server by hand.

#### Configs

| Protocol | Message | Covers |
|---|---|---|
| VLESS, VMess, Trojan, Shadowsocks | `Vless`, `Vmess`, `Trojan`, `Shadowsocks`, with `XrayStream` and `XrayMux` | Transports: raw (with HTTP header obfuscation), WebSocket, gRPC, HTTPUpgrade, XHTTP (all options, XMUX, a separate download path), mKCP. Security: TLS (SNI, ALPN, uTLS fingerprint, pinning, ECH, private CA, versions, suites) or REALITY (with ML-DSA-65). `Sockopt`: TCP Fast Open, MPTCP, keep-alive, congestion control, domain strategy, happy eyeballs, `dialer_proxy` chains, fragmentation, UDP noise. Mux with XUDP. `target_strategy`: send host names, or resolve destinations on the client (Xray `targetStrategy`). |
| Hysteria2 | `Hysteria2` | Port hopping, Salamander obfuscation, certificate pinning, Brutal rates. |
| TUIC v5 | `Tuic` | Congestion control, UDP relay mode, 0-RTT, ALPN. |
| WireGuard | `WireGuard` | A wg-quick interface with any number of peers; `reserved` bytes. |
| AmneziaWG | `AmneziaWg` | WireGuard plus `Jc`/`Jmin`/`Jmax`, `S1`–`S4`, `H1`–`H4` (number or range), `I1`–`I5`. |
| OpenVPN | `OpenVpn` | Remotes (protocol, address family), HTTP proxy, username/password, CA/cert/key (key password, extra certificates, CRL) or PKCS#12, `tls-auth` / `tls-crypt` / `tls-crypt-v2`, `verify-x509-name`, remote certificate KU/EKU, peer fingerprints, TLS version/profile/ciphers/groups, data ciphers (and fallback), compression (decompression only), timers, routes, `route-nopull`, pull filters, DNS, MTU. |
| IKEv2 | `Ikev2` | EAP-MSCHAPv2, EAP-TLS, certificate or PSK; identities; CA; proposals; MOBIKE. |
| L2TP/IPsec, SSTP, PPTP | `L2tp`, `Sstp`, `Pptp` | Username/password, PSK or machine certificate, PPP methods, MPPE. |
| SOCKS | `Socks` | SOCKS5, username/password, whether the proxy accepts UDP, `target_strategy` (host names sent to the proxy as with `socks5h`, or resolved locally as with `socks5`), `Sockopt`. |
| HTTP, HTTPS proxy | `Http` | CONNECT (TCP only), Basic authentication, extra headers, `target_strategy`; with `tls` set, an HTTPS proxy (full `Tls` options, HTTP/2 with `h2` ALPN); `Sockopt`. |
| Hysteria (version 1) | `Hysteria` | Port hopping, up/down rates (required), obfuscation password, SNI, ALPN, private CA, QUIC windows. |
| Snell | `Snell` | Versions 4 and 6, PSK and user key, http/tls obfuscation, connection reuse, v6 modes, optional ShadowTLS. |
| NaiveProxy | `Naive` | HTTP/2 or HTTP/3 CONNECT with padding, username/password, extra headers, UDP over TCP, `Tls`. |
| AnyTLS | `AnyTls` | Password, `Tls`, session-pool settings. |
| SSH | `Ssh` | Password and/or private key, pinned host keys, algorithm lists. TCP only. |
| OpenConnect | `OpenConnect` | AnyConnect/ocserv, GlobalProtect, Fortinet, F5, Pulse, Juniper; username/password, auth group, client certificate, OTP token, pre-filled login form, certificate pinning, DTLS, compression, MTU, DPD. |
| Tailscale | `Tailscale` | Control server (Tailscale or Headscale), pre-auth key, exit node, routes, ephemeral nodes. |
| MASQUE | `Masque` | CONNECT-IP (RFC 9484) over HTTP/3, 2 or 1: path template, authority, headers, Basic auth, `Tls`, MTU, DNS inside the tunnel, Cloudflare WARP device keys. |
| Tailcat | `Tailcat` | A tunnel relayed through DERP servers: server keys, client key, pre-shared key, DERP map and region. |
| Tor | `Tor` | Bridge lines (with pluggable transports the client has). |
| *(a carrier)* | `ShadowTls` | ShadowTLS v1–v3 under Shadowsocks or Snell: the connection rides a real TLS handshake with a cover site. |
| *(not a protocol)* | `Balancer` | Failover or balancing over other servers (§4.6). |

Field meanings follow each engine's own configuration: Xray JSON for the Xray family and the plain proxies, sing-box
options for the protocols taken from sing-box, wg-quick, OpenVPN directives and strongSwan proposal notation. Open
vocabularies (ciphers, fingerprints, congestion controls) are strings, so a new engine value needs no schema change.

The schema describes the protocols themselves and is independent of any client's engines. A client that cannot run a
server, or one of its options, on a given platform MUST say so on that server and give the reason. It MUST NOT drop
the option silently. The schema leaves out device-local options (network interface, fwmark, TUN settings, file paths),
SIP003 plugins, options that run programs (OpenConnect host-check scripts), and options that identify the device
(OpenConnect mobile device ids, a Tailscale host name).

The list covers every client protocol of Xray-core and sing-box (up to version 1.15). ShadowsocksR is excluded:
sing-box removed it in version 1.6, and Xray-core never had it. A later revision can add a protocol as a new config
member (§7.1).

#### Requires tokens

`requires` lists feature tokens a client MUST understand before it may use the server. Without it, an old client
would silently ignore a new field and connect with a wrong config.

- A client that meets an unknown token MUST NOT connect to that server. It SHOULD show the server, marked as
  needing a newer app.
- A revision that adds a field whose absence changes what goes on the wire MUST define a token for it. Tokens are
  short dotted names, for example `xray.finalmask`.
- The registry of version 1 is empty.

### 4.4 Secrets in servers

A protocol config carries its client secrets (UUID or id, password, private key, certificate and key) unless it
takes them from the account's default credentials (§4.5).

### 4.5 `Credentials`: default client credentials

`account.credentials` holds the user's default client secrets. It is one `Credentials` message with one field per
protocol, numbered like the config oneof of `Server`, so a body can carry at most one default per protocol. Each field
holds that protocol's client secrets under the field names of the server config:

| Type | Used for | Fields |
|---|---|---|
| `IdCredential` | VLESS, VMess | `id`: a UUID, or any string of 1–30 bytes (Xray maps a non-UUID string to a UUID) |
| `PasswordCredential` | Trojan, Shadowsocks, Hysteria2, Hysteria, AnyTLS | `password` |
| `TuicCredential` | TUIC | `uuid`, `password` |
| `WireGuardCredential` | WireGuard, AmneziaWG | `private_key`, `addresses` |
| `OpenVpnCredential` | OpenVPN | `username`, `password`, `cert_pem`, `key_pem`, `key_password`, `pkcs12`, `pkcs12_password` |
| `Ikev2Credential` | IKEv2 | `local_id`, `username`, `password`, `cert_pem`, `key_pem`, `psk` |
| `UserPasswordCredential` | L2TP, SSTP, PPTP, SOCKS, HTTP, NaiveProxy, MASQUE | `username`, `password` |
| `SnellCredential` | Snell | `psk`, `userkey` |
| `SshCredential` | SSH | `username`, `password`, `private_key`, `private_key_passphrase` |
| `OpenConnectCredential` | OpenConnect | `username`, `password`, `cert_pem`, `key_pem`, `key_password`, `token` |
| `TailscaleCredential` | Tailscale | `auth_key` |
| `TailcatCredential` | Tailcat | `private_key` |

Tor has no client credential.

**Fill rule.** Credentials are filled as a whole set. A server that carries none of its protocol's credential fields
takes all of them from the default. A server that sets any of them uses its own set and ignores the default. A client
does not mix sets, for example one set's username with another's password, or a WireGuard key with another key's
addresses.

A provider with one id for all its VLESS servers therefore sends it once. A provider with a key per WireGuard server
puts each key in its server and can still send defaults for the protocols in which the user has one identity.

- Only client identity is a credential. Server identity (CA, server public keys, L2TP's IPsec PSK or machine
  certificate) always sits in the server. IKEv2's `psk` is included because with PSK authentication it is the
  client's own secret.
- A server that ends up without a required secret (none of its own, no default) is skipped with a note.
- Balancers take nothing from the defaults.
- Clients SHOULD apply the fill when they store a server, so a server the user later shares or exports is complete
  on its own, and SHOULD re-apply it on every refresh, so a rotated credential reaches every server.
- A protocol added in a later revision is a new field; older clients ignore it.

### 4.6 `Balancer`: a server that chooses among other servers

A balancer is a `Server` whose config is `balancer`. It has everything a server has (stable `id`, `Display` with name,
tags, flags, multiplier and status), sits in the list where the provider put it, and is selected and connected like
any server. A balancer is provider-defined: clients SHOULD NOT let the user edit it in place, and MAY let the user
copy it into a user-owned server.

A `Balancer` has a `strategy`, `member_ids` and a `health_check`.

| `strategy` | Behaviour | Members |
|---|---|---|
| `FAILOVER` | The first healthy member in list order; on failure or drop, the next. | Any protocols. |
| `LOWEST_LATENCY` | The healthy member with the lowest latency; re-evaluated at every check; switches only when another member is faster by more than `tolerance_ms`. | Any protocols. |
| `ROUND_ROBIN`, `RANDOM` | Per-connection spreading inside one engine (an Xray balancer, for example). | All usable members run in one engine that balances per connection. Otherwise the client uses `LOWEST_LATENCY` and says so on the balancer. |

- **Members.** `member_ids` name 2 to 64 other servers of the list, in failover order. Members remain ordinary
  servers. Balancers do not nest: an id that names a balancer is dropped with a note, as are unknown and duplicate
  ids.
- **Skipped at run time.** A client skips members in *maintenance* and members it cannot run (unknown protocol,
  unknown `requires` token, unsupported on this platform).
- **`health_check`.** It has `url`, `interval_secs`, `timeout_ms`, `tolerance_ms` and `max_failures`. An unset field
  takes its default from [`DEFAULTS.md`](DEFAULTS.md), and values are clamped. The client requests the URL only
  through the member's tunnel.
- **Unusable balancer.** When the strategy is unset or unknown, or no member is usable, the balancer stays in the
  list, marked unusable, with the reason ("needs a newer app", "no usable member"). The user may have selected it, and
  a visible entry with a reason serves the user better than one that disappears. It becomes usable again on a later
  refresh and keeps its place.
- A balancer's own `status` works like any server's: a balancer in *maintenance* is skipped by automatic selection.
- `dialer_proxy` MUST NOT name a balancer.

A client that does not know the `balancer` variant (a partial implementation) needs no special rule. An unknown config
oneof member already means "needs a newer app" (§7.2), and the members keep working as ordinary servers. If a later
revision adds behaviour inside `Balancer`, for example a new health-check mode, it defines a `requires` token such as
`balancer.<feature>`. A new strategy needs no token, because the unknown enum value already makes the balancer
unusable.

### 4.7 `Account`

The stable per-user section. It changes on renewal, a plan change, a credential rotation or a move.

| Field | Meaning |
|---|---|
| `label` | The subscriber's label at the provider (a username). Display only. |
| `plan` | Plan name ("Pro 100 GB"). Display only. |
| `expires_at` | Unix seconds; 0 = never. |
| `state`, `message` | Active, expired, limited (traffic used up) or disabled, with a short plain-text reason. Default active. |
| `credentials` | Default client credentials (§4.5). |
| `panel_url`, `renew_url` | This user's pages (§4.10). |
| `moved_to`, `backups` | Where the subscription lives (§8.3). Honoured only in a signed body. |
| `login_url` | Where this account logs in again: a login URL (§10.6). Honoured only in a signed body. |

A panel that wants to say "expired" sends `account.state` and an empty `servers` section.

### 4.8 `Limits`

The volatile per-user section: what is used and what it counts against. It changes on most refreshes of an
active user and is a few dozen bytes.

| Field | Meaning |
|---|---|
| `upload_bytes`, `download_bytes` | Traffic used in the current period. |
| `total_bytes` | Combined allowance (upload + download). 0 = unlimited. |
| `upload_limit_bytes`, `download_limit_bytes` | Separate allowances, for providers that meter directions apart. 0 = not metered apart. |
| `traffic_resets_at` | When the used counters go back to zero. 0 = no reset. |
| `connected_devices`, `allowed_devices` | Concurrent devices now, and how many are allowed at once (0 = unlimited). Shown as "2 of 3 devices". |

These fields are for display. The panel does the accounting and the enforcement, and a client MUST NOT enforce a
limit. The panel counts devices from what it sees on its own servers (sessions, source addresses). A limit in this
section, including any added later, MUST NOT need the client to identify itself or its device.

When both a body and a `subscription-userinfo` header are present, the body wins.

### 4.9 `Brand`

A `Brand` has a `name`, a logo given as a URL and a SHA-256 hash (with an optional dark-theme variant), and the
provider-wide pages `support_url` and `website_url` (§4.10).

Logo rules for clients:

- The logo URL MUST be https and on exactly the subscription URL's host. Subdomains and registrable domains do not
  match, so a client needs no Public Suffix List. A URL on any other host is ignored, so no other host learns the
  user's IP address.
- The client fetches the logo only as part of a subscription refresh, right after the body, and only when `sha256`
  differs from the cached file. Displaying the logo causes no request, so the provider learns only what the refresh
  itself revealed.
- The fetch carries no cookies and no `Referer`, follows no redirect, and uses the same network path as the
  subscription fetch.
- At most 64 KiB. PNG (at most 512×512) or SVG. SVG is sanitised to static shapes: no scripts, no event
  attributes, no external references (`href` to anything but an internal `#id`), no `<foreignObject>`, no
  animation, no embedded raster images.
- The client caches the logo by hash and deletes the cache entry with the subscription.
- **Fallback to `/favicon.ico`.** When the body declares no logo, or the logo fails the host rule, the hash, the size
  or the sanitiser, the client MAY request `/favicon.ico` on the subscription URL's origin (same scheme, host and
  port). It does so only during a refresh, with the same request rules and the same 64 KiB cap. The fallback accepts
  ICO and PNG, and it is the only place where ICO is accepted. From an ICO the client takes the largest image up to
  256×256. The favicon has no declared hash, so the client caches it by the SHA-256 of what it received and
  revalidates it with its own `ETag`, at most once a day. If the fallback fails as well, the client draws its own
  placeholder, for example initials.

### 4.10 Links

Each URL sits in the section whose data it changes with:

| Where | Fields | Meaning |
|---|---|---|
| `brand` | `support_url`, `website_url` | Provider-wide pages, the same for every user. |
| `account` | `panel_url`, `renew_url` | This user's own page at the provider, and where to renew or buy more. |
| `account` | `moved_to`, `backups` | Where the subscription lives. Signed bodies only (§8.3). |
| `account` | `login_url` | Where the account logs in again: a login URL (§10.2), which the client fetches itself. Signed bodies only (§10.6). |

Pages are https only (`mailto:` is also allowed for `support_url`), at most 2,048 characters, and opened only when
the user clicks. Clients SHOULD show the host before opening.

### 4.11 `Announcement`

A body carries at most one announcement. A provider that has something new to say replaces it.

- `id`: stable. A dismissed id stays dismissed until the provider sends a new id.
- `level`: info or warning (shown with the subscription), or critical (also shown as a banner on the client's main
  view). The user can always dismiss an announcement. A client MUST NOT show it as a modal dialog or an OS
  notification, and MUST NOT play a sound.
- `starts_at`, `ends_at`: shown only inside the window, evaluated on the client's clock.
- `title`, `text`, `buttons`: plain text in the body's one language.
- A button opens an https URL and does nothing else: it cannot trigger an app action or a deep link. Clients SHOULD
  confirm and show the host first.

### 4.12 `Routing`

The provider's routing rules: `domain_strategy`, `rules` (first match wins; traffic that matches nothing goes
through the tunnel) and `rule_sets` (geo files the rules refer to, each pinned by SHA-256).

A rule is a list of `Matcher`s (any one matching is enough) and an action: proxy, direct or block. A matcher is one
of `domain` (the domain and its subdomains), `full_domain`, `keyword`, `regex`, `cidr`, `geoip` or `geosite`. A rule
with an unknown action is dropped.

Routing is the subscription's provider layer. The user's own rules and settings sit above it and always win. Rule-set
files are fetched in the background and MUST match their `sha256`. A client re-downloads a rule set only when its
`updated_at` is newer than the copy it holds or its `sha256` has changed; with `updated_at` unset it compares
`sha256` only.

### 4.13 `Dns`

Provider DNS is Xray's DNS object in typed form:

- `servers`, each with `address`, `port`, `via` (proxy or direct), `domains`, `expect_ips`, `skip_fallback`,
  `query_strategy`, `timeout_ms`;
- `hosts` (static answers);
- `query_strategy`, `disable_cache`, `disable_fallback`, `disable_fallback_if_match`.

Domain and IP lists use the routing `Matcher`, so the format has one matcher grammar: Xray's `"geosite:ir"` is written
`{"geosite": "ir"}`. `domains` and `hosts` take domain kinds only, and `expect_ips` takes IP kinds only. Other kinds
are dropped with a note.

The schema leaves out `tag` and `useSystemHosts` (engine-local and device-local), and `clientIp` (EDNS client subnet,
which would tell DNS servers the user's network).

Clients map this to their engines (for example Xray `dns`, or sing-box DNS servers and DNS rules). A client reports to
the user any part that its engine cannot express. Like routing, DNS belongs to the provider layer, and the user's own
DNS settings win.

### 4.14 `Signing`

`signing.keys` lists the Ed25519 public keys to pin. A client uses it only when the body is signed (§8.2).

## 5. No escape hatch

Every server config consists of typed fields. The format has no `raw_json` field, no "extra directives" field,
and no way to embed a native `.ovpn`, wg-quick or share-link payload. The reasons:

- A client cannot show, validate or edit an opaque blob.
- A blob is an injection path: provider-controlled text would reach an engine configuration (OpenVPN `up` scripts,
  Xray inbounds, log paths).
- A blob undermines the typed contract. Panels would put everything in it, and the typed fields would fall out of
  use.

The format extends in four ways. Unknown fields are ignored, so a revision can add typed fields without breaking
existing implementations. `requires` tokens make an old client refuse a server it would misconfigure. Vendor field
numbers 1000–1999 carry vendor data (§7.1). Small revisions add new engine options.

A few fields hold a string in an engine's own grammar for one option: a Tor bridge line, an AmneziaWG signature
packet, an OpenConnect login-form answer. They are data with that fixed grammar. A client validates each against its
grammar and MUST NOT pass it to any other part of an engine's configuration.

## 6. HTTP

### 6.1 Request

A client fetches the subscription URL with:

```
GET /s/<token> HTTP/1.1
User-Agent: <ClientName>/<version> (<platform>)
Accept: application/vnd.usub.v1+protobuf, application/vnd.usub.v1+json;q=0.9, */*;q=0.1
Accept-Language: <the client's UI language, e.g. fa>
Accept-Encoding: br, gzip
If-None-Match: "<ETag of the last body applied>"
USUB-Base: "<the same ETag>"
```

- `Accept` lists both USUB media types. Clients MAY prefer either; listing `*/*` keeps legacy formats possible.
- `Accept-Language` carries the client's UI language (§6.6).
- `If-None-Match` and `USUB-Base` are sent only when the client holds the complete state of that ETag (§6.5).
- The request carries nothing else that identifies the user or the device: no device id, no cookies and no `Referer`.
  The client MUST NOT rewrite the URL.
- The `User-Agent` SHOULD be the client's honest name and version. It SHOULD NOT imitate another app.
- For a subscription that came from a login (§10), the client adds one header, `Authorization: Bearer <access token>`
  (§10.5). The URL of such a subscription holds no secret. The client sends the token on every fetch and follows no
  redirect. For a subscription with a URL token, the client sends no `Authorization` header.

### 6.2 What a panel serves

In this order:

1. `Accept` contains `application/vnd.usub.v1+protobuf` and the panel can encode protobuf: serve it.
2. `Accept` contains `application/vnd.usub.v1+json`: serve JSON.
3. The URL carries a panel-defined format parameter (`format=usub-json` or `format=usub-protobuf` is suggested):
   serve that. This helps browsers, `curl`, and proxies that drop `Accept`.
4. The `User-Agent` names a client the panel knows reads USUB, and there is no usable `Accept`: serve JSON.
5. Anything else: the legacy format the panel already chooses by `User-Agent` (base64 links, Xray JSON, Clash,
   sing-box).

A USUB response carries:

```
Content-Type: application/vnd.usub.v1+protobuf      (or application/vnd.usub.v1+json)
Content-Language: fa
Vary: Accept, Accept-Language, User-Agent, USUB-Base
Cache-Control: private, no-cache, no-transform
ETag: "<opaque; different per encoding and per language>"
USUB-Signature: <base64 Ed25519 signature>           (signed bodies only, §8.2)
```

An answer to a request that carried `Authorization` (§10.5) also lists `Authorization` in `Vary`.

`no-transform` keeps intermediaries from altering a signed body. Panels SHOULD also send the legacy metadata headers
(§6.7) on this response, because other tools read them. A USUB client takes the body over the headers.

### 6.3 Recognising the answer

1. By `Content-Type`.
2. Otherwise by content (static hosts often send `text/plain`): the bytes `0A 04 75 73 75 62` mean binary, and a
   JSON object whose `format` is `usub` means JSON. A JSON object that is authorization server metadata (§3.3)
   marks the URL as a login URL: during an import the client continues with §10.2, and on a refresh it reports a
   refresh error.
3. Otherwise the body is a legacy format, handled as the client handled it before USUB.

Imported files and pasted text go through steps 2 and 3. A file carries no signature, so it cannot move a subscription
(§8.3).

### 6.4 Legacy answers

When the answer is a legacy format, the client reads it as before USUB and takes the metadata from the headers of
§6.7. Legacy formats have no carrier for tags, entry country, multiplier, status, balancers, logo, renewal link and
moves, so these are absent.

Once a key is pinned for a subscription, the client accepts only signed USUB bodies for it (§8.2), and a legacy answer
is a refresh error.

### 6.5 Updates: `304` and partial bodies

A refresh has three possible answers:

| Answer | When | Client |
|---|---|---|
| `304 Not Modified` | Nothing changed since the ETag. | Keeps everything. No signature is needed: the state it verified stands. |
| `200` with a partial body (`base` set) | Some sections changed, and the panel recognised `USUB-Base`. | Replaces each section present in the body; keeps each absent one. |
| `200` with a full body (`base` empty) | No or unknown `USUB-Base`, or the panel does not build partial bodies. | Starts from an empty state: takes every section present; every absent one is empty. |

One rule covers both kinds of body: a section that is present replaces that whole section, and an absent section is
unchanged from the state the body was built against. A full body is a partial body against the empty state. A section
is always replaced whole. A changed server therefore means the whole `servers` section, so removals and order need no
extra syntax, and a client cannot drift from the panel by applying a patch wrongly. Scalars are always sent.

**Request.** The client sends `If-None-Match` (standard HTTP, which allows the `304`) and `USUB-Base` (USUB, which
allows a partial body) with the same value, the ETag of the last body it applied. The two headers are separate because
generic HTTP caches (in HTTP libraries, operating systems and proxies) add `If-None-Match` on their own and expect a
full body or a `304`. Such caches do not add `USUB-Base`, so they do not receive a partial body. Clients SHOULD still
keep generic caches away from this request.

**Response.** A partial body sets `base` to the `USUB-Base` value it was built against (the exact header value, quotes
included; see [`examples/partial.json`](examples/partial.json)), and the response lists `USUB-Base` in `Vary`. A panel
MAY answer with a full body in every case, and a static host always does. The new `ETag` names the state after the
body is applied.

**Client rules:**

- A partial body whose `base` differs from the `USUB-Base` the client sent is rejected; so is a partial body when
  none was asked for. The client then fetches again without the two headers (a full body) and keeps its old state
  until that succeeds.
- A partial body is applied as a whole or not at all. If it fails as a whole (a hard limit, the signature, `base`),
  the client applies none of it. Entry-level problems (a bad server inside `servers`) are skipped with a note, as in
  any body.
- After applying a body, the client stores the new ETag with the new state, atomically.
- A client that wants to tell the user what changed compares the replaced sections with the old ones. Stable ids make
  this possible without further fields.

### 6.6 Language

- A body is in one language, and no field has per-language variants.
- Clients SHOULD send `Accept-Language` with their UI language on every refresh. The panel answers in that
  language, or in its default when it has no translation, and says which in `Content-Language` and in `lang`.
- The response varies by language, so `Vary` lists `Accept-Language` and the ETag differs per language (and per
  encoding). A signed panel signs each variant it serves. When the user changes the UI language, the old ETag no
  longer matches and a full body comes back.
- A static host serves one language.
- Clients use `lang` for text direction.

### 6.7 The same information in legacy formats

So that apps without USUB support show as much as they can, a panel MAY also put the information into legacy
headers. All of them can also be `#name: value` lines at the top of a plain or base64 body, which helps static
hosting. Names as documented by Hiddify and Happ.

| USUB field | Legacy carrier | Read by |
|---|---|---|
| `limits` upload, download, total; `account.expires_at` | `subscription-userinfo: upload=…; download=…; total=…; expire=…` | v2rayN/NG, Hiddify, Happ, Streisand, Clash-family and sing-box clients |
| `brand.name` | `profile-title` (plain or `base64:`); fallback `content-disposition` filename | same |
| `refresh_interval_secs` | `profile-update-interval` (whole hours) | same |
| `brand.support_url` | `support-url` | Hiddify, Happ |
| `account.panel_url` | `profile-web-page-url` | Hiddify, Happ |
| `account.renew_url` | Happ `sub-expire: 1` with `sub-expire-button-link` | Happ |
| announcement text | `announce` (plain or `base64:`, at most 200 characters) | Happ |
| announcement button | Happ `sub-info-text`, `sub-info-button-text`, `sub-info-button-link` | Happ |
| `account.moved_to` | Happ `new-url` (or `new-domain`) | Happ. USUB clients ignore it (unsigned, §8.3). |
| `account.backups` | Happ `fallback-url` | Happ. USUB clients ignore it (unsigned, §8.3). |
| `display.name` | link fragment, `remarks`, `ps` | all |
| `display.exit_country` | a flag emoji at the start of the name | most |
| `display.description` | Happ `?serverDescription=<base64>` after the fragment | Happ |
| `routing`, `dns` | per-entry `routing` / `dns` in Xray JSON; Happ `routing` header | Xray-JSON clients; Happ |
| tags, entry country, multiplier, status, balancers, logo, devices | no carrier | none |

### 6.8 Import link

The import link is client-neutral, and any USUB client can register it:

```
usub://import?url=<url>[&key=<key>]
```

| Parameter | Required | Format |
|---|---|---|
| `url` | yes, once | The subscription URL, percent-encoded as a query component (RFC 3986; what `encodeURIComponent` produces), so its own `?`, `&`, `=` and `#` survive. After decoding: an absolute `https` URL of at most 2,048 characters. |
| `key` | no, at most once | One Ed25519 public key (32 bytes) as base64url without padding: 43 characters of `[A-Za-z0-9_-]`. Padding and standard base64 (percent-encoded) are also accepted. Exactly one key per link; key rotation happens only inside signed bodies (§8.2). |

- The authority is `import`, or `login` (below); other authorities are reserved. Parameters may come in any order;
  unknown ones are ignored. A repeated `url` or `key`, a malformed `key`, or a link longer than 4,096 characters
  makes the link invalid. There is no fragment.
- The client chooses the display name of a subscription. It MAY use `brand.name` from the body (§4.9), the host, or a
  name the user types. A link has no parameter for a name.
- A client MUST NOT import silently. It fetches the subscription, shows a preview with the source host and (with
  `key`) the key fingerprint, and saves nothing until the user confirms.
- With `key`, the first fetch MUST be a USUB body signed by that key (header or `.sig` file); otherwise the client
  refuses the import. The client then pins the body's `signing.keys` (which must include that key; if the body lists
  none, the client pins that key alone) and the body's `id`. Without `key`, the client trusts on first use (§8.2).

Example:
`usub://import?url=https%3A%2F%2Fsub.example.com%2Fs%2FEXAMPLETOKEN&key=RkFLRS1FRDI1NTE5LVBVQkxJQy1LRVktMzItQllURVM`

#### Login link

A link with the authority `login` starts a login at a provider:

```
usub://login?url=<url>[&key=<key>]
```

- The parameters have the format and the limits of the table above, and every rule of the import link applies.
  Two meanings differ: `url` is the login URL (§10.2), and `key` is the key that must sign the subscription fetched
  after the login (§10.4).
- The link carries no secret and no personal data. A login URL is public, and `key` is a public key. The link has
  no parameter for a username, a password, a code or a token, and a client MUST NOT read one from a link.
- When the user opens the link, the client fetches the metadata (§10.2) and shows the host. A client MUST NOT open
  the browser before the user has confirmed, and it saves nothing until a login succeeds.

Example: `usub://login?url=https%3A%2F%2Fpanel.example.com%2F.well-known%2Foauth-authorization-server%2Fusub`

#### When several apps register `usub://`

The scheme is meant to be shared, so more than one installed client may claim it. The operating system decides
which client receives a link. Android asks the user or uses the user's default. On Apple's mobile platforms the
choice is undefined. On desktop systems it is the last app registered or the user's default.

- Sharing the scheme is acceptable. An import link holds a subscription URL that the user was about to give to a
  client anyway, and whichever client opens it shows a preview first. A login link holds a public URL and a public
  key, and any app that receives it still has to send the user through the provider's own page.
- A provider SHOULD NOT publish a link that contains a URL token where others can read it.
- `usub://` MUST NOT be used as an OAuth redirect URI (§10.3). A callback has to return to the app that started
  the login, and a shared scheme cannot guarantee that.
- A client MAY accept the same parameters on its own link scheme, for providers that want to address one client.

### 6.9 Status codes

This section defines what each answer to a subscription fetch means and what the client does. §10.5 and §10.6 add the
rules that are specific to a login subscription.

**Ground rules:**

- A status never deletes servers, credentials or pins, and never moves a subscription. Status responses are unsigned.
  They can change what the user sees and, for a login subscription, the logged-in state. The data changes only through
  a valid body.
- A panel that can still serve a body SHOULD answer `200` with `account.state` (expired, limited, disabled) and the
  servers it wants to leave. A body can be signed, carries `account.renew_url` and the announcement, and works with
  partial updates. The error statuses below are for panels that will not serve a body.
- The client honours `Retry-After` where it is sent, clamped to 1 minute – 24 hours, so a hostile value cannot stop
  refreshes for long.
- To back off is to retry after 1 minute and to double the wait each time, up to the refresh interval.

**The problem body.** An error status MAY carry a body of type `application/problem+json` (RFC 9457) that tells the
user the reason. Clients read these members and ignore the others:

| Member | Meaning |
|---|---|
| `title` | A short summary, in the language of `Accept-Language`. Plain text, at most 80 characters. |
| `detail` | The explanation for the user. Plain text, at most 500 characters. |
| `usub_url` | One link to offer as a button (renew, support, status page). https only and on the subscription URL's host; any other link is ignored. Opened only on a click, after showing the host. |

A problem body is unsigned and is used for display only. The client discards it when the status it came with no longer
applies. Its display strings follow §8.5. A problem body is at most 16 KiB. A client ignores a larger or malformed
one, and the status still applies.

| Status | Meaning | Client does |
|---|---|---|
| `200` | A body, full or partial. | Applies it (§6.5). A `200` whose body is not a recognised format, such as a captive-portal page or a CDN challenge, is a refresh error: the old data stays. |
| `304` | Unchanged. | Keeps everything (§6.5). |
| `301`, `302`, `303`, `307`, `308` | Redirect. | Follows https to https, at most 5, and stores none (§8.1). The client follows no redirect on login requests or on the fetch of a login subscription (§8.8). |
| `400` | The request was malformed (a client bug). | Refresh error; tries again at the next interval. |
| `401` | URL-token subscription: the link is no longer valid. | As `404`. For a login subscription: §10.6. |
| `402` | Unpaid or expired. | Marks the subscription as expired and prompts the user to renew, with the problem body's `usub_url` if present, else the stored `account.renew_url`. Keeps the servers. Keeps refreshing at the normal interval, so a renewal shows up by itself. |
| `403` | Access denied: the account is disabled or blocked by the provider. | Marks the subscription as disabled and shows the problem body's `detail`. Keeps the data. Refreshes every 6 hours at most. |
| `404` | The subscription was not found: a wrong or revoked token, a deleted user. | Marks the subscription as not found. Keeps the servers. Does not try backups (§8.3). After 3 `404`s in a row, stops automatic refreshes until the user acts. For a login subscription: §10.6. |
| `410` | Removed for good. | As `404`, but stops automatic refreshes at once and offers to remove the subscription. |
| `408`, `421` | Timeout, or the wrong connection. | Retries once on a new connection, then backs off. |
| `429` | Too many requests. | Backs off and honours `Retry-After`. The client does not present this as a problem the user must fix. |
| `500`, `502`, `504`, and CDN codes `520`–`530` | The panel or the path to it failed. | Backs off; tries backups (§8.3). |
| `503` | Maintenance. | Honours `Retry-After`, tries backups, and shows "provider maintenance" with the problem body's `detail` when there is one. |
| any other `4xx` | Not defined here. | Refresh error, as `400`. |
| any other `5xx` | Not defined here. | As `500`. |

The following statuses are deliberately left undefined: `406` and `415` (the `Accept` header always allows `*/*`, so
they should not occur), `451` (a panel that cannot serve a region answers `403` with a problem body), `423` (a WebDAV
status; a suspended account is `403`), `426` (it concerns an HTTP upgrade; a body's `version` tells the client that it
needs a newer app, §7.2), and `409`, `412` and `413` (they do not occur on a `GET`).

## 7. Versioning

### 7.1 Schema

- Field numbers and field names are never changed or reused. A removed field's number and name go into `reserved`.
- A revision may only add: optional fields, messages, enum values, oneof members. `revision` goes up by one.
  Implementations do not branch on it.
- Numbers 1000–1999 in every message are vendor-private, and the standard does not allocate them. Vendor JSON keys
  start with `x` and the vendor's name (`xAcmeNote`). A client MUST NOT pass vendor data to an engine.
- Open vocabularies are strings, so a new cipher or fingerprint needs no revision.
- A major version (a new media type `…v2+…`, `version: 2`) is reserved for changes that cannot be additive. A panel
  serves the highest major version that the `Accept` header lists.

### 7.2 Old client, new body

- Unknown fields and JSON keys: ignored. Unknown enum value or name: "unset".
- Unknown config oneof member or unknown `requires` token: the server stays visible, marked "needs a newer app",
  and is never connected.
- Unknown balancer strategy: the balancer stays visible, marked "needs a newer app".
- Unknown rule action: the rule is dropped.
- Login (§10): unknown members of the metadata and of a token response are ignored.
- A `version` higher than supported: the client keeps its old data and tells the user the subscription needs a
  newer app.

### 7.3 New client, old body

- Every field is optional on the wire; a missing field takes its default ([`DEFAULTS.md`](DEFAULTS.md)).
- A client MUST keep reading every revision of the major versions it supports.

The wire format is designed for transfer. Clients SHOULD convert bodies into their own storage format, which has its
own versioning.

## 8. Security and privacy

### 8.1 Transport

- A client accepts a USUB body only over https, with normal certificate validation. It rejects a USUB body
  fetched over plain http as a whole. What a client does with a legacy format over http is outside this standard.
- The client follows HTTP redirects for the body fetch (https to https only, at most 5) and does not store them, so a
  `301` does not move a subscription. It follows no redirect for a subscription that came from a login (§8.8).
- Login (§10) uses https for the metadata, the authorization endpoint, the token endpoint and the subscription URL,
  with no fallback to http. The one exception is the loopback redirect of a desktop client (§10.3), which stays on the
  device. §8.8 gives the rules.

### 8.2 Signed bodies

A signed body carries a detached Ed25519 signature over the body bytes as served. The signature travels in a response
header or, for hosts that cannot set headers, in a sibling `.sig` file.

```
USUB-Signature: <base64 of the 64-byte Ed25519 signature>

signed message = "usub-v1\n" + <media type, lower case, no parameters> + "\n" + <body bytes>
```

The body bytes are the bytes after `Content-Encoding` is removed. The media type is the one of §3.1 for the
encoding served; when the host sends a generic `Content-Type`, the client uses the type it detected (§6.3).

The signature is detached for three reasons:

- Neither protobuf nor JSON has a canonical serialisation. Verifying a signature over "the canonical binary form" of
  a JSON body would mean re-encoding it byte-identically to what the signer produced, which libraries do not
  guarantee, and a JSON-only panel has no protobuf encoder at all.
- A wrapper (`{payload: bytes, signature}`) would turn a JSON body into base64 inside JSON.
- Signing the bytes as sent is one call on each side and works the same for both encodings. The cost is that a panel
  signs each variant it serves (encoding × language), and that a signature cannot travel with a pasted body or an
  imported file. Pasted bodies and imported files are therefore unsigned and cannot move a subscription.

#### The `.sig` file (for static hosts)

- **When:** a `200` response has no `USUB-Signature` header, and either the subscription has a pinned key or the
  body lists `signing.keys`. Otherwise no `.sig` request is made, so unsigned providers cost no extra round trip.
  A header, when present, is the only signature used.
- **Where:** the subscription URL with `.sig` appended to its path; scheme, host, port and query unchanged
  (`https://h/sub.json?x=1` becomes `https://h/sub.json.sig?x=1`). Same origin by construction. Redirects are not
  followed.
- **How:** the client fetches it right after the body, with the same request headers (`USUB-Base` included, so a
  dynamic host signs the same partial body) except `If-None-Match`, and with `Cache-Control: no-cache`. The client
  does not cache the file and does not fetch it on its own.
- **Content:** at most 512 bytes of text: one to four lines, each the base64 of a 64-byte signature, so a provider
  rotating keys can publish signatures by both. `Content-Type` is ignored.
- **What is signed:** the same message as for the header. The body counts as signed if any line verifies with a
  pinned key (on first import: a key in `signing.keys`, or the `key` of the import link).
- **`304`:** needs no signature and triggers no `.sig` request. Every `200` body needs a fresh `.sig`.
- **Failure** (404, timeout, too large, bad base64, no line verifies): the body is treated as unsigned. Without a
  pinned key, the client uses the body, ignores `moved_to` and `backups`, and pins nothing. With a pinned key it is a
  refresh error and the old data stays. A static host cannot replace two files atomically, so the client retries the
  body and the `.sig` once after a few seconds before it reports the error.

#### Pinning

- On first import over https, if the body is signed by one of the keys in its `signing.keys`, the client pins
  `signing.keys` and `id` (trust on first use) and SHOULD show the key fingerprint.
- An import link may carry the key (§6.8). Then even the first fetch must verify against it, and a failure aborts
  the import.
- Afterwards, for that subscription, a body is accepted only if all of these hold:
  - the signature verifies with a pinned key;
  - `id` equals the pinned id;
  - `issued_at` is not lower than the last accepted one (no replay of an old body);
  - for a partial body, `base` equals the `USUB-Base` the client sent (a partial body built for another state,
    for example another device's, cannot be replayed onto this one).

  Any other answer, including an unsigned body, a legacy format or a body for another `id`, is a refresh error,
  and the client keeps its servers. This rule prevents a downgrade.

#### Rotation

- The provider adds the new public key to `signing.keys` while still signing with the old one. Clients replace
  their pinned set with the list whenever a signed body carries the `signing` section. Later the provider signs with
  the new key and removes the old one. Providers SHOULD overlap for at least the longest refresh interval they
  allow, better 30 days.
- **Lost or leaked key:** there is no recovery key. A body signed by an unknown key is shown as "provider key
  changed", and the client keeps the old servers working and waits. The user either confirms the new key (the client
  shows the fingerprints of the old and the new key) or imports again. The situation is the same as an SSH host-key
  change.

#### What signing protects

Signing protects against a tampered response: TLS interception with a rogue CA, a hostile CDN or reverse proxy, a
hijacked domain or DNS. It does not protect against a compromised panel. Per-user bodies are signed online, so the key
sits on the panel. An offline-signed list of allowed origins, which would cover that case, is reserved for a later
revision.

### 8.3 Moves and backup links

- `account.moved_to` and `account.backups` are honoured only in a body signed by the pinned key. A client ignores them
  entirely in an unsigned body: it does not apply them, store them or offer them to the user. The same holds for the
  legacy `new-url`, `new-domain`, `fallback-url` and `moved-permanently-to` headers.
- A signed `moved_to` replaces the stored URL at once and keeps the pinned key and id. The client SHOULD show that
  the link moved, with the new host, and SHOULD offer to undo the move for 30 days. The next refresh uses the new
  URL and must verify with the same pinned key. The client drops its stored ETag on a move, so the first refresh at
  the new URL sends neither `If-None-Match` nor `USUB-Base` and gets a full body.
- Signed `backups` (at most 4) are stored, and replaced whenever a signed body carries the `account` section. The
  client tries them in order only when the main URL fails (network error, timeout, 5xx). A `401`, `403` or `404` is an
  answer and triggers no backup. A backup's answer must pass the same signature, `id` and `issued_at` checks. The
  client always tries the main URL first on the next refresh.
- Targets MUST be https with public host names: no IP literals in private or loopback ranges, no `localhost`.
- A move changes only where the subscription is fetched. The login URL the client stored for the subscription and the
  token endpoint stay as they are. A signed `account.login_url` moves the login (§10.6) under the same rules: a client
  ignores it in an unsigned body, and its target MUST be https with a public host name.
- For a subscription that came from a login, a signed `moved_to` or a signed backup is the only way its access token
  reaches an origin other than the one that issued it (§8.8). Both are ignored in an unsigned body, so no unsigned
  input can cause it.

### 8.4 Secrets and what a refresh reveals

- The body holds the user's credentials, and the URL is a bearer token. Clients MUST NOT log the body or the full URL,
  and MUST NOT send the URL anywhere else (no `Referer`, the logo fetch included). For a subscription that came from a
  login (§10), the tokens are the secret. The same rules hold for them, and §8.8 says where each may be sent.
- Panels: `Cache-Control: private`, no shared caching, long random tokens, and a new token when the user asks.
- A server or subscription the user exports or shares MUST NOT include `signing`, `account`, `limits` or any token of
  a login.
- Servers with `allow_insecure` / `insecure` are accepted, but clients SHOULD mark them, because the provider asked
  for no certificate check.
- PEM and key material are parsed by the engines' own parsers, after framing checks. Clients SHOULD NOT show private
  keys in full.

A refresh tells the provider exactly this: the client's IP address, the token, the client's name, version and platform
(`User-Agent`), the encodings it reads (`Accept`), and its UI language (`Accept-Language`). The language is the only
user setting the request reveals. Clients SHOULD list the subscription refresh, the logo or favicon fetch and the
`.sig` fetch among the automatic network requests they disclose to the user. For a subscription that came from a
login, the token refresh (§10.6) is one more automatic request. A login itself always starts with a user action. §8.8
lists what a login reveals.

### 8.5 Display strings

- Plain text only: no HTML, Markdown, scripts or images. Clients strip control characters and Unicode bidi
  overrides from every display string (names, tags, messages, labels).
- Every link opens only on a user click; https only (`mailto:` for support).
- A body carries one announcement at a time. A dismissed id stays dismissed, so a provider has to change the id to
  show an announcement again.

### 8.6 Chains and references

`dialer_proxy` and balancer `member_ids` may name only ids of non-balancer servers in the same server list. Chains
longer than 3, or with a loop, are skipped. `XhttpDownload` may not nest. A client requests a health-check URL only
through the tunnel being checked.

### 8.7 Limits for hostile bodies

A hard limit rejects the body. A soft limit skips the entry or truncates the value.

| What | Limit | Kind |
|---|---|---|
| Compressed response | 4 MiB | hard |
| Decompressed body (streamed; stop at the limit) | 16 MiB | hard |
| Nesting depth (JSON and protobuf) | 16 | hard |
| Servers | 5,000 | hard |
| Members per balancer | 64 | soft |
| Announcement buttons | 2 | soft |
| Routing rules / matchers per rule / rule sets | 2,000 / 5,000 / 8 | soft |
| DNS servers / hosts / matchers per server | 32 / 1,000 / 5,000 | soft |
| Any string unless stated | 4 KiB | soft (entry skipped) |
| PEM, PKCS#12, OpenVPN static keys | 64 KiB each | soft |
| URLs | 2,048 characters, https | soft |
| Ids | 1–64 characters of `[A-Za-z0-9._-]`; a duplicate id drops the later entry | soft |
| Logo | 64 KiB, PNG at most 512×512 or sanitised SVG; favicon fallback: ICO or PNG, 64 KiB | soft |
| `.sig` file | 512 bytes, 4 signatures | soft (body treated as unsigned) |
| Pinned keys / backups | 4 / 4 | soft |
| `refresh_interval_secs` | 600 – 604,800 | clamp |
| Fetch | 15 s to connect, 30 s in total, at most 5 redirects | timing |
| Problem body (§6.9) | 16 KiB; `title` 80, `detail` 500 characters | soft (ignored) |
| `Retry-After` | 1 minute – 24 hours | clamp |
| Authorization server metadata, token response (decompressed) | 64 KiB each | hard (the login fails) |
| Access token, refresh token | 4,096 characters each | hard (the login fails) |
| `client_id` / `usub_label` | 128 / 32 characters | the client does not send more |
| Login requests | 15 s to connect, 30 s in total; no redirects; waiting for the browser: 10 minutes | timing |

### 8.8 Login

§10 describes the flow, which is OAuth 2.0 with the authorization code grant and PKCE as RFC 8252 and RFC 9700
describe it for native apps. This section gives its security and privacy rules.

**One origin.** The issuer, the login URL, `authorization_endpoint`, `token_endpoint` and `usub_subscription_url`
MUST share one origin: the scheme `https`, the same host and the same port. The comparison is exact, so subdomains
and registrable domains do not match. The `issuer` in the metadata MUST be the issuer the login URL was built from
(§10.2). A client rejects metadata that fails either check.

| Secret | Where it goes | Where it MUST NOT appear |
|---|---|---|
| Authorization code | It arrives in the callback, and the client sends it to the token endpoint in a `POST` body. | In a log, or in a request to any other endpoint. |
| PKCE verifier, refresh token | The token endpoint, in a `POST` body. | In a URL, a header or a log. |
| Access token | The subscription URL, in the `Authorization` header: the body fetch, its `.sig` file (§8.2) and logout (§10.7). | In a URL, in the logo or favicon fetch (§4.9), or in a request to any other origin. |

- A client MUST NOT follow a redirect on the metadata fetch or on any request that carries one of these secrets.
  It treats a `3xx` as a failure.
- Only a signed body can change where the access token goes. A signed `moved_to` or a signed backup (§8.3) may
  place the subscription on another origin, and the client then sends the token there. This is acceptable because
  a client honours both fields only in a body signed by the pinned key. An unsigned body, a header, a redirect or
  a legacy answer cannot cause a token to be sent to another origin. A move leaves the token endpoint unchanged,
  so a refresh token goes only to the origin that issued it.
- The client sends no cookies on its own requests and ignores `Set-Cookie`.

**The browser.** The user logs in on the provider's own page, in the user's browser. A client MUST use an external
user-agent and MUST NOT use an embedded web view (RFC 8252 §8.12). The external user-agent is the system
authentication session on Apple platforms (`ASWebAuthenticationSession`), Custom Tabs on Android, and the default
browser on desktop systems. The client does not see a password, a one-time code or a captcha, and has no field
for one. Before it opens the browser, the client shows the host the user is about to log in to.

**PKCE and `state`.**

- PKCE with `S256` is REQUIRED. A panel MUST reject an authorization request without `code_challenge`, or with any
  method other than `S256`, and MUST reject a token request whose `code_verifier` does not match.
- PKCE makes an intercepted code useless. Another app on the device can observe a redirect to a private-use scheme
  or to a loopback port. The code cannot be exchanged without the verifier, and the verifier stays in the client
  that started the login.
- `state` protects the client against a forged callback. The client generates a fresh random `state` and a fresh
  verifier (32 random bytes each) for every authorization request, and drops a callback whose `state` is missing
  or different.
- A code is single-use and short-lived (§9). A panel that sees a code twice SHOULD revoke the tokens issued for it.

**`iss`.** A client holds logins at several providers, and every panel accepts every client. A hostile provider
could therefore pass the user's browser on to another provider's login page and collect the code that comes back
(a mix-up attack, RFC 9700 §4.4). To prevent this, a panel MUST add its issuer as `iss` to every authorization
response (RFC 9207), and a client MUST drop a callback whose `iss` is missing or differs in any character from
the `issuer` of the metadata the login started from. The code then cannot reach the wrong token endpoint.

**Unauthenticated clients.** Clients are public: they have no client secret, and `client_id` proves nothing
(§10.3). An app on the user's device can therefore start a login by itself. If the browser is already logged in at
the provider, the provider's page is the only barrier between that app and a token.

- A panel MUST NOT complete an authorization without an action by the user on its page. This holds for every
  authorization: when the browser has a session, when the same `client_id` was approved before, and when the
  request asks for silent approval (a panel answers an OpenID Connect `prompt=none` with an error).
- The page SHOULD say what is asking: an app on this device, the `client_id` it gave (marked as unverified unless
  the redirect URI is a listed https one, §10.3), and that the app will get access to the subscription.
- A provider MAY ask for the password or the second step again at this point. Re-authentication is the one measure
  that makes an existing browser session useless to such an app.
- This rule binds panels. A client cannot enforce it, because the app to be stopped is itself a client. The user's
  list of logins (§9) lets the user check afterwards.

**Tokens.**

- A client SHOULD keep tokens in the operating system's secure store (Keychain, Keystore, Credential Manager, the
  Secret Service). It MUST NOT log them, put them in a URL, show them, or include them in anything the user exports
  or shares (§8.4). The client deletes them with the subscription.
- Panels store tokens hashed and MUST NOT log them (§9).
- A USUB token gives access to the subscription only (§10.1). A panel that runs other authorization servers or
  other OAuth flows on any origin MUST NOT accept their tokens at the subscription URL, its `.sig` file or the
  logout request, and MUST NOT accept a token of the USUB authorization server anywhere else. A token that a
  client keeps on a VPN device must not open an API, an AI connector or an account page, and theirs must not
  fetch a subscription.

**Signing.** The metadata and the token responses are unsigned and are protected by TLS. Signing protects the
subscription that the login leads to:

- A login link may carry `key` (§6.8). The first body fetched after the login MUST then be a USUB body signed by
  that key, as for an import link. Otherwise the client saves nothing.
- Without `key`, the client pins the first body on first use (§8.2). A token response carries no key, because a
  key received over the same TLS connection would add no assurance.
- When the user logs in again for a subscription that has a pinned key, the body MUST pass every check of §8.2
  (signature by a pinned key, the pinned `id`, `issued_at` not going back). A login therefore cannot replace a
  pinned subscription with one of another provider or another user.
- A signed `account.login_url` moves the login URL (§8.3, §10.6). A client ignores the field in an unsigned body,
  so an attacker who can only tamper with a response cannot send the user to another host to log in.

**Phishing.** A login link can name a hostile login URL. These measures limit the damage:

- The user types the password in the browser, which shows the real address, and a password manager fills a
  password only on the site it belongs to. A form inside a client could offer neither.
- The client shows the host in full before it opens the browser. For a name with non-ASCII labels it also shows
  the `xn--` form.
- With a `key` in the link, the client shows the key fingerprint, as an import preview does.
- A client opens the browser only after the user chose to log in at the host shown. That choice is the
  confirmation §6.8 requires.

**Privacy.** What the browser tells the provider's website, its own cookies included, is between the browser and
that site and is outside this standard. The client itself sends `client_id` and the redirect URI, which name the
app and are the same for every installation of it; the optional `usub_label`; and what every request reveals (IP
address, `User-Agent`, `Accept-Language`). No value identifies the device, and no field exists for one (§2). A
client MUST NOT put a per-device or per-installation value into `client_id`, the redirect URI or any other
parameter. `state` and the PKCE values are random and fresh for every request.

`usub_label` names the login in the provider's list of the user's logins. It is optional and empty by default, and
it holds only what the user typed or picked. A client MUST NOT fill it in by itself or derive it from the device
(device name, hardware name, host name, OS user name or serial number). A panel MUST NOT require it and MUST NOT
treat it as an identifier.

## 9. Notes for panel authors

This section is informative. It covers error answers, cheap partial bodies and running a login.

**Errors.** A user whose plan ran out is best served with `200`, `account.state` set to expired, and
`account.renew_url`. The client keeps its data and shows the renewal link. A panel that refuses to serve a body
answers `402` with a problem body whose `usub_url` is the renewal page (§6.9). Use `403` for a disabled account,
`404` or `410` for a removed one, `429` with `Retry-After` when rate limiting, and `503` with `Retry-After` for
maintenance.

**Partial bodies.** The ETag is opaque to clients. A panel that wants cheap answers builds it from per-section
versions it already has, so it can decide what to send before building anything, for example
`"<servers>.<brand>.<account>.<limits>.<lang>.<encoding>"`:

```php
[$servers, $brand, $account, $limits] = parseEtag($request->header('USUB-Base'));   // null when unknown
if ($servers !== $this->serversVersion($user)) {   // e.g. max(updated_at) and count of this user's configs
    $body->setServers($this->mapServers($user));
}
if ($brand !== $this->brandVersion()) {            // provider-wide; cached in memory
    $body->setBrand($this->brand());
}
// ... one test per section; nothing changed: 304
```

- Make language and encoding part of the ETag. A request for another language or encoding then gets a full body.
- Deletions do not raise `max(updated_at)`. Combine it with `count(*)`, use soft deletes, or use a version counter
  that every write bumps. Otherwise a removed server is never sent.
- Give `limits` its own version, apart from `account`, so that a usage change costs a partial body of only
  `limits`.
- Provider-wide data (brand, announcement, routing, server templates) can be cached in memory per version. A
  partial body then costs the token lookup plus the changed per-user sections.
- Put a user identity that many servers share into `account.credentials` once (§4.5).
- Keep server ids stable. They carry the user's selection and history.

**Login (§10).**

- **Use an OAuth library.** The wire format is that of OAuth. USUB adds one metadata member
  (`usub_subscription_url`), the redirect URI rules of §10.3 and the `usub_label` parameter. In tests with two
  server libraries, the USUB-specific code stayed under 60 lines for each: a client lookup that accepts every
  `client_id`, the redirect URI check, the label, the metadata member and the subscription endpoint.
- **One origin.** The issuer, the metadata, both endpoints and the subscription URL share one origin (§8.8). The
  metadata is the same for every user and can be a static file. A library that publishes it only as
  `/.well-known/openid-configuration` needs an alias at `/.well-known/oauth-authorization-server/usub`.
- **Other OAuth flows.** The issuer `https://<host>/usub` keeps USUB apart from what else the host runs (§10). An
  authorization server at the root, or at another path, for an API, an AI connector or single sign-on, keeps its
  own registration, scopes and redirect rules. USUB asks of it only that it accepts no USUB token (§8.8). Route
  `/.well-known/oauth-authorization-server/usub` to the USUB metadata before any catch-all route for well-known
  paths. Give the USUB authorization server its own endpoints, or make a shared library apply the rules of §10.3
  only to requests that arrive at them. Keep the two kinds of token apart (§8.8): with one token store, a scope
  or an audience that each protected endpoint checks is enough.
- **Metadata lists.** Publish `"none"`, `"S256"` and `"code"` in the metadata lists (§10.2), also when the library
  offers more. Clients look for these values and ignore the others.
- **Scopes.** Clients send no `scope`. If the library refuses to issue a token without one, give it a default
  scope (RFC 6749 §3.3). If it ties refresh tokens to a scope such as `offline_access`, configure it to issue them
  without.
- **Redirect URIs.** Check the form of a redirect URI (§10.3); there is no list of clients to check against. The
  default policy is in [`registry/redirect-uris.json`](registry/redirect-uris.json) and can be loaded as it is:
  two patterns that are always accepted, and the list of claimed https redirects. Reject every other URI, and
  compare the `redirect_uri` of the token request with that of the authorization request as exact strings.
- **User approval.** Require a user action on every authorization (§8.8). Check the library's default: some
  libraries remember a consent per `client_id` and skip the page the next time. Turn that off, so that every login
  is a new grant.
- **`iss`.** Send `iss` in the authorization response (RFC 9207). Most libraries have a setting for it.
- **Codes.** At least 128 bits of randomness, single use, valid for at most 60 seconds, bound to `client_id`,
  `redirect_uri` and `code_challenge`. 60 seconds is enough because the client exchanges the code at once, with no
  person involved.
- **Tokens.** At least 128 bits of randomness, or signed tokens with an equivalent guarantee. Store hashes.
- **Lifetimes.** Suggested: an access token of 12 hours, and a refresh token that lapses after 90 days without
  use.
  - 12 hours is the default refresh interval (§4.1). A client obtains a new access token whenever the old one has
    run out (§10.6). A refresh shortly before or shortly after the 12 hours therefore succeeds, and no request
    fails on the way. A stolen access token is usable for half a day at most.
  - The 90 days of the refresh token count from its last use. A running client uses it at least every 7 days, the
    longest refresh interval, so only a device that was off for three months has to log in again. An active user
    should not be cut off on a fixed date.
  - A long-lived access token without a refresh token also conforms.
- **Rotation and lost responses.** Rotating the refresh token on use is good practice (RFC 9700 §4.14), and many
  libraries end the whole login when a rotated-out token appears again. On a bad network the response to a token
  refresh can be lost. The client then still holds the old token, and its next attempt ends the login. Where the
  library allows it, keep the previous refresh token valid until the new one has been used once, or for a short
  overlap. Without such an overlap the user has to log in again, which is safe but inconvenient.
- **`401` and `404`.** The two statuses have different meanings (§10.6). `401` with
  `WWW-Authenticate: Bearer error="invalid_token"` tells the client that the access token is no longer valid and
  that it should use the refresh token. `404` tells it that the subscription of this login is gone. Answer a
  request without an `Authorization` header with `401` as well.
- **Caching.** Send `Vary: Authorization` and `Cache-Control: private` on every response to a request with a token
  (§6.2).
- **Subscription id.** Keep the body's `id` the same for the user across logins. It names the user's subscription,
  and a client that pinned it refuses a body with another id.
- **List of logins.** Show the user their logins (label, `client_id`, `User-Agent`, created, last used) with a way
  to end one or all, and end all of them when the password changes. Do not try to tell devices apart beyond that
  (§2).
- **The login page.** Rate limits, lockouts, captchas and uniform error messages are matters of the login page, as
  for any web login, and are outside this standard. On the token endpoint, limit failed requests per source
  address.
- **CORS.** No endpoint needs CORS, because clients are native apps.
- **Logs.** Keep token endpoint request bodies, `Authorization` headers and the query of authorization URLs
  (`code`, `state`) out of logs.
- **Legacy apps.** An app that only accepts a URL cannot use a login. Keep issuing URL tokens to serve such apps.

## 10. Login

A subscription URL that contains a token is the simplest way to subscribe. This section leaves it unchanged, and a
provider that only hands out URLs implements none of it. Login is a second way to subscribe. The user logs in on
the provider's own web page, in the browser, and the client receives tokens with which it fetches the
subscription. No URL contains a secret, and the client does not see a password.

| Method | The user | What the client holds |
|---|---|---|
| **URL token** | Pastes or scans the subscription URL, or opens an import link (§6.8). | The URL, which is the secret. |
| **Login** | Logs in on the provider's page with whatever the provider offers: a password, a one-time code, a second step, a passkey or single sign-on. | An access token, and usually a refresh token. The subscription URL holds no secret. |

Login is OAuth 2.0: the authorization code grant (RFC 6749) with PKCE (RFC 7636), used as RFC 8252 describes for
native apps and within the limits of RFC 9700. The wire format is that of OAuth, so existing libraries work on
both sides. Discovery uses OAuth authorization server metadata (RFC 8414). USUB adds one metadata member,
`usub_subscription_url` (§10.2); fixed rules for redirect URIs without registration (§10.3); and one optional
parameter, `usub_label` (§10.4).

Login is OPTIONAL for panels and for clients.

**Scope of the rules.** A provider may run other OAuth flows on the same host: an API, an AI connector, single
sign-on. USUB login therefore has an authorization server of its own, the **USUB authorization server**, at its
own issuer, usually `https://<host>/usub` (§10.2). Every rule in this section and in §8.8 that binds "a panel"
binds the USUB authorization server and the subscription endpoint, and nothing else. Other authorization servers
on the same origin keep their own rules for registration, scopes and redirect URIs, and they place no requirement
on the USUB one. The USUB authorization server may share code, a user database or a login page with them; it must
not share their client rules or their tokens (§8.8).

### 10.1 What a login yields

A login yields a token response (§10.4) with an access token and, optionally, a refresh token. The subscription
URL comes from the metadata (§10.2). It is the same for every user and holds no secret.

- A refresh is the request of §6.1 with `Authorization: Bearer <access token>` added (§10.5). `304` and partial
  bodies (§6.5), signatures and pinning (§8.2), and moves and backups (§8.3) work as for any subscription.
- Each login has its own tokens, so the provider can show the user their logins and end one of them while the
  others continue.
- Login uses no scopes. A token gives access to one thing, the user's subscription. A client sends no `scope`, a
  panel applies its default when none is sent (RFC 6749 §3.3), and a client ignores a `scope` in a response.

### 10.2 Starting a login: discovery

A login starts from the provider's authorization server metadata (RFC 8414), a small JSON document at a
well-known URL. That URL is the login URL. A client reaches it from any of three inputs:

| The user gives | The client |
|---|---|
| A **provider address**: a host name with no scheme and no path (`example.com`), with an optional port. | Takes `https://<host>/usub` as the issuer and fetches `https://<host>/.well-known/oauth-authorization-server/usub`. If the answer is anything other than valid metadata, the provider offers no login at this address. |
| A **login link** `usub://login?url=…` (§6.8), clicked, pasted or scanned. | Fetches `url`. The answer must be valid metadata. |
| An **https URL**, pasted. | Fetches it as for any import. The answer tells the client what the URL is (§6.3): a subscription is imported, and metadata starts a login. |

The login URL is built from the issuer as RFC 8414 §3.1 specifies: `/.well-known/oauth-authorization-server` is
inserted between the host and the issuer's path. For the usual issuer `https://panel.example.com/usub` it is
`https://panel.example.com/.well-known/oauth-authorization-server/usub`. A provider address always means that
issuer, with the path `/usub`. A client tries no other well-known path: the document at the root belongs to
whatever other authorization server the host runs, if any (§10).

A panel MAY use another issuer, with another path or none, for example `https://panel.example.com/t1` with the
login URL `https://panel.example.com/.well-known/oauth-authorization-server/t1`. Such a login is then reached
only through a login link or a pasted login URL, not through a provider address.

```
GET /.well-known/oauth-authorization-server/usub HTTP/1.1
Host: panel.example.com
User-Agent: <ClientName>/<version> (<platform>)
Accept: application/json
```

```
HTTP/1.1 200 OK
Content-Type: application/json
```
```json
{
  "issuer": "https://panel.example.com/usub",
  "authorization_endpoint": "https://panel.example.com/usub/oauth/authorize",
  "token_endpoint": "https://panel.example.com/usub/oauth/token",
  "response_types_supported": ["code"],
  "grant_types_supported": ["authorization_code", "refresh_token"],
  "code_challenge_methods_supported": ["S256"],
  "token_endpoint_auth_methods_supported": ["none"],
  "authorization_response_iss_parameter_supported": true,
  "usub_subscription_url": "https://panel.example.com/usub/subscription"
}
```

The same document is [`examples/oauth-authorization-server.json`](examples/oauth-authorization-server.json). It is
plain JSON with the member names of RFC 8414, in snake_case. It holds no secret and no per-user data, so it can be
a static file. `usub_subscription_url` is a USUB extension member, which RFC 8414 §2 allows. Its presence tells a
client that this authorization server serves a USUB subscription.

| Member | A panel | A client |
|---|---|---|
| `issuer` | MUST send. | MUST check that the login URL is the well-known URL of this issuer (RFC 8414 §3.3). For a provider address, `issuer` is then exactly `https://<host>/usub`. |
| `authorization_endpoint` | MUST send. | Opens this page in the browser (§10.3). |
| `token_endpoint` | MUST send. | Exchanges the code and refreshes tokens here (§10.4). |
| `usub_subscription_url` | MUST send. | Fetches the subscription here with the access token (§10.5). The URL holds no secret. |
| `response_types_supported` | MUST send, with `"code"` in it. | Ignores it. |
| `code_challenge_methods_supported` | MUST send, with `"S256"` in it. | MUST refuse to log in when `"S256"` is not listed. |
| `token_endpoint_auth_methods_supported` | MUST send, with `"none"` in it. The default that RFC 8414 defines for an absent member does not include `"none"`. | Ignores it. |
| `authorization_response_iss_parameter_supported` | MUST send `true` (§8.8). | Checks `iss` in every callback, whatever this member says. |
| `grant_types_supported` | SHOULD send `["authorization_code", "refresh_token"]`. | Ignores it. |
| any other member | MAY send, for example a library's other members or those of OpenID Connect. | Ignores it. |

- A panel may list more values than these (other response types, other authentication methods). A client looks
  only for the values named here.
- `issuer`, the two endpoints and `usub_subscription_url` MUST have one origin (§8.8), which is then also the
  origin of the login URL. Each is an absolute https URL of at most 2,048 characters without a fragment, and
  `issuer` also has no query. A client rejects metadata that fails a check and opens nothing.
- The client follows no redirect for this fetch. It also rejects metadata that a pasted URL reached through a
  redirect, because the login URL is the URL the user gave. The fetch carries no cookies and no `Referer`.
- The client fetches the metadata anew for every login. With the tokens it stores the login URL, the issuer, the
  token endpoint and the subscription URL.
- Before it opens the browser, the client shows the host and waits for the user (§8.8).

### 10.3 The authorization request

The client opens `authorization_endpoint` in the user's browser (§8.8) with these query parameters, added to any
query the URL already has:

| Parameter | Value |
|---|---|
| `response_type` | `code` |
| `client_id` | The client's app id (below). |
| `redirect_uri` | Where the browser sends the user back (below). |
| `state` | Fresh random text for this request, with at least 128 bits of randomness. |
| `code_challenge` | `BASE64URL(SHA-256(code_verifier))`, without padding (RFC 7636). |
| `code_challenge_method` | `S256`. No other method is allowed. |

```
https://panel.example.com/usub/oauth/authorize?response_type=code
    &client_id=com.example.app
    &redirect_uri=http%3A%2F%2F127.0.0.1%3A49152%2Fcallback
    &state=EXAMPLESTATE
    &code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
    &code_challenge_method=S256
```

The line breaks are for reading only. The provider decides what happens on the page: password, one-time code,
second step, captcha, password reset, sign-up. When the user is done, the browser is sent to the redirect URI:

```
http://127.0.0.1:49152/callback?code=EXAMPLECODE&state=EXAMPLESTATE&iss=https%3A%2F%2Fpanel.example.com%2Fusub
```

When the user refused or the request failed, the callback carries `error` (for example `access_denied`) in place
of `code` (RFC 6749 §4.1.2.1). The client checks `state` and `iss` first and drops a callback in which either is
missing or wrong (§8.8). When the user closes the browser, no callback arrives, and a client stops waiting after
10 minutes at most.

A panel refuses a request without `code_challenge`, and a request whose `code_challenge_method` is anything other
than `S256`. The method has no default and must be written out. The panel may refuse with an error page or with an
`error` redirect to a valid redirect URI. In both cases it MUST NOT issue a token for such a request.

#### `client_id`

`client_id` is the client's own app identifier in reverse-DNS form (`com.example.app`): 1 to 128 characters of
`[A-Za-z0-9._-]`, the same for every installation. It is informational. A panel shows it in the user's list of
logins and binds the code to it.

- The USUB authorization server MUST NOT require registration, MUST NOT reject an unknown `client_id`, and MUST
  NOT grant or refuse anything because of its value. Another authorization server of the same provider may
  register its clients; a USUB client never uses such a registration.
- An open standard has no registry in which every client could be entered at every panel, and a public client
  cannot prove its id in any case (RFC 8252 §8.6). The protection comes from PKCE and from the user's action on
  the page.

#### Redirect URI

`usub://` MUST NOT be used as a redirect URI: several apps may register that scheme (§6.8), and a callback has to
return to the app that started the login. A redirect URI carries no query and no fragment. A panel MUST accept
these two forms without registration:

| Form | Example | For |
|---|---|---|
| **Loopback** (RFC 8252 §7.3): `http`, the host `127.0.0.1` or `[::1]`, any port, any path. | `http://127.0.0.1:49152/callback` | Desktop clients. The client listens on a free port of the loopback interface only, for this one callback, and answers it with a short "return to the app" page. |
| **Private-use scheme** (RFC 8252 §7.1): a scheme that contains at least one dot and is the reverse of a domain name the app's author controls, followed by `:/` and a path, with no authority. | `com.example.app:/oauth/callback` | Mobile clients. On Apple platforms the system authentication session delivers the callback only to the app that started it. |

- A panel MUST reject every other redirect URI and show an error page; it MUST NOT redirect to it. This covers
  `http` to any other host (`localhost` included), a scheme without a dot (`usub:`, `myapp:`), a private-use
  scheme followed by `//`, and any `https` URL that is not listed.
- A claimed https redirect (App Links, Universal Links; RFC 8252 §7.2) is on the app author's own origin, which a
  panel cannot tell from any other website without a list. A panel accepts such a URI only when it is listed for
  the `client_id` of the request, and only as the exact string.
- The default list is in the repository: [`registry/redirect-uris.json`](registry/redirect-uris.json). It holds
  the two always-accepted forms as regular expressions, and `clients`, the claimed https redirect URIs of client
  apps. Each entry has the app's `client_id`, its `name`, its `redirect_uris` and the `proof_domain` whose
  `/.well-known/assetlinks.json` and `/.well-known/apple-app-site-association` show that the app's author controls
  those URLs. An app is added by a pull request, and a maintainer checks the two files. The list starts empty. A
  panel SHOULD load this file as its policy and MAY add entries of its own.
- A listing gives an app a working https redirect. It is not a client registration, and a client MUST NOT depend
  on it: every client supports one of the two forms above.
- The `redirect_uri` of the token request (§10.4) MUST equal that of the authorization request, character for
  character, port included.
- The loopback callback is the only use of plain `http` in the standard, and it stays on the device.

### 10.4 The token request

The client exchanges the code at `token_endpoint` (RFC 6749 §4.1.3) in a form-encoded `POST`:

```
POST /usub/oauth/token HTTP/1.1
Host: panel.example.com
User-Agent: <ClientName>/<version> (<platform>)
Content-Type: application/x-www-form-urlencoded
Accept: application/json

grant_type=authorization_code&code=EXAMPLECODE
&redirect_uri=http%3A%2F%2F127.0.0.1%3A49152%2Fcallback
&client_id=com.example.app
&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
&usub_label=Work%20laptop
```

| Parameter | Value |
|---|---|
| `grant_type` | `authorization_code` |
| `code` | The code from the callback. |
| `redirect_uri`, `client_id` | Exactly as in the authorization request. |
| `code_verifier` | The PKCE verifier: 43 to 128 characters (RFC 7636 §4.1). |
| `usub_label` | Optional. The user's own name for this login (§8.8): plain text, at most 32 characters. |

The line breaks in the body are for reading only. The request has no client secret and no `Authorization` header.
`usub_label` is sent here because this request goes directly from the client to the panel in a `POST` body,
whereas authorization parameters pass through the browser's address bar and history.

```
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "access_token": "EXAMPLEACCESSTOKEN",
  "token_type": "Bearer",
  "expires_in": 43200,
  "refresh_token": "EXAMPLEREFRESHTOKEN"
}
```

| Member | Required | Meaning |
|---|---|---|
| `access_token` | yes | Sent with every fetch of the subscription (§10.5). Opaque to the client. |
| `token_type` | yes | `Bearer`, in any letter case. Any other value fails the login. |
| `expires_in` | no | Seconds for which the access token is valid, counted from the response. When it is absent, the client uses the token until the panel answers `401`. |
| `refresh_token` | no | Used to obtain a new access token without the user (§10.6). When it is absent, the user logs in again once the access token ends. |

The response is the JSON document of RFC 6749 §5.1. It has no protobuf form. A client ignores unknown members.

An error is the JSON document of RFC 6749 §5.2 with status `400`:

```
HTTP/1.1 400 Bad Request
Content-Type: application/json
Cache-Control: no-store

{"error": "invalid_grant"}
```

| `error` | Meaning for the client |
|---|---|
| `invalid_grant` | The code or the refresh token is wrong, used, expired or revoked. The login has failed, or has ended (§10.6). |
| `invalid_request`, `unsupported_grant_type`, `invalid_client`, others | A general failure of this login. |

`error_description` is meant for developers. A client does not show it as a message from the provider.

**After the token response.** The client fetches the subscription (§10.5) without `If-None-Match` and `USUB-Base`
and applies the body.

- With a `key` from a login link, that first body MUST be signed by the key (§6.8, §8.8).
- The client saves the subscription only when the body is accepted. It then stores the subscription URL, the login
  URL, the issuer, the token endpoint and the tokens.
- When the fetch or a check fails, the client saves nothing and SHOULD log out (§10.7), so that no unused login
  remains at the provider.

### 10.5 Fetching the subscription

```
GET /usub/subscription HTTP/1.1
Host: panel.example.com
Authorization: Bearer EXAMPLEACCESSTOKEN
User-Agent: <ClientName>/<version> (<platform>)
Accept: application/vnd.usub.v1+protobuf, application/vnd.usub.v1+json;q=0.9
Accept-Language: en
If-None-Match: "<ETag of the last body applied>"
USUB-Base: "<the same ETag>"
```

- All of §6 applies. A login subscription differs from a URL-token subscription in two points: the request has an
  `Authorization` header (RFC 6750), and the token identifies the user while the URL is the same for all users.
- A client MUST send the token on every fetch of a subscription that came from a login, and MUST NOT put the token
  in the URL.
- The response adds `Authorization` to `Vary` (§6.2) and remains `Cache-Control: private`.
- The ETag, `304`, partial bodies and signatures work as for any subscription. A `.sig` file (§8.2) is on the same
  origin, and the client requests it with the same `Authorization` header.
- The client fetches the logo and the favicon (§4.9) without the token.
- The client follows no redirect (§8.8).
- A signed `moved_to` or signed backups may name another origin, and the client then sends the token there (§8.3,
  §8.8).

### 10.6 Lifetime, token refresh, logging in again

**Token refresh.** A client MUST support the refresh token grant (RFC 6749 §6):

```
POST /usub/oauth/token HTTP/1.1
Host: panel.example.com
Content-Type: application/x-www-form-urlencoded
Accept: application/json

grant_type=refresh_token&refresh_token=EXAMPLEREFRESHTOKEN&client_id=com.example.app
```

- The response is a token response as in §10.4. A `refresh_token` in it replaces the stored one (rotation, RFC
  9700 §4.14). When the response has none, the stored one remains. The client stores the new tokens before it
  uses them.
- Before a subscription refresh, the client obtains a new access token if `expires_in` has run out by its own
  count or will run out within the next minute. It also does so when a subscription refresh is answered with
  `401`, and then repeats that refresh once. A client refreshes tokens at no other time.
- A token refresh is automatic and needs no user. The client sends it only to the token endpoint stored with the
  tokens.
- `invalid_grant` means that the login has ended. A network error or a `5xx` does not end the login: the client
  keeps its tokens and tries again at the next refresh with the refresh token it has.
- That next attempt can still end the login. This happens when the lost response had rotated the refresh token
  and the panel treats the old one as replayed (§9). The client is then logged out as after any `invalid_grant`.

**Statuses.** For a subscription that came from a login, two statuses have a meaning of their own. For every other
status §6.9 applies, and the client keeps its tokens.

| Status | Meaning | The client |
|---|---|---|
| `401` | The access token is invalid or expired. The panel sends it with `WWW-Authenticate: Bearer error="invalid_token"` (RFC 6750). | Refreshes the token and repeats the request once. It is logged out when it has no refresh token, when the token refresh fails with `invalid_grant`, or when the repeated request is answered with `401` again. |
| `404` | The subscription of this login was revoked or removed. | Does not try the refresh token. On the first and second `404` in a row it keeps its tokens, marks the subscription as not found and refreshes as usual, so a single misrouted answer does no harm. On the third it is logged out. |

**Logged out.** A logged-out client:

- keeps everything except the tokens: servers, credentials, the user's selection, the pinned key and id. It does
  not disconnect. Whether the servers still accept the user is for the provider to decide, and the client does not
  guess;
- marks the subscription as logged out and offers "log in again". It uses no modal dialog and does not raise an OS
  notification on every refresh;
- stops refreshing the subscription automatically until the user logs in again.

For a subscription with a URL token, `401` and `404` have the meaning of §6.9. A signed `account.login_url` gives
such a subscription a "log in again" as well (below).

**Logging in again** is a complete new login from the stored login URL, with fresh metadata, the browser and new
tokens. Afterwards:

- the new tokens, issuer, token endpoint and subscription URL replace the stored ones, and the client drops the
  stored ETag, so the first fetch returns a full body;
- when a key is pinned, that body must pass every check of §8.2. If it fails, the old data stays and the client
  reports the error;
- when nothing is pinned and the body carries an `id` other than the stored one, the user has logged in to another
  account. The client says so and asks before it replaces anything.

**The login URL** stored with a subscription is the one the login started from. A signed body may replace it with
`account.login_url` (§8.3), which is how a provider moves its login to another origin. The tokens the client holds
continue to go to the endpoint that issued them, and the new login URL is used from the next login on. A client
ignores the field in an unsigned body.

### 10.7 Logout

When the user removes a subscription that came from a login, or chooses to log out, the client tells the provider:

```
DELETE /usub/subscription HTTP/1.1
Host: panel.example.com
Authorization: Bearer EXAMPLEACCESSTOKEN
```

```
HTTP/1.1 204 No Content
```

- The panel revokes the access token and the refresh token of this login and leaves other logins untouched. It
  answers `204`. It answers an already invalid token with `401`, which is equally final for the client.
- The client sends the request once, on a best-effort basis, and forgets the tokens whatever the answer. When the
  request failed, the client tells the user that the login may still be listed at the provider, with
  `account.panel_url` when it has one.
- After a logout without removal, the subscription is in the logged-out state of §10.6.
- `DELETE` is defined only for a request with a token. A URL-token subscription has no logout.
- A token revocation endpoint (RFC 7009) is not required, and a client does not look for one.

### 10.8 Why OAuth, and what is left out

- **Login in the browser** is the established pattern for native apps (RFC 8252). The provider's page already
  handles passwords, one-time codes, second steps, captchas, password reset, passkeys and single sign-on, and the
  provider can change any of these without a new revision of this standard or a new version of any client. The
  client does not handle a password, and the user types it where the address bar and the password manager can
  vouch for the site.
- **PKCE** makes this safe for public clients, which have no secrets and no registration.
- **The exact OAuth wire format** lets a panel or a client use an existing library for the part where mistakes
  cost most.
- **OAuth metadata (RFC 8414)** is the standard way of discovery. Server libraries publish it and client
  libraries read it.
- **An issuer of its own** (`/usub`) lets USUB login sit next to any other OAuth flow on the same host. USUB needs
  rules that an API or an AI connector does not want (no registration, any `client_id`, fixed redirect forms, no
  scopes), and they need rules USUB does not want. RFC 8414 issuers with a path give each its own document and
  endpoints, and nothing on the wire has to mark a request as a USUB one.
- **Tokens in a header** keep the secret out of URLs, and so out of logs, histories, screenshots and shared links.

The following are deliberately left out:

- **Client registration, client secrets and scopes.** There is no registry to register at, a public client cannot
  keep a secret, and there is one thing to authorise.
- **OpenID Connect.** The client needs no identity token, because the subscription body already carries the
  account (§4.7). A panel built on an OpenID Connect library works, and a client ignores its extra members.
- **The implicit and password grants.** RFC 9700 forbids them, and a client does not collect a password.
- **The device grant, pushed requests and sender-constrained tokens.** They add more parts than a subscription
  fetch justifies. A later revision can add them compatibly (§7.1).
- **A `user=` parameter in the login link.** It would put a personal identifier into links that get shared.
- **Cookies.** The client sends none. The cookies of the user's browser belong to the browser and the provider's
  site.

## 11. Appendix: why two encodings

One realistic body was measured: 50 servers (30 VLESS with XHTTP+REALITY or WS+TLS, 3 VMess, 4 Trojan over gRPC,
2 Shadowsocks 2022, 3 Hysteria2, 1 TUIC, 3 WireGuard, 1 AmneziaWG, 2 OpenVPN, 1 IKEv2), 3 balancers, one shared
credential with a client certificate, key and CA, one announcement, account, links and routing. Fake data, random
keys; protoc 25.2 and python-protobuf 4.25; gzip level 6; the brotli CLI.

| Bytes | raw | gzip | brotli q5 | brotli q11 |
|---|---|---|---|---|
| JSON, pretty (2-space) | 39,053 | 8,703 | 8,227 | 7,707 |
| JSON, minified | 24,698 | 8,206 | 7,846 | 7,437 |
| Protobuf binary | 14,388 | 7,567 | 7,246 | 6,998 |

- Uncompressed, protobuf is 42 % smaller than minified JSON. With HTTP compression the gap is 6–8 % (about
  0.5 KB). Roughly 4.5 KB of the body is key and certificate material that no codec can shrink.
- Parsing (C-backed parsers called from Python, on a desktop PC): protobuf to a typed message in about 15–65 µs,
  JSON to an untyped tree in about 95–175 µs. Both are far below one network round trip.

Binary offers a strict typed contract (generated code) and a smaller size without compression. JSON offers easier
debugging and suits panels without protobuf tooling. The saving that matters most on a bad network is the `304`, which
costs the same in both. The model is defined once in the `.proto`, so both encodings carry the same information, and a
later major version could drop either without changing a field.
