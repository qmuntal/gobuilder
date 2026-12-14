# Design Report

This document records the operational design decisions behind `gobuilder`. Security-specific decisions are documented separately in [DESIGN-SECURITY.MD](DESIGN-SECURITY.MD).

The system provides temporary Windows ARM64 LUCI Swarming capacity for the Go project by dispatching GitHub-hosted Windows ARM64 runners when queued LUCI work exists.

## Components

- `scheduler` workflow: builds and starts `cmd/scheduler` on Ubuntu, enabling polling only for scheduled runs.
- `builder-windows-arm64` workflow: starts a Windows ARM64 runner and registers it as a LUCI Swarming bot.
- `cache-windows-arm64` workflow: populates compiler and Python-wheel caches without the LUCI environment.
- `verify-dependency-pins` workflow: checks dependency pins, cache paths, and exact reader/writer key expressions on every relevant pull request.
- `cmd/scheduler`: command-line entry point for querying Buildbucket and dispatching builder workflows.
- `internal/buildbucket`: Buildbucket queue client.
- `internal/githubactions`: GitHub Actions dispatch and active-run client.
- `internal/scheduler`: queue-depth, active-run, and slot allocation logic.

## Runtime Flow

1. GitHub starts the `scheduler` workflow on the 5-minute cron or by manual dispatch.
2. The workflow checks out the repository, sets up Go, builds `cmd/scheduler`, and runs it once. The Go scheduler performs steps 3-5 for each check.
3. The scheduler queries Buildbucket for `SCHEDULED` Go LUCI builds.
4. If work is queued and capacity is enabled, the scheduler queries GitHub Actions for active runs of the target builder workflow.
5. The scheduler accounts for incoming bots, consulting `STARTED` Buildbucket builds when needed, and dispatches one builder workflow run per selected free slot.
6. Each builder validates its slot, restores the dependency caches, prepares the runner and checks prerequisites as `swarming` before minting the machine token and starting `bootstrapswarm.exe`.

## Workflow Design

### Separate Scheduler And Builder Workflows

Decision: scheduling and builder registration are split into two workflows.

Rationale: the repository should have one scheduled workflow that decides when capacity is needed, rather than one scheduled workflow per builder slot or builder type. The builder workflow stays dispatch-only and owns the platform-specific LUCI registration steps.

Result: scheduling policy is centralized in one workflow, while builder workflows remain reusable capacity units that are only requested when the scheduler decides there is queued work and available capacity.

### Scheduler Cadence

Decision: keep `*/5 * * * *` as the wakeup schedule. Scheduled runs pass `--poll=30m` to the Go scheduler. It checks the queue immediately, then once per minute for up to 30 minutes, even when the queue is empty. Manual runs pass `--poll=0`, the CLI default, for a single check.

Rationale: GitHub can delay or skip scheduled starts. Polling within a run lets the scheduler refill slots without waiting for another cron event. A nonempty poll normally makes ten GitHub listing requests, or about 600 per hour at this cadence, before dispatches, pagination, and retries.

Result: checks run serially, measuring the interval from the start of each check. A slow check never overlaps another, and a failed check fails the step. The dispatch step has a 35-minute timeout to let the final check finish.

### Builder Workflow Dispatch Only

Decision: `builder-windows-arm64` is started by `workflow_dispatch`.

Rationale: builder runs should be created by the scheduler or by an explicit manual operation, not by pushes or pull requests.

Result: the builder workflow is an on-demand capacity unit rather than a normal CI workflow.

### Separate Cache Population

Decision: `cache-windows-arm64` populates dependency caches on a separate Windows ARM64 runner with no GitHub environment, LUCI credentials, or repository checkout. It runs manually, daily at 03:23 UTC, and on pushes to `main` that change either Windows ARM64 workflow. Per-ref concurrency prevents overlapping population runs.

Rationale: cache creation should not require LUCI environment approval, depend on a successful Swarming run, or upload files after the bot has executed build tasks.

Result: the credentialed builder uses `actions/cache/restore` with exact versioned keys and fails on a cache miss. Its `cache-mode: read` is enforced by the cache service; the population workflow uses `cache-mode: write` so it can check existing caches and save missing ones. Cache population must run on `main` before builders use new keys, and after eviction or a runner Python update. There is no in-builder download fallback or cache-save step.

