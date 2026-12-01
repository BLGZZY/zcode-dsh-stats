# User guide

[Quick Start](../README.md#quick-start) · [中文指南](guide.zh-CN.md)

## Install and inspect

Checked targets are **macOS / Apple Silicon with ZCode 3.16.3 and 3.18.2** and **Windows 11 x64 with official ZCode 3.14.4 and 3.16.3**. Windows was validated with an existing Anaconda base Python 3.11.4. Linux is not supported. Python 3.11+ is required on both target platforms; no pip dependencies.

On macOS, use `python3` or double-click `Install.command`. On Windows, open PowerShell in the downloaded directory and run:

```powershell
.\Install.ps1
# For an installation outside the discovered locations:
.\Install.ps1 -Asar 'C:\path\to\ZCode\resources\app.asar'
# Reuse an existing Python outside PATH (replace this example path):
.\Install.ps1 -PythonPath 'C:\path\to\python.exe'
```

The launcher resolves `py -3`, `python`, or `python3` to a persistent, non-virtual Python 3.11+ executable. That absolute path can be used by recovery after this terminal closes. If execution policy blocks the launcher, check `py -3 --version` and run `py -3 setup_auto.py enable` directly; no policy change is needed. If the launcher is absent but Python is installed, use its verified absolute path with PowerShell's call operator: `& 'C:\path\to\python.exe' setup_auto.py enable`.

On macOS, the default is `/Applications/ZCode.app/Contents/Resources/app.asar`; use `--asar` for other locations. On Windows, the installer discovers standard official ZCode locations. Multiple Windows candidates require an explicit `--asar` path; discovery does not choose an arbitrary copy. Pass the same target for later `check`, `prepare`, update, or removal commands. The PowerShell launchers spell this option `-Asar`. Do not target a development build.

Before installing Python, check for an existing installation outside PATH, including Python registry entries and Anaconda/Miniconda base installations. `-PythonPath` works with both launchers and can be combined with `-Asar`; it does not require environment activation. If no suitable Python exists, install an official Python 3.11+ package. With an existing winget, first inspect `winget show --id Python.Python.3.13 --exact --source winget`, then use `winget install --id Python.Python.3.13 --exact --source winget --scope user --interactive`. On macOS, an existing Homebrew can install Python with `brew install python`. Neither launcher installs a package manager, elevates privileges, changes execution policy, or stops ZCode.

The commands below use macOS `python3`; **on Windows use `py -3` after verifying its version, or the discovered absolute executable**. User data paths beginning with `~` refer to your home directory; on Windows this is `$HOME` in PowerShell (normally `%USERPROFILE%`).

`python3 setup_auto.py enable` installs the row and registers its local recovery plugin through ZCode's bundled manager. Required files are copied into `~/.zcode-dsh-stats/auto-marketplace/`; after setup the plugin does not depend on the original clone.

```sh
python3 setup_auto.py status
python3 install.py check
```

`enabled: true` means recovery is configured, not that a running window has loaded the row. `installed: true` confirms the archive marker. After restarting ZCode, `~/.zcode-dsh-stats/health.json` records window/update counts and data availability.

```sh
python3 install.py install     # Component only, without enabling recovery
python3 install.py prepare     # Validate a prepared archive; do not replace the app
python3 setup_auto.py disable  # Keep the component; turn off recovery
python3 install.py remove      # Remove this loader and disable recovery
```

On Windows, `.\Remove.ps1` removes the component and disables automatic recovery. Pass the same `-Asar` for a custom app location. To update the installed component and recovery copy, run `git pull --ff-only` followed by `.\Install.ps1` from the source directory.

If initial Windows setup reports a locked archive, wait for active tasks, fully quit ZCode normally with the user's authorization, then rerun setup; initial installation is not queued by the recovery helper. If setup fails midway, recovery remains disabled. A component already installed by that attempt is retained. Re-run setup after addressing the error. Existing zusage loaders are rejected to avoid overlapping bars; remove that overlay through its own installer first.

## Verified configurations

Windows verification used extension **0.4.0** with official ZCode 3.14.4, followed by a real official stable-channel upgrade to 3.16.3 on **2026-10-25**, with a custom app location and an existing Python outside PATH. Public examples use placeholder paths.

| Windows 11 x64 check | Result |
| --- | --- |
| `Install.ps1` with `-Asar` and `-PythonPath` | Installed successfully; automatic recovery enabled. |
| ZCode 3.14.4 existing local session and collector | Live statistics visible; health reports data available. |
| ZCode 3.14.4 activity, token and context cards | Real values, independent button anchors and viewport bounds verified. |
| ZCode 3.14.4 footer spacing | 24px row and 2px dock bottom padding verified. |
| Same-version simulated loader overwrite | Passed: deferred while the official app ran; repaired after normal exit; helper exited; live UI restored after relaunch. |
| Official stable upgrade 3.14.4 → 3.16.3 (2026-10-25) | Passed: native update replaced the archive; native SessionStart queued recovery; normal exit allowed automatic repair and helper termination, without manual reinstallation. |
| ZCode 3.16.3 UI after recovery and relaunch | Passed: restored 0.4.0 component, live data in all three cards, independent anchors and viewport bounds, 24px footer and 2px bottom padding; repair complete and helper exited. |
| 0.4.1 during real answer generation (2026-10-25, official ZCode 3.16.3) | Passed: mouse-opened each card during streamed answer output; all 10 samples per card stayed visible and within the viewport while text grew and the timeline auto-scrolled. Thinking-phase checks also passed. |
| Windows automated tests | 124-test Python suite passed with one POSIX-only skip; 6 Node tests passed. |

The earlier simulated drill removed only this component's loader entry on the same official ZCode 3.14.4 version. It verified `deferred-until-exit`, helper survival after the calling terminal ended, reuse on repeated checks, repair after all matching app processes exited, helper termination and the restored 0.4.0 UI after relaunch.

A separate real-upgrade verification then used the client's native updater and an officially signed stable-channel package on 2026-10-25. After the new version replaced the archive, opening an existing session automatically triggered SessionStart recovery. No setup or restoration command was run manually. The helper restored the loader after normal app exit and terminated; the entry takes effect on the next launch. Live verification after relaunch also passed in official ZCode 3.16.3: the 0.4.0 component displayed all three cards with correct positioning and spacing, and the recovery helper had exited. Future versions still require compatibility checks.

The macOS 124-test Python suite also passed, with one Windows-native-API skip.

On **2026-11-13**, official ZCode 3.18.2 on macOS Apple Silicon relocated the native 16px bottom gutter from the dock content to the composer column; the 0.4.3 selector patch no longer matched and the row sat 16px above the window edge. Extension **0.4.4** identifies the gutter by measured geometry instead. After a normal restart, live verification passed: the row pinned 2px above the window bottom edge, and `health.json` recorded version 0.4.4 with data available.

ZCode 3.14.4 predates `data-composer-layout`. Its verified legacy profile requires that exact version plus the scoped editor, surface, card and dock markers. Unknown legacy versions/layouts remain rejected; other versions still need the normal compatibility checks.

## Update recovery

The local plugin handles SessionStart events for startup/resume/clear/compact. This is a session event; macOS restoration runs in that hook without a persistent background helper. When a stable official archive lacks the loader, the hook checks the package, composer selectors and Electron integrity mode before reinstalling.

Installation uses locks, verified content-addressed backups, validation of unchanged payload bytes and atomic replacement. Unsupported versions or permission errors stop restoration. The same unchanged archive backs off for 30 minutes after failure. Status is recorded in `~/.zcode-dsh-stats/auto-status.json`; a short maintenance notice is supplied to the current session on repair, failure or deferral.

On Windows, the running app may lock `app.asar`. Automatic recovery then reports `deferred-until-exit` and starts or reuses one detached Python helper. It waits up to **24 hours** for all processes belonging to the configured official executable to exit normally. The helper survives the calling terminal's exit; after the app exits it rechecks compatibility, file state and opt-out before repairing. It then exits, and the restored component loads on the next app start. `worker-status.json` records its progress. If it times out, a later SessionStart can queue a new attempt. Disabling recovery or removing the component cancels the pending repair.

No forced restart, scheduled task, service, network download or extra model call is used. macOS keeps the direct hook-based restoration path. Install new extension versions using `git pull --ff-only` and `python3 setup_auto.py enable` from your clone.

Removal records an opt-out first. The plugin registration may remain, but the hook cannot reinstall the row while disabled. To remove the registration too, uninstall **ZCode DSH Stats** in ZCode's plugin manager. Backups and receipts are retained.

## Metrics

| Metric | Definition |
| --- | --- |
| Turns / steps | Distinct turns and completed main_turn requests in locally retained records. Failed, cancelled and background requests are excluded. |
| Model time | Sum of client-recorded completed main-request durations, including preparation, retries and completion handling. Not pure server inference time. |
| Tool time | Sum of dispatch-to-terminal intervals associated with retained main turns, including queue/approval waits and failed/cancelled calls. Parallel calls overlap; this is not wall-clock waiting time. |
| Mean TTFT | Arithmetic mean of valid first-token delays; missing timing samples are excluded and marked. |
| Decode tok/s | Sum of output tokens divided by sum of completion-minus-first-token durations over up to the 5 most recent timed completed requests in the current `(provider_id, model_id)` trailing segment (scanning back at most 15 same-model requests, and excluding isolated sub-500ms burst spikes above 3× the window median when at least 3 samples exist). Resets on model/provider switches; updated after completion. |
| Tokens | Cumulative completed main-request tokens, with legacy cached-input storage normalized to avoid double counting. |
| Cache hit | Input-weighted cache-hit ratio where stored usage provides sufficient evidence. |
| Context | Native usage/limit from the active pane; no model-window guessing. |

ZCode normally retains about 30 days of usage, so these are not permanent lifetime totals. Missing values show as unknown; `*` means partial sample coverage. Tool-only output may lack a first-token timestamp because ZCode records it for text/reasoning. Details show sample coverage.

Token details use independent sample counts. If cache writes are not fully reported, the input row is labeled non-cache-read input and includes any unreported writes. Partial rows carry an asterisk; they must not be treated as a complete reconciled partition.

Context details use only native total usage and capacity. System/tool/message token breakdown is unavailable; character proportions are not converted into token counts.

Each pane uses its exact session ID. A new draft hides the row; a remote session without local records shows unavailable instead of borrowing another session's values. Collector data older than 10 seconds is hidden.

Since **0.4.1**, detail cards stay open while a streaming answer auto-scrolls the conversation or the card's own content scrolls. Scrolling an ancestor or resizing the window updates the card's anchor; scrolling its button out of view dismisses it. Earlier versions incorrectly dismissed cards on every scroll event. Update the extension and fully quit/reopen ZCode to load the fix.

Since **0.4.4**, the native 16px bottom gutter is identified by measured geometry — an ancestor counts only when its own bottom padding is all that remains between the composer dock's bottom edge and its own — instead of fixed class names. Client updates that relocate the gutter (ZCode 3.18.2 moved it from the dock content to the composer column) no longer leave the row above a 16px gap, and the row re-aligns within a frame of scrolling or resizing. If no gutter can be identified, the row keeps its position with the native spacing. Update the extension and fully quit/reopen ZCode to load the fix.

Since **0.4.5**, the row is kept as long as the composer is painted on screen. ZCode 4.0.0 opens its model picker as a modal layer that marks the rest of the app `aria-hidden` while the menu is open; earlier versions read that as a hidden composer, removed the row and restored the 16px gutter until the menu closed, so the composer jumped on open and again on close. `aria-hidden` and `inert` no longer count as hidden — they describe assistive technology and interaction, not pixels — while composers that are actually hidden, such as by `display: none`, still release the row and the gutter. Update the extension and fully quit/reopen ZCode to load the fix.

Since **0.4.6**, decode speed resets on model or provider switches and keeps a bounded 15-request lookback within the current `(provider_id, model_id)` trailing segment to collect up to 5 timed samples — bridging brief tool-only gaps without carrying stale speeds across long untimed stretches or previous models. When at least 3 timed samples exist, isolated sub-500ms burst spikes exceeding 3× the window's median rate (from buffered delivery or late first-token timestamps) are excluded, and database rows use `(started_at, completed_at, id)` for deterministic ordering. Update the extension and fully quit/reopen ZCode to load the fix.

Since **0.4.7**, bottom-gutter clamping is tracked per pane so split panes and side-chat composers never unclamp one another, sticky-bottom docks with no trailing flow content inside their scroller anchor outer gutter measurement to the scroller's bottom edge across overscroll or sticky lag, `alignToBottom` clamps shifts to non-negative values and never shifts the row past its dock edge (preventing scroll-height expansion inside scrollable timelines) while clearing stale transforms when no gutter is active, and a `ResizeObserver` on each pane and composer anchor keeps alignment and narrow-mode layout up to date on non-window resizes. Update the extension and fully quit/reopen ZCode to load the fix.

Since **0.4.8**, bottom-gutter detection starts from the stats row's own unshifted bottom edge (so ZCode 4.1.2's `pb-4` gutter placed directly on `[data-v4-composer-dock]` is compacted to 2px instead of being skipped), stays scoped inside the session pane (`[data-session-id]`) so outer desktop window-frame padding is never clamped, and caps `alignToBottom` to small rounding/border deltas (`<= 2px`) so the row never detaches downward from the composer card across uncompacted gaps. Update the extension and fully quit/reopen ZCode to load the fix.

