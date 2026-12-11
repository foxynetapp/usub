# USUB defaults

The value a client assumes for every field that is absent, `null` or zero. The same defaults are written next to
each field in [`usub.proto`](proto/usub/v1/usub.proto); if the two ever disagree, the `.proto` wins.

Three kinds of default:

- **A value** (for example `300`): the client uses exactly that value.
- **Engine default**: the client passes nothing and lets the protocol implementation use its own value. Used only
  for tuning knobs whose best value depends on the implementation.
- **Off / none / empty**: the feature is not used.

A field marked **required** has no default. Without it, the body is invalid (envelope) or the entry is skipped with a
note (anything inside a section).

Any field not listed here is **off / none / empty** when unset.

## Envelope (`Subscription`)

| Field | Default |
|---|---|
| `format` | required (`"usub"`) |
| `version` | required (`1`) |
| `revision` | `0` |
| `id`, `issued_at` | required in a signed body; otherwise empty |
| `lang` | unknown; the client uses `Content-Language`, else its own UI language |
| `base` | empty: a full body |
| `refresh_interval_secs` | `43200` (12 hours); clamped to `600`–`604800`; a user's own setting wins |
| any absent section | in a full body: empty. In a partial body: unchanged |

## `Brand`

| Field | Default |
|---|---|
| `name` | the subscription URL's host |
| `logo` | none; the client may fetch `/favicon.ico` from the subscription URL's origin, else draws its own placeholder |
| `logo_dark` | `logo` |
| `support_url`, `website_url` | none |

## `Account`

| Field | Default |
|---|---|
| `state` | `ACCOUNT_STATE_ACTIVE` |
| `expires_at` | `0`: never expires |
| `label`, `plan`, `message` | none |
| `credentials` | none: every server carries its own secrets |
| `panel_url`, `renew_url` | none |
| `moved_to` | none: the subscription stays at its URL |
| `backups` | none |
| `login_url` | none: the login URL the client stored stays (a subscription with a URL token has none) |

## `Limits`

| Field | Default |
|---|---|
| `upload_bytes`, `download_bytes` | `0` |
| `total_bytes` | `0`: unlimited |
| `upload_limit_bytes`, `download_limit_bytes` | `0`: not metered apart |
| `traffic_resets_at` | `0`: no reset |
| `connected_devices` | `0` |
| `allowed_devices` | `0`: unlimited |

## `Announcement`

| Field | Default |
|---|---|
| `id`, `title` | required |
| `level` | `ANNOUNCEMENT_LEVEL_INFO` |
| `starts_at` | `0`: already started |
| `ends_at` | `0`: no end |
| `text`, `buttons` | none |

## `Server` and `Display`

| Field | Default |
|---|---|
| `Server.id` | required |
| `Server.requires` | none |
| `Server` config | required: exactly one |
| `Display.name` | required |
| `Display.traffic_multiplier` | `1` |
| `Display.load_percent` | none: no load shown |
| `Display.status` | `STATUS_UNSPECIFIED`: normal |
| `Display.status_until` | `0`: unknown |
| `Display.entry_country` | same as `exit_country` (no relay) |
| `Display.exit_country`, `city`, `description`, `tags` | none |

## `Balancer` and `HealthCheck`

| Field | Default |
|---|---|
| `Balancer.strategy` | required; unset makes the balancer unusable ("needs a newer app") |
| `Balancer.member_ids` | required: 2 to 64 |
| `HealthCheck.url` | the client's own latency-test URL, which the user can set (any 2xx is success; requested through the member's tunnel only) |
| `HealthCheck.interval_secs` | `300`; clamped to `30`–`3600` |
| `HealthCheck.timeout_ms` | `5000`; clamped to `1000`–`30000` |
| `HealthCheck.tolerance_ms` | `50`; clamped to `0`–`1000` |
| `HealthCheck.max_failures` | `2`; clamped to `1`–`10` |

A client MAY let the user override the health-check defaults for all balancers.

## Xray family (`Vless`, `Vmess`, `Trojan`, `Shadowsocks`)

