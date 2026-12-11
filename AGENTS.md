# MageSuite_ServerStatusLogger

## Overview

- Module: `MageSuite_ServerStatusLogger`
- Namespace: `MageSuite\ServerStatusLogger`
- Package: `creativestyle/magesuite-server-status-logger`
- GitLab repo: `magesuite/server-status-logger`
- Project: reusable MageSuite module
- Depends on: no `sequence` and no composer requirements; uses `Magento_Cron` (`cron_schedule`, cron group), `Magento_Indexer` (`indexer_state`, `mview_state`), `Magento_Backend` (`system` config section)
- Admin config: Stores > Configuration > Advanced > System > Server status logger (`system/server_status_logger`), default scope only
- Config reader: `Helper/Configuration.php` (retention only; the cron schedule is read by Magento through `config_path`)

## Summary

Snapshots the server state for post-mortem analysis of slow or stuck shops: OS processes (`ps`), MySQL `SHOW FULL PROCESSLIST`, `indexer_state`, `mview_state` with pending changelog counts and running or just-finished cron jobs. A cron stores a JSON snapshot in `server_status_log` (by default every minute between 00:00 and 06:59), a daily cron purges old rows, and `bin/magento server:status` prints the current or a stored snapshot as console tables. `MageSuite_Importer` reuses the snapshot and renderer for import steps.

## Features

### 1. Periodic status logging (KRG-1551)

- Entry: `Cron/LogServerStatus.php`, job `log_server_status` in own cron group `server_status_log` (`etc/crontab.xml`, `etc/cron_groups.xml`, not a separate process)
- Config: `system/server_status_logger/cron_schedule`, default `* 0-6 * * *`; admin comment says to disable with an impossible date such as `* * 31 2 *`
- DB: `server_status_log` (`id`, `log_data` mediumtext, `created_at`), `etc/db_schema.xml`
- Logic:
  - `Model/GenerateCurrentStatus.php` calls every resolver of `Model/StatusResolversPool.php` (DI array in `etc/di.xml`); the array key becomes the key in the JSON
  - resolvers: `database_processlist` (query text cut to 3000 chars), `procesess` (`ps axww`), `mview_state` (+ `pending_count`), `indexer_state`, `cron_jobs` (`running` or finished in the last 2 minutes)
  - `log_data` is plain `json_encode()` output despite the column comment "Compressed log data"
- Gotchas:
  - snapshots contain full command lines and full SQL text; they may hold personal data or secrets passed on the command line
  - the `procesess` key and class name are misspelled; both are part of stored data and DI, renaming breaks old logs and `MageSuite_Importer`
  - `Procesess` ignores kernel threads via fnmatch pattern `\[*\]` (DI argument `ignoredProcesessPatterns`); commands longer than 4096 chars are always logged because `fnmatch()` fails on them; lines without a `CMD` column are skipped (MGS-5228)
  - a resolver added to the pool is rendered by `RenderLogData` with `$data[<key>]`; older logs lack the key, giving an undefined-key warning

### 2. Log cleanup

- Entry: `Cron/LogsCleanup.php` → `Model/CleanLogs.php`, job `clean_server_status_logs`, fixed schedule `30 0 * * *`
- Config: `system/server_status_logger/logging_retention_period`, default `7` (days)
- Logic: deletes rows with `created_at` older than `CURDATE() - N days` (DB date); value `<= 0` disables cleanup

### 3. CLI `server:status`

- Entry: `Console/Command/ServerStatus.php`, registered in `CommandList` (`etc/di.xml`), dependencies via factories
- Logic:
  - without `--log_id` / `-i`: generates and prints the current status
  - with it: loads the row, prints `Logged at` and the stored snapshot
  - rendering: `Model/RenderLogData.php` calls `render()` of resolvers implementing `Model/StatusRendererInterface.php`, tables via `View/TableRendererTrait.php`; empty sections are skipped (RK-1180)
- Gotchas: an unknown `log_id` prints an empty title and nothing else

## Used by other packages

- `MageSuite_Importer` (`creativestyle/magesuite-importer`): `sequence` on this module; `Observer/Command/LogServerStatusBeforeCommandExecution.php` stores `GenerateCurrentStatus` output per attempt in `import_step.server_status_log`; `Controller/Adminhtml/Import/ShowServerStatusLog.php` renders it with `RenderLogData` into a `BufferedOutput` (RK-1179); plugin `DisableMviewState` (around `MviewState::getCurrentStatus`) returns `[]` when the importer indexer is disabled
- `creativestyle/magesuite-magerun`: lists `server_status_log` in its strip-table group

## Dead code

- `CronJobs`: injected `\Magento\Framework\Mview\View\Collection` and property `$views` are unused
- `Api/Data/StatusLogInterface.php` is implemented by `Model/StatusLog.php` but not used as a type anywhere (no preference)

## Tests

- None
