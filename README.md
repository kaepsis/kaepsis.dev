# kaepsis.dev

Landing page del portfolio: HTML e CSS statici, senza build.

Viene servita da Caddy sul VPS, dalla cartella `/var/www/kaepsis.dev`.

## Pubblicare

Ogni push su `main` pubblica il sito in automatico: il workflow [Deploy](.github/workflows/deploy.yml) copia i file sul VPS con rsync. Si può anche lanciare a mano dalla scheda Actions.

Il workflow usa il secret `DEPLOY_SSH_KEY`, la chiave privata dell'utente `deploy-web` del VPS. Quell'utente può solo fare rsync dentro `/var/www/kaepsis.dev` e non ha una shell.

Le demo dei progetti stanno su `<progetto>.demo.kaepsis.dev`.
