# Home Assistant App: Gatus

## Installation

1. Navigate in your Home Assistant front-end to **Settings** -> **Apps** -> **Install app**.
2. Add the repository `https://github.com/mreditor97/homeassistant-apps` from the menu in the top right, if you
   haven't already.
3. Find the "Gatus" app and click it.
4. Click on the "INSTALL" button.

## How to use

1. Add the services to check under **Endpoints** on the app's **Configuration** tab, or in the Gatus files (below).
2. Start the app.
3. Turn on **Show in sidebar** on the app page, and open **Gatus** from the sidebar.

## Configuration

Simple checks and the dashboard texts are set on the app's **Configuration** tab. Anything more (other kinds of check,
other alert services, maintenance windows and so on) goes in Gatus's own files. Both can be used together.

```yaml
endpoints:
  - name: Router # Name shown on the dashboard
    type: Website (http) # What kind of check to make (optional, see below)
    url: 192.168.1.1 # The address
    group: Network # Group shown on the dashboard (optional)
    interval: 30s # How often to check, default 1m (optional)
    status: 200 OK # The answer that counts as up (optional)
    response_time: 500ms # Down when the answer takes longer (optional)
    alert: true # Fire a gatus_alert event in Home Assistant (optional)
  - name: Example
    type: Website (https)
    url: example.com
    certificate: 14 days # Down when the certificate expires sooner (optional)
    conditions: "[BODY] == pat(*Example Domain*)" # More conditions (optional)
homeassistant_alerts: true # Let endpoints alert Home Assistant
ui:
  title: Gatus # Browser tab title (optional)
  header: Gatus # Text at the top of the dashboard (optional)
  dashboard_heading: Health Dashboard # (optional)
  dashboard_subheading: Monitor the health of your endpoints # (optional)
ssl: false # HTTPS for the status page on its own port (see below)
certfile: fullchain.pem
keyfile: privkey.pem
leave_front_door_open: false # Open the status page's own port without a login (optional)
log_level: INFO # DEBUG, INFO, WARN, ERROR or FATAL
```

On the Configuration tab, `type`, `interval`, `status`, `response_time` and `certificate` are dropdowns. In YAML, write a
choice exactly as the dropdown shows it. Everything you choose has to be met for the endpoint to count as up.

| `type`            | Checks                                                                        |
| ----------------- | ----------------------------------------------------------------------------- |
| `Website (https)` | The website answers                                                           |
| `Website (http)`  | The website answers. Used when `type` is empty and the address has none       |
| `Ping`            | The device answers a ping                                                     |
| `TCP port`        | The port accepts a connection. The address needs the port, as `nas.local:445` |
| `TLS certificate` | The port accepts a TLS connection, on port 443 if the address has none        |
| `SSH`             | A server answers first, as SSH does, on port 22 if the address has none       |

An address with its own type, such as `https://example.com` or `tcp://nas.local:445`, is used as it is, whatever `type`
says. An address Gatus has no check for, such as `rtsp://`, is left out, and the app log says so. For another interval
than the dropdown has, use the [Gatus files](#gatus-files).

`status` is only for websites. `certificate` is only for `https` websites and TLS certificates. The app log says so when
one is ignored. Without `status`, a website has to answer `200`. Any other type has to connect.

`conditions` are [Gatus conditions][gatus-conditions] joined with `&&`, for what the dropdowns can't do. They are checked
as well as the other choices. Only a condition on `[STATUS]` replaces the default of `200`, so `[STATUS] == 418` works.

Gatus follows redirects, so `status` is about the page it ends on. A site that shows a login page usually answers `200`.
A certificate that isn't trusted, such as a self-signed one, counts as down for a website and for `TLS certificate`.
Check that one from the Gatus files, with `client: { insecure: true }`.

A `$` in an option is kept as it is.

### Alerts in Home Assistant

With `homeassistant_alerts` on, an endpoint with `alert: true` fires a `gatus_alert` event in Home Assistant when it
goes down (after 3 failed checks in a row) and when it comes back. The app sends it through the Supervisor, so no
token is needed. Use it in an automation:

```yaml
triggers:
  - trigger: event
    event_type: gatus_alert
actions:
  - action: notify.notify
    data:
      title: "Gatus: {{ trigger.event.data.event_data.endpoint }}"
      message: "{{ trigger.event.data.event_data.status }}"
```

In the Gatus files, add `alerts: [{type: homeassistant, send-on-resolved: true}]` to an endpoint for the same.

### Gatus integration

Home Assistant has its own [Gatus integration][ha-gatus], which adds a sensor for each endpoint. With
`homeassistant_alerts` on, the app tells Home Assistant about Gatus, so the integration shows up under
**Settings** → **Devices & services** as discovered. Add it, and enter the URL from the app log, which looks like
`http://5519ca89-gatus:8090` (the first part depends on the app repository).

Home Assistant doesn't fill the URL in by itself yet, as its Gatus integration doesn't read it from the app.

Gatus is served on port 8090 to Home Assistant only, with no login, over the Supervisor's internal network. Apps that
use the host network, and the host itself, reach the app from the same address as Home Assistant, so they can open it
too. It isn't mapped to a host port.

### Gatus files

The Gatus files are in the app's configuration folder. Reach it with the Samba share, Studio Code Server or File editor
app, in the `app_configs` folder (`addon_configs` on Home Assistant versions from before the add-on to app rename), in
the folder ending in `_gatus`. Inside the app it is `/config`.

Every `*.yaml` and `*.yml` file in the folder, and in folders inside it, is read and merged, so you can split endpoints
over several files. Gatus checks for changes every 30 seconds and applies them without a restart. If a change is
invalid, the log says why and Gatus keeps running with the last configuration that worked. See the
[Gatus documentation][gatus-config] for every option.

On the first start the app writes an example `config.yaml` that checks Home Assistant itself:

```yaml
endpoints:
  - name: Home Assistant
    group: Home Assistant
    url: http://homeassistant:8123/manifest.json
    interval: 1m
    conditions:
      - "[STATUS] == 200"
      - "[RESPONSE_TIME] < 1000"
    alerts:
      - type: homeassistant
        send-on-resolved: true
```

The address comes from the Supervisor, which knows Home Assistant's port and whether it serves HTTPS itself (an
`ssl_certificate` in its `http` configuration). With HTTPS the example gets `client: { insecure: true }` too, as the
certificate isn't for the name `homeassistant`. If the Supervisor doesn't give the address, the example isn't written,
and the app tries again on its next start. With no other endpoint, it checks the Supervisor until then, as Gatus doesn't
start without one.