| Field | Default |
|---|---|
| `address`, `port` | required |
| `Vless.id`, `Vmess.id`, `Trojan.password`, `Shadowsocks.password` | required here or from `account.credentials` |
| `Vless.flow` | none |
| `Vless.encryption` | `"none"` |
| `Vmess.security` | `"auto"` |
| `Vmess.alter_id` | `0` (AEAD) |
| `Shadowsocks.method` | required |
| `Shadowsocks.uot` | off |
| `Shadowsocks.uot_version` | `2` |
| `XrayStream` transport | raw TCP |
| `XrayStream` security | none |
| `RawTransport.header_type` | `"none"` |
| `WsTransport.heartbeat_period` | `0`: off |
| `WsTransport.early_data` | `0`: off |
| `GrpcTransport` numeric options | engine default |
| `XhttpTransport.mode` | `"auto"` |
| `XhttpTransport` other options, `Xmux` | engine default |
| `KcpTransport` numeric options | engine default |
| `KcpTransport.header_type` | `"none"` |
| `Tls.server_name` | the server's `address` when it is a host name |
| `Tls.fingerprint` | none: the engine's own TLS stack |
| `Tls.alpn`, `min_version`, `max_version`, `cipher_suites`, `curve_preferences` | engine default |
| `Tls.allow_insecure` | off |
| `Reality.fingerprint` | `"chrome"` |
| `Reality.server_name`, `public_key` | required |
| `Sockopt` numeric options and `domain_strategy` | engine default |
| `Sockopt.dialer_proxy` | none: dial directly |
| `XrayMux.enabled` | off |
| `XrayMux.concurrency` | `8` |
| `XrayMux.xudp_concurrency` | `16` |
| `XrayMux.xudp_proxy_udp443` | `"reject"` |
| `target_strategy` | `"AsIs"`: host names go to the server |

## `Socks` and `Http`

| Field | Default |
|---|---|
| `address`, `port` | required |
| `Socks.udp` | `false`: the client sends no UDP through this server |
| `target_strategy` | `"AsIs"`: host names go to the proxy (`socks5h`) |
| `Socks.username`, `password` | none: no authentication (or from `account.credentials`) |
| `Http.tls` | none: plain HTTP proxy |
| `Http.username`, `password` | none: no authentication (or from `account.credentials`) |
| `Http.headers` | none |
| `sockopt` | as for the Xray family |

## `Hysteria2`

| Field | Default |
|---|---|
| `address`, `port` | required |
| `password` | required here or from `account.credentials` |
| `hop_ports` | none: no port hopping |
| `hop_interval` | `30` seconds |
| `sni` | the server's `address` when it is a host name |
| `obfs` | none |
| `up_mbps`, `down_mbps` | `0`: BBR (no Brutal rates) |
| `insecure` | off |

## `Tuic`

| Field | Default |
|---|---|
| `address`, `port` | required |
| `uuid`, `password` | required here or from `account.credentials` |
| `congestion_control` | `"cubic"` |
| `udp_relay_mode` | `"native"` |
| `alpn` | `["h3"]` |
| `heartbeat` | `10` seconds |
| `sni` | the server's `address` when it is a host name |
| `zero_rtt`, `disable_sni`, `udp_over_stream`, `insecure` | off |

## `WireGuard` and `AmneziaWg`

| Field | Default |
|---|---|
| `private_key` | required here or from `account.credentials` |
| `addresses` | required here or from `account.credentials` |
| `peers` | required: at least one |
| `mtu` | `1420` |
| `dns` | none: the provider or user DNS layer applies |
| `reserved_bytes` | none |
| `WireGuardPeer.public_key`, `address`, `port` | required |
| `WireGuardPeer.allowed_ips` | `["0.0.0.0/0", "::/0"]` |
| `WireGuardPeer.persistent_keepalive` | `0`: off |
| `WireGuardPeer.preshared_key` | none |
| `AmneziaWg.wireguard` | required |
| `AmneziaWg` `jc`, `jmin`, `jmax`, `s1`–`s4`, `h1`–`h4`, `i` | `0` / empty: off (plain WireGuard on the wire) |

## `OpenVpn`

