# Changelog

All notable changes to **Lanes** are documented here. Newest first.

Fork of the original [Multirun](https://github.com/rkhmelyuk/multirun) by Ruslan Khmeliuk.
Uninstall the original plugin before installing this one.

## [1.0.15] — `$ProjectFileDir$` survives a Rerun
- **Fixes `$ProjectFileDir$` in an application's VM options expanding to an empty string** when
  the application is rerun from the Run tool window (also on restart-on-crash, memory-limit restart
  and relaunch from the Lanes Monitor). A VM option like
  `-Xbootclasspath/a:$ProjectFileDir$/resources` became `-Xbootclasspath/a:/resources` and the app
  failed to start. Reported as [IJPL-263432](https://youtrack.jetbrains.com/issue/IJPL-263432),
  inherited from Multirun.
- Cause: each application in a group was started without a data context. The first launch only
  worked by borrowing the context of the click that started the group; a Rerun reuses the
  application's own environment, which had none, and the IDE expands VM-option macros against that
  context only. Applications now carry the group's launch context plus the project and its folder,
  like the IDE's own Compound configuration.

## [1.0.14] — One process scan for every sampler, and a column-visibility fix
- The monitor, the status bar widget and the memory/CPU watcher run on different schedules (2s, 5s
  and 10s) and each scanned the machine's process table on its own. They now **share one scan**
  when they fire together: measured ~600 ms down to ~95 ms for that moment. Actions that must be
  exact - Force Kill, the memory chart - still take a fresh scan.
- **Fixes columns you un-hid coming back hidden** the next time the monitor opened: clearing the
  stored selection did not actually remove it.

## [1.0.13] — The monitor keeps the applications that already stopped
- The Lanes Monitor now works like `docker ps -a`: an application that exits **stays in the list**
  as history instead of disappearing, so you can see what ran and restart it with one click. The
  row is greyed out and **keeps the last values it had** (PID, ports, memory, CPU, trend) frozen at
  the moment it stopped.
- **Running applications stay at the top**; the history of stopped ones follows below.
- The Status column says **stopped** when you stop or kill an application (the exit code there is
  just how the signal surfaced), **paused** while monitoring is paused, and keeps a real failure's
  code (`exited (1)`) because that one is worth seeing.
- Starting an application on a port a stopped one was using **replaces that history row**, instead
  of leaving two rows claiming the same port.
- **Pause/Resume Monitoring are disabled for stopped applications.** Resume used to be offered on a
  stopped app and looked like a start button, but it never started anything - use Restart.
- **Running applications are marked with the green dot** the IDE puts on its own Run button, so a
  running app is told apart from a stopped one at a glance (a paused app keeps its dot - it is
  still running, just not sampled).
- New **Remove from List** action (toolbar and right-click), enabled for stopped applications: it
  drops them from the monitor and forgets their history. Running applications are not removable -
  they would be listed again on the next refresh, and *Pause Monitoring* is the way to take a
  running app out of sampling.
- The history lives for the IDE session and follows the run tabs: closing an application's run tab
  also drops it from the monitor.
- Stop and Force Kill are disabled on rows of applications that already exited.

## [1.0.12] — Fixes a crash when stopping several applications at once
- Stopping a group no longer reports an internal error
  (`ArrayIndexOutOfBoundsException` from `LanesProcessRegistry.unregister`). The platform fires the
  termination callbacks of the stopped applications on several threads at once, and removing the
  entries used a list walk that is not atomic, so one callback could shrink the list while another
  was still indexing into it. The applications did stop correctly - the error was raised after the
  fact - but it surfaced as an IDE error report.

## [1.0.11] — Much cheaper monitoring
- The monitor's sampling no longer walks the machine's whole process table once **per application**.
  `ProcessHandle.descendants()` scans every process on the system on each call (~94 ms with ~640
  processes running), and it was called once per monitored app by each of the three sampling loops -
  so a refresh cost grew with the number of apps (~600 ms for 10 apps, every 2 seconds). One scan
  now resolves every process tree at once: ~130 ms for the same 10 apps, and flat as apps are added.
- The listening-ports call (`lsof`) now uses `-b -w`, skipping the kernel calls that block on every
  mounted file system. On a machine with many mounts (a Docker host with a few dozen overlay mounts
  is enough) that stat storm dominated the call: measured 889 ms before, 190 ms after, with the same
  ports reported.
- The status bar widget resolved the process tree of every app **twice** per tick (once to collect
  pids, once to aggregate); it now reuses the single scan. This loop runs even with the monitor
  closed, so it was burning CPU in the background.
- Net effect with 10 apps running: roughly 1.5 s of work per monitor refresh down to ~0.4 s, and
  the cost no longer scales with the number of applications.

## [1.0.10] — Maintenance release
- No functional changes since 1.0.9. Republished to the Marketplace after fixing a description
  formatting issue: a leading emoji in the plugin description made the upload fail validation
  ("description must start with Latin characters"), because the Marketplace checks that the first
  characters of the rendered text are plain Latin. The emoji were moved off the opening line.

## [1.0.9] — Env file field only where the IDE actually loads it
- The **Environment file (profile)** field on native run configurations is now offered only on
  **Node.js** and **npm/pnpm/yarn**, where the IDE really applies it at launch. It used to also
  appear on **Mocha, Karma and Jest**, but those run states never invoke plugin launch extensions
  (verified against the IDE's own code, 2024.2–2026.1), so the field silently did nothing there —
  the configured file was never loaded, and the Lanes Monitor's Env column stayed empty. Hiding it
  beats pretending. For test runners, use the native *Environment variables* field or run them
  through a **Lanes group** (group env injection uses a different mechanism and works for every
  type). The pre-Play env combo in the run toolbar follows the same rule.
- Marketplace description: the support message moved to the top, right below the banner.

## [1.0.8] — Monitor no longer mislabels a standalone run as a group's app
- Fixes the Lanes Monitor showing a Lanes group name (and that group's env profile) for an app you
  started standalone with the IDE's own Play/Debug, when a same-named app also exists inside a Lanes
  group. The Lanes column now shows "-" and the Env column shows the env the run actually loaded
  (matched by the real process, not by name).

## [1.0.7] — Monitor shows the started group for nested apps
- Fixes the Lanes Monitor's Lanes and Env columns for apps launched through a nested Lanes group:
  they now show the top-level group you actually started (and the env profile it launched with),
  instead of the inner group's own name/profile. E.g. starting "CORE" (which contains "LOGIN") now
  lists every app under "CORE" with the env picked next to Play. Purely a display fix - restarting
  or switching an individual app from the monitor still works exactly as before.

## [1.0.6] — Pause monitoring per application
- The Lanes Monitor can now pause monitoring for one or more selected apps (Pause Monitoring /
  Resume Monitoring, in the toolbar and the right-click menu). A paused app keeps running - Lanes
  just stops sampling its memory/CPU (no process-tree walk, no ps/lsof), so a heavy app can be
  excluded from monitoring on demand and you choose exactly which apps to watch.
- A paused app stays in the table, greyed out and frozen at its last values, and resumes right
  where it left off.

## [1.0.5] — Clearer crash message for a Memory limit / NODE_OPTIONS conflict
- When an app with a Memory limit configured crashes and its own stderr shows Node rejected a flag
  in NODE_OPTIONS (a real interaction: this app's Memory limit sets NODE_OPTIONS, and its start
  script may reassign NODE_OPTIONS itself without `export` - bash keeps an already-exported variable
  exported across such a reassignment, and Node disallows some flags, like `--trace-gc`, in
  NODE_OPTIONS specifically), the crash notification now explains this instead of just showing the
  exit code.

## [1.0.4] — Env picker now matches the run configuration selector's style
- The toolbar button from 1.0.3 now renders like a combo box, the same style as the run
  configuration selector next to it: the env icon, the active profile's name, and a dropdown arrow.
  Clicking it opens the profile list directly (no separate popup dialog); picking one updates the
  name shown right there.

## [1.0.3] — Pick the .env profile from the toolbar
- Fixes 1.0.2: the pre-Play picker never actually rendered (the platform widget it relied on only
  shows once a non-default "execution target" is already active, which nothing ever set for a
  Lanes group or a plain Node run configuration).
- Replaced with a toolbar button next to the run configuration selector (both classic and new UI):
  shown once the selected Lanes group or native Node run configuration (Node.js, npm/pnpm/yarn,
  Karma, Jest, Mocha) has 2 or more saved `.env` profiles. Clicking it opens a small list of the
  profiles, the active one marked; picking a different one persists it as the active profile,
  exactly like switching it from the Lanes Monitor - no modal, no restart required to just change
  what the next Play/Debug will use.

## [1.0.2] — Pick the .env profile before Play/Debug (superseded by 1.0.3)
- Attempted a pre-Play environment picker in the run widget itself, before Play/Debug even starts.
  Never actually appeared in a real IDE - see 1.0.3.

## [1.0.1] — Moved to the PixelC0d3 GitHub organization
- Internal: the project moved to the [PixelC0d3](https://github.com/PixelC0d3) GitHub organization.
  The plugin id is now `io.github.pixelcodes.lanes` and the Kotlin package moved accordingly.
- No functional change; Welington Monteiro remains the plugin's maintainer/vendor.

## [1.0] — Initial release

### Grouping
- Group any number of run configurations into a single **Lanes** configuration and start them with
  one click.
- **Nesting / composite configurations**: a Lanes configuration can contain other Lanes
  configurations, so you can build a "master" configuration that starts several groups at once —
  with loop protection (detects and prevents A-contains-B-contains-A cycles).

### Execution modes
- **Parallel** or **one by one** (the next configuration starts only after the previous one has
  started — useful when "Before launch" tasks would otherwise collide).
- **Enable/disable per application** — an *On* checkbox per row; unchecked apps stay in the list
  (keeping their settings) but are not launched.
- **Ready when** (docker-compose-style `depends_on`): with one-by-one, the next application only
  starts once the previous one is actually ready — `port:3003`, `http://localhost:3003/health`
  (2xx/3xx), or `log:some text` (console output contains it). Capped at 2 minutes, then the chain
  continues anyway. Also feeds the monitor's Status column (healthy/down, re-checked every refresh).
- **Delay between configurations** (one-by-one only): `0` starts immediately, a positive value
  waits up to N seconds (with a countdown), a negative value waits for the previous process to
  *complete* first (serial execution). Locale-aware (accepts `,` or `.` as the decimal separator).

### Environment variables & .env files
- Define environment variables directly on the Lanes configuration — applied to every child
  configuration, overriding same-named variables, and propagating through nested Lanes
  configurations too.
- **Environment file with profiles**: point the *Environment file* field at one or more `.env`
  files (multi-select browse) and switch between them from a dropdown — no retyping paths.
  Re-read on every run; the configuration's own Environment variables field still wins on
  conflicts.
- **Per-application env file override**: an *Env file (app)* column lets a single app use its own
  `.env` file instead of the group's.
- **Native Play/Debug support**: the same `.env`-profile loading is available directly on
  Node.js and npm/pnpm/yarn run configurations — not just inside a Lanes group. A switch button on
  the run toolbar restarts that same run with the chosen profile. Optional module: only active in
  IDEs with the JavaScript plugin; uninstalling the plugin removes it cleanly. (Since 1.0.9 the
  field is only offered where the IDE actually applies it at launch — see the 1.0.9 entry.)
- Works with any configuration type that exposes environment variables (Node.js, npm, Java
  Application, …); other types run unchanged.

### Execution presets
- Save the current On/Off selection of applications plus the active environment profile as a named
  **preset**, and switch between scenarios ("backend only", "full stack", …) from a dropdown — no
  more re-checking boxes by hand.

### Import from docker-compose.yml
- Reads a compose file and applies it to run configurations already in the list whose name matches
  a service: `mem_limit` (and `deploy.resources.limits.memory`) → Memory limit, `env_file` → an
  environment profile, `depends_on` → reorders the list and adds a `port:<published>` Ready when
  gate. Services without a matching configuration are reported and skipped — it never creates one.

### Per-application memory limit
- An editable **Memory limit (MB)** column applies a heap cap at launch
  (`NODE_OPTIONS --max-old-space-size` for Node.js, `JAVA_TOOL_OPTIONS -Xmx` for the JVM) — the
  process-level analog of Docker's `mem_limit`.

### Lanes Monitor (docker-stats-style process table)
- Lists **every** process the IDE is running — apps started by Lanes *and* standalone (singleton)
  runs — with PID, ports, uptime, status, memory usage/limit, memory %, memory trend and CPU %.
  Each application is measured as its whole process tree (e.g. an `npm` wrapper plus its `node`
  child), refreshed automatically every 2 seconds. A distinct "configured" icon marks every saved
  Lanes instance everywhere the platform shows it (switcher, toolbar widget, Edit Configurations
  tree, monitor).
- **Env** column shows the active profile — click to view the variables actually loaded (with a
  name filter and a mask-values toggle for screen sharing) — for grouped apps and standalone runs
  alike.
- **Ports** are clickable (opens `http://localhost:<port>`); **Kill Process on Port…** stops
  whatever is listening on a port, even processes the plugin didn't start.
- **Mem trend** sparkline (color-coded by proximity to the limit) opens a full-session memory chart
  with labeled axes, CSV export, and a **leak-analysis** tab (growth rate, projected growth/hour,
  R², a per-process breakdown, and a text export).
- **Restart / Stop / Force Kill** per row or in batch (multi-select survives the automatic
  refresh); **Restart All** and **Restart Unhealthy** toolbar actions; **Switch Environment**
  per-row (just that app) or group-wide (toolbar, applies to every running app at once, preserving
  each app's executor — Debug comes back as Debug).
- **Show/Hide columns** picker; **Aggregated Logs** tab merges every running app's console into one
  color-coded stream, with an app selector, composable filters (substring/regex, show/hide,
  case-sensitive, minimum log level) and an ANSI toggle for real terminal colors.
- Shows a branded empty-state illustration when nothing is running instead of a plain text line.
- Windows support via PowerShell `Get-Process` for memory/CPU (Ports and Kill-by-Port need `lsof`,
  Linux/macOS only).

### Status bar widget
- A compact indicator shows how many applications Lanes is running, their combined memory and how
  many are unhealthy — e.g. `▶ 3 apps · 1.2 GiB · ⚠ 1`. Click it to open the Lanes Monitor; it
  hides itself when nothing is running.

### Restart policies & alerts (docker style)
- **Restart application on crash** — relaunches an app that exits with a crash code (max 3 attempts
  per run); intentional stops never trigger it.
- **Crash notification with Restart** — when crash-restart is off (or exhausted), a one-click
  Restart button appears instead of failing silently.
- **Unhealthy alert** — an app whose `port:`/`http` Ready when condition stays down for 3
  consecutive checks is reported unhealthy with a Restart button; re-arms on recovery.
- **Sustained CPU alert** — a configurable CPU % threshold held for 3 consecutive checks raises a
  notification with Restart (0 disables it; values above 100% make sense on multi-core machines).
- **Memory limit alert** — configurable threshold (default 90%) with a **Notify** or **Restart
  application** action, docker-like OOM handling.

### Console tab handling
- Mark the tab of a failed configuration; optionally close tabs of successfully completed ones;
  reuse tabs for succeeded and/or failed runs; running configurations show a `*` in their tab
  title.
- **Save console logs to folder** — writes each configuration's output as `<name>.log` via the
  IDE's standard mechanism, relative paths resolved against the project root.

### Restarting and stopping
- **Restart on rerun** (default on) — running a Lanes configuration that's already running stops
  its own processes first, waits for termination, then starts again; other running Lanes groups are
  untouched. Can be disabled per configuration.
- **Stop Lanes** action stops everything the plugin started (and cancels anything still queued),
  available from `Run → Stop Lanes` and via <kbd>Shift</kbd>+<kbd>Alt</kbd>+<kbd>K</kbd> (macOS:
  <kbd>Control</kbd>+<kbd>Alt</kbd>+<kbd>K</kbd>).

### Supported executors
Run, Debug, Run with Coverage, Profiler, and JRebel (Run and Debug).
