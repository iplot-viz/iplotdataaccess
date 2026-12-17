# iplotDataAccess

Data access for IDV components (MINT, iplotlib, ...): one interface to read signals from CODAC
UDA, IMAS, CSV files and pyuda servers.

`iplotDataAccess` provides:

- `DataAccess`: reads a data sources configuration file, connects to each data source and sends
  each request to the data source it names;
- one data source class per type: `CODAC_UDA`, `IMAS`, `CSV` and `PYUDA`;
- `DataObj` and `DataEnvelope`: the data returned (x and y arrays, units, error code);
- live CODAC UDA data, received as server-sent events;
- export of CODAC UDA data to Parquet or HDF5 files.

## Requirements

- Python >= 3.9 (CI runs on Python 3.11, on Linux and Windows)
- `iplotLogging >= 1.2.2`, `pandas >= 2.2.0`, `cachetools`, `requests`, `sseclient-py`, `pyarrow`,
  `h5py`. The full list, with versions and optional extras, is in [pyproject.toml](pyproject.toml).
- Each data source type has its own requirements:

| Type        | Needs                                                                                     |
|-------------|-------------------------------------------------------------------------------------------|
| `CODAC_UDA` | The CODAC UDA client module `uda_client_reader`. It is not installed with this package.  |
| `IMAS`      | The `imas` extra (`imas-python >= 2.0`).                                                  |
| `PYUDA`     | The `pyuda` extra (`uda`, `uda-mast`).                                                    |
| `CSV`       | Nothing more.                                                                             |

A type whose module cannot be imported is logged as an error and left out; the other types still
work.

## Installation

From PyPI:

```bash
pip install iplotDataAccess
pip install "iplotDataAccess[imas]"      # with an extra
```

| Extra    | Installs                                                                      |
|----------|-------------------------------------------------------------------------------|
| `imas`   | `imas-python >= 2.0`, `PyYAML >= 6.0.1`, `keyring`                            |
| `imaspy` | Same as `imas` (old name).                                                    |
| `pyuda`  | `uda >= 2.9.2`, `uda-mast`                                                    |
| `test`   | `pytest >= 6.0`, `pytest-cov`, `PyYAML >= 6.0.1`, `imas-python[netcdf] >= 2.0` |

From source, with test dependencies:

```bash
git clone https://github.com/iplot-viz/iplotdataaccess.git
cd iplotdataaccess
pip install -e ".[test]"
```

## Package layout

```
iplotDataAccess/
├── dataAccess.py          # DataAccess
├── appDataAccess.py       # AppDataAccess: one DataAccess shared by an application
├── dataSource.py          # DataSource, base class of the data source types
├── dataCommon.py          # DataObj, DataEnvelope, DataType
├── data_sources.cfg       # the data source types and the classes that implement them
├── udaAccess.py           # CODAC_UDA (UdaAccess)
├── imasAccess.py          # IMAS (IMASDataAccess), with imasUtils.py, simdbAccess.py, localPulseAccess.py
├── csvAccess.py           # CSV (CsvAccess)
├── pyudaAccess.py         # PYUDA (PyudaAccess)
├── realTimeStreamer.py    # live data (CODAC_UDA)
├── nestedDatatype.py      # fields of structured CODAC UDA variables
├── dataHandling/exportData/   # export of CODAC UDA data to Parquet or HDF5
└── tests/                 # a sample configuration and CSV pulse, and more tests
tests/                     # the test suite
```

## Quick start

The repository has a sample CSV pulse, `iplotDataAccess/tests/csv/ITER/MCTB-TEST/data_111.csv`.
From the root of a source checkout, write this configuration to `mydatasources.cfg`:

```json
{
    "mycsv": {
        "type": "CSV",
        "path": "iplotDataAccess/tests/csv/ITER",
        "default": true
    }
}
```

Then:

