# limits Wiki

Generates rate-limit configuration for Nginx, Apache, Traefik and HAProxy from one YAML file, so the same policy can be expressed once and deployed on whichever proxy you run.

There is no documentation site for this project, so this wiki carries the detail: the configuration reference, how to wire the output into each server, and how to verify it before it reaches production.

## Read this first

**The Nginx generator currently produces configuration that Nginx rejects**, including the output of the default `config.yaml`. This is a known open bug, and there is a second problem in the same generator that is not yet tracked. Details and workarounds in [Known issues](Known-Issues).

Whatever you generate, **validate it with the real tool before deploying it**. See [Testing your output](Testing-Your-Output). That is good practice with any generator, and it is not optional here.

## Pages

- **[Known issues](Known-Issues)**: what is broken right now, per backend, with workarounds
- **[Configuration](Configuration)**: every key in `config.yaml` and what it means
- **[Server integration](Server-Integration)**: where the generated file goes for each of the four servers
- **[Testing your output](Testing-Your-Output)**: validating the config, then proving the limit actually fires

## How it works

One `config.yaml` describes the policy: a global limit, per-path overrides, an optional whitelist and blacklist. Four generators turn it into the native syntax of each server, and the output lands under `rate_limit_rules/<server>/`. A GitHub Actions workflow regenerates them.

The design is the same as [patterns](https://github.com/fabriziosalmi/patterns), the sibling project for WAF rules: one source of truth, native output per platform, no runtime component of its own.

## Rate limiting is one control, not a defence

The README is explicit about this and it is worth repeating on the front page: rate limiting slows abuse, it does not stop a determined attacker, and it does not replace authentication, a WAF or monitoring. Set limits that are generous enough not to break real users, and treat the numbers as something to tune from your own logs rather than to copy.
