# Changelog

The version scheme follows the other IFDD repositories: `YY.MM.XY`, X is the
variant (0 development/demo, 1 first production variant, …), Y the attempt;
releases before 26.11.11 followed `YY.MM.N`.

## [26.12.14] - 2026-12-31

- Version aligned across all ifdd-de repositories (26.12.14).
- `ifdd_ts_api_version` and `ifdd_ts_core_version` 26.12.14.
- CI: apt no longer reads the Microsoft packages of the runner image, which
  sometimes answer 403; downloads are tried again.
- Needs ifdd-ts-core 26.12.14 with FastAPI 0.170 and uvicorn 0.58.

## [26.12.13] - 2026-12-31

- Version aligned across all ifdd-de repositories (26.12.13).
- `ifdd_ts_api_version` and `ifdd_ts_core_version` 26.12.13.

## [26.12.12] - 2026-12-13

- Version aligned across all ifdd-de repositories (26.12.12).
- Version scheme in the texts: `YY.MM.XY` (before `YY.MM.N`).
- New shared variable `ifdd_unit_url`, written as `IFDD_UNIT_URL`: ts-core
  converts a value into the unit of the bounds of its property with the
  unit service. An installation with ts-api needs a unit instance, and the
  unit host in `ifdd_proxy_internal_hosts`.
- Existing instances keep their `.env` (skip list): add `IFDD_UNIT_URL` there;
  `ifdd-meta update` names it as a new setting.

## [26.12.11] - 2026-12-11

- Version aligned across all ifdd-de repositories (26.12.11).
- `ifdd_ts_api_version` and `ifdd_ts_core_version` 26.12.11 (ifdd-ts-core with
  FastAPI 0.167).
- `.gitignore`: `wheels/*.whl`; only the placeholder of `wheels/` is versioned.

## [26.11.11] - 2026-11-24

- Version aligned across all ifdd-de repositories: `ifdd_ts_api_version` and
  `ifdd_ts_core_version` 26.11.11 (ifdd-ts-core 26.11.11 has no code changes).
- CI: GitHub Actions pinned to commit SHAs (version as comment),
  `persist-credentials: false` on every checkout; the same in the workflows of
  the instance.

## [26.11.2] - 2026-11-18

- Instance version 26.11.2; the instance still requires `ifdd-ts-core`
  26.11.1 (`ifdd_ts_core_version`), which has no changes.
- Documentation: `ifdd-ts-core` is on PyPI; `wheels/` is needed only for an
  unreleased build. The template CI comment says why it still installs
  ts-core from its `main` branch.

## [26.11.1] - 2026-11-14

- Documentation: the architecture diagram in `docs/en` and `docs/de` is
  PlantUML instead of Mermaid, so it also renders in PDF builds. The Sphinx
  project of the full documentation needs `sphinxcontrib-plantuml`, Java and
  Graphviz instead of `sphinxcontrib-mermaid`. `tests/docs/get_plantuml.sh`
  downloads the pinned PlantUML jar (1.2026.10) for `tests/check_docs.py`; the
  template CI installs Java and Graphviz.
- `ifdd_ts_api_version` and `ifdd_ts_core_version` 26.11.1.

## [26.10.3] - 2026-10-30

- `ifdd_ts_api_version` and `ifdd_ts_core_version` 26.10.3: ifdd-ts-core
  26.10.3 with FastAPI 0.162.0. The instance needs that release on PyPI or
  its wheel in `wheels/`.
- Documentation check: Sphinx 9.2.0 (`tests/docs/requirements.txt`).
- Upgrade: `cruft update`, then rebuild the image and recreate the container.

## [26.10.2] - 2026-10-22

First version.

- Template of the time series API on `ifdd-ts-core`: image `python:3.14-slim`
  as user `tsapi`, read-only container, route `Host && PathPrefix` on the host
  of Grafana with the proxy's security headers, networks of the proxy and of
  ingest.
- `.env` without secrets; pre-generation hook checks path, URL, roles (no
  dot), networks and realm.
- Documentation `docs/en`, `docs/de`.