```python
from iplotDataAccess.dataAccess import DataAccess

da = DataAccess()
da.load_config()                       # finds ./mydatasources.cfg

d = da.get_data("mycsv", pulse="ITER:MCTB-TEST/111", varname="VAR1", tsS=0, tsE=2)
print(d.errcode, d.xunit)              # 0 s
print(d.xdata)                         # [0.  1.  1.1 1.5 2. ]
print(d.ydata)                         # [10 11 12 12 12]
```

## Configuration

### Data sources file

`DataAccess.load_config(conf_file=None)` reads the first of these files that can be opened:

1. `conf_file`, if given;
2. the file named by the `IPLOT_SOURCES_CONFIG` environment variable;
3. `mydatasources.cfg` in the current directory.

A file that opens but is not valid JSON is not skipped: `load_config` returns `False`.

The file is a JSON object with one entry per data source. The key is the name of the data source,
used in every request:

```json
{
    "codacuda": {"type": "CODAC_UDA", "host": "<UDA server host>", "port": 3090, "default": true},
    "imas":     {"type": "IMAS"},
    "mycsv":    {"type": "CSV", "path": "/data/csv"},
    "mast":     {"type": "PYUDA"}
}
```

When the file is loaded:

- an entry whose `type` is unknown, or whose module could not be imported, is skipped with a warning;
- `IMAS` sources are not connected: each request opens the pulse it names;
- the other sources connect. One that fails is left out, and its name is added to `da.unconnected`;
- the default data source is the first with `"default": true`, otherwise the first one loaded;
- `load_config` returns `True` if at least one data source is available.

`DataAccess(source_types=["CSV"])` loads only the given types, and
`DataAccess(leave_unconnected=["codacuda"])` does not try to connect the given names (a connection
that fails can take a long time). The old type name `IMASPY` is read as `IMAS`, with a warning.

Settings for every type:

| Key                | Meaning                                                                          |
|--------------------|----------------------------------------------------------------------------------|
| `type`             | `CODAC_UDA`, `IMAS`, `CSV` or `PYUDA`. Required.                                 |
| `default`          | `true` for the default data source.                                              |
| `controlsmetadata` | URL of a controls metadata REST server, read by `get_hmi_var_dict()` (`<url>/variable_hmi`). |

`CODAC_UDA`:

| Key                    | Default | Meaning                                                                    |
|------------------------|---------|----------------------------------------------------------------------------|
| `host`, `port`         |         | UDA server.                                                                |
| `rturl`                | `https://controls.iter.org/dashboard/backend/sse` | Server of the live data.         |
| `cache_size`           | `300`   | Number of request results kept in memory.                                  |
| `variable_group_limit` | not set | `get_var_dict(..., path=...)` splits folders holding more variables than this. |
| `uda_for_export`       | not set | Host of another UDA server (same port), kept as `uda_for_export` for applications that export data. |

`IMAS`:

| Key                    | Default | Meaning                                                                    |
|------------------------|---------|----------------------------------------------------------------------------|
| `populate_pulse_table` | `false` | `true`: `get_pulses_df` lists the SIMDB simulations and the pulses of `pulse_list_folder`. |
| `simdb_url`            | `https://simdb.iter.org/scenarios/api/v1.2/simulations` | SIMDB list of simulations. |
| `simdb_metadata_url`   | `https://simdb.iter.org/scenarios/api/v1.2/simulation/{uuid}` | SIMDB metadata of one simulation. |
| `simdb_user`, `simdb_password` | login name, not set | SIMDB credentials. Without a password, the keyring (service `iplotDataAccess_simdb`) is tried, then the user is asked. |
| `pulse_list_folder`    | not set | Absolute path of a folder searched for IMAS data (`master.h5`, `*.nc` or `*.tree` files). |

If the SIMDB certificate cannot be verified, set `REQUESTS_CA_BUNDLE` (read by `requests`) to the
CA bundle.

`CSV`:

| Key              | Default | Meaning                                                  |
|------------------|---------|----------------------------------------------------------|
| `path`           |         | Folder of the CSV files.                                 |
| `pulse_location` | `ITER`  | Location used in the pulse names of `get_pulses_df`.     |