## Troubleshooting

- **Python error:** check `python3 --version` (macOS) or `py -3 --version` (Windows); Python 3.11+ is required. No pip packages are needed.
- **Operation not permitted:** run setup in your own Terminal. If macOS still denies app modification, grant the responsible app the relevant app-management permission under System Settings → Privacy & Security, then retry. Setup never changes system permissions or uses sudo.
- **Windows script execution blocked:** run the verified Python CLI directly instead of changing PowerShell execution policy.
- **Windows access denied / file in use:** keep tasks intact and report the target path. Retry after a normal user-authorized app exit if the file is in use; do not elevate, change ACLs or disable security controls.
- **Compatibility refused:** keep the official app intact and report its version. The installer does not disable integrity validation or re-sign the app.
- **Installed but invisible:** wait for active tasks, fully quit/reopen ZCode, and enter an existing local session. Check `install.py check` and `health.json`. Drafts and inline editors hide the row.
- **Update still missing the row:** start/resume a session and inspect `auto-status.json`. On Windows, `deferred-until-exit` means the helper is waiting for a normal app exit; inspect `worker-status.json`, finish your tasks and exit normally, then reopen after repair. An expired helper can be queued again by the next session start/resume.
- **16px gap under the row after an official update:** the client moved its native bottom gutter. Update to 0.4.4+, which identifies the gutter by measured geometry, then fully quit/reopen ZCode. If the gap persists on a newer client, report the exact client version; the layout needs a measured profile, not a selector patch.
- **Row flickers or vanishes while a menu or dialog is open:** versions before 0.4.5 removed the row whenever the client marked the app `aria-hidden` behind a modal layer, as ZCode 4.0.0 does for its model picker. Update to 0.4.5+, then fully quit/reopen ZCode.
- **Busy operation:** wait for the existing operation to finish, then retry; do not delete its locks while it runs.

Archive backups stay in `~/.zcode-dsh-stats/backups/`. Normal removal edits only this extension's marked entry, preserving newer app contents. Avoid restoring old archives over a newer official version.