| Field | Default |
|---|---|
| `remotes` | required: at least one |
| `OpenVpnRemote.port` | `1194` |
| `OpenVpnRemote.proto` | `"udp"` |
| `OpenVpnRemote.family` | any |
| `remote_random` | off: remotes in order |
| `verify_x509_type` | `"subject"` |
| `OpenVpnTlsAuth.key_direction` | bidirectional |
| `compress` | none |
| `tun_mtu` | `1500` |
| `mssfix` | engine default |
| `server_poll_timeout` | `120` seconds |
| `reneg_sec` | `3600` |
| `hand_window` | `60` |
| `tran_window` | `3600` |
| `tls_timeout` | `2` |
| `cipher`, `data_ciphers`, `data_ciphers_fallback`, `auth`, `tls_version_min`, `tls_cert_profile`, `tls_cipher`, `tls_ciphersuites`, `tls_groups` | engine default |
| `OpenVpnHttpProxy.port` | `8080` |
| `OpenVpnHttpProxy.auth` | engine default |
| `remote_cert_tls`, `float`, `redirect_gateway`, `route_nopull`, `block_ipv6`, `push_peer_info` | off |

## `Hysteria` (version 1)

| Field | Default |
|---|---|
| `address`, `port`, `up_mbps`, `down_mbps` | required |
| `password` | required here or from `account.credentials` |
| `hop_ports` | none |
| `hop_interval` | `30` seconds |
| `obfs` | none |
| `sni` | the server's `address` when it is a host name |
| `alpn` | `["hysteria"]` |
| `recv_window_conn`, `recv_window` | engine default |
| `insecure`, `disable_mtu_discovery` | off |

## `ShadowTls` (on `Shadowsocks` and `Snell`)

| Field | Default |
|---|---|
| `shadow_tls` | none: a direct connection |
| `version` | `3` |
| `password` | required for versions 2 and 3 |
| `tls.server_name` | required (the cover site) |

## `Snell`

| Field | Default |
|---|---|
| `address`, `port` | required |
| `psk` | required here or from `account.credentials` |
| `version` | `4` |
| `userkey` | none |
| `obfs_mode` | `"none"` |
| `obfs_host` | none |
| `reuse` | off |
| `mode` | `"default"` |

## `Naive`

| Field | Default |
|---|---|
| `address` | required |
| `port` | `443` |
| `username`, `password` | required here or from `account.credentials` |
| `quic` | off: HTTP/2 |
| `quic_congestion_control` | engine default |
| `udp_over_tcp` | off |
| `insecure_concurrency` | engine default (1) |
| `tls.server_name` | the server's `address` when it is a host name |

## `Ssh`

| Field | Default |
|---|---|
| `address` | required |
| `port` | `22` |
| `username` | required here or from `account.credentials` |
| `password`, `private_key` | at least one, here or from `account.credentials` |
| `host_keys` | none: any host key is accepted, and the server is marked |
| `host_key_algorithms`, `client_version`, `ciphers`, `macs`, `kex_algorithms` | engine default |

## `AnyTls`

| Field | Default |
|---|---|
| `address`, `port` | required |
| `password` | required here or from `account.credentials` |
| `tls.server_name` | the server's `address` when it is a host name |
| `idle_session_check_interval`, `idle_session_timeout`, `min_idle_session` | engine default |

## `OpenConnect`

| Field | Default |
|---|---|
| `address` | required |
| `port` | `443` |
| `flavor` | `"anyconnect"` |
| `username`, `password`, `cert_pem`, `key_pem`, `key_password`, `token` | from `account.credentials` when none is set here |
| `auth_group`, `form_entries` | none |
| `server_name` | the server's `address` when it is a host name |
| `peer_fingerprints`, `ca_pem` | none: the system trust store |
| `insecure`, `no_udp`, `compression_disabled`, `pfs` | off |
| `reported_os`, `user_agent`, `version`, `compression_mode`, `mtu`, `dpd_interval` | engine default |

## `Tailscale`

| Field | Default |
|---|---|
| `control_url` | `"https://controlplane.tailscale.com"` |
| `auth_key` | required here or from `account.credentials` |
| `exit_node` | none: only the network's routes |
| `exit_node_allow_lan_access`, `accept_routes`, `ephemeral` | off |

## `Masque`

| Field | Default |
|---|---|
| `address`, `port`, `tls` | required |
| `username`, `password` | none (or from `account.credentials`); not with `warp` |
| `path` | `"/.well-known/masque/ip/{target}/{ipproto}/"`, or `"/"` with `warp` |
| `host` | `tls.server_name`, else `address`; `"cloudflareaccess.com"` with `warp` |
| `http_version` | `3` |
| `disable_version_fallback` | off |
| `remote_dns` | engine default |
| `mtu` | `1280` |
| `warp` | none |
| `MasqueWarp.private_key`, `addresses` | required |
| `MasqueWarp.public_key` | none: the certificate is checked by `tls` |

