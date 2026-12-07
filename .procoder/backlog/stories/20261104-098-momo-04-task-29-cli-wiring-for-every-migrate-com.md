# momo-04 Task 29: CLI wiring for every migrate command and exit codes

Status: done 2026-11-11
Created: 2026-11-04
Epic: momo-04-migrations-core-postgresql
Sprint: 009-fix-every-open-github-issue-86-to-108-the-kuvryn-orbit-port
Carried: 007-sprint-7-finish-every-open-backlog-story-auditing-each — S-26 unmet: the windows-latest job runs go test ./... without cgo or the integration tag, so the SQLite and sqlite-vec packages never run on Windows (ci.yml line 144 runs only the pure-Go pair with the tag). Whether that satisfies the criterion's wording, or the sqlite-vec packages must be added with a cgo toolchain, is a decision for the story owner. All other criteria ticked (run 42776939577).
Carried: 002-generator-from-go-structs-with-its-type-prerequisites — S-10 needs CLI commands rebase, lint, rollback and new, which are not built; [update 2026-11-08: `new --custom` is built since issue 37, so only rebase, lint and rollback are missing]; S-26 needs the SQLite+sqlite-vec packages on the Windows job. Carried until those land.

## Description

Implements plan momo-04-migrations Task 29: CLI wiring for every migrate command and exit codes (`.procoder/plans/momo-04-migrations.md:2950`). The plan task is the executable specification: follow its steps in order (failing test first, then the implementation, then the passing run) and its Interfaces exactly. Spec coverage: S-10, S-11, S-26, S-27, S-28, S-46. Files: `cmd/momo/migrate.go`, `cmd/momo/main.go`. Contributes to S-11, S-27, S-28, S-46; those criteria are verified in the stories that define their named tests.

## Acceptance criteria

- [x] `TestCLIContracts` exists as written in the plan, failed before the implementation, and passes now
- [x] `TestOfflineCommandsNoDatabase` exists as written in the plan, failed before the implementation, and passes now
- [x] `TestCLIExitOneOnDrift` exists as written in the plan, failed before the implementation, and passes now
- [x] `TestWindowsPaths` exists as written in the plan, failed before the implementation, and passes now
- [x] [S-10] `TestCLIContracts`: each command's exit codes and outputs as documented in Interfaces; offline commands run with no database URL set; fails if an offline command opens a connection.
- [x] [S-26] The windows-latest CI job runs `go test ./...` (generator, CLI, migrate and root packages) and, with `-tags integration`, the pure-Go SQLite driver packages `driver/sqlitepure` and `internal/sqlshared`; `TestWindowsPaths` (cli/paths_test.go:16) asserts generated imports and migration paths use forward slashes; the job fails if a package fails. The cgo sqlite-vec packages do not run on Windows, by decision.
- [x] `procoder check` gate is clean and the task's commit is made

## Evidence

### Implementation evidence (2026-11-05)

