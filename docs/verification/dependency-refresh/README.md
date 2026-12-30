# Dependency refresh verification

Evidence for revision `16f2d8be3631d3d514ed9e653b5e664cab914a0c`, compared with
the task base `06e309c09afadf03f2fae931b19dbd5206a332af`. The commit that adds
this directory changes no code, dependency or built asset. Each command log starts
with the revision and the exact command, and ends with the exit code.
`main-results.txt`, `minimum-lane.txt` and `update-regressions.txt` are excerpts,
and `version-changes.txt` is generated from the lockfiles. Home directory paths are
shortened to `~`.

Environment: Linux x86_64, PHP 8.5.13, Composer 2.11.4, Bun 1.3.11, Node
24.24.0, Redis 8.0.5. Every run used a separate clone and local throwaway Redis
instances.

## Installs and versions

| Check | Result | Log |
| --- | --- | --- |
| `composer install --no-cache` in a clone without `vendor` | exit 0 | [log](logs/composer-install.txt) |
| `bun install --frozen-lockfile --no-cache` in a clone without `node_modules` | exit 0, 418 packages | [log](logs/bun-install.txt) |
| Manifest and lockfile checksums after both installs | unchanged, `git diff` empty | [log](logs/lock-integrity.txt) |
| `composer validate --strict` and locked platform requirements | valid, no unmet requirement | [log](logs/lock-integrity.txt) |
| `composer audit --locked` and `bun audit` | clean | [log](logs/audits.txt) |

No `--ignore-platform-reqs`, `--no-security-blocking`, `--force` or similar flag
was used. The base has 110 Composer advisories and 32 Bun vulnerabilities
([log](logs/main-audits.txt)). `composer.json` is unchanged.

[Every version change in both lockfiles](logs/version-changes.txt)

### Held versions

- **Playwright `~1.65.2`.** From 1.66.0, `playwright run-server` exits with code 0
  right after it starts when launched the way `pest-plugin-browser` 4.3.1 launches
  it, most likely because Symfony Process closes its standard input. All 54 Browser
  tests then fail. 1.65.2 keeps running ([probe](logs/playwright-hold.txt)). The
  tilde range stops `bun update` from moving to 1.66.
- **Pest 4 and its plugins, PHPUnit 12.** Pest 5 needs PHP 8.4 and this package
  supports PHP 8.3. `composer.json` already limits them.
- **Recharts 3.8.0.** Existing exact pin, kept.
- **jsdom 29 and jest-dom 6.** Newer releases are new majors.
- **Exact overrides.** Kept, except the Vite+, Vitest and
  `postcss-selector-parser` entries. Those moved within their majors because
  `bun audit`, which CI enforces, fails on the previous versions. The Vite+ core
  package follows the version that Vite+ 1.12.0 pins.

## Suites and build

| Command | Base | Updated | Log |
| --- | --- | --- | --- |
| `composer test` | 741 passed, 1 skipped | 741 passed, 1 skipped | [log](logs/package.txt) |
| The skipped test, with Redis available | passed | passed | [log](logs/skipped-test-with-redis.txt) |
| `composer test:compatibility`, Predis | 9 passed | 9 passed | [log](logs/compatibility-predis.txt) |
| `composer test:compatibility`, PhpRedis | 9 passed | 9 passed | [log](logs/compatibility-phpredis.txt) |
| Browser suite, all 13 files in three isolated copies | 54 passed | 54 passed | [log](logs/browser-suite.txt) |
| `bun run test` | 297 passed | 297 passed | [log](logs/frontend.txt) |
| `bun run build` | reproduces committed assets | reproduces committed assets | [log](logs/build.txt), [base](logs/main-build.txt) |
| `composer analyse` | no errors | no errors | [log](logs/analyse.txt) |
| Pint, frontend format, lint and types | passed | passed | [log](logs/static.txt) |

[Base result lines](logs/main-results.txt). On the base, the two Compatibility
files ran as separate commands. The Package assertion count falls from 5989 to
5787 because three tests assert once per built file and the new build has fewer
chunks.

### Regressions from the update, fixed in `16f2d8b`