The example is only written when the folder has no YAML files of yours. On every start the app sets the address in it to
the Supervisor's, as long as nothing else in it was changed. Once you change anything but the address or the comments,
the app leaves the file alone. To get the example back, remove every `*.yaml` and `*.yml` file in the folder, including
in folders inside it.

The app writes `app-options.yaml` in the folder on every start, from the Configuration tab. Don't edit it: change the
options instead. A setting can only be in one place, so leave these out of your files, or Gatus refuses the
configuration:

- `storage`: the app keeps results in SQLite at `/data/gatus.db`, which is kept across restarts and app updates and
  included in backups.
- `skip-invalid-config-update`: the app turns it on, so an invalid edit doesn't stop Gatus.
- `alerting.homeassistant`, while `homeassistant_alerts` is on.
- Any `ui` setting you set on the Configuration tab.
- `web`: the app has Gatus listen on `127.0.0.1:28347`, where only the sidebar panel and the status page port reach it.

The Home Assistant `/ssl` folder is mounted read-only at `/ssl`, for the status page's HTTPS or an endpoint's client
certificate.

### Secrets

In the Gatus files, `${NAME}` is replaced with an environment variable, not with Home Assistant's `secrets.yaml`.
Write a literal `$` as `$$`.

## Sidebar panel

The dashboard opens from the sidebar through Home Assistant Ingress, so it uses your Home Assistant login. Only Gatus's
own login, if you set one, asks again (see [Gatus's own login](#gatuss-own-login)).

The badge links on an endpoint's page point to the sidebar panel's address, so they only work for someone logged in to
Home Assistant. For badges to embed elsewhere, use the status page on its own port (below).

If the panel shows that it couldn't start, the app log says why. Gatus keeps monitoring and alerting meanwhile.

## Status page on its own port

To open the status page outside Home Assistant, for example on a wall display, set a host port for `80/tcp` under
**Network** on the app's **Configuration** tab. It works like the AdGuard Home app's web interface:

- It asks for the username and password of a Home Assistant user. Home Assistant checks them, so there is no separate
  password to set.
- With `ssl: true` it uses HTTPS, with `certfile` and `keyfile` from the Home Assistant `/ssl` folder (for example from
  the Let's Encrypt or DuckDNS app). The app won't start with the port set until those files exist. It is then at `https://<home assistant>:<port>`, otherwise at
  `http://<home assistant>:<port>`. Without HTTPS, the password is sent readable by anyone on the network, so turn it on
  or put a reverse proxy with HTTPS in front.
- `leave_front_door_open: true` drops the login, for a public status page or with [Gatus's own
  login](#gatuss-own-login). Keep the port off the internet then, unless the page is meant to be public.

Some addresses never ask for the login, as with Gatus's own login:

- the health check (`/health`) and Gatus's metrics (`/metrics`, only if you turn on `metrics` in your Gatus files),
  for `GET` only;
- the badges and charts made for embedding, for `GET` only;
- results pushed to [external endpoints][gatus-external] (`POST /api/v1/endpoints/<key>/external`), which Gatus checks
  against the endpoint's own token.

### Gatus's own login

Gatus has its own [`security`][gatus-security] settings, with basic login or OIDC (for example Authentik). Set them in
a Gatus file, and set `leave_front_door_open: true` so the port doesn't ask twice. Know that:

- They apply to the sidebar panel too, so with basic login it asks for Gatus's password as well.
- OIDC can't sign in inside the sidebar panel, as the sign-in leaves the Home Assistant page. Use it on the status page
  port only. Set `redirect-url` to that port's address followed by `/authorization-code/callback`.
- They only protect the endpoint status data. The dashboard page, badges, and the raw uptime and response time data
  stay readable without a login.
- OIDC sessions are kept in memory, so everyone signs in again after the app restarts.

```yaml
security:
  oidc:
    issuer-url: https://authentik.example.com/application/o/gatus/
    redirect-url: https://status.example.com/authorization-code/callback
    client-id: <client ID>
    client-secret: <client secret>
    scopes: [openid]
```

## Support

Report problems in the [issue tracker][issue] on GitHub.

[gatus-config]: https://github.com/TwiN/gatus#configuration
[gatus-conditions]: https://github.com/TwiN/gatus#conditions
[gatus-external]: https://github.com/TwiN/gatus#external-endpoints
[ha-gatus]: https://www.home-assistant.io/integrations/gatus/
[issue]: https://github.com/mreditor97/app-gatus/issues
[gatus-security]: https://github.com/TwiN/gatus#security