A CSV file has a `Time` column and one column per variable. A unit can follow the name, in
parentheses: `VAR_A (V)`.

`PYUDA`:

| Key               | Default         | Meaning                                              |
|-------------------|-----------------|------------------------------------------------------|
| `host`, `port`    | those of pyuda  | UDA server.                                          |
| `list_shot`       | the latest shot | Shot whose signal list fills `get_var_dict`.         |
| `pulse_list_size` | `200`           | Number of recent shots searched by `get_pulses_df`.  |
| `cache_size`      | `100`           | Number of signals kept in memory.                    |

### Environment variables

| Variable                    | Default                 | Meaning                                                    |
|-----------------------------|-------------------------|------------------------------------------------------------|
| `IPLOT_SOURCES_CONFIG`      | not set                 | Data sources file, when `load_config` gets none (see above). |
| `IMAS_HOME`                 | not set                 | IMAS: must be an existing folder to read a pulse given as `N` or `N/run`. |
| `IPLOT_DUMP_PATH`           | `~/.local/1Dtool/cache` | IMAS: folder of `pulses_df.parquet`, the SIMDB list cache, reused for 7 days. |
| `IPLOT_STREAM_READ_TIMEOUT` | `60`                    | Live data: seconds without any event before the connection is reported lost (minimum 5). |
| `MINT_GET_EXTRE`            | not set                 | CODAC_UDA with `extremities=True`: `true` builds the samples at the window edges with extra requests, instead of the server's `extSamples` option. |

Logging goes through `iplotLogging`, configured with its own variables (`IPLOT_LOG_PATH`, ...).

## Reading data

`da.get_data(name, **kwargs)` returns a `DataObj`. `name` must be a loaded data source:
`get_data(None, ...)` returns an error, not the default data source. The keyword arguments depend on
the type:

| Argument     | `CODAC_UDA` | `IMAS` | `CSV` | `PYUDA` |
|--------------|-------------|--------|-------|---------|
| `varname`    | Variable name. | IDS path, e.g. `core_profiles/profiles_1d[0]/electrons/temperature`; `ids:occurrence/path` for another occurrence. | Text contained in the name of exactly one column. | Signal name, e.g. `ip`. 1D signals only. |
| `pulse`      | `location:folder/number`; `0` is the last pulse of the folder, `-N` the N-th before. Without `pulse`, a time window. | `N` or `N/run` (opened as `imas:hdf5?user=public;pulse=N;run=run;database=ITER;version=3`, needs `IMAS_HOME`), an IMAS URI, or a file path (e.g. netCDF). Required, or `uri`. | `location:folder/number`, read from `<path>/<folder>/data_<number>.csv`. Required. | Shot, `30420` or `MAST/30420`; `0` is the latest shot, `-N` the N-th before. Required. |
| `tsS`, `tsE` | Without `pulse`: ISO 8601 (`"2022-05-04T12:30:00"`) or nanoseconds since the epoch (`"1651667400000000000"`). With `pulse`: seconds from the start of the pulse. | Time range in seconds, read with `DBEntry.get_sample`. | Bounds on the `Time` column. | Bounds in seconds. |
| `nbp`        | Number of samples asked (UDA `decSamples`), default 1000; `-1` for all. | Not used. | Not used. | At most `nbp` points, keeping every n-th one; default all. |
| Others       | `tsFormat` (`"absolute"`, default, or `"relative"`), `decType`, `extremities` (UDA `extSamples`, default `False`), `retType`: passed to the server. | `uri`: IMAS URI to open. | | |

Examples, with the configuration above (they need the server or file they name):

```python
d = da.get_data("codacuda", varname="BUIL-SYSM-COM-4503-BU:SRV6101-NSBPS",
                tsS="2022-05-04T12:30:00", tsE="2022-05-05T12:30:00", nbp=-1)
d = da.get_data("codacuda", varname="UTIL-HV-M1:TS2000-QT01",
                pulse="ITER:CWS-SCSU-BASIN-FILL-TESTS/130124", tsS="0.0", nbp=-1, tsFormat="relative")
d = da.get_data("imas", varname="core_profiles/profiles_1d[0]/electrons/temperature",
                pulse="/data/iter_scenario_53298_seq1_DD4.nc")
```

