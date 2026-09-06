# Configuration

Everything comes from one `config.yaml`. Five sections.

## global

```yaml
global:
  enabled: true
  requests_per_minute: 60
  burst: 20
  window: 1m
  limit_by: ip
  # limit_by_header: custom_header
```

| Key | Meaning |
| --- | --- |
| `enabled` | Whether a global limit is emitted at all |
| `requests_per_minute` | The allowance |
| `burst` | How many requests may exceed the rate before refusal. Without a burst, a browser loading a page with a dozen assets trips the limit on its own |
| `window` | The period the allowance applies to. **See the Nginx caveat below** |
| `limit_by` | What identifies a client: `ip`, `user_agent`, or `header_name` |
| `limit_by_header` | The header name, when `limit_by: header_name` |

**The `window` caveat.** Nginx accepts only per-second and per-minute rates, so any window other than `1m` (or a value expressible as `r/s`) cannot be represented there. The generator emits it anyway and Nginx rejects the file: see [Known issues](Known-Issues). Apache, Traefik and HAProxy have their own expressible ranges.

**On `limit_by`.** Limiting by IP is the default and the only one that is hard to forge cheaply. `user_agent` and a custom header are trivially spoofed, so treat them as shaping for well-behaved clients, not as a control against someone who does not want to be limited.

## paths

Per-path overrides, taking precedence over `global`:

```yaml
paths:
  /login:
    enabled: true
    requests_per_minute: 10
    burst: 5
    window: 1m
    limit_by: ip
  /api:
    enabled: true
    requests_per_minute: 120
    burst: 40
    window: 1m
    limit_by: ip
  '/search/(.*)':
    enabled: true
    requests_per_minute: 100
    burst: 20
    window: 1m
    limit_by: ip
```

The key is a path, and a quoted key can be a regular expression, as in the `/search/(.*)` example.

The shape of that example config is the right instinct: **the endpoints worth limiting hardest are the ones that cost you when abused**, not the ones with the most traffic. `/login` at 10 per minute is a credential-stuffing brake; `/api` at 120 is generous because legitimate clients are chatty.

## whitelist and blacklist

```yaml
whitelist:
  enabled: false
  ips:
    - 192.168.1.10
    - 192.168.1.11/32
    - 2001:0db8::/32

blacklist:
  enabled: false
  ips:
    - 192.168.1.20
    - 192.168.1.22/32
```

Both accept single addresses and CIDR ranges, IPv4 and IPv6.

**Do not enable the whitelist on the Nginx path right now**: it generates a config that returns an empty 200 to the whitelisted client, and an `if` in a context Nginx does not allow. See [Known issues](Known-Issues).

Whitelisting also deserves a word of caution in general: an address you exempt is an address that is not rate limited, including when it is compromised or shared by a NAT with a few hundred other people behind it.

## advanced

```yaml
advanced:
  log_level: info
```

`debug`, `info`, `warning` or `error` for the rate-limit messages.

Set it to `debug` while tuning, so refusals are visible in the log, then put it back. A rate limiter that never logs is one you cannot tune, and one that logs every refusal at debug in production is a disk-space problem during exactly the attack you built it for.

## Choosing numbers

There is no correct default. The honest procedure:

1. Look at your own access logs and find the 99th percentile request rate for a real user
2. Set the limit comfortably above it, and the burst to cover a page load
3. Deploy, watch the refusals for a week, and adjust
4. Only then tighten the sensitive paths

Starting from someone else's numbers means discovering your real traffic pattern through support tickets.
