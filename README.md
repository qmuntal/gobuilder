# gobuilder

## GitHub Actions

This repository has the following workflows:

- `scheduler` uses a 5-minute cron to start `cmd/scheduler` with `--poll=30m`. The Go scheduler checks the queue immediately, then every minute for up to 30 minutes. Manual runs check once. GitHub may delay or throttle scheduled starts.
- `builder-windows-arm64` is started by the scheduler and starts a LUCI Swarming bot.
- `cache-windows-arm64` populates the compiler and Python-wheel caches without using the LUCI environment.
- `verify-dependency-pins` checks dependency pins, cache paths, and exact reader/writer key expressions on every PR that changes the relevant files.

The `builder-windows-arm64` and `cache-windows-arm64` workflows declare `permissions: {}` so the default `GITHUB_TOKEN` has no repository permissions. Only the builder uses the `luci-builder-windows-arm64` environment. The `scheduler` workflow grants `contents: read` to check out the Go source and `actions: write` to dispatch the builder workflow in the same repository with the built-in token.

The `scheduler` workflow uses a single GitHub Actions concurrency group, so overlapping scheduled or manual scheduler runs do not allocate builder slots at the same time.

The scheduler counts queued Go LUCI builds by querying Buildbucket, the backend used by https://ci.chromium.org/ui/p/golang. It counts `SCHEDULED` builds in the `golang/ci` builder bucket, then starts up to the configured maximum number of `builder-windows-arm64` workflow runs.

- `--max-jobs`: maximum active builder workflow slots, default `5`
- `--poll`: how long to repeat the queue check once per minute (e.g. `30m`); `0` (default) checks once
- `--workflow`: required GitHub Actions workflow file or ID to dispatch
- `--bot-hostname-prefix`: base LUCI hostname before `--NN`, default `windows-arm64-azure-qmuntal`. Set the `bot_hostname_prefix` workflow input when targeting a different fleet.
- `--buildbucket-project`: LUCI project to query, default `golang`
- `--buildbucket-bucket`: LUCI bucket to query, default `ci`
- `--buildbucket-builder-name`: optional builder-name substring to count; empty counts all builders

The scheduler workflow defaults to dispatching `builder-windows-arm64.yml`. Its manual `workflow` input accepts a different builder workflow filename or numeric ID. The separate `builder_name` input only filters the Buildbucket queue, so a value such as `gotip-windows-arm64` narrows the queued builds without selecting a different workflow. The selected builder workflow must accept a `bot_index` input and expose that slot in a run name ending in ` bot NN`.

Before dispatching, the scheduler counts active `builder-windows-arm64` workflow runs in GitHub Actions and reads their stable `bot_index` slots from the workflow run name. It starts only the remaining capacity up to `--max-jobs` and passes each new workflow the first free two-digit slot. The builder workflow uses that index as the suffix of the LUCI composite bot ID, keeping the bot pages stable in the LUCI UI while still allowing multiple concurrent slots. If an active workflow run does not expose a parseable slot, the scheduler dispatches no new builders rather than risk reusing an occupied bot ID.

An empty LUCI queue skips the GitHub lookup entirely. Otherwise, when capacity is enabled, the scheduler queries only active GitHub statuses, with no age cutoff. Two passes reserve the union of run IDs so a status transition or old pending approval need not appear on the newest page to be counted. Incomplete listings fail closed; completed workflow history does not limit scheduling.

A waiting or bootstrapping bot already covers one queued build. A one-shot bot serving a task does not. When this distinction changes the dispatch decision, the scheduler matches `STARTED` Buildbucket builds to in-progress runs by exact bot ID and start time, then refreshes the queue if it found a busy bot. Missing task evidence is treated as incoming capacity, not as permission to dispatch another bot.

The scheduler requests another page only when GitHub sends a `Link` with `rel="next"`. A terminal page can return two active runs while `total_count` still says four; the scheduler reserves the two observed slots rather than requesting a nonexistent page. If a whole page appears to be missing, the count shrinks between pages, or pages overlap, it restarts that status from page one and retains the slots already seen.

Both listing restarts and per-page HTTP 502, 503, and 504 retries are limited to two, with cancellable waits of 1 second and then 2 seconds. A persistently incomplete listing prevents all dispatches; dispatch requests themselves are never retried.