The `DataObj`:

| Attribute                | Meaning                                                                        |
|--------------------------|--------------------------------------------------------------------------------|
| `xdata`, `ydata`         | numpy arrays; empty (`[]`) after an error. CODAC_UDA `absolute` times are nanoseconds since the epoch. |
| `xunit`, `yunit`, `xlabel`, `ylabel` | As given by the data source. CSV: `xunit` is `s` and `yunit` comes from the column name. |
| `errcode`                | `0`: OK. `-1`: error. `-3` (CODAC_UDA): no data in the window.                 |
| `errdesc`                | Error message.                                                                 |
| `resolved_pulse`         | The pulse read, when `pulse` was `0` or `-N` (CODAC_UDA, PYUDA).               |
| `xtype`, `ytype`, `drank` | `DataType` of the x and y data, and rank (CODAC_UDA).                         |

Errors are reported in `errcode` and `errdesc`, e.g. `Invalid data source name <name>`. Exceptions
raised inside a data source are not caught: a CSV file that does not exist raises
`FileNotFoundError`.

`da.get_envelope(name, **kwargs)` takes the same arguments and returns a `DataEnvelope`, with
`xdata`, `ydata_min`, `ydata_max`, `ydata_avg` and the same units and error attributes:

| Type        | Envelope                                                               |
|-------------|------------------------------------------------------------------------|
| `CODAC_UDA` | Computed by the server (`decType=env`).                                |
| `PYUDA`     | Min, max and mean of `nbp` buckets (default 1000), computed locally.   |
| `IMAS`      | Placeholder: the data, with min and max at data - 0.5 and data + 0.5.  |
| `CSV`       | Not supported (`TypeError`).                                           |

## API reference

`DataAccess`, in `iplotDataAccess.dataAccess`:

| Name                                                 | Description                                                  |
|------------------------------------------------------|--------------------------------------------------------------|
| `DataAccess(source_types=None, leave_unconnected=())` | Loads the classes of the data source types (see Configuration). |
| `load_config(conf_file=None)`                        | Loads and connects the data sources; `True` if at least one is available. |
| `load_config_file(path)`                             | Same, for this file only; raises `OSError` if it cannot be opened. |
| `get_data(name, **kwargs)`                           | Returns a `DataObj` (see Reading data).                      |
| `get_envelope(name, **kwargs)`                       | Returns a `DataEnvelope`.                                    |
| `get_archive_window(name, **kwargs)`                 | CODAC_UDA: raw data, at most `nbp` samples (default 100 000); if the server refuses that many, an envelope of `env_nbp` points (default 1920). Other types: as `get_data`. `name=None` uses the default data source. |
| `get_data_source(name)`                              | The data source object, `None` if unknown; `name=None` gives the default one. |
| `get_default_ds_name()`                              | Name of the default data source.                             |
| `get_connected_data_source_names()`, `get_connected_data_sources()` | Connected data sources, by name (default first) or as objects. |
| `ds_list`, `unconnected`                             | Loaded data sources (`{name: object}`), and names of those not connected. |
| `clear_cache()`                                      | Empties the caches of the connected data sources.            |
| `start_subscription(name, params=[varnames])`        | CODAC_UDA live data: receives the samples of `varnames` from `rturl` until `stop_subscription`. It blocks: call it from a worker thread. Other types only log a warning. |
| `get_next_data(name, varname)`                       | Next received `DataObj` of `varname`; `errcode == -1` when none is waiting. |
| `stop_subscription(name)`                            | Stops the live data.                                         |
| `DataAccess.get_supported_data_source(source_types=None)` | `{type: class}` of the types in `data_sources.cfg` whose module imports. |

`AppDataAccess`, in `iplotDataAccess.appDataAccess`, holds one `DataAccess` for a whole
application:

