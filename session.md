# Session and idle policy

Open **Settings → Power & Lock → Screen Lock** for lock and sleep timing. Launcher search also
finds the individual delay controls. The timing controls are **Lock after** and **Sleep
after**, with Never and supported minute/hour delays. Vela uses these timings by default.
Changes save automatically after a short debounce; there is no Save/Discard or configuration-preview
flow on this page. The service owns pending changes so navigating away or unloading
the launcher does not lose them. Rapid edits coalesce, and edits made during a save
wait for its revision before the next write. Failed saves retain the selected values,
show an error and offer Retry rather than retrying indefinitely.
When Hypridle starts with a custom configuration, Settings indicates that it needs
manual review before Vela can apply its saved timings.

Only compatible delays are offered: automatic sleep follows a nonzero lock delay.
Choosing Never for locking leaves automatic sleep unavailable until locking is enabled.
Changing one field does not silently change the other. Lock-before-sleep stays enabled
in generated policies. Missing dependencies and saved-policy activation status remain
visible below the fields.

Hibernate is offered only when logind advertises `yes` or `challenge`. Confirmation requests
session locking, waits up to 20 seconds for logind LockedHint, and only then requests
hibernation. Suspend follows the same locking sequence. Capabilities are checked again
immediately before locking. Authentication uses the existing Polkit agent; no inhibitor is
ignored or forcibly released. A capability response does not establish swap/resume support
or prove successful recovery from hibernation.

The timing controls update `$XDG_CONFIG_HOME/vela/idle.conf`. Automatic saving
validates selected delays and uses private atomic writes. Automatic suspend must
follow a nonzero lock delay. Lock-before-sleep and application/system idle inhibition stay
enabled in generated policies. The previous owned policy is retained as `idle.previous`.
The retained configuration helper can restore it by swapping with the current policy;
the simplified Settings page does not expose that maintenance flow. Symlinks, unknown contents, manual edits and stale
revisions are refused instead of overwritten.

After saving, Screen Lock applies timings automatically when exactly one same-user
Hypridle process uses this exact file and belongs to a recognized `hypridle.service`
or `vela-idle.service` user unit. Hypridle reads its rules at startup, so activation
uses a bounded systemd D-Bus restart job, not a reload signal. The helper checks the
actual executable/arguments, main PID, unit type, absence of custom command hooks or
stop/failure propagation, and every process in the unit's cgroup before restarting.
Only a cgroup containing the idle daemon alone is eligible. After systemd confirms
the job, verification waits up to two seconds for the new PID and executed process
to settle, then checks the executable, arguments, cgroup and policy hash before
reporting active. This bounded activation check does not restart again or add shell
polling. An activation failure is shown once in the page's error text. Its private mode-0600 receipt under
`$XDG_STATE_HOME/vela/idle-activation.json` binds the policy revision to PID, process
start time and boot ID; stale receipts cannot establish active status.

At shell startup, Vela automatically connects a running standard vendor
`hypridle.service` to the saved policy, including when both controls already say Never.
Opening Screen Lock or saving a timing change also reconciles the connection. An already
verified policy causes no restart. The packaged shell is ordered after an already
scheduled Hypridle service; it does not start an absent optional idle daemon.
Vela verifies a single same-user daemon, the vendor unit's command and hooks,
and an independent cgroup before writing a private service drop-in, reloading the
user manager and restarting that daemon. Package installation itself does not activate
this integration or restart services.

The connection accepts an unambiguous default configuration with understood general
settings and simple lock/sleep listeners. Other listeners, such as display standby and
resume, are copied verbatim into private `vela/idle-extra.conf` and sourced by the owned
policy. Later timing edits and restoration retain this `extraConfig` reference. The
original Hypridle file stays unchanged, and existing differing extra rules or drop-ins
are never overwritten. A private drop-in at
`systemd/user/hypridle.service.d/50-vela-policy.conf` selects Vela's absolute policy path.

Custom includes, hooks, lock/sleep commands, inhibitor exceptions, ambiguous defaults,
custom units/startup, shared cgroups and multiple idle owners require manual review.
These are reported without adopting them, with Retry available after the issue is resolved.
Failures do not create a background retry loop. You can still configure a reviewed independent
idle service with `--config /absolute/path/to/vela/idle.conf` manually. Vela does not
change appearance or compositor autostart.
An activation failure is separate from saving: the policy stays saved and the page
reports that it is not active. Another edit can attempt activation again.

This extends the existing Python configuration helper: startup reconciliation and timing
edits are bounded configuration operations, without a persistent observer or worker. It uses
the existing Python D-Bus/PyGObject dependencies. No shell polling or additional runtime
service is introduced. The generated lock-before-sleep and inhibitor behavior stays intact.

The generated options follow the [Hypridle configuration documentation](https://wiki.hypr.land/hypr-ecosystem/user/hypridle/).
Sleep actions use the [logind interface](https://www.freedesktop.org/software/systemd/man/latest/org.freedesktop.login1.html).
Dependencies are Python D-Bus, PyGObject and logind; activated idle policies additionally
require Hypridle, Hyprlock, loginctl and systemctl. No packages are installed by the editor.

Validation uses disposable files and mocked D-Bus. It does not lock, blank, suspend or
hibernate the host. Idle inhibitor consumers, lock acknowledgement,
resume and hibernation must be tested deliberately in the real session.

The launcher fixture checks real saves to a disposable policy file after navigating
away. Its mocked worker cases cover coalescing, revision ordering, page destruction,
unchanged selections, disabled sleep and explicit retry after failure. The Python
fixtures retain private-file, backup, external-edit and stale-revision checks.


The helper's `status` request remains read-only; startup and Settings use `reconcile`.
Matching arguments alone do not establish that a policy is active; only a matching verified activation receipt does. Unit tests exercise
process replacement, revision changes, shared/descendant cgroups, custom hooks, multiple
owners and restart failures with a simulated process tree and fake service manager.
An actual private D-Bus fixture also verifies property reads, subscription and restart-job
completion against a fake systemd manager, without any host service action.
They do not establish real Wayland idle registration, lock acknowledgement or suspend.