## Scheduler Design

### Queue Source

Decision: queue depth comes from Buildbucket `SearchBuilds` against the Go LUCI project.

Default query settings:

- Project: `golang`
- Bucket: `ci`
- Status: `SCHEDULED`
- Builder-name filter: `windows-arm64` from the scheduler workflow input

Rationale: Buildbucket is the backend for the Go LUCI builders shown in the LUCI UI, so it is the source of queued work the temporary Swarming bots are meant to serve.

Result: the scheduler scales GitHub-hosted builder capacity from LUCI queue pressure rather than GitHub-side events.

The scheduler workflow defaults to targeting `builder-windows-arm64.yml`. Its `workflow` input independently selects the builder workflow filename or numeric ID to count and dispatch. The `builder_name` input only changes the queue substring filter; narrowing it to a value such as `gotip-windows-arm64` does not change the selected workflow. A selected builder workflow must accept `bot_index` and expose its slot in the run name.

### Active Run Accounting

Decision: active GitHub Actions builder runs count against the configured maximum before new runs are dispatched.

The GitHub client counts runs in these statuses:

- `requested`
- `queued`
- `in_progress`
- `waiting`
- `pending`

The client queries the workflow-specific endpoint once per active status, with `in_progress` last. It repeats the sweep and reserves the union by run ID, including manual runs and reruns. This catches moves into already-read states without scanning completed history or imposing an age cutoff on approvals. A run seen active and then completed may reserve its slot for this tick. Invalid IDs and unexpected returned statuses are errors.

Rationale: active runs all occupy capacity, but a one-shot bot already executing a task cannot serve another queued build. Where it affects the decision, the scheduler reads `STARTED` builds in the project/bucket without the queue's builder-name filter. It reads the actual bot ID from `infra.backend.task.details.bot_dimensions.id`, falling back to the `id` in legacy `infra.swarming.botDimensions`. The ID must match `<bot_hostname_prefix>--NN` and the build must have started at or after the current in-progress attempt's start. Otherwise the slot counts as incoming. On a match, the scheduler refreshes queue depth to avoid dispatching for a build just claimed between reads.

Result: `--max-jobs` means maximum active builder workflow slots, not maximum newly dispatched jobs per scheduler tick.

### Workflow Listing Retries

Decision: retry HTTP 502, 503, and 504 responses per workflow-run page. Separately, if the data changes during pagination (see below), restart the affected status listing from page one. Each policy allows at most three attempts with cancellable waits of 1 second and then 2 seconds. The scheduler retains observed active run IDs across listing attempts, but requires a complete read before proceeding.

Rationale: a transient GitHub API failure should not immediately lose a scheduling tick. Only read-only listing requests are retried; retrying dispatch requests could create duplicate builders.

Result: other errors still fail immediately. After retry exhaustion, the scheduler reports the final API error and dispatches no builders rather than using incomplete active-run data.

### Slot Allocation

Decision: scheduler-dispatched builders use two-digit slots from `01` through `--max-jobs`.

Rationale: stable slots make LUCI bot pages easier to follow while still allowing multiple concurrent temporary bots.

Result: the scheduler chooses the first free slots and passes each one as the `bot_index` workflow input.

Existing slots are parsed from the final ` bot NN` suffix of each run's display title. The workflow-specific API endpoint establishes the run's identity, so parsing does not assume the title prefix matches a workflow filename or numeric ID.

Allocation rules:

- No queued LUCI work means no dispatch.
- No available active-run capacity means no dispatch.
- Unknown active builder slots mean no dispatch.
- Dispatch count is `min(max(0, queue depth - incoming builders), max(0, max jobs - active builder runs))`.
- Each dispatched workflow receives `bot_index` formatted as two digits.

### Unknown Active Builder Slots

Decision: if an active target workflow run has an unparseable slot in its run name, the scheduler dispatches no new builders.

Rationale: the scheduler cannot know which slot that run occupies. Continuing could reuse a slot that is already active.