- Red first: with only the tests written, `go vet` and `go test ./cmd/momo` failed with `undefined: runMigrate`. Green after `cmd/momo/migrate.go`: `MOMO_REQUIRE_INTEGRATION=1 ... go test -tags integration -race -count=1 ./cmd/...` is `ok` (TestCLIContracts, TestOfflineCommandsNoDatabase, TestCLIExitOneOnDrift against the running PostgreSQL, plus TestMigrateLifecycle, TestMigrateDiffRefusesOverwrite, TestMigrateBaselineAndResolve, TestMigrateUsageErrors, TestMigrateRedactsURL).
- Deviation, tests: the plan's momo.yaml snippets lack `version: 1`, which `config.Load` requires, so the tests add it.
- Ticked, `TestWindowsPaths` (2026-11-05): decision was to follow the plan, so migrations may live in nested directories. `Discover`, `ComputeSum`, `VerifySum` and `AppendSum` now walk the tree with `fs.WalkDir`, with slash-separated paths, the root `momo.sum` skipped, and files ordered by version. The second subtest is restored as written in the plan (it asserts `archive/2026/20260101000000_init.up.sql` is recorded); only the file modes are the gosec-clean 0o750 and 0o600. It failed first (nested file not recorded) and passes now: `go test ./cmd/momo -run TestWindowsPaths -count=1 -v` is PASS for both subtests, and `GOOS=windows go vet ./cmd/momo/` is clean. Added tests: `TestDiscoverWalksNestedDirectoriesOrderedByVersion`, `TestDiscoverRejectsVersionInTwoDirectories`, `TestSumWalksNestedDirectories`, and the integration test `TestMovingAppliedMigrationIntoArchiveKeepsHistory` (apply, move into archive/2026, refresh momo.sum: Plan and Status show nothing pending, the checksum gate passes).
- NOT ticked, S-10: wired diff, plan, apply, status, validate [--db], baseline, drift and resolve with exit codes 0/1/2/3. `rebase`, `lint`, `rollback` and `new --custom` have no engine support yet [update 2026-11-08: `new --custom` now has it, see the section at the end] (Engine.Rebase, Engine.Lint, down migrations and custom-migration creation do not exist) and return exit 2 "not available yet"; the plan does not explicitly allow that, so the criterion stays open until those engine stories land.
- NOT ticked, S-26: the windows-latest CI job was not run or changed here.
- The two review rounds of 2026-11-05 are under "Review history" below.

### `new --custom` (2026-11-08, issue 37)

- `momo migrate new --custom <name>` is built (`Engine.NewCustom`, `cmd/momo/migrate.go`): it writes an empty hand-written up file, a snapshot copied from the latest one and the extended momo.sum. Tests: `TestNewCustomWritesChainedFiles`, `TestNewCustomRefusals`, usage cases in `TestMigrateUsageErrors`. CI run 42410529827 on c2107a55807362186f9eaba839d070654722dfb7 is green.
- Story stays OPEN: S-10 (every documented command wired) still lacks `rebase`, `lint` and `rollback`, which exit 2 "not available yet" because Engine.Rebase, Engine.Lint and down migrations do not exist; S-26 (Windows job) is also untouched.

### Sprint 7 (2026-11-10)

`lint`, `rollback` and `rebase --onto <dir> [name]` are wired (cmd/momo/migrate.go); only `new --custom` had been before. `notAvailable` is gone.

- [S-10]: `TestCLIContracts`, `TestOfflineCommandsNoDatabase` (validate, lint and rebase never read the database URL), `TestMigrateLintExitCodes` (1 on errors, 0 on warnings and clean), `TestMigrateRollbackAndRebaseNeedTheirInputs` (exit 2 without a URL, without `--onto`, for a missing directory), `TestMigrateRollbackCLI` (integration: exit 1 with no down file and nothing run, then rolled back, pending again, applied anew). Green: ci-agent run 42776939577 on 0dafa15e799e4e052ca9b05bc94eed3b231d421f, all jobs success.
- Deviations: `rebase --onto` takes a directory only (the plan also allows a version); `lint --db` means "only the pending migrations", there is no row-count rule; the rebase success path is covered by `TestMigrateRebase` at engine level, not through the CLI.
- [S-26] (2026-11-10), unticked: the windows-latest job of ci.yml runs `go test ./...` (ci.yml dispatch run 42779413962 on 0dafa15e799e4e052ca9b05bc94eed3b231d421f, every job success), which runs `TestWindowsPaths` and the lint and rebase CLI unit tests. That proves the forward-slash half only. The criterion also asks for the SQLite+sqlite-vec packages on that job: their tests need cgo and the `integration` tag and the job runs neither (`go test ./...` without tags, no cgo), so they never run on Windows.
- Carry reason: S-26 needs a Windows job that runs the SQLite packages (`driver/sqlitepure`, `internal/sqlshared`, or the cgo ones with a toolchain). `.github/workflows/ci.yml` line 144 already runs the pure-Go pair with the integration tag; whether that satisfies the story's wording (the sqlite-vec packages are not in it) needs a decision from the story owner. Carried until then.

## Review history (2026-11-05)

The two review rounds on the first CLI wiring, moved out of Evidence to keep it within the Orbit size limit.

