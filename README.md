# Podman Recipe for TP-Link Omada Software Controller
rootless podman [quadlet][1] recipe
for the Omada Software Controller. Uses pure `systemd`
to orchestrate the containers.

Intended to be hosted locally on a Raspberry Pi. Utilizes mbentley's
[excellent Docker image][2]. For a previous version of
this repository targeted at a free tier class cloud server
for home-sized networks, see the `omada-v5` tag.

Includes [caddy-docker-proxy][7] to reverse proxy to the omada
web server and [sftpgo][5] for pushing backups from the controller
to an S3 compatible storage backend.

The Cloudflare ACME DNS API plugin is used for automatic
LetsEncrypt SSL cert generation. Certs use P-384 keys (set by the
`caddy.key_type` label in `caddy-proxy.container`) and are stored in
the `caddy-data` volume, so they survive container updates. If you
change the key type later, existing certs keep their old keys until
they renew.

## Installation
Contents of this repository are intended to live inside
`.config` in your home directory. Copy [`caddy.env.example`][6] to
`~/.config/containers/systemd/caddy.env` (one level above the
`omada` directory), `chmod 600` it, and fill in your `cloudflare`
keys.

Replace the `your-domain-here.example.com` hostnames in the `caddy`
labels of `omada.container` and `sftpgo.container` with your own.

You'll also need to configure A, AAAA, or CNAME DNS records pointing
to your server to access the Omada and sftpgo web interfaces.

Load the service files and start Omada, along with the services it
requires:

    systemctl --user daemon-reload
    systemctl --user start omada.service

Services start automatically when you log in. To start them at boot
without logging in:

    loginctl enable-linger

If you change any of the service files, reload the `systemd` daemon
and restart the affected service:

    systemctl --user daemon-reload
    systemctl --user restart <service>

Useful command for troubleshooting changes to the service
files:

    /usr/libexec/podman/quadlet --user --dryrun

which causes podman to parse the service files and check
for errors.

## Push notifications with brrr
Omada's webhooks can only send Omada's own JSON (or Google Chat's),
which [brrr][8] rejects since it requires a `message` field. The
`brrr-relay` container runs a small standard-library Python script
([`.config/omada-brrr-relay/relay.py`][9]) that reshapes the payload
and forwards it. It has no published port or caddy labels, so it's
only reachable from other containers on `caddy.network`.

1. Copy `brrr.env.example` to `brrr.env` (`chmod 600`) and set
   `BRRR_URL` to your brrr webhook URL.
2. In Omada, go to Settings > Platform Integration > Webhooks and
   create a webhook with URL `http://brrr-relay:8080/` and the Omada
   payload template. Put its Shared Secret in `OMADA_SECRET`.
3. `systemctl --user daemon-reload && systemctl --user start brrr-relay`
4. In each site's Logs > Setting (Alerts and Events), turn on Webhook,
   choose the webhook, and tick Webhook Notification on the events you
   want pushed.

The relay logs each payload it receives (`podman logs brrr-relay`).

[1]: https://www.redhat.com/en/blog/multi-container-application-podman-quadlet
[2]: https://github.com/mbentley/docker-omada-controller
[5]: https://hub.docker.com/r/drakkan/sftpgo
[6]: .config/containers/systemd/omada/caddy.env.example
[7]: https://github.com/lucaslorentz/caddy-docker-proxy
[8]: https://brrr.now
[9]: .config/omada-brrr-relay/relay.py