Result: malformed active runs temporarily block scale-up until they finish, which is preferable to slot collision.

### Dispatch Parallelism

Decision: when multiple builder runs are needed, `internal/scheduler` dispatches them concurrently and reports each successful slot.

Rationale: dispatching is network-bound and each selected slot is independent.

Result: a scheduler run can request multiple builders quickly. If one dispatch fails, successful dispatches are still counted and the first error is returned.

## LUCI Bot Naming

### Composite Bot IDs

Decision: builder runs register as `windows-arm64-azure-qmuntal--NN`.

Rationale: LUCI Swarming treats the suffix after `--` as the bot slot. The stable prefix keeps the host identity aligned with the LUCI bot certificate and bot group configuration, while the suffix distinguishes concurrent slots.

Result: LUCI UI pages are stable per slot and scheduler-dispatched runs can avoid active slot reuse.

### Manual Dispatch Slot

Decision: manual `builder-windows-arm64` dispatch defaults to slot `99`.

Rationale: manually started runs should not silently claim one of the normal low-numbered scheduler slots unless the operator chooses that explicitly.

Result: scheduler-dispatched runs use the configured range starting at `01`; ad hoc manual runs have a visible default outside the normal first few slots.

## Concurrency Design

### Scheduler Concurrency

Decision: the `scheduler` workflow uses one GitHub Actions concurrency group named `scheduler` with `cancel-in-progress: false`.

Rationale: overlapping scheduler runs could observe the same active-run state and request the same free slots. A later trigger does not interrupt the active polling window. GitHub may replace a pending run with a newer one.

Result: only one scheduler run allocates builder slots at a time.

### Builder Slot Concurrency

Decision: the builder workflow uses concurrency group `builder-windows-arm64-${{ inputs.bot_index }}` with `cancel-in-progress: false`.

Rationale: two builder runs with the same slot input should not register concurrently. Queueing is preferable to cancellation because a running builder may already be serving LUCI work.

Result: duplicate dispatches for the same slot serialize at the GitHub Actions layer.

### Scheduler And Builder Coordination

Decision: concurrency is enforced both by scheduler allocation and by GitHub Actions groups.

Rationale: scheduler allocation selects free slots, while GitHub Actions concurrency handles delayed or repeated dispatches for the same slot.

Result: the normal path avoids collisions proactively, and the workflow-level concurrency group provides a second coordination layer.

## Limits

### Maximum Jobs

Decision: `--max-jobs` defaults to `5` and must be between `0` and `99`.

Rationale: the workflow uses two-digit bot slots. `99` is the highest positive two-digit index, and `0` is useful as an explicit dry capacity setting.

Result: the scheduler refuses impossible three-digit slot plans.

### Builder Slot Input

Decision: `bot_index` must be exactly two ASCII digits and greater than zero. The workflow reads the literal input through an environment variable and rejects whitespace rather than trimming it.

Rationale: the builder workflow constructs a LUCI bot hostname from this value. The concurrency group uses the raw input, so distinct inputs must not normalize to the same bot ID.

Result: malformed manual inputs fail early before token minting or Swarming startup.

### Step Timeouts

Decision: workflows use step-level timeouts for setup, build, dispatch, downloads, token minting, and builder registration.

Rationale: hosted runners should not remain stuck forever in setup or registration phases.

Result: the longest builder phase is `Register LUCI builder`, currently limited to 60 minutes.

### Pagination And Response Bounds

Decision: each GitHub active-status query follows the `rel="next"` signal for numbered pages and is capped at the filtered API limit of 1,000 results (10 pages of 100). A short terminal page is valid even when `total_count` is stale within that page's range. An advertised continuation is read even if the reported total has already been reached. If a whole page implied by the count is missing, a nonterminal page is empty, the count shrinks between pages, or pages overlap, the scheduler retries the listing and fails closed if it remains inconsistent. There is no limit on completed history. Buildbucket responses are size-limited, and repeated page tokens are rejected for both queue and busy-bot queries.

Rationale: API clients should have explicit bounds even when services behave unexpectedly.

Result: the scheduler fails with an error instead of looping indefinitely or reading unbounded responses.

