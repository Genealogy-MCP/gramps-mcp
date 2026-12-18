# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.15.29] - 2026-12-18

### Changed

- CI comments name the renamed `genealogy-mcp/ci` project, and the release smoke-test gap points at #150

## [3.15.28] - 2026-12-18

### Security

- Upgraded `filelock` from 4.2.6 to 4.6.2 and `soupsieve` from 2.10 to 4.1.5 in `uv.lock`; both old versions had published advisories with a fixed release. soupsieve 4 needs Python 3.11.5, so `requires-python` is now `>=3.11.5`. Python 3.11.0 to 3.11.4 is no longer supported (#148)

## [3.15.27] - 2026-11-06

### Fixed

- `upsert_note` no longer refuses short notes that hold a real `...`, such as `Research is ongoing...`. It now refuses an update that repeats a note's 50-character person or family view word for word, and an update to a note over 500 characters when the new text has a `...`, is shorter than the stored note and has lost its ending or keeps it only before its last `...`. The check cannot tell every real `...` from a cut. It can still refuse a real edit, and it misses an edited shortened read of a note of 500 characters or fewer and a read that grew past the stored length (#142)

### Added

- `upsert_note` takes `allow_shortening` (default false). Pass true to skip the shortened-read check after reading the full text with `get` (#142)

## [3.15.26] - 2026-11-06

### Fixed

- `search` and `list_tags` now always send `page`. Gramps Web applies `pagesize` only when `page` is present, so these calls downloaded every matching row and `max_results` only limited what the tool showed. `search` reads the total for "Found N (showing M)" from the `X-Total-Count` header. A `search` on a custom type name such as `type.string = "LVG"` still fetches every Custom-typed row, because the name is matched on the client and a server page would hide later matches. `list_tags` now returns one page, 100 tags by default and at most 100, reports the total, and names the next page when more tags exist. Explicit nulls for `page` or `pagesize` are rejected. `resolve_gramps_id` needed no change: a `gramps_id` filter returns one row before paging runs (#141)

## [3.15.25] - 2026-11-06

### Fixed

- `get` on a note now returns the whole text. It used to cut anything past 500 characters and end the body with `...`, so a caller that read a note, edited it and wrote it back through `upsert_note` deleted the rest. `search`, `search_text` and save confirmations still cut long notes to 500 characters, and now report it with `truncated: true` and `full_length` below the text. `upsert_note` refuses an update whose text has a `...` at a point where the stored note continues with text the update drops, edits elsewhere in the note included, and the stored note stays as it was. A note that really ends in `...` still saves. An update whose text contains `...` makes one extra GET (#139)

## [3.15.24] - 2026-11-06

### Fixed

- `get_recent_changes` now always sends `page` (default 1) and `pagesize` (default 20, maximum 100). Gramps Web applies a limit only when both are present, so a call with `pagesize` alone, or with neither, fetched the tree's entire transaction history and sent up to three lookups per transaction. A call now returns at most `pagesize` transactions and sends at most `3 * pagesize` lookups, even if a server returns more than asked. A full page ends with a pointer to the next page. `pagesize` values outside 1 to 100 and explicit nulls for `page` or `pagesize` are now rejected (#140)

## [3.15.23] - 2026-11-03

### Fixed

- A person created with a Primary-role Birth or Death event in `event_ref_list` now gets `birth_ref_index` and `death_ref_index` pointing at it, so `search` and `get` show its "Born:" and "Died:" lines. Gramps Web sets both indexes when it updates a person but not when it adds one, so a person create with events now PUTs the same fields back onto the new handle in `replace` mode. That adds one GET and one PUT to such a create. If the re-save fails, the error names the stored handle so a retry updates that person instead of creating a duplicate (#134)

## [3.15.22] - 2026-11-03

### Changed

- A media update that replaces the stored file now spots the "same file already stored" 409 by the error's `status_code` instead of by finding "409" in the message text. Rewording the client's error message no longer turns that skip into a failed update, and a different error whose message happens to contain "409" now raises instead of being skipped (#133)

## [3.15.21] - 2026-11-03

### Fixed

- A media create whose upload answers 5xx, or times out after it was sent, now checks whether the record was stored. The server picks an uploaded record's handle, so the create lists the media records holding the file's MD5 checksum before the upload and compares after a failure. One new record means the upload landed, and the create saves its fields and reports success. No new record after a 5xx means nothing was written and a retry is safe. Otherwise the error gives the GQL checksum search to run before retrying. A failed metadata PUT after a good upload names the stored handle, so a retry updates that record instead of uploading the file again. Media upload, download and replace errors now raise `GrampsAPIError` with the status and `request_sent` instead of raw `httpx` errors. Each media create makes one extra checksum lookup (#131, #137)

## [3.15.20] - 2026-11-03

### Fixed

- A create whose POST times out after it was sent now checks for the record under the handle it sent, as a 5xx already did (#106). A landed write reports success instead of a timeout, so a retry no longer makes a duplicate. When no record is found yet, the error names the handle and says the server may still be saving it, because a slow server can commit after the client gives up. A connect error, connect timeout or pool timeout never reached the server and raises as before with no lookup. `GrampsAPIError` now carries `request_sent`, which a status code implies. Media creates upload under a handle the server picks, so they get no lookup yet (#137) (#130)

## [3.15.19] - 2026-11-03

### Fixed

- `docker-compose.yml` now publishes the port set in `GRAMPS_MCP_PORT`. The mapping was fixed at `127.0.0.1:8000:8000`, so a server moved to another port stayed healthy but the host could not reach it. Compose reads `GRAMPS_MCP_PORT` from the same `.env` it passes to the server and uses it for both sides of the mapping, still on loopback, with 8000 as the default. The README and `.env.example` now document the variable (#129)

## [3.15.18] - 2026-11-03

### Fixed

- The test seed now fails at the import step when the Gramps Web import task read fewer objects from the file than the fixture holds, instead of passing the import and failing later at verification. gramps-webapi 3.24+ returns the counts its dry run read in the task result, and the seed checks them against the same floors verification uses. A task with no counts fails closed. Rows that land in the wrong tree still only fail at verification. The plugin warm-up before the import is gone. A cold import loads the full fixture on 26.6.1 and 26.10.2, and an importer the worker failed to register would now show up as zero counts at the import step. The celery healthcheck now pings through the broker alone. Importing the app for the ping raced the entrypoint's tree creation and left a second, empty "Test Tree" (#94)

## [3.15.17] - 2026-11-03

### Changed

- Renovate now refreshes `uv.lock` every weekend with `lockFileMaintenance`, so transitive pins move forward instead of collecting advisories. It also raises vulnerability fix MRs from the OSV database (`osvVulnerabilityAlerts`), labelled `security` and outside the weekend schedule. `vulnerabilityAlerts` alone reads only GitHub Dependabot alerts, which this GitLab project has none of, and OSV covers direct dependencies only, so the weekly lock refresh is what reaches transitive ones (#114)

## [3.15.16] - 2026-11-03

### Changed

- Formatting a place hierarchy now costs one Gramps Web request at any depth. `format_place` read each enclosing place with its own GET, so a person born in a place six levels deep cost seven place requests in `search` output. It now reads the whole chain from the `profile=self` summary of the place itself. The old walk also had no bound and looped forever on a placeref cycle. A cycle now renders each place once, stops at the first repeat, and logs a warning that names the place (#122)

## [3.15.15] - 2026-11-03

### Fixed

- A failed media file download or file replacement now reports the HTTP status of the Gramps Web response on the raised `GrampsAPIError`. Both paths left `status_code` as `None` although a response existed, unlike every other API call (#112)

## [3.15.14] - 2026-11-03

### Fixed

- An `upsert_*` create (every entity but media) that Gramps Web answers with HTTP 5xx no longer hides a record that was written. Gramps Web commits the record before it updates the search index, and answers 500 when that step fails, so a caller who retried made a duplicate. The create now sends a handle it chose, and on a 5xx it fetches that handle. A stored record is reported as created with its gramps_id. Otherwise the error says nothing was written and a retry is safe, or names the handle to check when the lookup fails too (#106)

## [3.15.13] - 2026-11-03

### Fixed

- `upsert_person` now rejects a `primary_name` or `alternate_names` entry carrying a key outside the Gramps Name schema, before any API call. A bare `"surname"` next to `first_name` used to reach Gramps Web, which stored it and left `surname_list` empty, and every later update of that person failed with HTTP 400 `unknown Name keys: 'surname'`. The error now names the key and shows the `surname_list: [{"surname": ...}]` shape to use instead (#113)

## [3.15.12] - 2026-11-03

### Fixed

- `upsert_*` updates no longer fail with HTTP 400 `unknown Person keys: 'list_mode'` on a record that an older server version stored with a `list_mode` key. The PUT merge copied every stored key into the body, the leaked key included. It now drops `list_mode` from the stored record before merging (#116)

## [3.15.11] - 2026-11-03

### Fixed

- Two concurrent `make test` runs now both seed and pass. The grampsweb image defaults to 8 gunicorn workers, about 1.5 GB per test stack, so two stacks filled a 6 GB Docker VM and the kernel OOM-killed the celery worker mid-seed. Its import and index tasks then never finished and the seed died on a poll timeout. The test stack now runs 2 gunicorn workers, about 470 MB per stack. The seed's index rebuilds also honor `--timeout` instead of a hardcoded 60s (#124)

## [3.15.10] - 2026-11-03

### Fixed

- Two worktrees can run `make test` at the same time. The test stack published grampsweb on the fixed host port 5055, so a second stack failed to bind, `make test` ignored the failure, and the suite ran against the other worktree's instance while that worktree reset and reseeded it. grampsweb now gets an ephemeral host port per compose project. The seed script, `make schema-fetch` and the test suite read it back with `docker compose port grampsweb 5000`, so they only ever reach their own checkout's stack. `make test` now fails when its stack does not start or seed, and still skips integration tests when Docker is absent. The seed's `user add` calls now wait 120s instead of 30s, which parallel stacks exceeded (#124)

## [3.15.9] - 2026-11-03

### Fixed

- A container started with a non-default `GRAMPS_MCP_PORT` now turns healthy. The Dockerfile `HEALTHCHECK` probed a hardcoded port 8000, so the server ran on the configured port while every probe got `Connection refused` and the container stayed `unhealthy`. The probe now reads `GRAMPS_MCP_PORT` with the server's `8000` default, and `make docker-smoke` (the MR CI job) runs the server on port 8123 (#125)

## [3.15.8] - 2026-11-03

### Fixed

- A browser client behind a reverse proxy, such as MCP Inspector, can reach `/mcp`. The DNS-rebinding guard answered HTTP 403 to every non-localhost `Origin` header, and `GRAMPS_MCP_ALLOWED_HOSTS` did not change that. The new `GRAMPS_MCP_ALLOWED_ORIGINS` adds comma-separated origins such as `https://mcp.example.com` to the localhost defaults. It is separate from the host list on purpose, because a compose peer allowed by `Host` should not become a trusted browser origin (#128)

## [3.15.7] - 2026-11-03

### Fixed

- A reverse proxy or another compose service can reach `/mcp` again. FastMCP fixes its DNS-rebinding guard at construction from the default `127.0.0.1` host, so every `/mcp` request whose `Host` header was not localhost got HTTP 421, even with `GRAMPS_MCP_HOST=0.0.0.0`. The new `GRAMPS_MCP_ALLOWED_HOSTS` adds comma-separated hosts to the localhost defaults, which stay the only ones accepted when it is unset (#127)

## [3.15.6] - 2026-11-03

### Fixed

- `docker compose up` serves on the host port again. The server defaults to `127.0.0.1` (MCP-20), and nothing in the image set `GRAMPS_MCP_HOST`, so it listened only on the container's loopback and the published port 8000 reset every connection. The Dockerfile now sets `GRAMPS_MCP_HOST=0.0.0.0`, `docker-compose.yml` publishes the port on `127.0.0.1` only, since the server has no authentication, `.env.example` and the README document both, and `make docker-smoke` (the MR CI job) reaches `/health` from a second container (#118)

## [3.15.5] - 2026-11-02

### Fixed

- Over streamable HTTP, a tool call no longer sends an extra `GET metadata/` to Gramps Web or repeats the API version warning. FastMCP enters its lifespan once per request in stateless HTTP mode, so the startup version check ran on every call. `run_http_server()` now runs it once before serving, as `run_stdio_server()` already did, and the lifespan hook is gone (#121)
- The HTTP server now exits at boot when `GRAMPS_API_URL`, `GRAMPS_USERNAME` or `GRAMPS_PASSWORD` is missing, as the stdio server already did. Before, it served `/health` and failed every tool call. `make docker-smoke` passes placeholder credentials so the healthcheck still runs against a live server (#121)

## [3.15.4] - 2026-11-02

### Fixed

- The Docker `HEALTHCHECK` no longer goes past its 3s timeout on a loaded host. The probe called `localhost`, which can resolve to `::1` first while the server binds IPv4 only, so every probe paid a refused IPv6 connect before falling back. It now calls `127.0.0.1` with a 2s `urlopen` timeout, so a hung server fails the probe cleanly. `make docker-smoke` and the MR CI job now run the image's own healthcheck command against a live server (#123)

## [3.15.3] - 2026-11-02

### Fixed

- `docker compose ps` reports the service `healthy`. Both compose files ran `curl` as their healthcheck, but the slim Python image ships no `curl`, so the container stayed unhealthy forever. The compose overrides are gone, and the Dockerfile `HEALTHCHECK` (a Python `urllib` probe of `/health`) now applies (#119)

## [3.15.2] - 2026-11-02

### Fixed

- Tool calls share one API client for the whole session (MCP-21). Before, every call built its own client and closed the shared HTTP connection pool on exit, so the next call opened a new connection. `get_client()` in `client.py` now hands out the shared client and the stdio or HTTP runner closes it once at process exit, not the FastMCP lifespan that stateless HTTP enters per request (#105)

## [3.15.1] - 2026-11-02

### Fixed

- The Docker image starts again. The builder ran Python 3.11 and the runtime Python 3.14, so the copied venv's packages were invisible and the server failed with `ModuleNotFoundError: No module named 'mcp'` (every published image since the March 2026 base-image bump that moved only the runtime to 3.14). Both stages now use one `PYTHON_IMAGE` (Python 3.13, the newest version the test matrix covers), and `make docker-smoke` plus an MR CI job import the server inside the built image (#115)

## [3.15.0] - 2026-11-02

### Changed

- `make_api_call` takes an already parsed params model or `None`; the dict path that looked up a model per endpoint is gone. Every caller now passes a model, so the query and body sent to the API are unchanged (#104)
- Per-entity handlers are reached through `SEARCH_HANDLERS` (`tools/search_basic.py`), `GET_HANDLERS` (`tools/search_details.py`) and `UPSERT_HANDLERS` (`tools/upsert_table.py`). Operation names, the count of 22 and parameters are unchanged (#104)

### Removed

- `models/api_mapping.py`, the endpoint-to-params map, and the parameter modules for endpoints no operation calls: facts, holidays, living, DNA-match parser, relations, timelines and types (#104)
- Unused params classes (event span, family timeline, media file, single note/place/source/repository, DNA matches, report info, transaction by id) and the `ApiCalls` members for endpoints no operation calls. The typed-enum map and custom-type lookups behind the GQL rewrite stay (#104)
- The S2-S4 compatibility aliases: the `search_*_tool`, `get_*_tool` (except person and family) and `upsert_*_tool` names, and the re-exports from `gramps_mcp.tools` and `gramps_mcp.models` (#104)

## [3.14.2] - 2026-11-02

### Changed

- `upsert_person`, `upsert_family`, `upsert_citation`, `upsert_repository`, `upsert_tag` and `upsert_media` now run on the generic table-driven upsert, so all ten upserts share one handler. Operation names, the count of 22 and parameters are unchanged. Person keeps its `person_ref_list` existence and self-reference checks and citation its `source_handle` checks, both before any write. Family keeps `child_handles` to `child_ref_list` with Birth defaults on create only. Tag still updates by PUT with no list merge (#103)
- The citation nudge now follows one rule: person, event, place and media creates without a `citation_list` get it. Person creates did not before (#103)
- The repository save response is built with the entity hint, like every other entity (#103)
- A tool error raised during a save is passed through without a second error-level log line; its text is unchanged (#103)
- The generic upsert runs its media upload hook before the write instead of after it, so media keeps its upload-then-PUT order: a create uploads the file and PUTs the metadata onto the new record, and an update with `file_location` replaces the file (logging and skipping a 409) before the PUT. Media behavior and error text match 3.14.1 (#103)
- Write bindings and the upsert operation overlays moved from `overlays.py` to `write_overlays.py`; the person and citation checks, the media upload and the tag reply live in `write_hooks.py` (#103)

### Removed

- `tools/data_management.py`, the hand-rolled upsert module. The `upsert_*_tool` names stay importable from `gramps_mcp.tools` (#103)

## [3.14.1] - 2026-11-02

### Fixed

- Wrong credentials now surface as their real cause instead of `Unexpected error: Authentication failed: HTTP 429` on every call. A failed login raises `GrampsAuthError` carrying the HTTP status and the server's `error.type`, the request helper passes it through unwrapped, and tool errors map `invalid_credentials`, `account_unconfirmed`, `account_disabled` and a login 429 to messages naming the fix (#117)
- A failed login is cached for 2 s, so calls inside that window re-raise it without posting to the token endpoint and tripping its 1/second limit; a 429 from the token endpoint is retried with jittered backoff, at most 3 attempts spaced 1 s or more apart (#117)
- At startup a login failure is logged at error level with its real cause, not as a warning that the metadata endpoint is unreachable (#117)
- A token response without an `access_token`, such as an HTML page from a gateway, raises `GrampsAuthError` and enters the same cooldown, and report or backup task polling passes a login failure through instead of wrapping it as a polling error (#117)

## [3.14.0] - 2026-11-02

### Added

- Generic table-driven upsert (`tools/upsert_table.py`). `upsert_event`, `upsert_place`, `upsert_source` and `upsert_note` now run one handler in a fixed order: parse through the entity's hand model, reference checks, POST on the row's collection path or PUT on its item path (the PUT keeps the merge and `list_mode` behaviour), then media upload. No write happens before every reference check passes. The four entities bind no reference checks and no upload; the slots exist for later entities. Operation names, the count of 22 and response text are unchanged; the only parameter changes are the removals listed below (#102)
- `GrampsWebAPIClient.call_resource(method, path, params)` sends a request from a resource-table path template, sharing the body, `list_mode` and PUT merge path with `make_api_call`; the `ApiCalls` enum stays (#102)
- Write-model drift unit test over all ten write models: a hand-model field the table does not list fails unless allowlisted per (model, field) in `overlays.PAYLOAD_ONLY_FIELDS`, and each allowlisted field must be consumed before the request is sent; a read-only field in a hand model fails; table fields a model lacks only warn (#102)

### Changed

- `overlays.py` is the one handwritten per-entity policy module: read routes and endpoint lookups (from `tools/table_routes.py`), the operation overlays for `search`, `list_tags`, `get` and `delete` (from `operation_overlays.py`), and the new write bindings (#102)
- Media updates no longer send `file_location` in the PUT body; it only names the local upload source (#102)

### Removed

- `_handle_crud_operation`, `operation_overlays.py` and `tools/table_routes.py` (folded into the generic upsert and `overlays.py`) (#102)
- `change` from every write model and `media_list` from `upsert_media`: `change` is a server-set timestamp and the media component has no `media_list`, so neither is a field a caller can write (#102)
- `attribute_list`, `media_list` and `note_list` from `upsert_note`, `attribute_list` from `upsert_place`, and `attribute_list` and `media_list` from `upsert_repository`. gramps-webapi 3.24 rejects each with HTTP 400 (`unknown Note keys`), so since the 3.12.0 pin bump these parameters failed every call. The write models now mix in only the list fields their resource-table row declares, and the drift test fails when a model declares a list field its row lacks (#102)

## [3.13.0] - 2026-11-02

### Added

- `create_backup` operation: stores a server-side backup of the tree through `POST /api/backups/` (gramps-webapi 3.24+), waits up to 300 s when the server queues it as a task, and returns the backup id and creation time with a warning that the server prunes backups beyond its `backup_keep` setting (#110)
- `list_backups` operation: lists the tree's stored backups newest first with id, size, restorable flag and creation time; `limit` (1-200, default 20) caps the rows and the header reports truncation (#110)
- Backup error mapping on `status_code`: 403 names the missing ManageBackups permission, 404 flags a server older than 3.24, 409 reports a backup already running, 429 quotes the server's backup rate limit, 501 flags a missing backup directory (#110)

## [3.12.0] - 2026-11-01

### Changed

- Schema pin moved from gramps-webapi 3.16.0 to 3.24.0. `schema/openapi.json` and its sidecar are refreshed from grampsweb 26.10.2 (pinned by sha256 digest for web and worker in `docker-compose.test.yml`), `SCHEMA_VERSION` is `3.24.0`, and `resource_table.py` is regenerated by codegen (#109)
- `GrampsAPIError` carries a `status_code` attribute, set from the HTTP response when the request helper raises for an HTTP status; it is `None` for connection, timeout and parse failures (#109)
- Test compose shares a `gramps_backups` volume between web and worker and sets `GRAMPSWEB_BACKUP_DIR`, `GRAMPSWEB_RATE_LIMIT_BACKUP` and `GRAMPSWEB_BACKUP_KEEP`; the seed script also provisions an Editor-role user whose credentials live in `tests/_test_env.py` (#109)

### Removed

- The `oql` list parameter, which gramps-webapi 3.23 dropped, is gone from the resource table (#109)
- `urls` on `upsert_family`, and the URL lines in family output. Gramps families never stored URLs: gramps-webapi 3.16 dropped the key silently and 3.24 rejects it with HTTP 400, so the parameter now fails validation up front (#109)

## [3.11.2] - 2026-11-01

### Changed

- Renamed `CONTEXT.md` to `GLOSSARY.md`; upstream agent skills now read `GLOSSARY.md` for domain vocabulary. `docs/agents/domain.md` and `CLAUDE.md` point at the new name

## [3.11.1] - 2026-11-01

### Added

- Agent-skill configuration under `docs/agents/`: issue tracker (GitLab via `glab`), triage label vocabulary and domain-doc layout, linked from a new `## Agent skills` section in `CLAUDE.md`. The spec and ticket skills read these files to publish to this tracker
- Spec `docs/specs/2026-10-28-backup-operations.md`: pin bump to gramps-webapi 3.24.0 and the `create_backup` / `list_backups` operations (#108)

## [3.11.0] - 2026-11-01

### Security

- Dependency updates clearing known advisories (`mcp`, `certifi`, `msgpack`, `virtualenv`, `filelock`). The `mcp` floor is now 1.30.0 (#111)

### Removed

- Python 3.10 support: `requires-python` is now `>=3.11`, the `test-py3.10` CI job is gone, because the patched `filelock` releases need Python 3.11 and 3.10 is end of life (#111)
- `black` dev dependency, unused since `ruff format` handles formatting (#111)

## [3.10.3] - 2026-10-10

### Changed

- `get`, `search`, `list_tags` and `delete` are now built from the generated resource table. `registry_build.build_registry` turns per-operation overlays (`operation_overlays.py`) into registry entries, checking every overlay entity and verb against the table, and `merge_registry` joins them with the handwritten operations, failing on a name defined twice or a listing order that drifts. The per-entity search and detail handlers are generated from `tools/table_routes.py` read overlays (params class, label, formatter), which take their list endpoint from the table and fail at import when a params field is not a list filter the table knows. `DELETE_API_CALLS` and the gramps_id resolver map are derived from the table as well. Operation names, the count of 20, parameter schemas and response text are unchanged; the upserts stay handwritten (#101)

## [3.10.2] - 2026-10-10

### Added

- Pinned OpenAPI snapshot of the Gramps Web API under `schema/`: `openapi.json` as grampsweb 26.6.1 (gramps-webapi 3.16.0) serves it at `/api/openapi.json`, plus `openapi.meta.json` recording the source URL, Docker image digest, versions, SHA-256, licence and attribution. `make schema-fetch` refreshes both from the Docker test instance and refuses a server whose gramps-webapi version differs from the pin in `schema_pin.py` unless `--allow-version-mismatch` is passed. The snapshot is AGPL-3.0 content from gramps-web-api; `schema/README.md` says so (#100)
- Codegen (`python -m src.gramps_mcp.codegen`) emitting `resource_table.py`, the generated per-entity table of collection and item paths, verbs, list filter parameters and writable field names and types for the ten Gramps record types. Handwritten policy the spec cannot express (entity to component map, server-computed read-only fields, the upstream `PersonSchema` field list) lives in `resource_policy.py`; codegen fails when the served Person component disagrees with it. `codegen --check` runs as a unit test, so a stale or hand-edited table fails CI without Docker, and a second unit test pins `SCHEMA_VERSION` to the sidecar version (#100)
- Startup logs one warning on stderr when the live Gramps Web API version differs from the snapshot pin; the pre-3.x guard stays fatal. The 20 operations and their behaviour are unchanged: nothing reads the table yet (#100)

### Removed

- `grampsweb-docs/` (the vendored `api.md` and `apispec.yaml` from the docs site) and its `YAMLLINT_EXCLUDE` entry; the snapshot under `schema/` replaces it (#100)

### Changed

- `GLOSSARY.md` gains the registry-as-data glossary: resource table, schema snapshot, overlay, drift (#100)

## [3.10.1] - 2026-10-09

### Fixed

- `upsert_tag` refused every call that carried a `handle` with "Tag updates are not supported in Gramps Web API 3.x", although `PUT /api/tags/{handle}` answers 200 on the pinned grampsweb 26.6.1 and the change persists. The guard is gone: a handle now routes through `PUT tags/{handle}` like every other upsert, the stored tag is merged with the submitted fields so an omitted `color` or `priority` keeps its value, and the response says "updated" instead of "created". `name` is now only required when creating, so a colour-only update (`handle` + `color`) is accepted, and `change` is typed as the Unix-seconds integer Gramps stores instead of a string. Tags have no list fields, so `list_mode` does not apply. Operation description, parameter docs, and the `CLAUDE.md` coverage table no longer call tags create-only (#97)

## [3.10.0] - 2026-10-09

### Changed

- Read and delete operations now reject a parameter they do not recognise, closing the gap #71 left open on the write side. `search`, `search_text`, `get`, `list_tags`, `download_media`, and `delete` all parse a command the caller wrote, not a response from the server, so an undeclared key is a caller mistake and must not be dropped in silence: `search` called with `page_size` used to return a plausible default page with nothing saying the limit was ignored. The rejection names the offending key, lists the accepted parameters, and suggests the real field when one is close enough to be a typo. The analysis operations (`get_tree_stats`, `get_ancestors`, `get_descendants`, `get_recent_changes`) are covered too, and a registry-wide unit test fails on any registered parameter model that still accepts unknown keys. Every parameter model, read or write, now goes through the same parse boundary in `tools/_errors.py` (#95)
- `keys`, `skipkeys`, and `strip` are now declared on the read parameter models. They are documented Gramps Web query parameters that internal callers already relied on, and a forbidding model has to name every key it forwards (#95)

### Fixed

- `search_text` ignored `max_results`. Its registered schema declares the field, but the handler rebuilt the API request from a model that does not, so the limit never reached Gramps Web and the full first page came back regardless. The limit is now passed through as the page size (#95)
- `test_complete_marriage_record_workflow` and `test_place_hierarchy_creation` searched people, families, events, places, citations, repositories, and sources with a `query` key that no search model declares, so the "find existing record" steps never filtered and passed on whatever the first page held. They now use a GQL filter on the record (#95)
- `test_displayed_count_reflects_pagesize_truncation` passed `pagesize` to `search_text`, a key the operation does not accept. It now passes `max_results` (#95)

## [3.9.1] - 2026-10-09

### Changed

- `delete` on a tag now calls `DELETE /api/tags/<handle>` like every other entity type. The bulk route through `POST /api/objects/delete-by-handle/` existed only because of a stale belief that API 3.x had no tag DELETE endpoint; against the pinned grampsweb 26.6.1 image (webapi 3.16.0) the direct call answers 200 and the handle is 404 right after. `GrampsWebAPIClient.bulk_delete` had no other caller and is removed. The #81 regression test keeps guarding that a tag delete never touches the rest of the tree, and now also asserts the handle is gone (#90)

## [3.9.0] - 2026-10-08

### Changed

- Every upsert operation now rejects a parameter it does not recognise instead of ignoring it. Until now a misspelled key was dropped in silence: `upsert_event` called with `attributes` rather than `attribute_list` answered "Successfully updated" and wrote nothing, which is indistinguishable from success to the caller and to a reviewer reading the transcript. The rejection names the offending key, suggests the real field when one is close enough to be a typo, and states that nothing was saved, so the caller can correct the call in one step. Read operations are unaffected; this applies to the write models only, where an undeclared key is always a caller mistake (#71)

### Fixed

- Creating media no longer echoes the server's computed fields back in the update that follows the file upload. The upload response carries `checksum`, `thumb`, and `_class`, which are the server's to set and were previously sent straight back. An integration test asserts the created object keeps its checksum and file path (#71)
- `test_all_entity_attributes_comprehensive` and `test_complete_marriage_record_workflow` were passing parameter names that no model declares, including `publication_info`, `event_role`, and `note_handle`. Silent dropping let both tests assert success over data that was never stored. They now use the declared field names (#71)

## [3.8.1] - 2026-10-08

### Security

- Moved four locked dependencies past the releases that `pip-audit` now flags, so the audit job passes again. Runtime: pyjwt 2.13.0 to 2.15.1 and soupsieve 2.8.4 to 2.10. Dev only: urllib3 2.7.0 to 2.8.0 and virtualenv 21.6.1 to 21.14.5. None of the advisories is reachable from this server. Its only pyjwt call reads `exp` from the token the configured Gramps server just issued, with signature verification off, and the advisories cover verification, JWKS fetching and key import. The version ranges in `pyproject.toml` are unchanged (#96)

## [3.8.0] - 2026-09-08

### Added

- Four fields the Gramps Web API has always accepted are now declared on their upsert parameter models, so passing them stores the value instead of dropping it silently. `upsert_source` gains `abbrev` (the short form of a source title, already advertised in the usage guide before the field existed). `upsert_repository` gains `address_list`, the archive's postal address. `upsert_person` gains `address_list`, the addresses a person lived at, and `lds_ord_list`, their LDS ordinances. Before this, a caller passing any of them got a success message and no stored data, because the models drop undeclared input. All four are lists of plain dicts, matching every other nested structure on these models, and all four honour `list_mode` on update, merging with dedup by default and overwriting under `"replace"` (#75)

### Fixed

- Documented that LDS ordinance `type` and `status` must be passed as integers. Every other typed enum in this API takes the name string, but the server answers HTTP 500 for `{"type": "Baptism"}` here. The `lds_ord_list` field description now says so, and an integration test pins the behaviour so a future API version that accepts the name string is caught (#75)

## [3.7.5] - 2026-09-08

### Fixed

- `scripts/seed_test_db.py` no longer reports a successful seed against a tree that holds no data. The post-import gate probed two anchor records (person `I0001`, repository `R0000`), which cannot tell a full import from a partial one, so a run that loaded nothing still printed `Seed complete!` and left the integration suite failing 16 tests for no visible reason. `verify_data` now reads the `X-Total-Count` header for people, sources and citations and asserts the counts in `tests/fixtures/seed.gramps` (2157, 4, 2854), printing every observed count when the tree is short. The cheap anchor probe stays as the `--skip-if-seeded` fast path. This touches test infrastructure only. The shipped server, its dependencies, and the public tool surface are unchanged (#91)

## [3.7.4] - 2026-09-08

### Fixed

- The Docker test stack now stores the Gramps Web full-text search index in its own PostgreSQL service instead of a SQLite file. On SQLite the gunicorn worker writes that index synchronously while handling a delete, celery drains `update_search_indices_from_transaction` tasks against the same file, and the 5 s busy timeout expires, so `POST /api/objects/delete-by-handle/` intermittently answered HTTP 500 and `TestDeleteTagKeepsTree::test_delete_tag_leaves_other_objects_alone` flaked on every Python version in CI. PostgreSQL has no single-writer constraint, so the delete and the index tasks no longer race. This touches test infrastructure only. The shipped server, its dependencies, and the public tool surface are unchanged (#88)

## [3.7.3] - 2026-09-08

### Changed

- The comment explaining why `get` resolves a `gramps_id` through the native `?gramps_id=` filter no longer claims that Gramps Web API 3.x returns HTTP 500 for `gql=` queries on `/api/notes/`. That bug is fixed as of API 3.21.1, verified against `grampsweb:26.8.1`. The resolution path is unchanged: the native filter needs no GQL quoting, never touches the typed-enum rewrite, and works on every API version (#89)

## [3.7.2] - 2026-09-08

### Added

- `upsert_person` now accepts `citation_list`, so a source can be attached to the person record itself and not only to an event or family. The handles reach the API body on both create and update, and the existing list-merge policy applies unchanged: the default `list_mode: "merge"` appends with dedup, `list_mode: "replace"` overwrites the stored list (#76)

## [3.7.1] - 2026-09-08

### Added

- `upsert_place` now accepts `enclosed_by`, the parameter the usage guide already told callers to send. It had no counterpart on `PlaceSaveParams`, so Pydantic dropped it and the tool reported success while storing a place with an empty `placeref_list`, detached from its hierarchy. `enclosed_by` is now translated into a `placeref_list` entry, and `placeref_list` itself is documented as the escape hatch for date-qualified historic enclosures (#67)

### Fixed

- Merging a `placeref_list` on PUT no longer stacks parents. A place sits inside exactly one parent at a time, so an undated enclosure replaces the stored undated one; date-qualified entries still accumulate, so a historic enclosure survives a re-parenting. Gramps Web returns an empty `Date` object rather than `null` for an undated enclosure, so "undated" is decided on the date's contents, not its presence (#67)

## [3.7.0] - 2026-09-07

### Added

- `upsert_family` can now record the evidence for a parent-child relationship. The new `child_ref_list` parameter takes full edges, each with its own `citation_list`, `note_list`, `private` flag and `frel`/`mrel` relationship, so a birth act naming both parents attaches to the parent-child edge it actually evidences rather than to the marriage. `child_handles` stays as the shorthand for plain birth children and is ignored when `child_ref_list` is given. On update, an entry for a child already in the family updates that edge in place instead of appending a second one (#60, #63)
- `upsert_family` accepts a family-level `citation_list` for evidence about the couple, such as a marriage record (#62)
- `upsert_family` accepts `family_type` for the couple's relationship type: Married, Unmarried, Civil Union, Unknown, or a custom type (#64)

### Fixed

- Family relationship types are sent to Gramps Web as bare name strings. The `{"_class": "ChildRefType", "string": ...}` form the code used before is accepted by the API and then silently discarded, which left every adopted, fostered or step relationship stored as Birth (#60)

## [3.6.0] - 2026-09-07

### Added

- `upsert_citation` now accepts `confidence` (0=very low, 1=low, 2=normal, 3=high, 4=very high) and `upsert_note` now accepts `format` (0=flowed, 1=preformatted). Both were rendered by `get` but had no write path, so the values were silently dropped from PUT bodies; out-of-range values are now rejected by the param models instead of being sent to the API. The raw-PUT helper the `get` render tests used to set these fields is gone, and the tests write through the upsert tools on both create and update (#87, #55)

## [3.5.0] - 2026-09-07

### Added

- Custom type names now match through the same GQL name syntax: `type.string = "LVG"` (a GEDCOM-import custom event type) rewrites to a `type.value = <Custom int>` pre-filter server-side plus a client-side match on the returned type string, capped by `max_results`. Custom names come from `GET /api/types/custom/{datatype}` and are cached with the default maps. A type name that is neither default nor custom now raises an actionable error listing the known names instead of silently returning an empty set; `!=` on a custom name and custom names inside `or` queries are rejected with guidance, since the client-side match is only correct under `and` semantics (#85)

## [3.4.2] - 2026-09-07

### Changed

- The GQL guidance now matches what actually executes. The typed-enum hints for events, families, places, and repositories, the `gql://documentation` resource, the `search` operation description, and the dev reference all keep `type.string` as the syntax to write and now state that the MCP layer rewrites it into the matching integer comparison on the same field before the query is sent (`type.value`, or `place_type.value` on places). Each surface also names the two gaps a caller would otherwise hit as a silent empty result: custom type names are not translated yet, and only `=` and `!=` translate, so `~` on a type name matches nothing. The hints for events, families, and repositories, and the `search` operation description, dropped their "not bare `type`" advice, which the rewrite made false (#86)

## [3.4.1] - 2026-09-07

### Fixed

- Merge on update now covers every collection field, not just keys named `*_list`. The client decided merge vs replace by the `_list` name suffix, so `alt_names`, `urls`, `alternate_names`, and `alt_loc` were silently overwritten on every update even under the default `list_mode="merge"`; the check is now structural (both sides hold a list). Dict entries in any collection dedup on their full normalized identity, with `_class` stripped, typed enums collapsed, empty `Date` objects treated as absent, and the server-computed `sortval` ignored, so the enriched stored form matches the minimal payload form and re-PUTs stay idempotent. `list_mode="replace"` remains the way to remove entries (#82)

## [3.4.0] - 2026-09-07

### Added

- GQL typed-enum name filters now work: `type.string = "Birth"` (events), `place_type.string = "City"` (places), and `type.string` on families and repositories return real rows. The Gramps GQL engine evaluates filters against Python objects where `GrampsType` has no `.string` attribute, so every name comparison silently returned an empty set (HTTP 200). A new `_gql_type_rewrite` module translates the documented name syntax into the working `type.value = <int>` form before the API call; name-to-int maps come from `GET /api/types/default/{datatype}/map` and are cached per session. Non-type queries pass through byte-for-byte. An integration regression probe asserts the raw untranslated query still returns empty from the server, flagging when upstream fixes GQL and the layer can be deleted (#84)

## [3.3.11] - 2026-09-07

### Fixed

- `get` now renders citation confidence and tags, and note format. Confidence renders as its Gramps label (very low/low/normal/high/very high), note format as flowed/preformatted; unknown ints fall back to the raw number. Both use key-presence checks so the legitimate value `0` still renders. Tags render by name from the `extend=all` payload, never as handles; an empty tag list omits the line (#56)

## [3.3.10] - 2026-09-07

### Fixed

- `upsert_place` can set alternate place names again. `PlaceSaveParams` extended plain `BaseModel`, so `client.py` skipped the `to_api_payload()` hook it dispatches on `BaseDataModel` instances, and each `alt_names` entry reached the API as a raw string instead of a `PlaceName` object; every such request returned `400`. `PlaceSaveParams` now extends `BaseDataModel`, drops the `handle`, `gramps_id`, `note_list`, `media_list`, `tag_list`, `private`, and `list_mode` fields it was redeclaring, and wraps each `alt_names` string into `{"value": ...}` in its `to_api_payload()` override (#61). Known limitation: `alt_names` is overwritten rather than merged on update, because the client merges only keys ending in `_list` (#82)

## [3.3.9] - 2026-09-07

### Changed

- The test suite now starts every `make test` run from a pristine tree: `ensure_docker.sh` destroys the containers and volumes, restarts them, and reseeds from the fixture. The per-entity cleanup machinery in `tests/conftest.py` (`HandleRegistry`, the `MCP_TEST_` sweep, the atexit handler, ~420 lines) existed to repair the tree after runs and is deleted; write tests no longer track their entities

### Fixed

- `make docker-seed` is idempotent. It re-imported the fixture on top of an already-seeded tree, doubling every record (2157 people became 4314); it now passes `--skip-if-seeded` and converges. The probe behind `--skip-if-seeded` also changed from "any person exists" to an integrity check on two fixture anchors (person I0001 and repository R0000), so a partially damaged tree triggers a reseed instead of passing as healthy (#77)

## [3.3.8] - 2026-09-07

### Fixed

- Deleting a tag no longer destroys the entire tree. `bulk_delete` posted its JSON body to `POST /objects/delete/`, which reads only the `namespaces` query arg and silently discards the body; with no query string the server schedules an async batch delete of every object, with no undo data. `bulk_delete` now calls `POST /objects/delete-by-handle/` with `{"namespace": ..., "handles": [...]}` (synchronous, namespaced, undoable). The trailing slash matters: without it a 308 redirect drops the POST body. Adds a delta-based integration regression test that waits past the old async-delete window (#81)

## [3.3.7] - 2026-09-07

### Fixed

- The test suite no longer pairs shell-inherited `GRAMPS_USERNAME`/`GRAMPS_PASSWORD` with the local Docker URL. The three variables address one instance, so they now resolve as a group. Inherited credentials apply only when `GRAMPS_API_URL` names the instance and both `GRAMPS_USERNAME` and `GRAMPS_PASSWORD` are set; otherwise the suite uses the local seed credentials and prints which inherited variables it ignored. A password exported for the live instance used to make the local seed answer `403` and fail 62 integration tests with "Invalid username or password" (#80)

## [3.3.6] - 2026-09-06

### Fixed

- `get` on a record whose formatter produces no output no longer returns a zero-length response, which a caller cannot distinguish from a failure. A note with an empty text body now renders its header (type, `gramps_id`, handle, `private`) with a `(no text)` body marker instead of formatting to `""`. As a backstop for every entity type, `get` substitutes a stub naming the entity type and handle whenever the dispatched formatter yields only whitespace (#79)

## [3.3.5] - 2026-09-06

### Fixed

- `get` with a `gramps_id` now reads the handle from the raw API response instead of regex-parsing the formatted search text. Formatters return an empty string for sparse records (e.g. a note with an empty text body), which made `get` report "Could not resolve handle" for records that exist (#78)

## [3.3.4] - 2026-09-06

### Fixed

- `get` with a `gramps_id` now resolves the handle via the native `?gramps_id=` filter instead of a `gql=` equality query, for every entity type. Gramps Web API 3.x (verified on 3.16.0) returns HTTP 500 for any `gql=` query on `/api/notes/`, which made every note unreadable through `get`; the native filter returns 200 and is the simpler request for a plain equality. `search` remains a transparent GQL passthrough (#69)
- 5xx errors no longer claim "Please try again later": the notes bug proved a 500 can be deterministic, and the retry promise misled callers into retry loops. The message now includes the status code and states the failure may be a server-side bug that retrying the identical request is unlikely to fix (#69)

## [3.3.3] - 2026-07-15

### Fixed

- `search` now rejects GQL queries that filter the `private` field with a boolean literal (`private = True`, `private = False`, `private != True/False`, and case variants) *before* the API call, raising an actionable `McpToolError` instead of returning an empty result set. The Gramps GQL engine silently returns `[]` for these syntaxes (verified against the Docker test instance), which an LLM reading the empty list wrongly interprets as "no private records exist". The error redirects the caller to the syntaxes that actually filter -- the bare truthy check `private`, or the integer forms `private = 1` / `private = 0` -- or to listing records and filtering client-side on the now-visible `private` field (exposed by #52/#53). The detector is `private`-only by design (a general boolean-field detector would false-positive on fields that legitimately compare booleans) and applies to every entity type (#54)

## [3.3.2] - 2026-07-15

### Added

- Every entity formatter now surfaces an explicit `private: true`/`private: false` line so tree-wide privacy can be audited from `get` and `search` output alike. Person, family, event, place, source, citation, note, and repository renderings each emit the flag on both their search (`format_*`) and detail (`format_*_detail`) paths, always rendering `false` explicitly rather than omitting it — an omitted flag is ambiguous, an explicit `false` is auditable. The place inline path (embedded in a person's Born/Died lines) is deliberately left clean (#53)

## [3.3.1] - 2026-07-15

### Fixed

- Media `get` and `search` output now includes the stored `path`, `checksum`, and `private` fields unconditionally (shown even when empty or `false`), so an auditor can reconcile media against an external manifest without downloading and re-hashing every file. `private` renders as an explicit `true`/`false`. The `path` is emitted verbatim when it is tree-relative, but a new `render_media_path` guard suppresses it with `[non-relative path suppressed]` when the stored value is absolute, a home-directory (`~`) reference, or contains a `..` traversal segment (the guard trims surrounding whitespace before inspecting so a padded absolute path cannot slip through), closing the one vector by which a malformed record could leak a host filesystem path (MCP-19). Both operations share the single `format_media` formatter, so one change serves both (#52)

## [3.3.0] - 2026-07-14

### Changed

- Creating an event no longer requires a `citation_list`. `EventSaveParams` was the only entity model enforcing a citation on create; every other citable entity (person, place, media) already allowed uncited creation, so the validator was an outlier rather than a house policy. The create-time required set is now `("type",)` only, matching Gramps core (which permits uncited events) (#35)

### Added

- Create-only citation nudge: when a person, event, place, or media record is created without any citations, the upsert success response appends a soft reminder (`> Note: created without a citation. Consider adding a source to support this record.`) to prompt evidence backfill. The nudge reads the citation state from the create input, fires only on creation (never on update, to avoid re-nagging on unrelated later edits), and only for the four entity types that expose `citation_list` (#35)

## [3.2.6] - 2026-07-14

### Performance

- `_format_recent_changes` now resolves each transaction's (up to three) changed-object handles to Gramps IDs concurrently via `asyncio.gather` instead of one serial `get_gramps_id_from_handle` round-trip apiece (MCP-22). Because `get_gramps_id_from_handle` swallows its own errors and returns the raw handle, the default gather preserves the per-handle deleted-object fallback, and results are consumed in original order so the rendered "Objects changed" list is byte-identical to the previous serial output (#50)

## [3.2.5] - 2026-07-14

### Performance

- `format_family_detail`, `format_person_detail`, and `format_event` now issue their per-relative and per-event lookups concurrently instead of one serial round-trip at a time (MCP-22). Family and person detail fan out the birth/death date fetches for every member (father, mother, each child, plus parents/siblings/spouses/children of a person) through the shared `gather_bounded` helper (default 8 in flight), and both share a new `timeline_events` module that pre-fetches all referenced timeline events at once; event formatting fetches a family event's father and mother in parallel. Output is byte-identical to the previous serial rendering: results are consumed in emission order so member dates and timeline lines stay in place, repeated handles are fetched once, and every tolerant per-item fallback (unreachable event, failed parent lookup, malformed date) is preserved (#34)

## [3.2.4] - 2026-07-14

### Performance

- `format_person_detail` now pre-fetches every timeline event concurrently with a bounded fan-out instead of issuing one serial `GET_EVENT` request per timeline entry, cutting a long-timeline person's render from N sequential round-trips to a single batched wait (MCP-22). A new shared `gather_bounded` helper caps in-flight requests (default 8) so a large timeline cannot flood the shared `httpx.AsyncClient` pool or the upstream Gramps Web instance. Output is byte-identical: results are re-associated by handle to preserve chronological order, repeated handles are fetched once but still rendered per occurrence, and the per-event tolerant date fallback is preserved (#45)

## [3.2.3] - 2026-07-14

### Security

- Pinned third-party container base images (`Dockerfile`'s `python:3.14-slim-bookworm` and `ghcr.io/astral-sh/uv:python3.11-bookworm-slim`, `docker-compose.test.yml`'s `redis:7.4-alpine` and `ghcr.io/gramps-project/grampsweb`) to immutable `sha256` digests instead of mutable tags, closing a supply-chain reproducibility gap (S-16). Bumped the `grampsweb` test image from `26.2.0` to `26.6.1`. The project's own release image in `docker-compose.yml` (`registry.gitlab.com/genealogy-mcp/gramps-mcp:latest`) is intentionally left tag-pinned, since it is rebuilt every release rather than an external dependency (#46)

## [3.2.2] - 2026-07-14

### Security

- `_build_url_with_substitution` now percent-encodes every substituted URL path parameter (`handle`, `handle1`, `handle2`, `tree_id`, `task_id`, `transaction_id`, `report_id`, `filename`, `datatype`, `country`, `year`, `month`, `day`) via `urllib.parse.quote(..., safe="")` instead of interpolating the raw string. Previously a crafted value containing `/`, `?`, `#`, or other reserved URL characters could alter the request path or inject query/fragment parts (MCP-18) (#44)

## [3.2.1] - 2026-07-14

### Changed

- All runtime and dev dependencies now carry upper-bound version caps (`<next-major`, or `<1.0` for `0.x` releases) so a fresh resolve cannot silently cross a breaking major boundary. The lockfile remains the exact pin; caps are a coarse guardrail for un-locked installs. `requires-python` is deliberately left unbounded (#51)

## [3.2.0] - 2026-07-14

### Added

- `SimpleFindParams.max_results` and `SimpleSearchParams.max_results` now enforce a `1..100` bound (`ge=1, le=100`), matching the existing `TagSearchParams.pagesize` ceiling. Values above 100 are rejected at validation with an actionable error instead of being passed through unbounded (MCP-24) (#47)

### Changed

- Root and health endpoints now derive their meta-tool count at runtime from the registered FastMCP tools instead of a hardcoded `_META_TOOL_COUNT` constant, mirroring how `operations_count` derives from `len(OPERATION_REGISTRY)` (MCP-6). The constant is removed (#49)

### Fixed

- Root endpoint `version` field now derives from the package `__version__` (single source in `gramps_mcp/__init__.py`) instead of a stale hardcoded `"2.0.0"`, so it can no longer drift from `pyproject.toml` (#48)

## [3.1.1] - 2026-07-14

### Security

- Upgraded dependencies to resolve 9 known vulnerabilities across cryptography, msgpack, python-multipart, soupsieve, and starlette (#43)

## [3.1.0] - 2026-06-10

### Added

- `upsert_person` now supports `person_ref_list` (associations): directed, non-parent/child/spouse links to other people (e.g. cousin, godparent) with a free-text `rel` descriptor and optional citation/note evidence. Referenced handles are validated before write (unknown handle or self-reference is rejected). The read side renders an `Associations:` section resolving each ref to name and gramps_id via `extend=all` (#40)

## [3.0.14] - 2026-06-07

### Fixed

- `MediaClient` media operations (`upload_media_file`, `download_media_file`, `replace_media_file`) now retry once after an HTTP 401 by refreshing the stale token via `auth_manager.force_refresh`, matching the main client's mid-session JWT recovery. A persistent 401 still raises `GrampsAPIError` with no retry loop (#39)

## [3.0.13] - 2026-06-07

### Fixed

- `search_text_tool` header "showing N" now reflects the number of rows actually rendered after `pagesize` truncation, not the raw API result count (#33)

## [3.0.12] - 2026-06-07

### Fixed

- Merge mode (`list_mode="merge"`) no longer drops distinct reference-object list entries that happen to share a `ref` handle. Dedup now keys on the full normalized entry instead of `ref` alone, so two media references with different crop rectangles, or two child references with different birth/adoption relationships, both survive a merge. Normalization keeps the merge idempotent across re-PUTs despite the stored entity being returned in enriched form (#32)

## [3.0.11] - 2026-06-07

### Fixed

- Serialize concurrent token refresh in `AuthManager` with a lazy per-loop `asyncio.Lock` and double-checked locking, so concurrent calls with an expired or absent token trigger exactly one re-authentication instead of a redundant `POST /token/` storm (rate-limit risk); the 401-retry path now calls a token-identity-checked `force_refresh` and refreshes 60s before expiry (#31)

## [3.0.10] - 2026-06-06

### Fixed

- Raise `GrampsAPIError` on a non-JSON API response instead of returning a `{"error", "raw_content"}` dict that the PUT-merge path treated as a real record and wrote back to the server (#30)
- Return report-file bodies (`GET_REPORT_FILE`, `GET_REPORT_PROCESSED`) verbatim as text via a `raw` mode, so HTML report downloads no longer trip the new non-JSON guard

### Security

- Stop echoing the raw upstream response body back to the client on a JSON parse failure; the error message now omits the body, only stating the HTTP status (MCP-19)

## [3.0.9] - 2026-06-06

### Fixed

- Render both endpoints for range (modifier 4) and span (modifier 5) dates in `format_date`; previously only the start was shown (e.g. `between 1850` instead of `between 1850 and 1860`)

### Security

- Bump `pyjwt` 2.12.0 -> 2.13.0 and `pip` 26.1.1 -> 26.1.2 to clear `pip-audit` advisories (PYSEC-2026-175 through -179, PYSEC-2026-196)

## [3.0.8] - 2026-05-26

### Added

- Integration tests for family `child_handles` round-trip through Gramps Web API (create with children, clear via replace mode)

### Changed

- Update CLAUDE.md architectural limitation note to reflect `BaseDataModel` serialization hook pattern

## [3.0.7] - 2026-05-26

### Fixed

- Translate `child_handles` to Gramps `child_ref_list` structure in `FamilySaveParams.to_api_payload()`, fixing silent discard of children when creating/updating families

## [3.0.6] - 2026-05-26

### Changed

- Add default `to_api_payload()` to `BaseDataModel` for standardized API serialization
- Re-parent `NoteSaveParams` from `BaseModel` to `BaseDataModel`, removing duplicate `handle` field
- Replace duck-typed `getattr` dispatch in client with `isinstance(BaseDataModel)` type check

## [3.0.5] - 2026-05-25

### Changed

- Switch CI template include to public genealogy-mcp/ci-templates repo

## [3.0.4] - 2026-05-25

### Fixed

- Fix `extract_arguments()` enum serialization: use `model_dump(mode="json")` so dispatch dict lookups work on Python 3.11+ for all 9 entity types
- Remove dead `str()` wrapper in `get_tool` dispatch

## [3.0.3] - 2026-05-25

### Security

- Upgrade pytest to 9.0.3+ and pytest-asyncio to 1.3.0 (CVE-2025-71176)

### Changed

- Align CLAUDE.md with org conventions (Commands, Git Hosting Policy, Dependencies sections)
- Document `to_api_payload()` dispatch pattern in Known Architectural Limitations

## [3.0.2] - 2026-05-25

### Added

- Integration tests for `upsert_note` via `execute_operation` dispatch path (create and update)

## [3.0.1] - 2026-05-25

### Fixed

- Replace `NoteSaveParams.model_dump()` override with `to_api_payload()` to fix double-validation failure on `upsert_note`

### Security

- Bump `python-dotenv` >=1.2.2 (CVE-2026-28684)
- Upgrade transitive deps: `idna` 3.16 (CVE-2026-45409), `pip` 26.1.1 (CVE-2026-3219, CVE-2026-6357), `python-multipart` 0.0.29 (CVE-2026-40347, CVE-2026-42561), `starlette` 1.1.0 (PYSEC-2026-161), `urllib3` 2.7.0 (PYSEC-2026-142, PYSEC-2026-141)

## [3.0.0] - 2026-04-13

### Changed

- Migrate to mcp-codemode library for Code Mode framework (OperationEntry, search_operations, execute_operation, format_search_results, summarize_params)
- Handler signatures updated to accept `(ctx, params)` per library contract; inner logic unchanged via boundary shim
- Identifier normalization (`_normalize_identifier`) extracted to `tools/_identifier.py`
- Migrate CI pipeline to shared templates from facastagnini/ci-templates (custom test jobs preserved)

### Added

- `.dockerignore` for cleaner Docker builds

### Removed

- Local `OperationEntry`, `search_operations`, `summarize_params` definitions (now from mcp-codemode library)
- `tools/meta_search.py` and `tools/meta_execute.py` (replaced by library functions)


## [2.2.2] - 2026-03-21

### Fixed
- `search` operation now correctly passes GQL filter expressions to the Gramps Web API.
  Previously, GQL queries were silently ignored, returning all records unfiltered (fixes #43)
- `search` operation now respects the `max_results` parameter for controlling page size.
  Previously, `max_results` was ignored and the server default of 20 was always used
- `execute` meta-tool now validates all operation parameters through their declared Pydantic
  schema before dispatch, catching invalid or misspelled field names with actionable errors
  instead of silently ignoring them

## [2.2.1] - 2026-03-21

### Fixed
- `alternate_names` parameter description now documents all supported Gramps Name fields:
  `suffix`, `title`, `nick`, `call`, `famnick`, `citation_list`, `note_list`, and `date`.
  Previously only `first_name`, `surname_list`, and `type` were mentioned, making it
  impossible for LLMs to discover citation attachment on alternate names (fixes #42)

## [2.2.0] - 2026-03-21

### Added
- `format_person` and `format_person_detail` now display alternate names (AKA, married
  names, misspellings) with name type and resolved citation references (fixes #41)
- Primary name citations are now shown on the person header line when present

## [2.1.1] - 2026-03-20

### Fixed
- `upsert_media` now gracefully handles 409 Conflict when replacing a media file with
  identical content (same checksum). The duplicate upload is skipped and the metadata-only
  update proceeds normally. Previously this caused a hard failure.

### Changed
- `summarize_params()` in `operations.py` now surfaces enum member values in type strings,
  so `search` results show `EntityType: person, family, event, ...` instead of just
  `EntityType` — eliminates LLM guesswork about valid values
- `get` operation summary and description now explicitly state "There are no per-type get
  operations" and "Pass params.type to specify the entity kind" with explicit anti-patterns
  (`Do NOT use 'get_person' or 'get_media'`)
- `search` and `delete` operation summaries now include "Do NOT use per-type names"
  warnings (e.g. `search_person`, `delete_event`)
- `SimpleGetParams.type` description corrected from "person or family" to the full list of
  9 valid entity types
- `search` tool description now warns that `query` is a top-level parameter (not inside
  `params`) — fixes shape-copying mistake where LLMs mirror `execute`'s call structure
- `execute` tool description now explicitly states the `operation='get' + params.type='media'`
  pattern (not `'get_media'`)
- All 8 upsert Pydantic models converted from field-level required to `model_validator`
  create-required: fields are now `Optional` (allowing partial updates) with a validator
  that enforces presence only when `handle is None` (create mode). Affected:
  `MediaSaveParams.desc`, `PersonData.primary_name/gender`, `EventSaveParams.type/citation_list`,
  `PlaceSaveParams.place_type`, `SourceSaveParams.title`, `CitationData.source_handle`,
  `NoteSaveParams.text/type`, `RepositoryData.name/type`
- `meta_execute.py`: added prefix-based operation name suggestions after difflib — catches
  per-type names like `get_media` → suggests `get`, `search_person` → suggests `search`
- `test_parameter_alignment.py`: updated 8 alignment tests to reflect create-required
  (model_validator) vs field-level required pattern
- `test_parameter_validators.py`: `test_desc_is_required` updated to `test_desc_is_create_required`

### Added
- `TestUpsertPartialUpdate` in `test_data_management_unit.py`: 10 pure Pydantic tests
  verifying all 8 upsert models accept partial updates (handle present) and reject
  missing required fields on create (handle absent)
- 4 prefix suggestion tests in `test_meta_tools.py`: verify `get_media`, `search_person`,
  `delete_event` all surface the correct generic operation name in the error message
- `test_get_description_mentions_type_parameter` in `test_search_unit.py`
- 2 unit tests for 409 Conflict handling in `test_data_management_unit.py`:
  `test_update_media_409_skips_upload` and `test_update_media_non_409_error_propagates`

## [2.1.0] - 2026-03-20

### Added
- `download_media` operation: download media files from Gramps Web to local disk.
  Accepts handle or gramps_id plus an absolute destination path. Includes path
  security validation (absolute path required, no traversal, parent must exist).
  Category: read, read_only: true. (Closes #30)
- `MediaClient.download_media_file()`: binary download method returning
  `(bytes, content_type)` via `GET /media/{handle}/file`.
- `MediaDownloadParams` Pydantic model with cross-field validator (handle or
  gramps_id required).
- `tests/test_download_media_unit.py`: 9 unit tests for handler validation and
  mocked download flows.
- `TestMediaClientDownload` in `test_client_unit.py`: 3 unit tests for binary
  download request building and error handling.
- `TestDownloadMediaTool` in `test_data_management.py`: 2 integration tests.

### Changed
- Operation count: 19 -> 20 (2 meta-tools, 20 operations).
- Read category: 2 -> 3 operations (`get`, `get_tree_stats`, `download_media`).

## [2.0.0] - 2026-03-19 (Code Mode architecture)

### Breaking
- **19 individual tools replaced by 2 meta-tools**: `search` and `execute`. LLM
  clients now call `search(query="find people")` to discover operations, then
  `execute(operation="search", params={...})` to run them. All 19 operations
  remain available with identical parameters through the `execute` meta-tool.
- **Migration**: `call_tool("upsert_person", {...})` becomes
  `call_tool("execute", {"operation": "upsert_person", "params": {...}})`.
  `call_tool("search", {"query": "person"})` discovers available operations.

### Added
- `src/gramps_mcp/operations.py`: Operation registry (`OPERATION_REGISTRY`) with
  `OperationEntry` dataclass, `search_operations()` keyword search, and
  `summarize_params()` for parameter summaries. Single source of truth for all
  19 operations (MCP-30).
- `src/gramps_mcp/tools/meta_search.py`: `search` meta-tool handler — queries the
  operation registry and returns structured results with parameter schemas.
- `src/gramps_mcp/tools/meta_execute.py`: `execute` meta-tool handler — validates
  operation name, dispatches to the registered handler, and provides close-match
  suggestions for typos.
- `tests/test_operations.py`: 24 unit tests for registry completeness, search
  algorithm scoring, and parameter summarization.
- `tests/test_meta_tools.py`: 15 unit tests for search and execute meta-tool
  handlers, including error handling and dispatch validation.
- Root endpoint now includes `operations_count` alongside `tools_count`.
- Health endpoint now includes `operations` count alongside `tools` count.

### Changed
- Tool count: 19 individual tools reduced to 2 meta-tools (`search` + `execute`).
  Token overhead for tool schemas drops from ~19K to ~1K tokens.
- `server.py`: Registers 2 meta-tools instead of 19 individual tools. Both
  HTTP and stdio transports use the new `_META_TOOLS` dict.
- `search` meta-tool: `readOnlyHint=True, openWorldHint=False` (local registry).
- `execute` meta-tool: `readOnlyHint=False, openWorldHint=True` (external API).

### Removed
- `server_tools.py`: Replaced by `operations.py`. `TOOL_REGISTRY` dict,
  `_READ_ANNOTATIONS`, `_WRITE_ANNOTATIONS`, `_DELETE_ANNOTATIONS` annotation
  presets, and `TreeInfoParams`, `DescendantsParams`, `AncestorsParams` models
  all moved to `operations.py`.

## 2026-03-19 (GQL search discoverability)

### Added
- `tools/_gql_hints.py`: runtime smart hints for common GQL property-path mistakes.
  `gql_hint(entity_type, gql)` returns a corrective message when the query uses bare
  `name`, `surname`, or `firstname`/`first_name` on people (HTTP 200 silent zero-result
  bug — these are not valid Person properties in GQL).
- GQL documentation resource (`gql://documentation`) extended with a "Quick Reference
  by Entity Type" section: copy-paste GQL examples for Person, Family, Event, Place,
  Source, Citation, Note, Media, Repository.
- Search tool description explicitly warns: use `primary_name.first_name` and
  `primary_name.surname_list[0].surname` for person name searches (not bare `name`).

### Changed
- `_search_entities()` in `search_basic.py`: when results are empty, appends
  `Hint: <corrective message>` to the response if a known GQL mistake is detected.
- 13 new unit tests in `test_search_unit.py`: `TestGqlHint` (10 pure-function tests),
  `TestSearchEntitiesGqlHint` (2 integration tests), `TestSearchToolDescription` (1 test).
  `_gql_hints.py` has 100% branch coverage.

## 2026-03-17 (test suite quality)

### Changed
- `test_search_basic.py`: Removed redundant `load_dotenv()` (conftest.py owns env setup);
  tightened assertions from `"Found" or "No X found"` to require `"Found"` — exposes a
  known issue: several GQL queries return no results against the seed dataset (see TODO)
- `test_auth_integration.py`: Removed silent-pass `try/except ValueError` from
  `test_authentication_attempt` and `test_get_token_flow`; auth failure in integration
  context is now a real test failure
- `test_unified_api.py`: Extracted 3 pure URL-building tests (`test_build_url_*`) from
  `@pytest.mark.integration` class into unmarked `TestUrlBuilding` — they now run without Docker
- `test_auth_unit.py`: Added `TestConfigLoading` with 2 tests for settings/init that
  were incorrectly integration-marked; removed redundant singleton test
- `test_data_management.py`: Removed 2 validation-only tests already covered by
  `test_data_management_unit.py::TestUpsertMediaTool`; added ordering comment
- `test_complete_workflow.py`: Deleted dead `_create_or_find_person` legacy method
- `conftest.py`: Added shared `extract_handle(text)` utility function
- `pyproject.toml`: Removed `black>=26.3.1` from `[project.dependencies]` (was
  incorrectly a runtime dep; remains in dev group); removed unused `pytest-rerunfailures`

### Added
- `tests/conftest.py`: `extract_handle(text: str) -> str` shared test utility



### Added
- `.github/dependabot.yml`: monthly Dependabot updates for `pip`, `github-actions`,
  and `docker` ecosystems
- API version validation: server verifies Gramps Web API >= 3.x on first connection
  and raises a clear error for unsupported API 2.x instances
- `GrampsWebAPIClient.bulk_delete()`: validated public method for bulk entity deletion
  via `POST /objects/delete/` — replaces direct `_build_url`/`_make_request` calls in
  `_delete_via_bulk` and `conftest.py`, fixing MCP-18 violation
- `server_lifespan` FastMCP context manager in `server.py` — verifies API version
  before accepting HTTP connections (complements existing stdio startup verification)
- `DeletableEntityType` enum (10 types, including TAG) in `simple_params.py` —
  `DeleteParams.type` now uses this; `EntityType` retains 9 searchable types (no TAG)
  so LLMs cannot call `search(type="tag")` or `get(type="tag")` with invalid intent
- `tests/test_search_unit.py`: unit tests for `search_tool` and `get_tool` error paths
- `TestBulkDelete` in `test_client_unit.py`: 4 tests for `bulk_delete()` validation
- `TestServerLifespan` in `test_api_version.py`: tests lifespan hook wiring

### Changed
- All plain-text error returns in `search_tool`, `get_tool`, `delete_tool` converted to
  `raise McpToolError(...)` (MCP-8 compliance — LLMs now receive `isError=True`)
- `_extract_entity_data()` raises `ValueError("API returned an empty response")`
  instead of returning `None` — prevents silent `AttributeError` at call sites
- `startup.py` import moved to top-level so tests can patch
  `src.gramps_mcp.startup.GrampsWebAPIClient` (standard unittest.mock pattern)
- `conftest.py` no longer imports private symbols `_ENTITY_CLASS_NAMES` or
  `_delete_via_bulk`; uses `client.bulk_delete()` directly

### Changed
- Upgraded test Docker image from `grampsweb:v25.3.0` (Gramps 5.2) to `26.2.0`
  (Gramps 6.0) — fixes seed import failure caused by XML 1.7.2 version mismatch
- **Breaking**: Now requires Gramps Web API 3.x (Gramps Web 26.x or later);
  API 2.x (Gramps Web 25.x) is no longer supported
- Pagination changed from 0-based to 1-based to match API 3.x (`page=1` is now
  the first page)
- Tag deletion now uses bulk `POST /objects/delete/` endpoint (API 3.x removed
  `DELETE /tags/{handle}`)
- Tree stats formatting no longer shows media storage in MB (field removed in
  API 3.x)
- Test artifact sweep updated for 1-based pagination and bulk tag deletion

### Removed
- Diagnostic "Gramps plugin state" CI step (no longer needed)
- Tag update support (`upsert_tag` with handle) — tags are immutable after
  creation in API 3.x

## 2026-03-15 (test coverage)

### Added
- Five new unit test files bringing branch coverage from ~62% to **89.33%** — the
  80% threshold is now met by unit tests alone without Docker:
  - `tests/test_client_unit.py`: 34 tests for `client.py` pure functions, URL
    building, `_make_request` retry/error/header branches, `make_api_call` routing
  - `tests/test_auth_unit.py`: 18 tests for `AuthManager` singleton, token
    lifecycle, `authenticate`/`get_token`/`get_headers`/`close`
  - `tests/test_data_management_unit.py`: 26 tests for CRUD helpers
    (`_extract_entity_data`, `_format_save_response`, `_handle_crud_operation`,
    `delete_tool`, `upsert_family/repository/tag/media_tool`)
  - `tests/test_analysis_unit.py`: 33 tests for task polling, report tools
    (`get_descendants_tool`, `get_ancestors_tool`, `get_recent_changes_tool`,
    `get_tree_stats_tool`), and formatting helpers
  - `tests/test_api_mapping_unit.py`: 7 tests for `api_mapping.py` dispatch table

### Changed
- `tests/test_handlers.py`: Added ~44 tests covering previously-untested branches
  in `person_handler`, `family_handler`, `event_handler`,
  `person_detail_handler`, `family_detail_handler`
- `pyproject.toml`: Added `[tool.coverage.run] omit` for 7 unused parameter model
  files that inflated the denominator without contributing covered lines
- Cleaned lint issues across all new and modified test files (`test_client_unit.py`,
  `test_auth_unit.py`, `test_search_unit.py` — unused imports, import sorting, E501)

## 2026-03-15

### Changed

- **Test infrastructure**: Replaced `demo.grampsweb.org` with an ephemeral local Gramps
  Web Docker instance for all integration tests — eliminates network flakiness, shared
  state, rate limits, and external service dependency
- `docker-compose.test.yml`: New compose file with pinned `grampsweb:v25.3.0` + Redis +
  Celery; binds to `127.0.0.1:5055`; shares 5 named volumes between web and celery
- `scripts/seed_test_db.py`: New standalone seed script — polls health endpoint, creates
  owner user via `docker compose exec`, authenticates, imports `seed.gramps` via raw
  binary body (`application/octet-stream`), polls async task, rebuilds search index,
  verifies `I0001` exists
- `tests/fixtures/seed.gramps`: Vendored example.gramps dataset (2,157 people, 762
  families) — no runtime download required
- `Makefile`: Added `test-unit` (no Docker, 60% coverage floor), `test-integration`
  (full Docker lifecycle: teardown → up → seed → pytest → teardown), `docker-up/down/seed`
- `tests/conftest.py`: Default URL changed to `http://localhost:5055`; added
  `pytest_collection_modifyitems` hook — skips `@pytest.mark.integration` tests locally
  when Docker is unreachable; fails (not skips) when `REQUIRE_INTEGRATION=1`
- `tests/`: Added `pytestmark = pytest.mark.integration` to 8 test files; used
  class-level marker on `TestUnifiedApiCall` to preserve unit tests in same file
- `.github/workflows/ci.yml`: Test job now starts Docker, seeds data, runs tests, tears
  down; `COMPOSE_PROJECT_NAME` per matrix Python version; Docker image caching via
  `actions/cache`; `REQUIRE_INTEGRATION=1` ensures no silent skips in CI

### Fixed

- Removed 5 demo-server-specific `xfail`/`skip` workarounds: `test_find_anything`,
  `test_get_descendants_real_api`, `test_replace_note_list_on_event`,
  `test_create_tag_success`, `test_place_hierarchy_creation` — none apply to a fresh
  ephemeral instance
- Updated search queries to match example.gramps data: source `"census"` → `"Baptize"`,
  repository `"archive"` → `"Library"`, media `"pietrala"` → `"birth record"`, full-text
  `"pietrala"` → `"Warner"`

## [1.1.1] - 2026-03-13

### Fixed
- `upsert_media`: `file_location` parameter added to `MediaSaveParams` so it appears in
  the MCP schema and is discoverable by LLM clients — previously invisible, causing
  "file_location is required to create new media" errors when clients used `description`
  or `path` as the upload source
- `upsert_media`: Remove duplicate `description` field from `MediaSaveParams`; use `desc`
  (the Gramps-native field) consistently
- `delete_tool`: Replace manual `arguments.get()` extraction with `DeleteParams` Pydantic
  validation; remove defensive enum normalization that Pydantic already handles
- `upsert_repository_tool`: Remove pre-Pydantic manual checks that returned bare
  `TextContent` errors; validation errors now route through `raise_tool_error` consistently

### Tests
- Add `TestMediaSaveParams` unit tests (no network) for schema shape
- Add `TestCreateMediaToolValidation` integration tests: missing `file_location`, bad path,
  update without `file_location`

## 2026-03-13

### Changed

- `Dockerfile` converted to multi-stage build: `ghcr.io/astral-sh/uv:python3.11-bookworm-slim` builder + `python:3.11-slim-bookworm` runtime; build artefacts (`curl`, `ca-certificates`, `uv`) no longer present in the runtime layer
- `HEALTHCHECK` replaced `curl -f http://localhost:8000/health` with a Python `urllib.request` one-liner — eliminates curl from the runtime image
- `mypy` replaced by `pyright` (standard mode) as the type checker; `mypy` removed from dev dependencies, `pyright>=1.1.0` added; `[tool.pyright]` section added to `pyproject.toml`
- `typecheck` Makefile target now runs `uv run pyright src/`; CI lint job updated to match
- `mirrors-mypy` pre-commit hook removed (no official pyright pre-commit mirror; type-checking is CI+Makefile only)
- `requires-python` lowered from `>=3.11` to `>=3.10`; CI test matrix extended to `["3.10", "3.11", "3.12", "3.13"]`
- Fixed 9 latent "possibly unbound" bugs in `search_details.py` and 2 in `analysis.py` — handle/gramps_id extraction moved before `try` blocks so error-handler clauses always have a bound variable
- Added `-> Any:` return type to `client._make_request` and `data_management._extract_entity_data` to satisfy pyright's union inference (runtime behaviour unchanged)
- `auth.py`: `data["access_token"]` now explicitly cast to `str`; added `assert is not None` guard before return

## 2026-03-12 (AGPL Copyright Headers + CI Enforcement)

### Added
- AGPL-3.0 copyright headers on all 53 Python files in `src/` and `scripts/`, using three templates: A (original code only, 20 files), B (both authors for modified files, 32 files), C (fork author only for new files, 1 file — `tools/_errors.py`)
- `scripts/check_copyright_header.py`: pre-commit hook that verifies the project identifier line and AGPL license reference appear within the first 20 lines of every `src/` and `scripts/` Python file
- Pre-commit hook `check-copyright-header` in `.pre-commit-config.yaml`, scoped to `^(src|scripts)/.*\.py$`
- "Check copyright headers" step in the CI `lint` job in `.github/workflows/ci.yml`
- README.md License section rewritten to identify this project as a fork of [cabout.me/gramps-mcp](https://github.com/caboutme/gramps-mcp) with gratitude for open-sourcing; Acknowledgments section updated with cabout.me as first entry

## 2026-03-12 (Fail-Loud Config + Test Infrastructure)

### Changed
- `get_settings()` in `config.py` now raises `ValueError` listing all missing required env vars (`GRAMPS_API_URL`, `GRAMPS_USERNAME`, `GRAMPS_PASSWORD`) instead of silently falling back to demo credentials — prevents users unknowingly connecting to `demo.grampsweb.org`
- `tests/conftest.py` sets demo env vars via `os.environ.setdefault()` in a `pytest_configure()` hook (fires before collection/imports so `lru_cache` is never polluted); prints a targeting banner showing which server tests will run against

### Added
- `TestSettingsValidation.test_missing_env_vars_raises` in `test_tool_annotations.py`: asserts fail-loud behavior without network
- CI Test step now has explicit `env:` block with demo credentials for visibility

### Removed
- `test-sweep` Makefile target: redundant since artifact cleanup is automatic via 4-layer chain (pre-test sweep → fixture teardown → `pytest_sessionfinish` → atexit)

## 2026-03-11 (Resilient Recent Changes)

### Fixed
- `test_get_recent_changes_real_api` no longer fails when all recent transactions are deletions — assertion now accepts either gramps IDs (e.g., `I0001`) or `(deleted)` annotation
- `_format_recent_changes` in `analysis.py` shows deleted objects as `abc123456789... (deleted)` instead of raw hex handles
- Numeric `obj_class` codes (e.g., `5`) in transaction history are now resolved to names (`Place`) before display

### Added
- `normalize_obj_class()` in `utils.py`: converts Gramps internal numeric class codes (0–9) to canonical string names; passes string names through unchanged
- `_CLASS_TO_API_CALL` dispatch dict in `utils.py` replaces the 9-branch `if/elif` chain in `get_gramps_id_from_handle`
- 8 unit tests for `normalize_obj_class` in `tests/test_utils.py::TestNormalizeObjClass`
- 5 unit tests for `_format_recent_changes` in `tests/test_handlers.py::TestFormatRecentChanges`

## 2026-03-11 (Harden Test Artifact Sweep)

### Fixed
- `sweep_test_artifacts()` now finds and removes orphaned events and citations — added `event` (filter: `description ~ "MCP_TEST_"`) and `citation` (filter: `page ~ "MCP_TEST_"`) to `_SWEEP_GQL_FILTERS` in `tests/conftest.py`
- Families (which have no text field) are now swept via a person→family cascade: after finding test persons via GQL, their `family_list` handles are added to the delete queue
- All event creation calls in `tests/test_data_management.py` now include a `description` field with the `MCP_TEST_` prefix, making them discoverable by the sweep
- All citation creation calls in `tests/test_data_management.py` now include the `MCP_TEST_` prefix in the `page` field

### Added
- `_paginated_gql_query()` helper in `tests/conftest.py`: loops through pages until exhausted, ensuring the sweep catches all orphans even when artifact count exceeds a single page

## 2026-03-11 (Sweep Notes Fallback)

### Fixed
- `sweep_test_artifacts()` no longer emits a server-error warning for notes.
  The Gramps Web demo server's GQL engine returns 500 for any note query.
  Removed `note` from `_SWEEP_GQL_FILTERS`; added `_sweep_notes_fallback()`
  which lists all notes via `GET /notes/?pagesize=200` and filters client-side
  for the `MCP_TEST_` prefix, handling the `StyledText` dict wrapper.

## 2026-03-11 (Cleanup Infrastructure)

### Added
- `pytest_sessionfinish` hook in `tests/conftest.py`: sweeps `MCP_TEST_` artifacts after every pytest run, unconditionally — even when only unit tests ran or fixture teardown missed some entities. Acts as the final safety net in the 4-layer cleanup chain (pre-test sweep → registry teardown → session finish → atexit).

### Fixed
- Import ordering lint violation (`I001`) in `tests/conftest.py`: moved `import pytest` before local imports to satisfy ruff isort rules.

## 2026-03-11 (Sprint A — MCP Best Practices)

### Added
- 28 MCP Server Design rules (MCP-1 through MCP-28) added to CLAUDE.md covering: tool naming, descriptions, error handling, resources, transport/logging, security, performance, and testing
- `tools/_errors.py`: single source of truth for tool error handling — `McpToolError` exception and `raise_tool_error(-> NoReturn)` helper (MCP-8, MCP-10)

### Fixed
- Tool errors now propagate as exceptions so the MCP SDK sets `isError=True` on responses, allowing the LLM to distinguish errors from valid data (MCP-8)
- `load_resource()` now raises `FileNotFoundError`/`OSError` instead of returning error strings (MCP-13)
- `logging.basicConfig` explicitly sets `stream=sys.stderr` — required for stdio transport (MCP-15)
- HTTP server default host changed from `0.0.0.0` to `127.0.0.1`; configurable via `GRAMPS_MCP_HOST`/`GRAMPS_MCP_PORT` env vars (MCP-20)
- ~25 bare `except Exception: continue/pass` blocks across 13 handler files upgraded to log at `warning` level (MCP-11)
- Hardcoded tool count `19` removed; all references now use `len(TOOL_REGISTRY)` (MCP-6)
- Version synced: `src/gramps_mcp/__init__.py` bumped from `0.1.0` to `1.1.0` to match `pyproject.toml`
- Deleted dead `tools.py` re-export shim
- Error-case tests updated to use `pytest.raises(McpToolError)` instead of asserting on return text

## 2026-03-11 (Feature Gaps Sprint)

### Added

- `get_type` tool now supports all 9 entity types: event, place, source, citation, note, media, repository (was person/family only) — added 7 `@with_client` handler functions and `_GET_TOOL_DISPATCH` dispatch dict in `search_details.py`
- `delete_type` tool: deletes any of the 9 entity types by handle; uses `DELETE_API_CALLS` dispatch dict mapping type → API endpoint; added `DeleteParams` model
- `create_tag` tool: creates or updates tags (name, color, priority) via POST/PUT `tags/` endpoint
- `find_tags` tool: lists all tags in the tree as a formatted markdown list with handle and color
- `list_mode` parameter on all create/update tools: `"merge"` (default, existing behavior) or `"replace"` to overwrite list fields instead of appending; field is popped from payload before Gramps API call so it stays transparent to the upstream API
- stdio transport now serves `gql://documentation` and `gramps://usage-guide` resources via `list_resources`/`read_resource` handlers (previously HTTP-only via FastMCP decorators)
- Integration tests for all new features: `TestListModeReplace`, `TestDeleteTypeTool`, `TestCreateTagTool`, 7 new `get_type` tests for each newly-supported entity type

### Changed

- Tool count: 16 → 19 (`delete_type`, `create_tag`, `find_tags`)
- `GetEntityType` enum extended from 2 to 9 values (all entity types)
- CLAUDE.md: updated MCP coverage table, removed architectural limitation note for `list_mode`

## 2026-03-11

### Added

- Complete Gramps Web API reference in CLAUDE.md: all endpoints (entity CRUD, analysis, reports/export, utility), query parameters (extend, profile, sort, gql, dates), full data models with JSON examples for all 10 entity types and sub-objects (Date, EventReference, ChildReference, MediaReference, PlaceReference, etc.), GQL quick-reference, and current MCP coverage gap analysis

### Fixed

- Corrected 10 mypy type errors across 5 files: `str | None` param and return types in `event_handler.py` and `data_management.py`, `BaseModel | None` return in `api_mapping.py`, `float` annotation for `sleep_interval` in `analysis.py`, and None guard in `find_type_tool`
- Fixed Python 3.10 f-string backslash incompatibility in `tests/test_analysis.py` (4 occurrences) by extracting `split('\n')` calls to variables
- Auto-formatted 15 files with `ruff format` (trailing commas, whitespace)

### Added

- CI pipeline with linting, type checking, and multi-version test matrix
- Test coverage measurement with pytest-cov (branch coverage)
- Dependency security scanning with pip-audit in CI
- mypy pre-commit hook for local type checking
- Makefile with standard targets (install, lint, test, audit, clean, ci)
- Copyright and license notices to all source files

### Changed

- Migrated pytest config from pytest.ini to pyproject.toml
- Config initially fell back to demo instance defaults when env vars are unset (superseded by fail-loud behavior in 2026-03-12)

## [1.1.0]

### Added

- GitHub Container Registry (GHCR) publishing support (#12)

### Fixed

- Person event reference update merging (#10, #9)
- Overly permissive regex ranges in emoji detection (#3)
- Incomplete URL substring sanitization (#2)
- GitHub Actions Docker build failures (#13)

### Changed

- Optimized Docker builds for development and release (#14)
- Updated OpenWebUI instructions to use mcpo proxy approach (#18)

## [1.0.0]

### Added

- 16 MCP tools for genealogy research and management
- Smart search with Gramps Query Language (GQL)
- Full-text search across all record types
- Create/update operations for all entity types
- Tree analysis (descendants, ancestors, recent changes)
- JWT authentication with automatic token refresh
- Docker and standalone deployment options
- MCP resources: GQL documentation, usage guide
- Support for Claude Desktop, OpenWebUI, Claude Code
- Pre-commit hooks (ruff, file length, copyright, emoji check)
- Comprehensive integration test suite
