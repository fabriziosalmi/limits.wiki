# Server integration

Generated files land under `rate_limit_rules/<server>/`. Copy the one you need to the server and include it.

**Validate before including.** See [Testing your output](Testing-Your-Output), and [Known issues](Known-Issues) for the Nginx state.

## Nginx

`rate_limit_rules/nginx/nginx_rate_limit.conf`, included at `http` level:

```nginx
http {
    include /path/to/nginx_rate_limit.conf;
    ...
}
```

The file declares `limit_req_zone` directives, which belong in `http`, and a `server` block. Including it inside your own `server` block will not work: the contexts do not nest that way.

## Apache

`rate_limit_rules/apache/apache_rate_limit.conf`, inside a virtual host or an `.htaccess`:

```apache
<VirtualHost *:80>
    Include /path/to/apache_rate_limit.conf
</VirtualHost>
```

Apache needs the module the directives belong to actually enabled. `apachectl configtest` will tell you if it is not, which is one more reason to run it first.

## Traefik

Traefik is configuration rather than an include: copy the content of `rate_limit_rules/traefik/traefik_rate_limit.conf` into your `traefik.yml`.

```yaml
http:
  middlewares:
    # content of traefik_rate_limit.conf
  routers:
    # reference the middleware from the routes that need it
```

The second step is the one people skip: a middleware that no router references does nothing, silently. There is no error, no warning, and no rate limiting.

## HAProxy

Copy the content of `rate_limit_rules/haproxy/haproxy_rate_limit.conf` into the relevant `frontend`:

```haproxy
frontend http-in
    # content of haproxy_rate_limit.conf
```

HAProxy has no `include` inside a frontend, which is why this one is a copy rather than a reference. That also means regenerating the config is a manual re-paste, so note where you put it.

## Keeping it up to date

A GitHub Actions workflow regenerates the files in `rate_limit_rules/`. If you deploy from this repository, treat the generated directory as build output: change `config.yaml`, regenerate, validate, deploy. Editing the generated file directly means the next regeneration silently discards your fix, which today is a real risk on the Nginx path, where a hand fix is required.

The sustainable version of that workaround is to fix the generator, not the output.