## `Tailcat`

| Field | Default |
|---|---|
| `server_public_key`, `server_disco_key` | required |
| `private_key` | from `account.credentials`, else a random key |
| `pre_shared_key` | none |
| `derp_map_url` | `"https://tailcat.dev/derpmap.json"` |
| `derp_region` | `0`: any |

## `Tor`

| Field | Default |
|---|---|
| `bridges` | none: direct to the Tor network |

## System VPNs (`Ikev2`, `L2tp`, `Sstp`, `Pptp`)

| Field | Default |
|---|---|
| `address` | required |
| `Ikev2.auth` | `IKEV2_AUTH_EAP_MSCHAPV2` |
| `Ikev2.remote_id` | the server's `address` |
| `Ikev2.local_id` | the username, or the certificate subject |
| `Ikev2.ca_pem`, `Sstp.ca_pem` | none: the system trust store |
| `Ikev2.ike_proposals`, `esp_proposals`, `mobike` | platform default |
| `L2tp`, `Sstp`, `Pptp` `ppp_auth` | platform default |
| `Sstp.port` | `443` |
| `Pptp.port` | `1723` |
| `Pptp.mppe` | platform default |
| `Sstp.allow_insecure` | off |

## `Routing`

| Field | Default |
|---|---|
| `domain_strategy` | `"AsIs"` |
| `rules` | none: all traffic through the tunnel (below the user's own rules) |
| `rule_sets` | none |
| `Rule.action` | required; an unset or unknown action drops the rule |
| `RuleSet.sha256` | required |
| `RuleSet.updated_at` | `0`: unknown (compare `sha256` only) |

## `Dns`

| Field | Default |
|---|---|
| `servers` | none: the user's DNS settings apply |
| `hosts` | none |
| `query_strategy` | `"UseIP"` |
| `disable_cache`, `disable_fallback`, `disable_fallback_if_match` | off |
| `DnsServer.address` | required |
| `DnsServer.port` | the scheme's port: `53` for a plain IP and `tcp://`, `853` for `tls://` and `quic://`, `443` for `https://` |
| `DnsServer.via` | `DNS_VIA_PROXY`: through the tunnel |
| `DnsServer.domains`, `expect_ips` | none |
| `DnsServer.skip_fallback` | off |
| `DnsServer.query_strategy` | `Dns.query_strategy` |
| `DnsServer.timeout_ms` | `4000` |
| `DnsHost.domain`, `addresses` | required |

## Status handling (SPEC §6.9)

| Value | Default |
|---|---|
| `Retry-After` | honoured, clamped to `60`–`86400` seconds |
| Back-off | `60` seconds, doubling, up to the refresh interval |
| Refresh pace after `403` | at most once every `21600` seconds (6 h) |
| `404`s in a row before automatic refreshes stop | `3` |
| Problem body | ignored beyond 16 KiB; `title` 80, `detail` 500 characters |

## Login: authorization server metadata and OAuth members

These members belong to the OAuth 2.0 documents of a login (SPEC.md §10), which are defined outside the body and the
`.proto`. A client does not start a login without a member marked "required".

| Metadata member (RFC 8414) | Default |
|---|---|
| `issuer` | required; the login URL must be this issuer's well-known URL. For a provider address, `https://<host>/usub` |
| `authorization_endpoint`, `token_endpoint` | required; each on the issuer's origin |
| `usub_subscription_url` | required; on the issuer's origin. Its presence marks the document as a USUB login |
| `code_challenge_methods_supported` | required, with `"S256"` in it; the client refuses to log in otherwise |
| `response_types_supported` | a panel sends it with `"code"`; a client ignores it |
| `token_endpoint_auth_methods_supported` | a panel sends it with `"none"`; a client ignores it |
| `authorization_response_iss_parameter_supported` | a panel sends `true`; a client checks `iss` whatever it says |
| `grant_types_supported` and every other member | ignored by clients |

| OAuth member | Default |
|---|---|
| authorization request `scope` | not sent; the panel applies its default |
| authorization response `iss` | required: a callback without it is dropped |
| token request `usub_label` | absent; the client sends only what the user typed or picked |
| token response `expires_in` | absent: the access token is used until the panel answers `401` |
| token response `refresh_token` | absent at login: none, the user logs in again when the access token ends. Absent in a token refresh: the stored one stays |
| token response `scope` and unknown members | ignored |
