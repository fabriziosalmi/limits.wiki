# Testing your output

Two different questions, and both need answering: **does the server accept this file**, and **does the limit actually fire**.

## 1. Does it parse

Run the real checker. This is the step that catches the class of bug described in [Known issues](Known-Issues).

```bash
nginx -t                                   # Nginx
apachectl configtest                       # Apache
haproxy -c -f /etc/haproxy/haproxy.cfg     # HAProxy
```

Traefik has no equivalent one-liner for a static file, so start it against the config in a container and read the startup log: it reports what it could not parse.

Do this **before** the file is in your live configuration. On Nginx you can validate a candidate without touching the running config:

```bash
nginx -t -c /path/to/candidate.conf
```

## 2. Does the limit fire

Parsing is not behaviour. A config can be valid and limit nothing, which is the failure mode of the Traefik path in particular, where a middleware nobody references is silently inert.

```bash
# Fire more requests than the limit allows and watch the status codes
for i in $(seq 1 100); do
  curl -s -o /dev/null -w "%{http_code}\n" http://localhost/api
done | sort | uniq -c
```

You want to see a run of `200` followed by `429` (or `503`, depending on server and configuration). All `200` means the limit is not applied to that path. All `429` from the first request means the limit or the burst is far too tight.

Apache Bench gives you the same answer with concurrency:

```bash
ab -n 100 -c 10 http://localhost/api
```

Test the **paths you configured**, one at a time. A per-path override is exactly the thing that looks fine when you test `/` and does nothing where it matters.

## 3. Watch the logs

```bash
tail -f /var/log/nginx/error.log        # Nginx logs limit_req refusals here
tail -f /var/log/apache2/error.log
tail -f /var/log/haproxy.log
```

Setting `advanced.log_level: debug` in `config.yaml` while tuning makes the refusals visible. Turn it back down afterwards.

## 4. Check what you broke

The interesting test is not the attacker, it is the legitimate user. Before deploying:

- **Load a real page** in a browser and watch for failed assets. A page pulling twenty resources hits your limit twenty times in a second, which is what `burst` exists for
- **Consider your NAT clients.** An office, a university or a mobile carrier arrives from one address. A per-IP limit sized for one person applies to all of them together
- **Consider your monitors and health checks**, which are regular, automated, and will be the first thing you accidentally rate limit

## A safe rollout

1. Generate, and validate with the real checker
2. Deploy with limits **deliberately too generous**
3. Watch the logs for a week for refusals that should not be there
4. Tighten the sensitive paths first: login, password reset, anything that sends mail or costs money
5. Leave the bulk read endpoints loose

Rate limiting that is too tight fails visibly and immediately for real users; too loose fails invisibly and only under attack. Given a choice while you are still learning your traffic, err loose.
