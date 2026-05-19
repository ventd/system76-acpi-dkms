# ventd downstream fork

This is the [ventd](https://github.com/ventd/ventd) project's downstream fork of
[pop-os/system76-acpi-dkms](https://github.com/pop-os/system76-acpi-dkms) — the
DKMS backport of the in-tree `system76_acpi` driver for System76 laptops
running on older kernels that pre-date the mainline driver.

The fork exists so ventd's installer can pin to a known-good release tag via
the `BASE_URL=https://github.com/${VENTD_REPO}/releases/download/${VENTD_VERSION}`
pattern baked into the `ventd` binary.

## Scope

The `system76_acpi` driver was merged into the mainline Linux kernel around
v5.15. On any modern kernel the in-tree copy attaches and this DKMS module is
not needed. ventd installs this fork only on hosts whose running kernel does
not ship `system76_acpi` (older LTS kernels, some embedded distros).

## ventd's relationship with System76 hardware

On System76 systems the vendor-shipped userspace daemon
[`system76-power`](https://github.com/pop-os/system76-power) already drives
fans correctly through the same hwmon interface this driver exposes.
ventd detects `system76-power` and **steps aside by default**, registering
itself as monitor-only and leaving control to the vendor daemon.

This fork is therefore primarily about giving ventd a reliable source of
hwmon readings on older kernels — not about contesting fan control with
System76's stack.

## What this fork adds over upstream

The patch set against upstream is intentionally tiny so that rebasing onto
`pop-os/system76-acpi-dkms` stays cheap. On the `ventd` branch:

1. **`VENTD.md`** — this file.

That's it for `v0.1.0`. Anything broadly useful gets sent upstream as a PR
to `pop-os/system76-acpi-dkms` first; only ventd-specific glue lives here.

## Syncing with upstream

```sh
git remote add upstream https://github.com/pop-os/system76-acpi-dkms.git
git fetch upstream
git checkout master
git merge --ff-only upstream/master
git checkout ventd
git rebase master
```

Tag new ventd releases off the `ventd` branch as `v<n>.<m>.<p>`.

## License

Inherited from upstream. See [LICENSE](LICENSE).
