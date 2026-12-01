# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## 0.6.1 (2026-12-01)


### Bug Fixes

* **deps:** bump fasthttp v1.80.0
* **example:** bump `chainguard/go` and `chainguard/static` base images


## 0.6.0 (2026-11-24)


### Features

* **xttp:** `Route.Headers`, a struct whose `header:"Name"` fields become header parameters, tagged like `Query`; a `required:"true"` header is enforced with a 400 naming it, after `Route.Middlewares`. `Accept`, `Content-Type` and `Authorization` panic at `Add`
* **xttp:** `Route.PathParams`, a struct whose `path:"name"` fields give a path parameter its schema and `doc`; parameters it leaves out stay strings, and naming one not in the path panics at `Add`
* **xttp:** `xttp.Response{Description, Body}` as a `Responses` value replaces the status text, e.g. to say when a 409 happens


### Bug Fixes

* **xttp:** path parameters from a `Group` prefix (e.g. `/orgs/:org`) are now documented, and `PathParams` can describe them
* **example:** bump `chainguard/go` and `chainguard/static` base images


## 0.4.2 (2026-11-17)


### Bug Fixes

* **deps:** require go 1.27.4 for GO-2026-6859 (net/http); bump fiber v3.7.0, fasthttp v1.79.0, golang.org/x/crypto v0.59.0, x/sys, x/text


## 0.5.0 (2026-11-18)


### Features

* **xlog:** `New(Config)` builds a JSON or dev logger with level, source, redaction, a `message` key rename and a `service` group (name, version, env) computed once; it sets nothing global
* **xlog:** level functions `Debug`, `Info`, `Notice`, `Warn`, `Error`, `Fatal` `(ctx, msg, args...)` on `slog.Default()`, with the source pointing at the caller
* **xlog:** `LevelNotice` (between Info and Warn) and `LevelFatal` (logs, then exits 1), printed as `NOTICE` and `FATAL`
* **xttp:** `OutboundLog`, an `http.RoundTripper` that logs outbound calls (method, host, path, status, latency, size) through `slog.Default()`; query, headers and bodies are never logged, and it is not linked unless used


### Performance

* **xlog:** the dev handler no longer allocates per line (was 8 allocations)


### Documentation

* root README is about libgo's philosophy; every package README follows one layout (install, features, usage, reference, build tags, not included)


## 0.4.0 (2026-11-10)


### ⚠ BREAKING CHANGES

* **xttp:** pprof is compiled in only with `-tags xttp_pprof`; without it `Profiling.Enabled` panics at startup. Profiling now mounts in any `Mode`, including `ModeRaw`
* **xerr:** `Error`, `ErrorSource` and `Errors` move to the stdlib-only `pkg/xerr`; xttp keeps type aliases


### Features

* **xttp:** `ModeDefault` and `ModeRaw`; `-tags xttp_slim` requires an explicit `Mode`, so `ModeRaw` builds leave the default middleware out (~0.7 MB smaller)
* **xttp:** Subresource Integrity on the Scalar docs page
* **xlog:** context attrs, redaction and a dev handler for `log/slog`
* **perf(xttp):** precomputed canonical security headers, typed access-log attrs


### Bug Fixes

* **xerr:** `Errors.Error` no longer panics on empty or nil lists
* **xlog:** drop Secret and DSN, redact group contents, keep context attrs top level, escape control chars


## 0.3.0 (2026-11-05)


### ⚠ BREAKING CHANGES

* **xttp:** a `required:"true"` query parameter on `Route.Query` is now enforced with a 400; it was documentation only
* **foreverwork:** log lines no longer include the job payload; set `Worker[T].Describe` to log chosen fields
* Go 1.27.3 or later is required


### Features

* **xttp:** `Bind` (strict JSON) and `BindQuery`, returning a 400 `*Error`
* **xttp:** `Config.MapError`, `CodeOf`, `IsCode`
* **xttp:** `Config.OnResponse`, called with the final status, also after a recovered panic and with `AccessLog` off
* **xttp:** `Principal`, `SetPrincipal`, `PrincipalOf`, and constant-time `BearerTokens` and `APIKey` that refuse to start with no secrets
* **xttp:** `Route.Security` and `Config.SecuritySchemes` in the OpenAPI document
* `example/` is the hardened reference service: per-command config, JSON logs, shared signal context, version injection, token auth, a sample `internal/` module, `.env.example` and a hardened Dockerfile
* separate `make` commands for each check, plus `trivy` and `gitleaks` scans