## Dependency Decisions

### Go Toolchain

Decision: the scheduler workflow uses `actions/setup-go` with `go-version-file: go.mod`.

Rationale: `go.mod` is the repository's source of truth for the scheduler's Go version.

Result: workflow and local builds use the same declared Go toolchain line.

### Marketplace Actions

Decision: marketplace actions are pinned by commit SHA and keep a version comment next to the SHA.

Rationale: the SHA controls the exact implementation, while the comment preserves human-readable upgrade context.

Result: updates are explicit diffs in workflow files.

### `llvm-mingw`

Decision: the cache workflow downloads and verifies `llvm-mingw`, then caches the workspace-relative `llvm-mingw` directory by `LLVM_MINGW_VERSION` and `LLVM_MINGW_SHA256`. The builder adds the restored compiler's absolute `bin` directory to the process and Machine paths and grants `swarming` read and execute access to the toolchain.

Rationale: Go's CGO tests on Windows need a MinGW-compatible C toolchain, and the GitHub-hosted runner does not provide the same CIPD-provisioned compiler layout as LUCI builders.

Result: the runner gets a known ARM64-compatible toolchain before Swarming starts.

### LUCI Tools

Decision: `luci_machine_tokend.exe` and `bootstrapswarm.exe` are downloaded from `go-builder-data` into `C:\golang`.

Rationale: these match the Windows ARM64 LUCI setup used by the Go builder infrastructure.

Result: the workflow follows the existing LUCI bootstrap path rather than carrying local copies of the tools.

### Python Interpreter

Decision: both Windows ARM64 workflows require an application named `python3.exe` on `PATH`, without falling back to `python.exe`.

Rationale: the pinned `bootstrapswarm.exe` launches `python3` by name. Finding a differently named interpreter during setup would not satisfy that requirement.

Result: a missing interpreter fails the setup step before Swarming user creation or credential handling.

### `pywin32`

Decision: `pywin32` is pinned by `PYWIN32_VERSION` in both Windows ARM64 workflows and mirrored in `.github/requirements-builder-windows-arm64.txt` for Dependabot. The cache workflow uses `pip download --only-binary=:all:` to populate `pywin32-wheels` under the workspace, keyed by the Python and `pywin32` versions. The builder installs from the restored wheels with `--no-index`.

Rationale: `bootstrapswarm.exe` needs Python Windows integration, but the builder workflow should not check out the repository just to read a dependency file. The requirements file exists as update metadata.

Result: Dependabot can discover `pywin32` updates, and `verify-dependency-pins` requires all relevant pull requests to keep both workflow pins synchronized. The builder does not contact PyPI or save the pip cache.

### Dependency Update Flow

Decision: runtime dependency pins live in the workflow environment; Dependabot-visible metadata may mirror those pins when required by tooling. Dependency pins and cache paths shared by the cache and builder workflows must match.

Rationale: the builder workflow is intentionally self-contained. Update automation should not force the credentialed builder job to depend on checked-out repository files.

Result: updates to mirrored dependencies require metadata and both runtime workflow pin changes. A read-only PR check requires workspace-relative cache directories and compares the shared pins and the actual `with.path` and `with.key` values of the writer and restore steps. New cache keys must be populated before the corresponding builders can start.

## Runner Preparation

### Dedicated Swarming User

Decision: the builder workflow creates or updates a local `swarming` user, grants it `SeCreateSymbolicLinkPrivilege` instead of adding it to Administrators, prepares `C:\b`, and starts `bootstrapswarm.exe` under that account with `Start-Process -Credential -LoadUserProfile -UseNewEnvironment`. Tool paths needed by the Swarming process are written to Machine-scope `PATH` before launch. The LUCI machine token is written to `C:\luci_machine_tokend\token.json`, which is `bootstrapswarm`'s default Windows token path, so no `LUCI_MACHINE_TOKEN` environment variable is needed.

Rationale: this approximates the Go Azure builders' interactive `swarming` login model without rebooting the GitHub-hosted runner. The symbolic-link privilege supports builds without granting administrator membership. `-UseNewEnvironment` avoids inheriting the GitHub runner account's profile variables, while `-LoadUserProfile` initializes the target user's Windows profile state.