[Failing output before the fixes](logs/update-regressions.txt)

| Failure | Cause | Fix |
| --- | --- | --- |
| 2 Package tests | Laravel now caches `Vite::manifestHash()` per process and uses another hash | `AssetManifest` hashes the published manifest itself |
| 2 frontend tests | Lucide names the class `lucide-layers-3` | Updated the assertions; the icon paths are package-owned and unchanged |
| 41 PHPStan errors | Stricter types in PHPStan, Laravel and Mockery | Type annotations, two scoped ignores, one redundant loop condition removed |
| 54 Browser tests | Playwright 1.66 | Held at 1.65 |

### Blockers and unverified checks

No known blocker remains. Not run here: PHP 8.3 and 8.4, Redis 6.2 and 7
servers, and Valkey 8. The hosted CI matrix covers them. Predis 2 is not tested:
its CI lane was retired because Composer blocks every 2.x release over security
advisories. The oldest supported pair,
Laravel 12.38.0 with Horizon 5.46.0, ran on PHP 8.5 with no failures; its tests
are reported as deprecated because that Testbench release uses a PDO constant
that PHP 8.5 deprecates ([log](logs/minimum-lane.txt)).

The build needs `variables_order=GPCS`, as in PHP's stock `php.ini` files. With
no `php.ini`, both revisions fail to build.

## Browser

Chromium 159 against the package's Workbench fixture, with the built assets
published by `workbench:build` ([log](logs/fixture.txt)). The configured Horizon
path is `horizon`. A real Horizon worker processed eight synthetic jobs: four
`SucceedingJob` and four `FailingJob`.

[Full record of routes, interactions and checks](logs/browser-walk.txt)

| Check | Desktop 1440x900 | Mobile 390x844 |
| --- | --- | --- |
| `/horizon`, `/horizon/jobs/completed`, `/horizon/jobs/pending`, `/horizon/failed`, `/horizon/queues`, `/horizon/metrics/jobs`, `/horizon/batches`, `/horizon/instances`, `/horizon/monitoring` | all 200 | all 200 |
| Click a completed job, then a failed job | correct job ID and class shown | correct job ID and class shown |
| Navigation | sidebar link to Jobs | open menu, tap Jobs |
| Horizontal page overflow | 0px on every page | 0px on every page |
| Console errors or warnings | 0 | 0 |
| Failed or missing requests | 0 | 0 |

| Screen | Desktop | Mobile |
| --- | --- | --- |
| Dashboard | [image](screenshots/updated-desktop-dashboard.jpg) | [image](screenshots/updated-mobile-dashboard.jpg) |
| Completed jobs | [image](screenshots/updated-desktop-jobs-completed.jpg) | [image](screenshots/updated-mobile-jobs-completed.jpg) |
| Pending jobs, empty state | [image](screenshots/updated-desktop-jobs-pending.jpg) | [image](screenshots/updated-mobile-jobs-pending.jpg) |
| Completed job | [image](screenshots/updated-desktop-completed-job-detail.jpg) | [image](screenshots/updated-mobile-completed-job-detail.jpg) |
| Failed job | [image](screenshots/updated-desktop-failed-job-detail.jpg) | [image](screenshots/updated-mobile-failed-job-detail.jpg) |
| Menu | | [image](screenshots/updated-mobile-menu.jpg) |
| Denied job read | [image](screenshots/denied-desktop-job-read.jpg) | [image](screenshots/denied-mobile-job-read.jpg) |
| Base on the left of each pair | [image](screenshots/comparison-desktop.jpg) | [image](screenshots/comparison-mobile.jpg) |

Across 23 screens, base and updated screenshots of the same data differ by at
most 0.006% of pixels. Two different pages differ by 3.75%
([log](logs/visual-comparison.txt)).

### Denied access

The fixture's own `Horizon::auth` callback denies any environment other than
`local`, so a second copy ran as `staging` on the same Redis data. At both
widths, the job list, a completed job, a failed job and their Horizon API routes
returned 403 with no job data. The same requests to the authorized fixture
returned 200 with the job.
