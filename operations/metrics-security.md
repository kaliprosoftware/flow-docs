# Metrics security

> **Metrics:** [Setup](metrics.md) • [Security](metrics-security.md) • [Metric list](metrics-reference.md) • [Queries](metrics-queries.md)

How to protect the [metrics endpoint](metrics.md) with TLS, a credential and a list of allowed addresses.

## Securing the endpoint

The metrics listener speaks **plain HTTP with no authentication and no source restriction** unless you set `tls`, `auth`, and/or `allow`. Anyone who can reach the port can read route names, traffic volumes, error rates and backend hostnames unless you do.

```kdl
system {
    metrics {
        listen "127.0.0.1:9090"
        tls cert-path="/etc/flow/certs/metrics.crt" key-path="/etc/flow/certs/metrics.key"
        auth {
            bearer token-file="/etc/flow/metrics-token"
        }
        allow {
            cidr "10.0.0.0/8"
        }
    }
}
```

- **`tls` encrypts the connection** — the same cert/key pair a service listener's own `cert-path`/`key-path` would use.
- **`auth` requires a credential on every scrape** — exactly one of `basic` or `bearer`, the two schemes Prometheus's own scrape configs support natively (so no custom header is ever needed on the scraper side). A request with a missing or wrong credential gets `401` with a `WWW-Authenticate` header naming the scheme; nothing about `/metrics`'s content is returned.
- **`allow` restricts which source addresses may scrape at all** — see [`allow`](#allow) below. Checked *before* `auth`: a disallowed peer gets `403` no matter what credential it sends, since there's no credential that makes a disallowed network position allowed.
- Bind it to loopback (`127.0.0.1`) or to an internal interface, and let your scraper reach it over a trusted network — `tls`/`auth`/`allow` are defense in depth, not a reason to expose the port more broadly.
- **A non-loopback `listen` with all three absent is refused at config load** — see [`insecure-allow-public`](#insecure-allow-public) for the explicit opt-out. With at least one of the three set, Flow instead just logs a warning at startup naming whichever is still missing.
- Use network controls (firewall, security group, Kubernetes `NetworkPolicy`) to restrict who can connect.

### `insecure-allow-public`

```kdl
metrics {
    listen "0.0.0.0:9090"
    insecure-allow-public true
}
```

The explicit, named opt-out of the refusal above. Setting it has no effect at all unless
`listen` is non-loopback *and* `tls`/`auth`/`allow` are all absent — the one combination that
would otherwise refuse to start. With it set, Flow starts, but logs a loud warning on every
single start:

```
metrics endpoint is not bound to a loopback address and has no TLS, authentication, or IP
allowlist — insecure-allow-public=true overrode Flow's own refusal to start like this; add
tls, auth, or allow to close this
```

There is no middle ground between "refused" and "started with a standing warning" — this flag
is meant to be visible and uncomfortable, not a quiet way to disable the check.

### `allow`

```kdl
allow {
    cidr "10.0.0.0/8"
    cidr "192.168.1.0/24"
}
```

Any number of `cidr "…"` entries (IPv4 or IPv6). A scrape from a source address outside every
listed range gets `403` — no `WWW-Authenticate`, no indication of which scheme (if any) would
have worked, since the problem is the network path, not the credential. Omitting `allow`
entirely, or leaving it as an empty `allow { }` block, means every source address may attempt
to authenticate (or, with no `auth` either, may scrape directly).

### `auth { basic … }`

```kdl
auth {
    basic username="admin" password-env="FLOW_METRICS_PASSWORD"
}
```

| Attribute | Meaning |
|---|---|
| `username` | Required, a plain value — not a secret, so it's just a KDL string. |
| `password-env="VAR"` | `VAR`'s value, read from the environment, **is** the password. |
| `password-file="/path"` | Read the password from this file (trailing newline stripped). |

Exactly one of `password-env`/`password-file`; set both and Flow refuses to load.

**What to actually put in `VAR` or the file: the raw password, nothing else.** Not
`username:password`, not base64, not `Basic <anything>` — Flow does that encoding itself when
it compares against what the client sent (see [Wire format](#wire-format) below, which is
about the *client's* request, not this value). For the example above:

```bash
export FLOW_METRICS_PASSWORD=hunter2
```

or, for `password-file="/etc/flow/metrics-password"`, a file containing exactly:

```
hunter2
```

### `auth { bearer … }`

```kdl
auth {
    bearer token-file="/etc/flow/metrics-token"
}
```

| Attribute | Meaning |
|---|---|
| `token-env="VAR"` | `VAR`'s value, read from the environment, **is** the token. |
| `token-file="/path"` | Read the token from this file (trailing newline stripped). |

Exactly one of `token-env`/`token-file`; set both and Flow refuses to load.

**What to actually put in `VAR` or the file: the raw token, nothing else.** Not `Bearer
<token>` — just the token itself; Flow adds the `Bearer ` prefix expectation on its own side
when checking the client's request (see [Wire format](#wire-format) below). For the example
above, `/etc/flow/metrics-token` should contain exactly:

```
s3cr3t-token-value
```

and with `token-env="FLOW_METRICS_TOKEN"` instead:

```bash
export FLOW_METRICS_TOKEN=s3cr3t-token-value
```

### Wire format

The scheme blocks above configure the credential Flow checks *against*; this is the request
Flow checks *for*. Needed only when talking to the endpoint directly — Prometheus's
`bearer_token`/`bearer_token_file`/`basic_auth` scrape-config options (see
[Scraping](metrics.md#scraping)) already produce the right header, so this section matters for
`curl` or a custom scraper, not for Prometheus itself.

| Scheme | Required header | Case-sensitive? |
|---|---|---|
| `bearer` | `Authorization: Bearer <token>` — capital `B`, exactly one space | Yes — `bearer <token>` and `BEARER <token>` both fail, the same as a wrong token |
| `basic` | `Authorization: Basic <base64(username:password)>` — the standard HTTP Basic encoding | Yes, same as `bearer` |

A missing `Authorization` header, a malformed one, or one in the wrong case all fail exactly
the same way as a wrong credential: `401` with `WWW-Authenticate` naming the configured scheme.
There is no separate "malformed request" status.

### Resolution order

Each credential (`bearer`'s token, `basic`'s password) is resolved by exactly one rule, checked
in this order — stated here once, in full, rather than left to assemble from the attribute
tables above:

1. `token-env` (or `password-env`) is set → that environment variable's value **is** the
   secret. Unset at startup → Flow refuses to start.
2. Else, `token-file` (or `password-file`) is set in KDL → read the secret from that literal
   path. Unreadable → Flow refuses to start.
3. Else (neither given in KDL at all) → read the path itself from `FLOW_METRICS_TOKEN_FILE`
   (or `FLOW_METRICS_PASSWORD_FILE`), then read the secret from that path. Env var unset, or
   the path it names unreadable → Flow refuses to start.
4. Setting both `-env` and `-file` on the same scheme is rejected when the config loads — never
   "one silently wins."

Every outcome here is a startup-time failure, never a silent fallback to "no authentication":
an unresolvable credential behaves exactly like an unreadable TLS certificate.

### Why there's no plain inline `password`/`token`

Every other secret-bearing setting in Flow (`header-transform`'s `upsert` value, for one) accepts a literal value in the KDL file, with a documented "it sits in plain text, protect the file" caveat. `auth`'s credential is deliberately **not** offered that way: unlike a backend-facing header value, this credential gates who can read Flow's own operational data, and this feature exists specifically to close that gap — an inline option would just reopen it for anyone who reaches for the easy path. Source it from a file or the environment instead.

### Supplying the file path without touching the KDL file

Omit `token-file`/`password-file` from KDL entirely and set the matching environment variable instead — step 3 of [Resolution order](#resolution-order) above, the same two-step pattern `--license-file`/`FLOW_LICENSE_FILE` already uses: the env var is consulted only when the KDL attribute is absent, and only names a path — it never holds the secret directly (that's what `token-env`/`password-env` are for).

| Scheme | KDL path attribute | Environment fallback for the path |
|---|---|---|
| `bearer` | `token-file` | `FLOW_METRICS_TOKEN_FILE` |
| `basic` | `password-file` | `FLOW_METRICS_PASSWORD_FILE` |

> **Planned:** mTLS client-cert verification for this listener. See [Roadmap](../roadmap.md#observability).
