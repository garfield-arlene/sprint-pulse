<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="branding/sprint-pulse-logo-dark.svg">
    <img src="branding/sprint-pulse-logo.svg" alt="Sprint Pulse" width="420">
  </picture>
</h1>

A Jira Server/Data Center dashboard gadget that combines the ideas of **Sprint Health** and **Sprint Statistics** into a single view: sprint health metrics at the top, and all sprint issues grouped by status with story points below.

![Sprint Pulse showing an active sprint with scope change, estimate changes, carryover, impediments, and issues grouped by status](dash-health-4.0.png)

## Features

- **Board selector** next to the sprint picker, shown when more than one sprint board is visible. It scopes the sprint list to a single board, or shows all boards, and remembers the choice per user.
- **Sprint picker** with dates and state (active, closed, future). The running sprint is selected by default, and at most the 20 most recent closed sprints are listed.
- **Health summary cards** for:
  - Committed story points
  - Completed work, split into the original commitment and scope added during the sprint, each with story points, issue count and completion percentage
  - Story points and issue counts added and removed during the sprint (scope change)
  - Issues carried over from the previous sprint and their current story points
  - Story Point estimates changed during the sprint, with separate point totals and issue counts for increases and decreases
  - Blocked and flagged issue counts
  - Total/completed issue counts
  - Story-point completion percentage with a progress bar
- **Issues by status**, grouped and collapsible, showing key, summary, type, current story points, per-issue estimate changes, assignee, priority, and blocked/flagged indicators.
- **Per-group totals** and a sprint summary row (total SP with separate estimate points added/removed, issue count, completed SP).
- **Blocked/flagged detection** from issue links, custom fields, and labels.
- **Auto-refresh** (every 30 seconds by default, configurable or off) that keeps the metrics live, with a last-updated timestamp and no polling while the browser tab is hidden. The interval is selectable in the gadget itself, next to the Refresh button, so it can be changed even when the gadget's configuration form is not available.
- **Permission-aware**: all queries run as the logged-in user, so only issues that user can see are returned.
- Read-only: no Jira data is modified.

## Requirements

| Requirement | Version / details |
| --- | --- |
| Jira | Jira Software Data Center 10.3.26 LTS. Jira Core alone is not enough; sprints come from Jira Software |
| Java | JDK 17 for building and running Jira 10.3.26 |
| Maven | 3.8 or later (tested with 3.9.11) |
| Network | Access to Maven Central and `https://packages.atlassian.com/maven-public/` for the first build and the first `jira:run` |
| Memory | About 2 GB free for the local Jira instance |
| Jira data | A Jira project using sprints and, ideally, a numeric **Story Points** field |
| Node.js | 20, optional, only for running the gadget smoke test locally |

No Jira license is needed for local development: `mvn jira:run` installs a developer license automatically.

### One-time Maven setup

`mvn jira:run` downloads the Jira 10.3.26 webapp, whose own build depends on artifacts that only Atlassian hosts. The repositories in `pom.xml` are not used for those, so add the Atlassian repository to `~/.m2/settings.xml`:

```xml
<settings>
  <profiles>
    <profile>
      <id>atlassian</id>
      <repositories>
        <repository>
          <id>atlassian-public</id>
          <url>https://packages.atlassian.com/maven-public/</url>
          <snapshots><enabled>false</enabled></snapshots>
        </repository>
      </repositories>
      <pluginRepositories>
        <pluginRepository>
          <id>atlassian-public</id>
          <url>https://packages.atlassian.com/maven-public/</url>
          <snapshots><enabled>false</enabled></snapshots>
        </pluginRepository>
      </pluginRepositories>
    </profile>
  </profiles>
  <activeProfiles>
    <activeProfile>atlassian</activeProfile>
  </activeProfiles>
</settings>
```

The development script supplies the included Maven settings automatically, so this setup is only needed when invoking Maven directly.

## Build

```bash
cd my-jira-gadget
mvn package
```

The installable plugin is written to `my-jira-gadget/target/sprint-pulse-<version>.jar`, for example `sprint-pulse-4.3.0.jar` (an OBR file is also generated).

## Run a local Jira

`scripts/dev-jira.sh` starts Jira Software 10.3.26 with the latest local Sprint Pulse build installed and loads a set of test data. It works on Linux and on Windows under WSL 2:

```bash
scripts/dev-jira.sh start    # start Jira and load the test data if it is missing
scripts/dev-jira.sh stop     # stop Jira cleanly
scripts/dev-jira.sh status   # is Jira running?
scripts/dev-jira.sh seed     # load the test data into a running Jira if it is missing
scripts/dev-jira.sh reset    # delete the test projects and load them again
scripts/dev-jira.sh fresh    # set the current Jira aside and start a brand-new one
scripts/dev-jira.sh logs     # follow the Jira log
```

Jira runs at <http://localhost:2990/jira>; log in as `admin` / `admin` and open the **Sprint Pulse** dashboard. The first start downloads Jira and takes 10 minutes or more; later starts take about three minutes.

