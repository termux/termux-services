# How to run services with runit on Termux

1. Install termux-services with `pkg install termux-services`
2. Restart your shell so that the service-daemon is started
3. Enable a service by running `sv-enable <service>`, or just start it with `sv up <service>`
4. Check the log content of `$PREFIX/var/log/sv/<service>/current` in case there are problems

You can also stop services with `sv down <service>`, or disable them with `sv-disable <service>`
A service is disabled if `$PREFIX/var/service/<service>/down` exists, so the `sv-enable` and `sv-disable` scripts touches, or removes, this file.

## Available Commands

```sh
sv-enable <service>
```
Enables a service by removing the `down` file and starting it with `sv up`. The service will autostart on boot.

```sh
sv-disable <service>
```
Disables a service by creating a `down` file and stopping it with `sv down`. The service will not autostart.

```sh
sv-status-all
```
Displays the status of all services in `$PREFIX/var/service`. For each service, it shows:
- Whether the service is `ENABLED` or `DISABLED` (based on presence of the `down` file)
- The output from `sv status` (e.g. `run`, `down`, or `unknown`)

This is useful for quickly auditing which services are active or inactive.