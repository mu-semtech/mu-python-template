# Changelog

All notable changes to this template are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.0-beta.4] - 2026-11-30

When upgrading from 1.x, the changes of the 2.0.0 betas below apply as well, most notably the port from Python 2.7 to Python 3 in 2.0.0-beta.1.

### Breaking
- The base image is `python:3.13-slim` (was `tiangolo/meinheld-gunicorn:python3.8`). gcc and g++ are installed, other system libraries can be installed with an `on-build.sh`.
- The meinheld server was replaced by gunicorn with threaded (`gthread`) workers. Some environment variables of the meinheld-gunicorn-docker image (e.g. `MODULE_NAME`, `APP_MODULE`, `GUNICORN_CONF`, `WORKERS_PER_CORE`, `MAX_WORKERS`) are no longer supported, as far as we know they weren't used. Use `WEB_CONCURRENCY`, `HOST`, `PORT`, `BIND` and `GUNICORN_CMD_ARGS` instead.
- Logs are written to stdout only, the `/logs` directory is no longer used.
- `validate_json_api_content_type` and `validate_resource_type` raise a `BaseHTTPException` instead of returning an error response. Returning their result from a route keeps working.
- An unsupported `LOG_LEVEL` raises an error at startup.
- The deprecated `update_modified` helper was removed.

### Added
- `BaseHTTPException`, raise it anywhere in a request handler to return a JSON:API error response.
- Keyword-only `sudo` and `scope` arguments for `query` and `update`. Sudo queries are only allowed when the container sets `ALLOW_MU_AUTH_SUDO` and raise a `RuntimeError` otherwise. `DEFAULT_MU_AUTH_SCOPE` sets a fallback scope.
- The `mu-auth-allowed-groups` and `mu-auth-used-groups` headers returned by mu-authorization are forwarded to the client, and the resolved groups are reused for subsequent queries within the same request.
- `sparql_escape_decimal`, also used by `sparql_escape` for `decimal.Decimal` values.
- `on-build.sh` support to run custom commands (e.g. installing system libraries) during the image build, in line with the other templates.
- `DEV_SERVER=gunicorn` to run the production server with live-reloading in development mode.
- `app.before_first_request` is provided again for services written against older Flask versions (deprecated).
- `PRINT_DEPRECATION_WARNINGS` to control the deprecation warnings logged by the template.
- arm64 images are built for all releases, `latest` and feature branches.
- `.dockerignore`.

### Changed
- `query` and `update` execute on a copy of `helpers.sparqlQuery` and `helpers.sparqlUpdate`, making them thread-safe. Configuration set on those objects still applies to every query.
- `update` returns the SPARQLWrapper `QueryResult`.
- Dependencies are pinned (Flask 3.1, SPARQLWrapper 2.0, rdflib 7.6, gunicorn 26.2) and installed with uv.

### Deprecated
- Using `helpers` and `sparql_escape` without importing them. A warning is logged on first use.
- `app.before_first_request`, run startup code at the top level of your `web.py` instead.

### Fixed
- `sparql_escape` escapes `True` and `False` as `xsd:boolean` instead of `xsd:integer`.
- `validate_resource_type` compared strings by identity, which could reject valid resource types.
- `validate_json_api_content_type` crashed on requests without a `Content-Type` header.
- `query` and `update` can be used outside of a request (e.g. on startup or in a background thread).

## [2.0.0-beta.3] - 2025-05-09

### Added
- `LOG_SPARQL_ALL` to control the logging of executed queries, and `LOG_SPARQL_QUERIES` and `LOG_SPARQL_UPDATES` to control read and update queries separately.
- Failing queries are logged.
- Startup errors are logged with a full stack trace.

### Changed
- Development mode starts the Flask development server via `flask run`.
- `MODE` is set to `production` explicitly, and compared safely.
- Woodpecker configuration updated to v3.

### Fixed
- Type check of `sparql_escape_float`.
- Installing the requirements of the service on startup in development mode.

## [2.0.0-beta.2] - 2023-03-27

### Added
- Install the requirements of the service on startup in development mode.

### Changed
- The helper documentation in the README is generated from the docstrings (`README.py`).
- Builds moved from Drone to Woodpecker.

### Deprecated
- `update_modified`.

## [2.0.0-beta.1] - 2022-05-06

### Breaking
- Ported to Python 3 (Python 3.8), was Python 2.7.
- Production runs on gunicorn with meinheld workers, based on the `tiangolo/meinheld-gunicorn` image, with 1 worker by default (`WEB_CONCURRENCY`).
- The unused `verify_string_parameter` helper was removed.

### Added
- JSON:API compliant error responses with the `application/vnd.api+json` content type.
- The `MU-SESSION-ID`, `MU-CALL-ID`, `MU-AUTH-ALLOWED-GROUPS` and `MU-AUTH-USED-GROUPS` headers are passed on to SPARQL queries.
- `MU_SPARQL_TIMEOUT`.
- The template `logger` is exposed and documented, `log` accepts multiple arguments.
- `/app` is added to the `PYTHONPATH`.

### Fixed
- Escape helpers: strings are escaped with triple quotes, `<` and `>` are escaped in URIs, timestamps keep their (sub)second precision.
- `validate_json_api_content_type` checks the content type header.

## [1.0.0] - 2018-05-06

Initial release: a Flask based template on Python 2.7 with helpers for SPARQL queries and updates, SPARQL escaping, logging to stdout and file, and live-reloading in development mode.

[2.0.0-beta.4]: https://github.com/mu-semtech/mu-python-template/compare/v2.0.0-beta.3...v2.0.0-beta.4
[2.0.0-beta.3]: https://github.com/mu-semtech/mu-python-template/compare/v2.0.0-beta.2...v2.0.0-beta.3
[2.0.0-beta.2]: https://github.com/mu-semtech/mu-python-template/compare/v2.0.0-beta.1...v2.0.0-beta.2
[2.0.0-beta.1]: https://github.com/mu-semtech/mu-python-template/compare/v1.0.0...v2.0.0-beta.1
[1.0.0]: https://github.com/mu-semtech/mu-python-template/releases/tag/v1.0.0