### Review fixes (2026-11-05)

- Redaction (finding 1): `TestRedactURL` calls `redactURL` directly with fake wrapped errors that carry raw passwords: URL form, percent-encoded password, a decoded password given as a secret, raw `@`, `/` and `#` in the password, `?password=` and another secret in a query, key=value DSN (plain and quoted) and a URL inside a longer message. The key=value case was not covered by `redactURL` at all, so a `password=` rule was added. Mutation kills (each reintroduced, then restored): `redactURL` as a no-op, the secrets loop removed, the userinfo regex removed, the URL-with-query rule removed, and the key=value rule removed all fail `TestRedactURL`.
- Overwrite refusal (finding 2): files are published with `os.Link`, which fails when the target exists, so a file that appears after the early check is still never replaced (with an exclusive-create fallback where hard links are unsupported); `momo.sum` keeps the rename. `TestPublishNewNeverReplaces` fails when `Link` is replaced by `Rename`. `TestMigrateDiffRefusesOverwrite` now fixes the clock (`migrateClock`) and pre-creates the exact target (a directory of that name, which the migration walk ignores). It asserts exit 1 naming the target and that nothing else was written, and it fails when the fixed clock is ignored, so it can no longer return early.
- Partial state (finding 3): `writeNewFiles` writes and fsyncs every temporary first, publishes the migration files, renames `momo.sum` last, then fsyncs the directory. Any failure removes all temporaries; a failure after some files were published removes those new files. `TestWriteNewFilesRollsBackWhenSumFails` (a non-empty directory named momo.sum) fails when the removal of published files, or the temporary cleanup, is dropped. Dotfiles and dot directories (`.momo-*.tmp`, `.DS_Store`, `.git`) are skipped everywhere in the walk used by `Discover`, `ComputeSum` and `VerifySum`; every other file, including a nested README, stays hashed, as the plan's "every file" requires. `TestWalkSkipsDotEntries` fails without the rule. The `momo migrate hash` command that the validate and apply messages name did not exist; it now recomputes `momo.sum` and writes it atomically (exit 0; 2 for a missing directory; 3 for I/O), tested by `TestMigrateHashRepairsSum`. The plan's Task 29 command list now includes it.
- Unknown command (finding 4): the word goes through `errf`; `TestMigrateUnknownCommandIsRedacted` (`momo migrate postgres://u:topsecret@h/db`) fails with the raw print.
- Help (finding 5): `baseline -h` and `resolve -h` exit 0, and flags are parsed once (the argument checks moved into the shared engine setup). `TestMigrateHelpAndStrayArguments`.
- Exit mappings (finding 6), now in the help text: `ErrBaselineMismatch` and `ErrBranchConflict` exit 1 (findings); `ErrNoSnapshot` exits 2 (the user must run diff); an unreadable migration directory in `validate` exits 3 (execution error, per the plan's table). Pinned by `TestMigrateValidateUnreadableDirectoryExitsThree`.
- Wire tests (finding 7): `TestMigrateApplyLockWait` covers a held advisory lock (exit 3 naming the holder after `--lock-wait 600ms`; success once released; `--force-unlock` cannot take a live PostgreSQL advisory lock, which the help now says: the flag targets the SQLite lock row). `TestMigrateStatusExitsOneOnDirty` pins status exit 1. validate, plan, apply, status, drift, baseline, resolve and hash reject a stray positional with exit 2 and redact it (`TestMigrateHelpAndStrayArguments`, `TestMigrateStrayArgumentIsRedacted`). Mutations: ignoring `--lock-wait`, a status that never reports dirty, and the positional check removed each fail their tests. The early `Lstat` check in `writeNewFiles` is an optimisation: link plus rollback gives the same outcome without it, so removing it is an equivalent mutant.

### Review fixes, round 2 (2026-11-05)

- Flag errors (MEDIUM): the flag package echoed bad values verbatim (`--rename-table <url>`, `--bogus=<url>`, a top-level `--<url>`). Every FlagSet in `cmd/momo` (migrate top level, each migrate subcommand, generate) now uses `SetOutput(io.Discard)` and a no-op `Usage`; the parse error is printed through the redacting `errf` (generate: `fail`) followed by the usage text, and `-h` still prints usage and exits 0. The remaining direct prints of user-derived text (`momo: unknown command`, `no help for`, generate's commit error and diagnostics) are redacted too. Tests: `TestMigrateFlagParseErrorsAreRedacted` (URL as `--rename-table` value, `--bogus=<url>`, top-level `--<url>`), `TestGenerateFlagParseErrorIsRedacted` (`--bogus=` and `--check=<url>`), `TestRunUnknownCommandIsRedacted`, `TestSubcommandHelpStillExitsZero`. Mutation kills (restored): the top-level and the subcommand `SetOutput` back to the raw writer, the redaction of the top-level error, generate's `SetOutput`, and the redaction in `Run` each fail their tests.
- Symlinks (LOW): `walkFiles` follows a symlink to a file and refuses a symlink to a directory with `migrations: <path> is a symlink to a directory; not supported` (before: `read linkdir: is a directory`, exit 3). Documented in the walk's doc comment and in `momo migrate help`. `TestWalkSymlinks` and `TestMigrateValidateRefusesDirectorySymlink` (validate exit 1 with the problem line; hash exit 3); the check removed fails both.
- Hash report (INFO): `momo migrate hash` lists `changed:`, `added:` and `removed:` files against the momo.sum being replaced before it writes (nothing on a first run). `TestMigrateHashReportsChanges`; removing the report call fails it.
- Compatibility note: the dotfile skip of the previous round changes the content of momo.sum compared with sums written before it (dotfiles and dot directories were hashed then). No sum has been published yet, so nothing needs migrating; a directory hashed by an earlier build shows its dotfiles as `removed:` on the next `momo migrate hash`.

## Reworded 2026-11-11 (user decision)

User decision of 2026-11-11, recorded in .procoder/ask/decisions.md, section "Carried plan stories": reword the criteria to the design that shipped, cite CI evidence, and close the story. The `Carried:` lines above stay as the history.

- Original: [S-26] The windows-latest CI job runs `go test ./...` for the generator, CLI and SQLite+sqlite-vec packages; `TestWindowsPaths` asserts generated imports and migration paths use forward slashes; fails if the job is skipped.
  - Reason: the pure-Go SQLite driver (`driver/sqlitepure`, with the shared SQL code in `internal/sqlshared`) running on the Windows job is enough for the SQLite-on-Windows half of S-26. The sqlite-vec packages need cgo and a Windows C toolchain, which the job does not have, so they are not required there.

### Sprint 9 CI evidence (2026-11-11)

Jobs of ci.yml run 42965315635 on main (headSha 47818647165f0231b1117bb6ebe2bce67dbed444, conclusion success). The job logs carry package-level `ok` lines, not `-v` output: unit (1.26) 130341061373 (`make test`), race (1.26) 130341061707 (`make test-race`), integration (1.27, 0.8.7-pg17, postgres) 130341061675 (`make test-integration-postgres`: MOMO_REQUIRE_INTEGRATION=1 and `-tags integration -race`, so a skipped database test fails), windows 130341061640, bench-module 130341061885 (`make test-bench-module`), lint 130341061844.

- windows job 130341061640, step `go test ./...`: `ok` for momo, momo/cli (95.804s), momo/gen (235.520s), every momo/gen/... package, momo/migrate, momo/migrate/sqlite, momo/migrate/postgres, momo/schema, momo/internal/repocheck and momo/driver/sqlitepure.
- windows job 130341061640, step `go test -count=1 -tags integration ./driver/sqlitepure/... ./internal/sqlshared/...`: `ok` for momo/driver/sqlitepure (1.311s) and momo/internal/sqlshared (1.198s).
- `TestWindowsPaths` is in cli/paths_test.go:16 (no build tag), so it ran inside the `momo/cli` package that is `ok` on Windows.
- Earlier run of the same job: ci.yml dispatch run 42779413962 on 0dafa15e799e4e052ca9b05bc94eed3b231d421f.