Manual `builder-windows-arm64` workflow dispatches default to slot `99`; scheduler-dispatched runs use the first free slot in the configured active range. Slot inputs must be exactly two ASCII digits from `01` to `99`, with no surrounding whitespace.

Design details are documented in [DESIGN.md](DESIGN.md). Security hardening details are documented in [DESIGN-SECURITY.MD](DESIGN-SECURITY.MD).

## Builder caches

Run `cache-windows-arm64` on `main` before starting builders. It also runs daily at 03:23 UTC and on pushes to `main` that change either the cache or builder workflow. It needs no LUCI environment approval or credentials.

The cache workflow downloads and SHA-256 verifies `llvm-mingw`, then downloads the pinned `pywin32` wheel for the runner's Python version. Compiler cache keys include the version and archive hash; wheel cache keys include the Python and `pywin32` versions. Both workflows cache `llvm-mingw` and `pywin32-wheels` relative to `GITHUB_WORKSPACE`, so a runner on a different drive can restore them.

Builders only restore these caches, and install `pywin32` offline from the cached wheels. `cache-mode: read` makes this restriction enforceable by GitHub's cache service, independently of `GITHUB_TOKEN` permissions. The population workflow uses `cache-mode: write` to allow both restores and saves. A missing cache fails the builder before Swarming user creation or credential handling; rerun `cache-windows-arm64` on `main` after cache eviction or a runner Python update. The workspace-relative caches use new `v2` keys; let the cache workflow populate both on `main` before retrying builders.

## LUCI builder setup

The `builder-windows-arm64` workflow follows the Go dashboard builder setup by minting a LUCI machine token with `luci_machine_tokend` and starting the Swarming bot with `bootstrapswarm`. Before it can work, the builder must be approved and defined by the Go team in LUCI.

The `builder-windows-arm64` workflow runs on a Windows ARM64 runner. It downloads `luci_machine_tokend.exe` and `bootstrapswarm.exe` from `go-builder-data`, matching the Azure Windows ARM64 setup in `golang/build`. The Swarming bot handles CIPD-managed payloads after it starts.

The runner must provide `python3.exe` on `PATH`; `python.exe` alone is not sufficient. Before minting a token, the builder uses the same clean `swarming` login and working directory as the bot to check that Python imports `win32security`, GCC targets ARM64, and `C:\b` is writable. The builder removes all copies of `gdb`, `patch`, and `pkg-config` it finds on the runner's `PATH`, including script wrappers.

The workflow grants the local `swarming` user `SeCreateSymbolicLinkPrivilege` for symbolic links instead of adding it to Administrators.

The certificate and private key are only used while minting `token.json`; the workflow deletes those PEM files before starting `bootstrapswarm`. The token is written to `C:\luci_machine_tokend\token.json`, which is `bootstrapswarm`'s default Windows token path, and the local `swarming` user is granted read access to it.

The workflow registers each GitHub Actions run as a LUCI composite bot ID of the form `windows-arm64-azure-qmuntal--NN`, where `NN` is the stable `bot_index` slot. LUCI Swarming uses the suffix after `--` as the bot slot identifier, while the host identity used for bot auth and bot group lookup is the base `windows-arm64-azure-qmuntal`. The LUCI bot certificate and bots.cfg entry should therefore be issued/configured for the base hostname, not for a single suffixed slot.

Configure the following variable in the `luci-builder-windows-arm64` environment:

- `LUCI_BOT_CERT_PEM`: certificate PEM issued by the Go team

Configure the following secret in the same environment:

- `LUCI_BOT_KEY_PEM`: private key PEM generated with `genbotcert`; it should contain an `RSA PRIVATE KEY` PEM block

`LUCI_BOT_CERT_PEM` and `LUCI_BOT_KEY_PEM` may be stored as raw multiline PEM or PEM with literal `\n` escapes. The workflow normalizes line endings before invoking `luci_machine_tokend`.

If `LUCI_BOT_KEY_PEM` starts with `-----BEGIN RSA PRIVATE KEY-----` but still fails validation, make sure the secret contains the complete `.key` file generated by `genbotcert`, including every base64 body line and the matching `-----END RSA PRIVATE KEY-----` footer.

The runner OS/architecture must match the LUCI builder you register.