The script needs JDK 17, Maven, Python 3 and curl. It finds JDK 17 by itself (or uses `JAVA_HOME`) and adds the Atlassian Maven repository for its own Maven runs, so the one-time Maven setup is not needed when you use it. On WSL, keep the repository in the Linux file system (for example `~/sprint-pulse`), not under `/mnt/c` or a link into it: on the Windows file system Jira takes 30 minutes or more to start, usually times out, and its database can be damaged, so the script refuses to run there.

The test data, with sprint dates set relative to the day it is loaded:

| Project | Board | Sprints |
| --- | --- | --- |
| Sprint Pulse Test (SP) | SP board | SP Sprint 0 (closed), SP Sprint 1 (active: 21 points committed, 8 completed, 3 added, 5 removed, one blocked and one flagged issue), SP Sprint 2 (future) |
| Mobile App (MOB) | MOB board | MOB Sprint 1 (closed), MOB Sprint 2 (active, one flagged issue), MOB Sprint 3 (future) |

Loading is safe to repeat: projects that are already loaded are left alone, a load that was interrupted is redone, and existing projects that the script did not create are never changed. Jira's generated runtime and data live in `my-jira-gadget/target`, so `mvn clean` deletes them; the next `scripts/dev-jira.sh start` then creates a new Jira and loads the test data again. `scripts/dev-jira.sh fresh` moves the complete generated runtime to `~/.local/state/sprint-pulse/backups` before starting a brand-new Jira with test data.

To run Jira by hand instead, run `mvn jira:run` (or `mvn jira:debug`, debugger on port 5005) from `my-jira-gadget` with `JAVA_HOME` set to JDK 17. `jira:run` stops Jira as soon as its standard input closes, so keep that terminal open.

## Installation

