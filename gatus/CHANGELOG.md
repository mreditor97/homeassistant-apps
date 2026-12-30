The first release of Gatus as a Home Assistant app. [Gatus](https://github.com/TwiN/gatus) checks your services on a schedule, keeps their history, and can alert you when one goes down. This release includes Gatus 5.38.0, for `aarch64` and `amd64`.

### Getting started

Install the app, start it, and turn on **Show in sidebar**. On its first start it adds an example that checks Home Assistant itself, so there is something on the dashboard straight away. Add your own services under **Endpoints** on the **Configuration** tab.

### Checks

- Choose the kind of check from a dropdown: website (HTTPS or HTTP), ping, TCP port, TLS certificate or SSH.
- Dropdowns also set how often to check, which answer counts as up, how quickly it has to answer, and how long its certificate must still be valid.
- Add your own Gatus conditions for anything the dropdowns don't cover.
- For everything else Gatus can do, such as DNS checks, other alert services and maintenance windows, put your own Gatus files in the app's configuration folder. They work alongside the Configuration tab, and changes apply without a restart. If an edit is invalid, Gatus keeps running with the last configuration that worked.

### Home Assistant

- **Sidebar:** the dashboard opens in Home Assistant and uses your Home Assistant login.
- **Alerts:** turn on **Alert Home Assistant** for an endpoint, and it fires a `gatus_alert` event when it goes down (after 3 failed checks in a row) and when it comes back. Use the event in an automation. No token is needed.
- **Gatus integration:** Home Assistant discovers the app for its own Gatus integration, which adds a sensor for each endpoint. When you add it, enter the URL shown in the app log.

### Status page

- The status page can also have its own port, for example for a wall display. It is off until you set a port for `80/tcp` under **Network**.
- It asks for a Home Assistant username and password. Badges, embedded charts, the health check and, if you turn them on, metrics can be read without a login.
- Turn on `ssl` to use HTTPS with a certificate from your `/ssl` folder. Without it, the password is sent unencrypted.
- `leave_front_door_open` removes the login, for a public page or when you use Gatus's own login.

### Your data

Results are kept across restarts and updates, and are included in the app's backups.

### Good to know

- A website with a certificate that isn't trusted, such as a self-signed one, counts as down. Check it from the Gatus files with `client: { insecure: true }`.
- Gatus's own OIDC login doesn't work in the sidebar panel. Use it on the status page's port.
- Leave `web`, `storage` and `skip-invalid-config-update` out of your Gatus files, because the app sets them.

The app's **Documentation** tab covers every option. Please report problems in the [issue tracker](https://github.com/mreditor97/app-gatus/issues).