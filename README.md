# kaepsis.dev

Landing page del portfolio: HTML e CSS statici, senza build.

Viene servita da Caddy sul VPS, dalla cartella `/var/www/kaepsis.dev`.

## Pubblicare

```sh
scp index.html styles.css favicon.svg vps-kaepsis:/var/www/kaepsis.dev/
```

Le demo dei progetti stanno su `<progetto>.demo.kaepsis.dev`.