| Name                                                                    | Description                    |
|-------------------------------------------------------------------------|--------------------------------|
| `AppDataAccess.initialize(config_file=None, source_types=None, leave_unconnected=())` | Creates the `DataAccess` on the first call, then calls `load_config(config_file)`; returns its result. |
| `AppDataAccess.get_data_access()`                                       | The `DataAccess` (`None` before `initialize`). |
| `AppDataAccess.is_configured()`                                         | Result of the last `initialize`. |

Data source objects, from `da.get_data_source(name)`. The arguments depend on the type; see its
class:

| Method                              | Description                                                      |
|-------------------------------------|------------------------------------------------------------------|
| `get_pulses_df(...)`, `search_pulses_df(text)` | pandas DataFrame of the pulses. Columns: CODAC_UDA `Pulse, Time From, Time To, Duration, Status, Description`; CSV `pulseId, Status`; PYUDA `Pulse, Run`; IMAS `alias, ip, b0, workflow, date, description, uuid, dashboard_link, imas_uri, source`. |
| `get_pulse_info(...)`               | Information on one pulse (`None` for CSV).                       |
| `get_var_dict(...)`, `get_cbs_dict(...)` | Variables as a nested dict of folders.                      |
| `get_var_fields(...)`               | Fields, type and description of a variable (CODAC_UDA, PYUDA).   |
| `get_hmi_var_dict(refresh=False)`   | Variables of the `controlsmetadata` server: `{name: {description, units, type}}`; `{}` without one. |
| `connect()`, `is_connected()`, `clear_cache()` |                                                       |
| `add_pulse_info(...)`, `update_pulse_info(...)` | CODAC_UDA: creates or updates a pulse. Needs the `uda_client_writer` module (`is_write_capable()`). |

Other modules:

| Name                                          | Description                                                     |
|-----------------------------------------------|-----------------------------------------------------------------|
| `dataCommon.DataObj`, `DataEnvelope`, `DataType` | Returned data, and data types.                               |
| `dataCommon.DataEnvelopeException`            | Raised by `DataEnvelope.set_y_data` when min, max and avg differ in length. |
| `dataSource.DataSource`                       | Base class of the data source types. A subclass must set `source_type`. |
| `dataSource.DS_CODAC_TYPE`, `DS_IMAS_TYPE`, `DS_CSV_TYPE`, `DS_PYUDA_TYPE` | The type names.                    |
| `dataHandling.exportData.exportData.connectUDA(host, port=3090)` | Connection used by `generateData`.            |
| `dataHandling.exportData.exportData.generateData(logfile, conn, csvfile, formatType, startTime, endTime, outputFolder, ...)` | Exports the variables listed in `csvfile` (`name,description` rows) between `startTime` and `endTime` (nanoseconds) to the file `outputFolder`: Parquet if `formatType` is `"parquet"`, otherwise HDF5. Returns `(ok, message)`. Needs `uda_client_reader`. |

The package version is available as `iplotDataAccess.__version__`.

## Running the tests

```bash
pip install -e ".[test]"
pytest --cov=iplotDataAccess
```

- Tests that need `uda_client_reader` or `imas` are skipped when the module is missing.
- The IMAS netCDF tests download a sample file from Zenodo into `IPLOT_TEST_DATA_CACHE` (default
  `~/.cache/iplotdataaccess-tests`), and are skipped without network access.
- `PYUDA_LIVE_TESTS=1` also runs the pyuda tests against a live server.
- `pytest` runs `tests/` only (`testpaths` in [pyproject.toml](pyproject.toml)). Run the tests of
  `iplotDataAccess/tests/` with `pytest iplotDataAccess/tests`; some of them need ITER servers.

`iplotLogging` writes its log file under `~/.local/1Dtool/logs` by default; set `IPLOT_LOG_PATH`
to write it elsewhere.

## Contributing

1. Fork the repository.
2. Create your feature branch: `git checkout -b my-new-feature`
3. Commit your changes: `git commit -am 'Add some feature'`
4. Push to the branch: `git push origin my-new-feature`
5. Open a pull request against `develop`.

## License

MIT
