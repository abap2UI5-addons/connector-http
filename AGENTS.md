# AGENTS.md

Single source of truth for agents working on **http-connector**.

Calls abap2UI5 apps of another system via HTTP: the browser talks to a consumer
system, which forwards every request through an SM59 destination to the source
system where the apps run.

## What this repository is

A **source** repository in the abap2UI5 ecosystem: humans and agents edit here,
and CI gates every change. It is installed with abapGit on both systems,
consumer and source, and depends on the
[abap2UI5](https://github.com/abap2UI5/abap2UI5) core at runtime.

The default branch is **`standard`**, not `main`. The `cloud` branch is an
unmaintained prototype from 2025-11: it has no CI; like `standard` it goes
through the core's `z2ui5_cl_ui5_util_http` (`factory_cloud`, and still its
`client_request`, which `standard` no longer calls), nothing from
the core's frozen `src/99`.

## Layout

| Path | Contents |
| --- | --- |
| `src/01` | Consumer side: the ICF handler `z2ui5_cl_http_con_handler` and its SICF node `/sap/bc/z2ui5_http` |
| `src/02` | Source side: the ICF handler `z2ui5_cl_http_con_server` and its SICF node `/sap/bc/z2ui5_http_srv` — an ordinary abap2UI5 endpoint |

## What this depends on in the core

There is no version pin on the core — abaplint resolves it from its `main`
branch. That is why `ci` also runs on a weekly schedule: a rename
upstream breaks this repository silently, and with no pull request open nothing
else would notice.

The connector calls:

| Member | Where in the core | Status |
| --- | --- | --- |
| `z2ui5_cl_ui5_http_handler=>run` | `src/02` | released; the source side is nothing more than this call |
| `z2ui5_cl_ui5_http_handler=>_check_csrf_rejected` | `src/02` | released |
| `z2ui5_cl_ui5_util_http=>factory`, `->get_req_info`, `->get_header_field`, `->set_cdata`, `->set_header_field`, `->set_status` | `src/00/03` | not released — used **on purpose**, see below. The `query` of `get_req_info` is new in 1.147.0 |

The consumer needs abap2UI5 1.147.0 or newer (the raw `query` of
`get_req_info`), the source 1.143.0 or newer (the first release with
`z2ui5_cl_ui5_http_handler`).

### Inbound through the core's utility, outbound is the connector's own

Reading the browser's request and writing its response goes through the
core's `z2ui5_cl_ui5_util_http` instead of `if_http_server` directly - a
deliberate maintainer decision: the connector handles the request exactly the
way the framework does. Do not rewrite that half to the kernel API to satisfy
the linter; the finding is accepted in `abap2ui5lint-baseline.json`, and the
price is that a rename of that class in the core breaks this repository, which
the weekly scheduled run exists to notice.

The forwarded call is the other half, and it lives here
(`z2ui5_cl_http_con_handler=>call_source`, on `if_http_client`). The framework
never calls another server, so the connector does not borrow the outbound
helpers `z2ui5_cl_ui5_util_http` still carries (`client_create`,
`client_call`, `client_request` - the last one the connector called
before). The two
kernel classes that abaplint's dependency set does not have -
`cl_http_client` for the create, `cl_abap_conv_in_ce` for a body without a
charset - are named dynamically; everything else is typed.

## Build and verify

```sh
npm ci
npm run check
```

`npm run check` runs abaplint, the 7.02 downport (`check:702`), the abap2UI5-linter and the namespace rename.
CI also runs the ABAP Unit tests - locally that is `npm run unit`, see below. This repository builds no view, so
the linter runs with `allClasses` and without the render gate; what it adds is
the released-API check.

## CI

