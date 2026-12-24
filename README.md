# Tailscale snap

This repository contains the snap package sources for [Tailscale](https://github.com/tailscale/tailscale).

For user documentation for the snap, please see [Tailscale on the Snap Store](https://snapcraft.io/tailscale).
See below for developer documentation.

## Local development

You can build the snap locally with:

```
snapcraft --use-lxd
```

Then install it (dangerous mode is required for locally built snaps):

```
sudo snap install --dangerous ./tailscale_*.snap
```

In dangerous mode, these interfaces are not automatically connected,
so they must be manually connected:

```
sudo snap connect tailscale:firewall-control
sudo snap connect tailscale:network-control
sudo snap connect tailscale:sys-devices-virtual-dmi-ids
```

Once the interfaces are connected,
then you must restart the tailscaled service
(it will have failed without the interfaces):

```
sudo snap restart tailscale
```

Now you can manage tailscale with the `tailscale` command:

```
tailscale status
```

## End-to-end tests

Each pull request to `main` builds this snap and tests it with the `headscale` and `derper` snaps
from `latest/edge`, on amd64 and arm64. Pull requests that only change `.md` or `.rst` files are skipped.

The tests are in [tailscale-headscale-derper-test](https://github.com/canonical/tailscale-headscale-derper-test),
shared by the three snaps. [e2e workflow](.github/workflows/e2e.yaml) sets which version of them runs here.

- [Run the tests locally](https://github.com/canonical/tailscale-headscale-derper-test/blob/main/docs/local-e2e-testing.md)
- [Change this snap and the tests together](https://github.com/canonical/tailscale-headscale-derper-test#change-a-snap-and-the-suite-together)

## Configuration

### Proxy settings

To configure proxy settings for `tailscaled`, use `snap set`, for example:

```
sudo snap set tailscale https-proxy=http://proxy.example.com:3128
sudo snap set tailscale http-proxy=http://proxy.example.com:3128
sudo snap set tailscale no-proxy=localhost,127.0.0.1
```

To remove a proxy setting:

```
sudo snap unset tailscale https-proxy
```

The service automatically restarts when proxy settings are changed.

### Disable logging to Tailscale

When using a custom coordination server such as [Headscale](https://github.com/juanfont/headscale), you may want to prevent `tailscaled` from sending logs to Tailscale's infrastructure. To do so:

```
sudo snap set tailscale no-logs-no-support=true
```

To re-enable:

```
sudo snap set tailscale no-logs-no-support=false
# or
sudo snap unset tailscale no-logs-no-support
```

> **Note:** Enabling this option disables Tailscale's technical support. [Ref](https://tailscale.com/docs/install/linux#disable-logging).


## Integration with other snaps

Other snaps can access tailscaled via its unix socket through the `tailscale:socket` slot.
This slot exposes a content interface, which will be a directory containing the `tailscaled.sock` socket file.

For example, if there is a snap called `derper`,
and it has this plug definition:

```
plugs:
  tailscale-socket:
    interface: content
    content: socket-directory
    target: $SNAP_COMMON/tailscale-socket
```

Then you can integrate `derper` with `tailscale` like this:

```
$ sudo snap connect derper:tailscale-socket tailscale:socket
```

And the tailscaled socket will be available to the `derper` snap
as `$SNAP_COMMON/tailscale-socket/tailscaled.sock`.

## License

This packaging repository is released under the BSD 3-Clause "New" or "Revised" license.

Tailscale is released under the BSD 3-Clause "New" or "Revised" license.
Please see the upstream repository for more information: https://github.com/tailscale/tailscale/
