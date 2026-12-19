# dsh-keep-awake (DSH Desktop fix)

## Origin

This project is a fork of [bearice/dsh-keep-awake](https://github.com/bearice/dsh-keep-awake), based on upstream `v0.5.0` (commit `bab5e5d`). Its version is bumped to `0.5.1`.

## What was fixed

Fixed the error when changing any option under Settings → Keep Awake in DSH Desktop `0.3.0-rc.4`:

```text
Config updates require a same-origin browser request.
```

Cause: DSH Desktop serves its UI from the `dsh-app://app` scheme and forwards requests to the local Host from the Electron main process. The forwarder removes `Origin`, `Cookie` and `Sec-Fetch-Site` and supplies its private `dsh-desktop-session` cookie instead. The plugin's original same-origin check only understood browser fetch metadata, so it rejected the Desktop settings save (`PUT /dsh-keep-awake/config`) with 403 as if it were a cross-site request.

Fix: while keeping the existing browser same-origin checks, the plugin now also accepts loopback Host requests carrying that private desktop session cookie (already authenticated by the Host web server). Cross-site origins, cookie-less requests without fetch metadata, and non-loopback Host requests are still rejected.
