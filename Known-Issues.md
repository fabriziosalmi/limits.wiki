# Known issues

## Nginx: the generated config does not validate

**Tracked as [#6](https://github.com/fabriziosalmi/limits/issues/6), open.**

`limit_req_zone ... rate=` accepts **only** `r/s` or `r/m`. Nothing else. The generator's `_parse_window()` produces other units, so the directive is rejected:

| `window` in config.yaml | emitted | valid |
| --- | --- | --- |
| `1m` (**the default**) | `rate=60r/1min` | no |
| `30s` | `rate=60r/30` | no |
| `2h` | `rate=60r/2h` | no |
| `5m` | `rate=60r/5min` | no |

Because `1m` is what the shipped `config.yaml` uses everywhere, **the default output fails `nginx -t`**. This is not an edge case reachable only with unusual settings.

**Workaround.** Fix the generated file by hand before including it: for a `requests_per_minute` policy the correct form is `rate=<rpm>r/m`. If your window is not expressible as `r/s` or `r/m`, convert it yourself: a limit of 60 requests per 2 hours is `rate=1r/m` rounded, and if that rounding is unacceptable then Nginx's `limit_req_zone` is the wrong tool for that window.

## Nginx: a whitelisted client gets an empty 200

**Not currently tracked.** Observed by reading `ratelimit2nginx.py`; if you hit it, it is worth an issue.

With `whitelist.enabled: true`, the generator emits this inside the `server` block:

```nginx
if ($limit_bypass) {
    return 200;
}
```

`return 200` ends the request with an empty body. So a whitelisted address does not bypass the rate limit and reach the site: it reaches **nothing**, with a 200 status. A whitelist that silently blanks the page for your own office IPs is worse than no whitelist.

There is a second problem in the same feature. The generator writes

```nginx
if ($whitelist) {
   set $limit_bypass 1;
}
```

**outside** the `server` block, at `http` level. Nginx does not allow `if` there, so this is another `nginx -t` failure.

**Workaround.** Leave `whitelist.enabled: false` and express the exemption directly in your own config, with a `geo` map feeding a `limit_req` exclusion, rather than a `return`.

## The other three backends are unverified

Apache, Traefik and HAProxy output has not been validated against their real config checkers in this project's CI. That is not a claim that they are broken; it is a statement that nothing has proved they are correct.

The open issue asks for exactly that: a smoke test that runs each generator and validates the result with `nginx -t`, `apachectl configtest`, `haproxy -c -f`, and Traefik's static-config validation. Until that exists, **you are the validation step**. See [Testing your output](Testing-Your-Output).

## What this means in practice

Generate, then validate, then deploy. Never generate and deploy. On the Nginx path today, expect to edit the output.