Result: the same launcher runs a preflight as `swarming` before token minting and starts the bot after minting. The preflight resolves `python3.exe` inside the clean child environment, imports `win32security`, checks the GCC target, and writes a temporary file in the actual workdir.

### Bot Reboot Policy

Decision: set `SWARMING_NEVER_REBOOT=true` at Machine scope before launching the bot, alongside `SWARMING_BOT_ONE_SHOT=1`, matching Go's Windows ARM64 provisioning.

Rationale: a bot-triggered reboot disconnects the GitHub-hosted runner before the one-shot process can exit normally. Machine scope ensures the setting reaches the bot started with `-UseNewEnvironment`.

Result: the workflow asks the bot configuration not to reboot the hosted runner after a task failure. This is not an OS-level prohibition on reboots.

### Tool Cleanup

Decision: the builder uses `Get-Command -All` to remove every `gdb`, `patch`, and `pkg-config` application it finds on the runner's `PATH`. Looking up bare names catches script wrappers as well as `.exe` files. There is no directory or architecture filter, so a native ARM64 copy on `PATH` is removed too.

Rationale: the standalone MinGW debugger cannot read the ARM64 executable built by the runtime tests. Strawberry's Perl implementation of `pkg-config` reports missing packages in a different format than the `cmd/go` script test expects.

Result: dependent Go tests skip or avoid the broken tools instead of failing because the wrong architecture binary was found.

## Known Implementation Limitations

### Only Windows ARM64 Is Supported Today

Limitation: the current implementation only supports the `builder-windows-arm64` workflow.

Reason: the workflow, tool downloads, runner label, LUCI hostname prefix, toolchain setup, and cleanup steps are all tailored to Windows ARM64.

Effect: adding another platform would require a new builder workflow and likely platform-specific dependency, runner-preparation, and LUCI registration decisions.

### No Graceful Bot Shutdown

Limitation: the workflow does not currently ask the Swarming bot to drain or shut down gracefully.

Reason: the implementation starts `bootstrapswarm.exe` and lets the GitHub Actions step bound the run. No supported local lifecycle hook is installed, and the workflow does not patch Swarming bot code.

Effect: when the `Register LUCI builder` step reaches its timeout or the workflow is cancelled, the bot process is ended by the runner environment rather than by a controlled Swarming drain sequence.

### Bot Lifetime Is Bound By The Machine Token

Limitation: increasing the `Register LUCI builder` step timeout above 60 minutes would not extend the usable bot lifetime.

Reason: the minted LUCI machine token is valid for 60 minutes.

Effect: the 60-minute timeout is an upper bound aligned with the credential lifetime, not an idle policy.

### No Local Idle Detection

Limitation: the builder workflow does not detect whether the Swarming bot is idle.

Reason: the current implementation avoids local bot hooks and source patching.

Effect: a bot can remain registered until the step timeout even if it is not doing useful work.

### Active Run State Depends On GitHub Actions Metadata

Limitation: scheduler slot allocation depends on active GitHub Actions workflow runs and parseable run names.

Reason: GitHub Actions is the only local source of already-requested builder capacity.

Effect: the GitHub and LUCI reads are not an atomic snapshot. A new run or rerun can still start after a lookup; per-slot Actions concurrency remains the final guard. Delayed or missing busy-bot metadata can temporarily under-provision. If an observed active run has an unparseable slot, the scheduler dispatches no new builders until that run is gone.

### Scheduled Wakeups Are Best Effort

Limitation: the scheduler cannot guarantee uninterrupted one-minute polling.

Reason: GitHub scheduled workflows can be delayed, skipped, or throttled.

Effect: if no scheduler run is pending when a polling window ends, capacity may lag behind LUCI queue growth until the next run starts.

## Non-Goals

- The scheduler does not attempt to predict individual LUCI build durations.
- The builder workflow does not patch Swarming bot source or local bot zip contents.
- The builder workflow does not implement a local idle detector today; the registration step timeout bounds the run.
- The scheduler does not manage capacity outside the configured GitHub Actions workflow and LUCI builder-name filter.