# not-quite-tiny-dfr: local changes

> The latest version of these changes, together with the full Touch Bar config and widgets, lives in
> [macbook-t2-linux-tools/touchbar](https://github.com/ECU-Diagnostics/macbook-t2-linux-tools/tree/main/touchbar).

A patch against [emzmo/not-quite-tiny-dfr](https://github.com/emzmo/not-quite-tiny-dfr), a customizable
Touch Bar daemon for Apple T2 Macs. The patch was made on a MacBook Pro 15,1.

- Base: branch `mbp142-t1-support`, commit `af2d90a` ("feat: support OnClick shell commands for Command widgets").
- Apply: `git apply changes.patch` (checked against that commit).
- License: the upstream MIT license applies, see [LICENSE](LICENSE).
- Not built or tested after being split out into this patch.

Size: 8 files, +940 / -114 lines.

## What it changes

- **Sliders** (`button.rs`, `config.rs`, `main.rs`): new options `SliderSolo` (an expanded slider takes the
  whole bar), `SliderGroup` (solo sliders with the same name open together), `SliderColors` (colour stops over
  0-100; icon, fill and handle take the interpolated colour), a per-state icon (muted / low / default) and a
  per-button `FontSize`.
- **Layout and redraw** (`main.rs`): relayout for solo/grouped sliders, tucked sliders (`Stretch = 0`) that take no
  room while closed, fixes for a pending-frame mark that kept the bar redrawing at 60 fps while idle, touch tracking
  that is dropped on layout reload or device removal so keys do not stay stuck, and a wake-source tally for
  diagnosing busy loops.
- **Command widgets** (`widget.rs`, `main.rs`): output is read on a thread so a command that backgrounds a child
  cannot block forever; `OnClick = "shell command"` also works on plain Icon/Text buttons; `IconWidth`/`IconHeight`
  for script icons.
- **Backlight** (`backlight.rs`): reads the display's real `max_brightness` (T2 gmux goes to 65535, the old constant
  was 509); a write failure around suspend/resume reopens the file and retries instead of panicking; a failed
  display-brightness read falls back to half brightness.
- **Media** (`media.rs`): `playerctl` calls run on their own thread so a slow player cannot stall rendering.
- **Display** (`display.rs`): small change (6 lines).
- **systemd unit**: ordering after logind with `ibridge-config-switch.service` as ordering only (no hard
  `Requires=`, which would stop the daemon starting on T2), optional `NOT_QUITE_TINY_DFR_USER`
  (set to a placeholder `alice` here), `ProtectHome=read-only`, network address families allowed for command
  widgets, and a writable `CacheDirectory`.