### Bug Fixes

* **security:** update to Go 1.27.3 (GO-2026-6809) and patch `golang.org/x/net` and `golang.org/x/crypto` (GO-2026-6866, GO-2026-6860, GO-2026-5932); `x/crypto` is pinned to a pre-release commit until a tagged fix exists
* **deps:** update `fiber/v3` to 3.6.1 and `fasthttp` to 1.77.0


## 0.2.0 (2026-10-19)


### Features

* **xttp:** security headers always on: helmet set plus `Cache-Control: no-store` on every response, also on 413/431 written before routing and on probes; no `Server` banner by default (`HideServerHeader`); `HelmetPreset: HelmetStrict` (deny-all CSP, `X-Frame-Options: DENY`, Permissions-Policy all off, preloaded HSTS on TLS); `Config.Helmet` overrides one field, `"-"` removes a header; `Config.Headers` for extra static headers
* **xttp:** `StatusOf(err)` for middleware that needs the response status of a returned error
* **xttp:** `ErrorDocument` / `ErrorObject` exported; error responses documented as `application/vnd.api+json`; `Config.DefaultErrors` adds them to every route
* **xttp:** `required:"true|false"` tag on any struct field
* **xttp:** `Config.Docs` (Enabled, Path, Page, Guard) and `Config.Profiling` (pprof behind a required Guard); the docs page carries its own CSP so it renders under `HelmetStrict`
* **xttp:** `Config.Logger`, `Config.AccessLog`, `(*API).ErrorHandler`: no package-level logger
* **xttp:** `Config.RateLimitHeaders` (default off: no `X-RateLimit-*`) and `Config.StrictContentType` (415 for non-JSON bodies)
* **xttp:** an empty `Route.Path` on a group registers the group prefix itself
* **xttp:** `example/strict`, the hardened reference server for the VAPT checklist
* **envy:** `Defaults(ptr)` applies only `default` tags; warnings go through `slog` instead of stdout
* **climd:** `AppConfig.Default`, the command run without arguments


### Bug Fixes

* **xttp:** error responses were documented as `application/json` while sent as `application/vnd.api+json`
* **xttp:** request body fields were always required
* **xttp:** `Run` listened on `tcp4` only; the default is now dual-stack `tcp` (set `Listen.ListenerNetwork` to keep IPv4 only)
* **xttp:** pre-routing errors (413, 431) missed the security headers


### Behaviour changes

* every response now carries `Cache-Control: no-store` and the helmet headers, and no `Server` header; `Headers: {"Cache-Control": "-"}` or `HideServerHeader: &f` restore v0.1.0
* `X-RateLimit-*` headers are no longer sent unless `RateLimitHeaders: &t`
* a `Responses` entry ≥ 400 with a `nil` body is now documented as `ErrorDocument`
* the listener accepts IPv6

## 0.1.0 (2026-10-18)


### Features

* add foreverwork ([bd6e3f9](https://github.com/moeghifar/libgo/commit/bd6e3f9d76e3ab0d25543750cf7f7429b7a4f5e2))
* add new climd readme ([f5afbab](https://github.com/moeghifar/libgo/commit/f5afbab3b3cba41943d822761d4e2bad5b1b01dd))
* add xttp, Fiber v3 routes with OpenAPI 3.1, JSON:API errors and server defaults ([94deab3](https://github.com/moeghifar/libgo/commit/94deab311079785e70c55d1671575d87b1408ba0))
* climd as Cobra replacement ([5531017](https://github.com/moeghifar/libgo/commit/55310176b49dcd7375637066248f54903c93a493))
* initial setup for env ([34c2e0d](https://github.com/moeghifar/libgo/commit/34c2e0dfa732becd59d81020a3cd307827920f09))
* next gen with dotenv ([d888d8a](https://github.com/moeghifar/libgo/commit/d888d8a4767bf77e66cbabb71439c9ee0b80cf42))