1. Open the [latest Sprint Pulse release](https://github.com/garfield-arlene/sprint-pulse/releases/latest).
2. Under **Assets**, download `sprint-pulse-<version>.jar`. Do not download the source code `.zip` or `.tar.gz`; Jira cannot install those archives.
3. In Jira, go to **Administration > Manage apps** (or **Apps > Manage apps**).
4. Choose **Upload app** and select the downloaded JAR.
5. Wait for the plugin to install and enable.

Developers building from source can instead run `mvn package` in `my-jira-gadget` and upload the JAR from `my-jira-gadget/target`.

The development and verification target is Jira 10.3.26.

### Manual/offline alternative

Copy the JAR into `<jira-home>/plugins/installed-plugins/` and restart Jira.

## Usage

1. Open or create a dashboard and choose **Add gadget**.
2. Search for **Sprint Pulse** and add it.
3. Optionally pick a board from the dropdown next to the sprint list to limit it to a single board (also settable as **Board ID** in the configuration dialog). `All boards` lists sprints from every board you can see. The dropdown hides itself when only one board is available or the board list cannot be loaded, in which case the sprint list keeps working.
4. Select a sprint from the dropdown. It lists the running sprint, sprints still to come, and the 20 most recent closed sprints on the visible boards. The gadget loads health metrics and issues automatically; the running sprint is preselected, so the gadget shows data as soon as it loads.
5. Click **Refresh** to reload the selected sprint on demand. By default the gadget also refreshes itself every 30 seconds; the last-updated time next to the button shows when the data was fetched. The dropdown next to the button sets the refresh interval (`Auto off`, `Every 30s`, `Every 1m`, `Every 5m`) and is remembered per user.

The selected sprint is saved as a gadget preference. Other preferences (shown in the configuration dialog) include:

| Preference | Default | Purpose |
| --- | --- | --- |
| Sprint | none | Sprint to display |
| Board ID | empty | Filter available sprints to one rapid view/board; also changeable from the board dropdown in the gadget |
| Show Health Summary | `true` | Show or hide the health metric cards |
| Show Issues Table | `true` | Show or hide the issues table |
| Group by Status | `true` | Group issues by workflow status (grouping is currently always applied) |
| Auto refresh | 30 seconds | How often the gadget reloads the selected sprint (`30` seconds, `60` seconds, `300` seconds, or `Off`) |

### Selecting story points

The gadget uses the first custom field named **Story Points** or **Story Point Estimate**. If neither exists, it falls back to the first numeric (`float`) custom field. Make sure the field is on the issues in the sprint, otherwise story-point totals will be zero.

### How health metrics are calculated

- **Committed**: story points currently in the sprint, minus points added after sprint start, plus points removed from the sprint.
- **Completed**: story points and issue count for issues whose status category is **Done**.
  The Completed card splits them in two. **Committed** counts done issues that were in the sprint at its start, and its percentage is their points out of the Committed figure. **Scope Change** counts done issues that the sprint report lists as added after the sprint started, and its percentage is their points out of the Added figure. It shows a dash when nothing was added.
- **Added/Removed**: read from the GreenHopper sprint report, including the story points of issues added to or removed from the sprint; issue counts come from the report's added/punted issue lists.
- **Carryover**: current sprint issues that also retain the immediately previous sprint on the same board in their Sprint field.
- **Estimates changed**: Story Point edits from sprint activation through closure (or now for an active sprint). The card shows gross points added and removed, each with the number of issues whose estimate went up or down (an issue with both an increase and a decrease counts on both sides), so equal changes no longer disappear into a zero net value. Each affected issue still shows its signed net change beside its current value, such as `5 (+3)`, while the table total abbreviates both gross totals, such as `19 SP (+6 / -3)`.
- **Story points** are summed from all four issue lists in the sprint report (completed, incomplete, added, removed), so points on issues that were added and then removed still count toward the added/removed metrics.
- **Blocked**: issue has an issue link whose type name contains `block` or `imped`, or a populated custom field whose name contains `flag`, `impediment`, or `blocked`, or a `flagged`/`impediment` label.
- **Flagged**: a populated **Flagged** or **Impediment Flag** custom field, or a `flagged`/`impediment` label.

![Issue table showing a per-issue Story Point change and the matching net change in the total row](estimate-change-details.png)

## REST API

The gadget is backed by a REST module at `/rest/sprint/1.0`.

| Method | Path | Query parameters | Description |
| --- | --- | --- | --- |
| `GET` | `/rest/sprint/1.0/boards` | – | Boards with sprint support that the user can see, sorted by name |
| `GET` | `/rest/sprint/1.0/sprints` | `boardId` (optional) | Active and future sprints plus the 20 most recent closed ones (newest first); pass `boardId` to scope the list to one board |
| `GET` | `/rest/sprint/1.0/data` | `sprintId` or `boardId` | Sprint, health metrics, and issues grouped by status |

Example:

```bash
curl -u user:token "https://jira.example.com/rest/sprint/1.0/data?sprintId=1"
```

Sprints are discovered through the GreenHopper (Jira Software) Spring beans, located via the application context that GreenHopper publishes as an OSGi service: `SprintManager` for single sprint lookups and `RapidViewService` (`getRapidViews`/`getRapidView` + `getSprintsForView`) for board lists. Board visibility and `isSprintSupportEnabled` are honoured, so Kanban boards are excluded. If GreenHopper is unavailable, the gadget falls back to the **Sprint** custom field on issues visible to the current user (`sprint is not EMPTY`). Single-sprint lookups by `sprintId` return the sprint only when the user can see its board or at least one of its issues, so a sprint keeps loading after it leaves a board without exposing sprints the user has no access to. Sprint reports are generated in-process, with no HTTP fallback, and cached for 30 seconds (up to 20 sprints) to keep auto-refresh cheap.

## Project structure

```
my-jira-gadget/
├── pom.xml
└── src/main/
    ├── java/com/garfieldArlene/jira/gadget/rest/SprintGadgetResource.java
    └── resources/
        ├── atlassian-plugin.xml
        ├── gadget/my-gadget.xml
        ├── gadget/gadget.properties
        └── META-INF/spring/plugin-context.xml
```

- `SprintGadgetResource.java` — REST endpoints, sprint discovery, health calculations, issue serialization.
- `my-gadget.xml` — gadget definition, preferences, styles, and client-side rendering.
- `atlassian-plugin.xml` — plugin descriptor (gadget and REST modules).
- `tests/gadget-smoke-test.js` — runs the gadget JavaScript in a stubbed DOM/fetch sandbox to check loading, auto-refresh, preferences, and the board selector.
- `scripts/dev-jira.sh` — starts and stops the local Jira; `scripts/seed_test_data.py` loads the test data into it.

## CI pipeline

The GitHub Actions workflow in `.github/workflows/build.yml` runs automatically on every push to any branch that contains it. It also supports on-demand runs from **Actions > Build > Run workflow**; the button only appears when the workflow exists on the repository's default branch. It runs two gates in parallel before building:

- **Lint** — validates the Maven project and XML descriptors, syntax-checks the gadget JavaScript, smoke-tests it against a stubbed DOM, and runs Checkstyle (report uploaded as the `checkstyle-report` artifact).
- **Security scan** — runs Trivy against dependencies and the repository for `CRITICAL`/`HIGH` vulnerabilities and secrets.

The build job then packages the plugin and uploads the JAR and OBR as the `sprint-pulse-plugin` workflow artifact. A push of a `v*` tag also creates or updates the matching GitHub release and attaches the versioned JAR under **Assets**. To repair an existing tagged release, run the workflow manually and enter its tag (for example, `v4.3.0`) in **Existing v* tag to publish**.

## Development notes

- `node tests/gadget-smoke-test.js` (Node 20, no dependencies) exercises the gadget JavaScript locally; CI runs the same script.
- QuickReload is enabled (`enableQuickReload`), so `mvn jira:run` picks up many changes without a restart. Changes to `atlassian-plugin.xml` or Spring wiring normally still require a restart.
- `cdp-verify.ps1` is a Windows PowerShell helper that uses the Chrome DevTools Protocol to open a dashboard in a running Jira instance, verify the health cards render, and save a screenshot:

  ```powershell
  ./cdp-verify.ps1 -Url "http://localhost:2990/jira/dashboards/10000" -OutFile "dash-health.png"
  ```

  Start Chrome/Edge with `--remote-debugging-port=9222` before running it.

## License

BSD 3-Clause. See [LICENSE](LICENSE).
