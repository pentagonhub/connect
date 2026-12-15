# PentagonHub Connect

PentagonHub Connect pairs Home Assistant with PentagonHub for managed
configuration, capture, and release workflows. It does not require
PentagonHub Things. The Home Assistant Community Store (HACS) installs the
Live profile; PentagonHub Worker installs the Dev profile when needed.

HACS repository layout:

```text
custom_components/pentagonhub_connect/
```

## Role

- pair with the PentagonHub Core;
- report connection state through sensors and diagnostics;
- expose local diagnostics HTTP API;
- manage release storage under `/config/.pentagonhub_connect`;
- apply and export managed files;
- detect drift and create backups before apply.

The integration should not require git or GitHub credentials on Live HA. It
must not create containers or manage Cloudflare/Caddy routes.

## Installation

Add this repository to HACS as a custom integration repository:

```text
https://github.com/pentagonhub/connect
```

Then install **PentagonHub Connect** from HACS and restart Home Assistant.

After restart, add the integration from:

```text
Settings -> Devices & services -> Add integration -> PentagonHub Connect
```

By default the integration connects to:

```text
https://center.pentagonhub.com/api
```

For development or managed installs, provide the Core API URL assigned by
PentagonHub Center or Worker.

## Replacing the Legacy Integration

Connect has a new domain and requires a compatible Core. It is not an
in-place HACS update of the legacy PentagonHub package. Do not install both
connectors on the same HA. For a previously paired external Live, first
finish active operations and make a full HA backup. Follow the coordinated
cutover with the administrator: disconnect the old agent in Center, remove
its entry and package in HA, install Connect, and use **Existing Live** to
pair the same HA to the existing environment. Keep the legacy files until
the administrator has reviewed backups and local release state. Old local
release copies are not available as Connect rollback targets. Without a
compatible Core, do not switch an already working installation.

## Live Release Activation

For releases with an explicit activation plan, preview the plan before applying it. The plan can
reload supported Home Assistant domains, initialize newly created helpers
without resetting existing values, and verify the resulting entity states.
If the files were applied but activation failed, Center can request recovery
from the managed-file backup. This backup is not a full Home Assistant backup.

## Integration Surface

- config flow for HA-first device-code pairing;
- storage of the scoped PentagonHub installation token in the Home Assistant
  config entry;
- immediate and periodic heartbeat to PentagonHub Core;
- outbound SSE command notifications with authenticated HTTP command draining
  and heartbeat polling fallback;
- connection-state sensor;
- redacted diagnostics;
- local `/api/pentagonhub_connect/status` endpoint for authenticated HA users.