CI comes from the shared CI template of abap2UI5-addons (reusable workflows in
[rap-runtime](https://github.com/abap2UI5-addons/rap-runtime/blob/main/.github/ci/README.md),
pinned by commit in the `uses:` lines and moved by `bump-deps`), triggered
from `standard`:

* `ci` - on every push to `standard`, every pull request, weekly and by
  hand, one job per check: `check / abaplint (./abaplint.jsonc)`,
  `check / unit`, `check / rename` and `check / abap2ui5lint` (render gate
  off - no views here). These are the required status checks of the branch
  protection. Also `check / npm run check:702`, the 7.02 gate of a pull
  request (`.github/scripts/check-702.sh` downports a scratch copy of `src/`
  in `build/702` and lints it with `.github/abaplint/abap_702.jsonc`; `src/`
  is never rewritten). The call passes `branch: standard`, the branch the
  template publishes badges from.
* `ci-702` - on every push to `standard` `npm run auto_downport`, a
  force-push to the branch `702`, then abaplint on that branch
  (`.github/abaplint/abap_702.jsonc`). Never commit to `702` by hand.
* `build-namespace` - on every push to `standard` and after every
  `ci-702`: the `/Z2UI5/` variants `standard-#z2ui5#` (from `standard`) and
  `702-#z2ui5#` (from `702`), built with `.github/scripts/rename.mjs`. The
  `cloud` prototype has none. Never commit to those branches by hand.
* `build-rename` (manual, at most 6 characters), `bump-deps` (monthly; the
  template pin moves only with the `DEPS_TOKEN` secret).

**No ABAP Cloud lint, on purpose.** Both ICF handlers implement
`if_http_extension` (the classic ICF), which ABAP Cloud does not have -
abaplint for Cloud reports 6 issues, all of them that interface. An ABAP
Cloud connector is a different class (`if_http_service_extension`), not a
small fix; the unmaintained `cloud` branch is that prototype. No
`.github/deps.json`: the connector builds on no sibling addon.

Nothing offline can prove the outbound HTTP call, the SICF nodes or the round
trip through a real destination. State in the pull request what was and was
not verified in a system.

## Conventions

- ABAP object names start with `z2ui5_`; the connector's own objects carry
  `http_con`.
- Syntax level v750 with the `downport` rule, the same floor as the core.
- English for code, comments, commit messages, pull requests and issues.
- All text files are LF-only (`.gitattributes`).
- The ecosystem-wide rules — workflow and npm-script naming, toolchain versions,
  which documentation files exist, commit style — live in
  [CONVENTIONS.md](https://github.com/abap2UI5/abap2UI5/blob/main/.github/shared/CONVENTIONS.md)
  and bind this repository too.

## Namespace rename

`npm run rename` (CI: the `rename` job of `ci`) and the manual `build-rename` workflow
are abap2UI5's namespace rename for this addon - `.github/scripts/rename.mjs`,
the same file in every addon that has one. Every `z2ui5_` object becomes
`<name>_...`, for a customer name such as `ZMYUI5` or a registered namespace
such as `/CA2UI5/` (at most 6 characters), and so does every reference to
abap2UI5 and to the addons this one builds on: the branch `rename_<name>` runs
on an abap2UI5 renamed with the same name by its own `build-rename`. What
follows from it:

- Every object name has at most 25 characters (a transparent table
  11, an ICF node 10) - 30 minus what the longest new name adds.
- No literal names a `z2ui5_` object: the rename rewrites references, never a
  literal. Derive the name - from a typed reference, or behind the prefix of
  the class's own name.
- A change that spans several repositories: `RENAME_DEPS_FROM=<dir> npm run
  rename` takes the dependencies from the clones in `<dir>`.
- The source side's ICF node `z2ui5_http_srv` has 14 characters, and an ICF
  node at most 15 - so this addon allows names of at most 6 characters
  (`config.renameMaxLength` in `package.json`), a namespace counting one
  less than it has: `ZMYUI5` and `/Z2UI5/` fit, `/CA2UI5/` does not. A
  namespace leaves the node short (abaplint moves it below a node of the
  namespace, `/sap/bc/z2ui5/http_srv/`), so the limit is the customer
  name's. Shortening the node would move the URL every consumer system has
  configured.

## Unit tests

CI (the `unit` job of `ci`) runs the ABAP Unit tests on abap2UI5's transpiled Node
runtime, the way abap2UI5 tests itself: `npm run unit`
(`.github/scripts/unit.mjs`) copies the packages into a checkout of
abap2UI5's `main`, downports, transpiles and runs the tests of the classes
starting with `z2ui5_cl_http_con`. It fails when no test ran. The tests cover
what runs without a system - today `get_content_type`, `get_header_fields`,
`get_error_response` and `append_query` of the consumer handler;
the HTTP call itself stays untested offline.
