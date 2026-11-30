# SQL Tabs

Rich desktop SQL client and editor with a Vim mode, query result grids, inline
charts, and Markdown-annotated SQL "documents". Built on Electron.

> **This fork** has been modernized and focused on **PostgreSQL**. It runs on a
> current Electron (31) and Node.js (18+/22), uses the pure-JS `pg` driver (no
> native build step), and adds **autosave / session restore** so open tabs and
> unsaved work survive a crash, freeze, or quit. The other database backends
> from upstream (MySQL, MS SQL, Cassandra, Firebase) have been removed.

## Supported databases
- Sednai **PG-XZ**
- **PostgreSQL**
- **Amazon Redshift** (use a `redshift://` connection string)
- **IVOA TAP / ADQL** services such as the **ESA Gaia archive** - query
  astronomical catalogs over HTTP with ADQL (use `gaia://`, `gaiapre://`,
  `tap://` or `taps://`; see [Gaia / IVOA TAP](#gaia--ivoa-tap-archives) below)
- **AlaSQL** - a small in-process SQL engine used for scratch/`about:` tabs

## Supported platforms

- Linux
- macOS
- Windows (not tested)

## Features

- Multi-tab SQL editor (Ace) with an optional **Vim** keybinding mode
- Schema-aware **autocompletion**, on demand with **Ctrl+Space**; the schema of a slow
  archive is cached between sessions so completion works immediately at startup
- Result grids with lazy rendering, sorting, and CSV/JSON export - including
  `--- csv <file>` / `--- json <file>` block markers that **save results to disk**
- **Charts** rendered inline with [c3.js](https://c3js.org) (see below)
- **Cross-tables**, raw **CSV** view, and **Markdown** documentation blocks
- **Object / database info** browser (tables, columns, indexes, constraints,
  functions, triggers, …), compatible with PostgreSQL 10 → current; on TAP
  services it browses **schemas → tables → columns** from the service's
  **tableset** metadata (`GET <tap>/tables`), falling back to `TAP_SCHEMA`
- **Share** a result (CSV + query) to a Nextcloud/ownCloud public folder, with a
  local **shared-queries history** (see below)
- Query **history**, and a persistent **Vim** command/search history
- **SSH tunneling** to reach databases behind a bastion host; dead tunnels are
  detected and rebuilt on next use
- **Reconnection awareness**: when a connection drops (network, server restart,
  an external `ssh -L` tunnel dying), the next query reconnects and a
  non-blocking notice warns that the new backend session has no `SET` GUCs,
  `search_path`, temp tables or open transaction
- **Autosave & session restore** - open tabs and unsaved editor content are
  persisted to `~/.sqltabs/session.json` and restored on the next start



## Connecting

Enter a connection string in the tab's connection bar (`Ctrl/Cmd+L`):

```
postgres://user:password@host:5432/dbname
redshift://user:password@host:5439/dbname
```

- A trailing `--- alias` is shown as the tab label, e.g.
  `postgres://localhost/app --- local app`.
- **SSH tunnel:** prefix with an `ssh://` hop separated by `|`:
  `ssh://user@bastion | postgres://user@db-host:5432/dbname`
  (uses `~/.ssh/id_rsa`, or `?identity_file=...` on the ssh part).
- Passwords can be saved (encrypted) in `~/.sqltabs/config.json`.

## Gaia / IVOA TAP archives

Besides SQL databases, SQL Tabs can query any
[IVOA **TAP**](https://www.ivoa.net/documents/TAP/) (Table Access Protocol)
service that speaks **ADQL** over HTTP - most notably the **ESA Gaia archive**.
Results are fetched as CSV so values arrive as exact text, which matters because
Gaia `source_id` is a 64-bit integer that JSON's doubles would corrupt.

### Connection strings

| Connection string | Endpoint |
|-------------------|----------|
| `gaia://` | ESA Gaia archive (`gea.esac.esa.int`), anonymous |
| `gaia://<username>` | ESA Gaia archive, **authenticated** (password prompted) |
| `gaiapre://` / `gaiapre://<username>` | ESA Gaia **pre-release** archive (`geapre.esac.esa.int`) |
| `tap://host/path`, `taps://host/path` | any IVOA TAP service (optionally `tap://user@host/path`) |

`gaia://` and `gaiapre://` are shortcuts for the ESA endpoints; for any other
archive give the full host and TAP path, e.g.
`taps://geapre.esac.esa.int/tap-server/tap`
`tap://tapvizier.cds.unistra.fr/TAPVizieR/tap` fior Vizier.

```adql
--- a few bright Gaia DR3 sources
SELECT TOP 10 source_id, ra, dec, phot_g_mean_mag
FROM gaiadr3.gaia_source
WHERE phot_g_mean_mag < 10
ORDER BY phot_g_mean_mag
```

### Authentication

Authentication mirrors the Postgres flow: put the username in the connection
string, and the app prompts for the password (stored encrypted in
`~/.sqltabs/config.json`, never in the repo). It POSTs to the service's `/login`
endpoint for a session cookie, which is attached to every request. An
authenticated session also exposes your personal `user_table` tables (saved /
uploaded results) in `TAP_SCHEMA`.

### Notes specific to ADQL

- **Top-N** uses `SELECT TOP n ...` (not `LIMIT`).
- **String literals use single quotes** - `WHERE flag = 'false'`. Double quotes
  mean *identifiers* in ADQL, so `"false"` is read as a column name.
- **`Ctrl/Cmd+I`** browses the service like Postgres Object Info does:
  with nothing under the cursor it lists the service's **schemas**,
  `Ctrl/Cmd+I` on `schema.` lists that schema's **tables**,
  and on a table name it shows its **columns** (name, datatype, unit,
  description), falling back to a `SELECT TOP 0` probe for tables
  `TAP_SCHEMA` does not describe (e.g. your own `user_table` tables).
  The schema and table lists come from the service's **tableset** - the
  VOSI metadata document at `GET <tap>/tables?only_tables=true`, advertised
  as the `ivo://ivoa.net/std/VOSI#tables-1.1` capability - because
  `TAP_SCHEMA` is only the *published* subset. On the Gaia pre-release
  archive, for instance, `TAP_SCHEMA` omits five queryable `user_*` schemas
  entirely (`user_dr4rc3` alone holds 101 tables), and flags seven as
  `esatapplus:public="false"`; the tableset lists all of them. There is no
  `/schemas` read endpoint:
  TAP+ serves `/tap/schemas` as its admin/modify resource and answers `500`
  to ordinary users, and its `show_hidden` / `only_shared_tables` parameters
  are accepted but ignored. If the tableset cannot be fetched the app falls
  back to `TAP_SCHEMA`, and a schema published nowhere says so rather than
  showing an empty list. The document is fetched once per endpoint and user
  and shared with autocompletion, which already used it.
- **"Did you mean" hints:** when the service rejects a table name
  (`Unknown table "gaaidr4.gaia_source"`, followed by every column of the
  query as unresolved), the error starts with a one-line hint checked against
  the same tableset: a close name for a typo (`gaaidr4` → `gaiadr4`), a
  letter-case mismatch (the Gaia archive rejects `GAIADR4` although ADQL says
  names are case-insensitive), the schemas that still hold the table when a
  schema was retired, or a reminder that some schemas appear only after login.
- **Long-running queries:** the synchronous endpoint is aborted at the service's
  own short limit (an expensive `COUNT`/`JOIN` returns "Job timeout/aborted.").
  Prefix the block with [`--- async`](#sql-documents-block-directives) to run it
  through the TAP **asynchronous** (`/async`) endpoint instead, which queues the
  job server-side with a much longer allowance. `Ctrl/Cmd+B` (Break Execution)
  aborts a running async job.

### Time series (DataLink)

Per-source products such as **epoch photometry** (light curves) and **epoch
radial velocity** are not returned by an ADQL `SELECT` - they are served through
the IVOA **DataLink** protocol. 
The `--- datalink` block marker bridges the two:
it runs the block's ADQL to collect `source_id`s, then downloads the requested
DataLink product for them and renders the combined result.

```adql
--- datalink epoch_photometry "Gaia DR4_RC3" chart scatter
SELECT TOP 50 source_id
FROM user_dr4rc3.vari_long_period_variable
WHERE score_lpv > 0.9
```

- **Syntax:** `--- datalink <retrieval_type> [release] [cols=a,b,c] [render-marker]`
- **`<retrieval_type>`** - the product to fetch (case-insensitive); see the table
  of Gaia products below.
- **`[release]`** - the dataset release token, **quoted if it contains a space**.
  Defaults to `"Gaia DR3"`; the pre-release archive uses e.g. `"Gaia DR4_RC3"`.
- **`cols=a,b,c`** - keep only these columns (comma-separated, no spaces), in the
  given order. Omit to return all columns. Unknown names are ignored.
- **`upload=<table_name>`** - instead of rendering, save the fetched product as a
  `user_table.<table_name>` table (so light curves can be JOINed later), e.g.
  `--- datalink epoch_photometry "Gaia DR4_RC3" cols=source_id,g_obs_time,g_mag upload=my_lightcurves`.
- Composes with a render marker, so `--- datalink epoch_photometry "Gaia DR4_RC3"
  cols=source_id,g_obs_time,g_mag chart scatter` plots a trimmed light curve.
- **Authentication:** DataLink uses the archive's separate data-server login
  (handled automatically from your connection's saved credentials); proprietary
  releases like DR4 require an authenticated `gaia://<user>` / `gaiapre://<user>`
  connection.
- Sources are fetched individually and combined; a run is capped at 5000 sources
  (narrow the query or split it for more).

#### Gaia DataLink products

These `retrieval_type` tokens are available (verified against the Gaia DR4_RC3
pre-release archive; DR3 exposes the same products where published). ZIP-format
products are unpacked and rendered automatically.

| `retrieval_type` | Product | Format |
|------------------|---------|--------|
| `EPOCH_PHOTOMETRY` | Epoch photometry (G/BP/RP light curves) | CSV |
| `EPOCH_PHOTOMETRY_CCD` | Epoch photometry, per-CCD | CSV |
| `EPOCH_ASTROMETRY` | Epoch astrometry | CSV |
| `EPOCH_PARAMETERS_RVS_SINGLE` | RVS epoch parameters (single) | CSV |
| `EPOCH_SPECTRUM_XP` | XP epoch spectra (BP/RP) | CSV |
| `EPOCH_SPECTRUM_RVS` | RVS epoch spectra | ZIP → CSV |
| `MEAN_SPECTRUM_XP` | XP mean spectrum | CSV |
| `MEAN_SPECTRUM_RVS` | RVS mean spectrum | CSV |

The exact set depends on the release and the source; availability and naming are
defined by the archive, not by SQL Tabs - any token the service accepts will work
here. (Some products are only present for sources that have that data.)

### Saving results as a TAP user table

`--- upload <table_name>` saves a query's result back to the archive as a
`user_table.<table_name>` table, **server-side** (the query runs as an async job
and its result is promoted - no data is re-uploaded from the client). You can
then JOIN against it in later queries, exactly like the archive's web "upload"
feature.

```adql
--- upload my_bright_sample
SELECT source_id, ra, dec, phot_g_mean_mag
FROM gaiadr3.gaia_source
WHERE phot_g_mean_mag < 8
```

- The table name must start with a letter and contain only letters, digits and
  underscores.
- Requires an authenticated connection (`gaia://<user>` / `gaiapre://<user>`);
  the new table appears as `user_<user>.<table_name>`.
- The block reports the outcome as a one-row result; query the new table in a
  following block to use it.

## Sharing results

The **share** button under a result uploads the result (as `results.csv`) and its
query (`query.sql`, or `query.adql` for TAP/ADQL connections) to a
**Nextcloud/ownCloud public folder** over WebDAV.

- In Nextcloud, create a folder, share it publicly with **"Allow upload and
  editing"**, and copy the resulting link (e.g. `https://cloud.example.com/s/TOKEN`).
- The first time you share, sqltabs asks for that link (and an optional link
  password); it is saved and reused afterwards. You can change it later under
  **Settings/Share link**.
- Each share goes into a timestamped subfolder named after the connection,
  `user_server_date_time/` (TAP connections resolve their real archive host, e.g.
  `knienart_geapre.esac.esa.int_2026-06-15_143907`), and the folder link is
  **copied to your clipboard**.
- Shared queries are remembered locally in `~/.sqltabs/shared_queries.json` and can
  be browsed with **`Ctrl/Cmd+Shift+Y`** - reload one into the editor, open it in
  the browser, or copy its link.

## SQL documents: block directives

A script is split into blocks separated by lines beginning with `---`. The text
after `---` on that line selects how the block's result is rendered:

| Directive | Renders the result as |
|-----------|-----------------------|
| *(none)* | a normal result table (default) |
| `--- chart <type> [options]` | a **chart** (c3.js) |
| `--- crosstable` | a pivoted cross-table |
| `--- csv` | raw comma-separated values |
| `--- hidden` | nothing (run for side effects) |

Adding a filename - `--- csv <file>` or `--- json <file>` - also **writes that
block's result to the local path** when the query finishes (CSV uses the same
quoting as the manual export; JSON saves the block's datasets). A leading `~`
expands to your home directory and relative paths resolve against it, e.g.
`--- csv ~/gaia/pleiades.csv`. A bare `--- csv` (no filename) stays render-only.

For TAP/ADQL connections further prefixes change **how the block is executed**
rather than how it is rendered: `--- async` runs via the asynchronous `/async`
endpoint (e.g. `--- async chart line`), `--- datalink <type> [release]` retrieves
a per-source DataLink product such as epoch photometry (e.g.
`--- datalink epoch_photometry "Gaia DR4_RC3" chart scatter`), and
`--- upload <table_name>` saves the result as a `user_table` table. See
[Gaia / IVOA TAP](#gaia--ivoa-tap-archives).

You can also embed Markdown anywhere with `/** ... **/` blocks (rendered as
documentation above/below the result).

### Charts

Charts are supported with C3.js. Start a block with `--- chart <type>`; 
The **first column is the x-axis** and each remaining **numeric column is a series**.
`<type>` is any [c3 chart type](https://c3js.org/examples.html): `line`
(default), `spline`, `area`, `area-spline`, `bar`, `scatter`, `pie`, `donut`,
`gauge`, 

```sql
--- chart area-spline
SELECT n, sin(n) AS sinn, n*sin(n) AS nsinn
FROM generate_series(1, 100) n
```

```sql
--- chart donut
/** ## Top 10 relations by size **/
SELECT relname, pg_total_relation_size(oid)
FROM pg_class ORDER BY 2 DESC LIMIT 10
```

More runnable examples live in [`examples/`](examples/).

## Keyboard shortcuts (selection)

| Action | Shortcut |
|--------|----------|
| Run script | `Ctrl/Cmd+R` |
| Execute block | `Ctrl/Cmd+E` |
| Cancel running block | `Ctrl/Cmd+B` |
| Execute all blocks | `Ctrl/Cmd+Shift+E` |
| Explain block / selection | `Ctrl+Shift+X` / `Cmd+Shift+X` |
| Explain ANALYZE block / selection | `Alt+X` / `Cmd+Alt+X` |
| Auto-format block / all | `Ctrl/Cmd+K` / `Ctrl/Cmd+Shift+K` |
| Object info under cursor | `Ctrl/Cmd+I` |
| Edit connection string | `Ctrl/Cmd+L` |
| Find | `Ctrl/Cmd+F` |
| History | `Ctrl+H` / `Cmd+Y` |
| Shared queries | `Ctrl/Cmd+Shift+Y` |
| New / close tab | `Ctrl/Cmd+T` / `Ctrl/Cmd+W` |

`EXPLAIN` is inserted after any leading `--- marker` line, so `--- csv`/`--- chart`
directives keep working; the editor text itself is not modified. Note that
`EXPLAIN ANALYZE` **executes** the statement — on `INSERT`/`UPDATE`/`DELETE` the
writes happen.

## Running from source

Requires **Node.js 18+** (tested on 22) and npm. No native toolchain is needed.

```bash
git clone git@github.com:Sednai/sqltabs.git
cd sqltabs
npm install        # also compiles the JSX into build/
npm start          # launches the app (dev mode)
```

`npm run compile` rebuilds `build/` after editing files in `src/`
(`npm run compile:watch` to watch).

## Building installers

No native modules are used, so packaging is just Electron + JS - there are no
per-platform native rebuilds. Installers are produced with
[electron-builder](https://www.electron.build) into `dist/`.

**Locally on Fedora** (AppImage + rpm need no extra tooling):

```bash
npm run dist:linux        # AppImage + deb + rpm
# or only the two that need no extra tools:
npx electron-builder --linux AppImage rpm --publish never
```

```bash
sudo dnf install libxcrypt-compat dpkg fakeroot
```

The **macOS `.dmg`** can only be built on a Mac. If building rpm/deb locally is
inconvenient, build everything in CI instead (below).

**All platforms via CI** - the included GitHub Actions workflow
([`.github/workflows/build.yml`](.github/workflows/build.yml)) builds Linux
(AppImage + deb + rpm on `ubuntu-latest`), macOS (dmg on `macos-latest`) and
Windows (nsis `.exe` on `windows-latest`). Trigger it from the **Actions** tab
("build-installers" → *Run workflow*) to get the installers as downloadable
**artifacts**, or push a version tag to also publish a release:

```bash
git tag v1.3.0
git push origin v1.3.0
```

A tagged run gathers every installer and creates a **draft GitHub Release** with
them attached - review it under *Releases* and click *Publish*. This is the
easiest way to build the macOS and Windows installers without owning those
machines.

| Platform | Installers |
|----------|------------|
| Ubuntu / Debian | `.deb`, `.AppImage` |
| Fedora / RHEL | `.rpm`, `.AppImage` |
| macOS | `.dmg` (Intel x64 + Apple Silicon arm64) |
| Windows | `.exe` (NSIS) |

The macOS dmg is **unsigned** by default (first launch: right-click → *Open*).
For notarized distribution, add an Apple Developer ID certificate and signing
configuration.

## License

GPL-3.0. Original work © Aliaksandr Aliashkevich; modifications © Sednai Sàrl. See [LICENSE](LICENSE).
