# Developing & integrating

This document covers `bundeshaushalt-cli` as a **TypeScript library**, plus its
architecture, testing and release setup. If you just want to use the
command-line tool, start with the **[README](README.md)** and
**[Usage.md](Usage.md)** instead.

The package ships both a CLI (`bundeshaushalt`) and a typed API client
(`BundeshaushaltClient`) for the
[bundeshaushalt.de](https://bundeshaushalt.de/) budget-data portal
(`/internalapi/budgetData`).

> **Stability note.** The client calls an *undocumented, internal endpoint* of
> the portal. It is not a published, stable public API and can change shape,
> rate-limit, or disappear without notice. Treat it as best-effort, especially
> for production or commercial use.

**Design goals**

- **Zero runtime HTTP dependencies** — built on Node's built-in `http`/`https` (no axios, no fetch polyfill).
- **One small dependency** for the CLI: [`commander`](https://github.com/tj/commander.js).
- **Strongly typed** — typed budget elements, metadata, and the `account`/`quota`/`unit` enums.
- **Well tested** — unit tests on Node's built-in test runner (`node --test`), every HTTP response mocked.
- **Read-only, no auth** — the budget-data endpoint needs no key; this client only reads.

## Build from source

```bash
npm install
npm run build        # compiles every workspace (tsc -b) to its dist/
```

Run the locally built CLI without a global install:

```bash
node apps/cli/dist/src/cli/index.js --help    # or: npm start -- --help
# or, after `npm link --workspace apps/cli`:
bundeshaushalt --help
```

## Library usage

```ts
import { BundeshaushaltClient, HaushaltApiError, HaushaltValidationError } from "@maschinenlesbar.org/bundeshaushalt-cli";

const client = new BundeshaushaltClient(); // defaults to https://www.bundeshaushalt.de

const top = await client.budgetData({ year: 2024, account: "expenses" });
console.log(top.meta.year, top.children?.length ?? 0, "children");

// A leaf (a Titel) has no `children`; `related` holds its path in each grouping.
const leaf = await client.budgetData({ year: 2024, account: "expenses", id: "090168301" });
console.log(leaf.related?.agency?.map((a) => a.label).join(" > "));

// A year outside 2012..next year is refused before any request.
try {
  await client.budgetData({ year: 1999, account: "expenses" });
} catch (err) {
  if (!(err instanceof HaushaltValidationError)) throw err;
  console.error(err.message); // Invalid year 1999: Expected a year between 2012 and …
}

// The API's own answers: an unknown id, or the realised figures of a year whose
// accounts are not closed yet, are an HTTP 404.
try {
  await client.budgetData({ year: 2024, account: "expenses", id: "1499" });
} catch (err) {
  if (!(err instanceof HaushaltApiError)) throw err;
  console.error(err.status, err.message); // 404 HTTP 404 for GET https://…
}
```

### Client options

```ts
new BundeshaushaltClient({
  baseUrl: "https://www.bundeshaushalt.de",
  timeoutMs: 15_000,
  maxRetries: 3,              // 429 / 503: waits Retry-After (<= 30 s), else linear backoff; 0..10
  maxResponseBytes: 50 << 20, // abort responses larger than 50 MiB (0 = unlimited)
  userAgent: "my-app/1.0",
  transport: customTransport, // inject your own HTTP transport
  onWarning: (message) => console.warn(message), // an answer delivered changed (U+FFFD), see below
  bigIntegerKeys: new Set(["id64"]),           // members whose numbers may pass 2^53: delivered as strings
});
```

A number a double can't carry exactly is a `HaushaltParseError`, never a changed value (see
*Error types*). A member named in `bigIntegerKeys` (a set or list of non-empty member names,
copied; default none, since the budget's amounts are far below 2^53) is the one exception: its
number value is delivered as its exact literal, as written, as a JSON string, whatever its size,
so its type is stable. The engine does both in one linear scan of the text before `JSON.parse`
(`scanNumbers`, which quotes the declared values in place; no reviver).

Text is never changed silently: bytes that aren't valid in the answer's charset and lone
surrogates written as JSON escapes (`\ud800`) become U+FFFD (the result is well-formed, so `jq`
reads the CLI's output), and `onWarning` gets one message naming the count and the request
(`GET <url>: 2 characters of the answer were not valid text (invalid bytes or a lone surrogate)
and replaced with U+FFFD.`); the CLI logs it as a `WARN` record of `bundeshaushalt.api`. One bad
character never sinks a whole answer.

Every option, and every optional param of `budgetData`, is typed `?: T | undefined`: an option
given as `undefined` means the same as an omitted one, so `{ baseUrl:
process.env.BUNDESHAUSHALT_BASE_URL }` compiles in a consumer with `exactOptionalPropertyTypes`
(`packages/client/test/types.test.ts` compiles such a consumer against the built declarations).

Only an omitted (`undefined`) `baseUrl` or `userAgent` selects the default
(`DEFAULT_BASE_URL`, `DEFAULT_USER_AGENT`). A blank one is a
`HaushaltValidationError` from the constructor, as is a bad base URL (see *Base URL
validation* below) or a `userAgent` with a control character (CR/LF included, at
either end too) or a character above U+00FF (`headerValueProblem`, applied by the
exported `assertHeaderValue`); surrounding spaces and tabs are trimmed. The CLI's
`--base-url` and `--user-agent` parsers apply the same rules.

### Methods

`client.budgetData({ year, account, quota?, unit?, id? })`. The `AccountValues` /
`QuotaValues` / `UnitValues` enums are exported for reference, and so are
`UNIT_PREFIX` and `unitOfId(id)`: an id's `G-`/`F-` prefix fixes its unit, so
`budgetData({ year: 2024, account: "expenses", id: "G-5" })` sends `unit=group`,
and `{ id: "14", unit: "group" }` is rejected before any request.

The response types follow the live wire shape, which varies by level: the top-level
`detail` has no `id`/`budgetNumber`; `children` is absent at a leaf; `parents` (one
list per level above) is absent at the top; `related` (a flat breadcrumb list per
grouping) and `detail.pdf` appear only at a leaf. Check the optional fields before
using them.

## Architecture

The repository is an **npm workspace** with two folders: `apps/` holds the programs it
publishes, `packages/` the libraries they are built from.

```
package.json         # private workspace manifest: no version, never packed
apps/cli/            # @maschinenlesbar.org/bundeshaushalt-cli — the published package
  package.json       # its version, bin, files (no workspace package in dependencies)
  src/index.ts       # library entry: re-exports @maschinenlesbar.org/bundeshaushalt-client
  src/cli/           # the CLI (below)
  test/              # CLI tests and every conformance-*.test.ts
packages/client/     # @maschinenlesbar.org/bundeshaushalt-client — private, shipped inside the CLI's tarball
  src/               # the API client (below)
  test/              # tests that only touch the client, + the transport helpers
tools/pack/          # prepack/postpack: ship the client (dist/node_modules) and commander in the tarball
tools/bump.mjs       # version bump + commit + tag (npm run bump)
tsconfig.docs.json   # TypeDoc only: the package entry, with the client read from its sources
```

- **The client is its own package** so a later MCP app can share it with the CLI. It is
  never published on its own: `apps/cli`'s `prepack` copies it into
  `apps/cli/dist/node_modules/`, where the CLI's imports find it, and the tarball ships it
  as plain files — so npm lists only commander (bundled) as a dependency, never the
  private client. `apps/cli/package.json` therefore doesn't name the client; prepack finds
  it through `apps/cli/tsconfig.json`'s project references. The library
  entry re-exports the client's `"."`, so `import { BundeshaushaltClient } from
  "@maschinenlesbar.org/bundeshaushalt-cli"` is unchanged.
- **The client's exports:** `"."` is the public library surface (`src/index.ts`);
  `"./internal/*"` maps to any module (`…/bundeshaushalt-client/internal/engine`) for what
  the CLI needs beyond that; `"./test/*"` reaches the client's test helpers from the CLI's
  tests (not bundled). Only `"."` is part of the library.
- **Dependencies point one way:** the app depends on the client, the client on nothing
  in the workspace.
- **The version lives in `apps/cli/package.json`.** The root has none; a plain
  `npm version` at the root is refused. Release with `npm run bump -- <patch|minor|major>`,
  which bumps the app, commits (the bare version as the message) and tags `vX.Y.Z`.
- **TypeScript:** `tsconfig.base.json` holds the compiler options; every workspace has a
  `tsconfig.json` (`src/`) and a `tsconfig.test.json` (`test/`), and the root
  `tsconfig.json`/`tsconfig.test.json` reference them, built with `tsc -b`.

The client (`packages/client/src/`) and the CLI (`apps/cli/src/`):

```
packages/client/src/
    enums.ts     # Account / Quota / Unit value sets, MIN_YEAR, UNIT_PREFIX + unitOfId
    types.ts     # BudgetData / BudgetElement / BudgetMeta + param object
    query.ts     # dependency-free query-string builder
    http.ts      # the Transport interface + default node:http/https transport
    engine.ts    # URL building, retry/backoff, redirects, JSON decoding, error mapping
    errors.ts    # HaushaltError / HaushaltApiError / HaushaltNotFoundError / HaushaltNetworkError / HaushaltParseError / HaushaltValidationError
    validate.ts  # input rules as pure functions (Problem) + assertValid
    client.ts    # BundeshaushaltClient — the budget-data surface over the engine
    index.ts     # the client's public surface (the library entry re-exports it)
apps/cli/src/cli/
    io.ts        # injectable I/O seam (stdout/stderr), the logger and the clock
    log.ts       # the stderr log: records with ts, level, topic; --log-format text|jsonl
    shared.ts    # option parsers, global-option resolver, JSON renderer
    commands/    # budget + expenses/income shortcuts
    program.ts   # assembles the commander program from injectable deps
    run.ts       # parses argv -> exit code (no process.exit; testable)
    index.ts     # #! bin shim
```

**Design notes**

- The HTTP layer is a single `Transport` function (`(req) => Promise<HttpResponse>`). The default
  uses `node:http`/`node:https`; tests inject a mock. This keeps the client free of any HTTP framework.
- The CLI is built around injectable `CliDeps` (client factory + I/O), so the whole program can be
  driven in-process by tests with a mocked client and captured output — no subprocesses.
- Output (`renderJson`, `shared.ts`): an answer that can't be printed is an `OutputError`, an
  ERROR record of `bundeshaushalt.output`, exit 1, naming the cause: "The answer is nested too
  deeply to pretty-print" (the stack) or "too large (more than N characters of JSON) to
  pretty-print" (V8's longest string). "; try --compact" is added only when the compact form of
  that very answer prints (probed, never assumed from the Node version). `--compact` takes V8's
  fast path (no gap), the only one that prints very deep nesting on Node 26, unless the answer
  holds a string or key of 64 Mi characters or more (`holdsHugeString`: iterative, linear, no
  allocation per value): there the fast path aborts the process on Node 26, so such an answer
  goes through the gap path (`JSON.stringify(value, null, "")`). DEL, C1 and the bidi controls,
  which `JSON.stringify` leaves raw, are escaped (`escapeControlChars`) in chunks of 64 Ki
  characters joined once, after a count: an answer whose escaped form would pass V8's longest
  string is an `OutputError` ("The answer is too large to print (N characters once its control
  characters are escaped).").
- `account`/`quota`/`unit` are validated against their enums and the year is range-checked before any
  request by the client (`validateBudgetParams`, exported), and the CLI relies on it. The year must be
  an integer from `MIN_YEAR` to next year (`maxYear()`, `yearProblem`); the `id` a token
  (`idProblem`, which runs `tokenProblem`: not blank and not only invisible characters or
  combining marks, no control or format character such as a zero-width space, a soft hyphen or a
  bidi control, no lone surrogate; then no "/", not "." or "..", not a bare `G-`/`F-` prefix),
  sent trimmed and in composed Unicode (`normalizeToken`; both exported). The portal dropped an
  invisible character itself and answered as if it weren't there; now the client refuses it, and
  each refusal quotes the value visibly (`quoteValue`). A library caller gets a
  `HaushaltValidationError` for every rejected param — an unknown key (`Id` for `id`, with a "did
  you mean" hint; `assertKnownKeys`, exported, also checks the constructor's options), a
  wrong-typed one named by its type
  (`Invalid year "2023": Expected a number, got a string.`, `Invalid id 1405: Expected a string …,
  got a number.`) — rather than a request with
  `account=bogus`, `id=` or `id=G-`, which the API answers with a 503 that would be retried. The
  client also owns the id/unit rule: a `G-`/`F-` id sets `unit` when it is omitted (`unitOfId`), and
  a `unit` that contradicts the id is a `HaushaltValidationError` (`idUnitProblem`), because the API
  answers a mismatched pair with a bare 404 for an id that exists. The CLI's own year and id checks are only the
  four-digit shape of `<year>` and an `--id` that looks like an option (`--id --quota`).
  The numeric `EngineOptions` must be integers in
  range (`timeoutMs` 0..2^31−1, `maxRetries` 0..10, `retryDelayMs` 0..30 000, `maxRedirects` 0..20,
  `maxResponseBytes` 0..`Number.MAX_SAFE_INTEGER`); anything else — `NaN`, `Infinity`, `-1`, `1.5` —
  makes the constructor throw a `HaushaltValidationError` naming the option, and so does a
  `transport` or `sleep` that isn't a function.

### Library / technical terms

**API client.** [`BundeshaushaltClient`](packages/client/src/client.ts) — the typed
wrapper over the budget-data endpoint. Usable as a library independently of the
CLI. Exposes a single method, `budgetData(...)`.

**Request engine.** [`RequestEngine`](packages/client/src/engine.ts) — builds URLs,
serialises queries, applies retry/backoff, follows redirects, decodes JSON and
maps errors. Sits between the client and the transport. `DEFAULT_BASE_URL` is
`https://www.bundeshaushalt.de`: the bare `https://bundeshaushalt.de` answers every request with
a 301 to it (seen 2026-11-22), which cost a second request each time and made the MCP server cite
every answer as fetched from another host after a redirect.

**Transport.** A single function `(HttpRequest) => Promise<HttpResponse>`
([`http.ts`](packages/client/src/http.ts)). The default (`nodeHttpTransport`) uses Node's
built-in `http`/`https`; tests inject a mock. This is the only HTTP seam.

**Retry / backoff.** Transient `429` (rate limit) and `503` responses are
retried automatically, up to `--max-retries` (`0`..`MAX_RETRIES`, 10). Each retry
waits `retryDelayMs × attempt` (200 ms, 400 ms, …), or longer when the response's
`Retry-After` — delay-seconds or an IMF-fixdate HTTP-date, parsed strictly by the
exported `parseRetryAfter` — asks for more: `Retry-After` can lengthen a wait, never
shorten it, so `0` or a date in the past doesn't make a zero-delay burst. A
`Retry-After` longer than `MAX_RETRY_AFTER_MS` (30 s) is not retried: the error
surfaces at once rather than retrying inside the window the server asked us to wait
out, and its message names the requested wait ("the server asked to wait 120 s
(Retry-After), longer than the 30 s the client waits; retrying sooner won't help"). `HaushaltApiError`
exposes `isRetryable` (true for `429`/`503`). A reset connection (`ECONNRESET`/`EPIPE`/
`ECONNABORTED`, or undici's `UND_ERR_SOCKET`, anywhere in the error's `cause` chain —
`isTransientNetworkError`, exported) is retried with the linear backoff too, whichever
transport reported it. Only `GET` and `HEAD` are retried; a timeout is not.
Each retry is announced: the engine option `onRetry(event: RetryEvent)` (exported type:
`{ retry` (1-based), `maxRetries`, `delayMs`, `status?` (absent for a reset), `url` (userinfo
redacted) `}`) is called once per retry right before the sleep, never when there is none, and
a throw in it is swallowed. The CLI's `action()` sets it to log one `WARN` record of
`bundeshaushalt.http`, `HTTP 503 from <host>: retry 1 of 3 in 2 s` (`retryMessage`; host only, whole
seconds, ms under 1 s). Tests: `packages/client/test/retry-hook.test.ts`, `apps/cli/test/retry-log.test.ts`.

**Transport contract.** The engine enforces its limits for every transport, not only
the built-in one: each call runs under the `timeoutMs` deadline (the request carries
an `AbortSignal` in `HttpRequest.signal`, aborted with the engine's timeout error as its
reason, which the built-in transport honours, and the engine rejects at the deadline whether the
transport stops or not; the built-in transport stops with that reason, and for a signal some
other caller aborted (the MCP server's tool call: its deadline, a cancellation) it says "Request
aborted by its caller before it finished", never a timeout it didn't have), and the body it
gets back is checked against `maxResponseBytes`. It accepts any `ArrayBuffer` view
(`Buffer`, a fetch `Uint8Array`, a `DataView`) or `ArrayBuffer` as the body, from any
realm, and reads headers from a plain object in any case, a `Headers` object or a
`Map`. A malformed response (no status, no headers, a string body) and anything a
transport throws become a `HaushaltNetworkError`. A redirect to a scheme other than
`http:`/`https:` (`file:`, `data:`) is refused before any transport sees it.

**maxResponseBytes.** A cap on the response body size in bytes — applied to both the
wire bytes and the decompressed output by the built-in transport, and to the body any
transport returns by the engine (`0` = unlimited; default 100 MiB), guarding against
unbounded responses. The message names the request, the option and the CLI flag: `GET <url>
failed: Response exceeded the size limit of <n> bytes (maxResponseBytes; --max-response-bytes
on the CLI)`. The built-in transport joins small chunks as they arrive (at most 1024 of them or
64 KiB unjoined), so its memory follows the bytes, not the number of chunks a server sends: a
Buffer per one-byte chunk held about 210 bytes of heap each.

**RawResponse.** The engine's raw-response shape (`data`/`contentType`/`status`)
— exported for completeness; the budget endpoint returns decoded JSON.

**Query builder.** [`buildQueryString`](packages/client/src/query.ts) — a dependency-free
serialiser: omits `undefined`/`null`, repeats keys for arrays, renders booleans
as `true`/`false`, and encodes spaces as `%20` (not `+`). Only `year` +
`account` are always sent; `quota`, `unit` and `id` are included only when set.

**Redirects.** Up to `maxRedirects` (default 5) `3xx` redirects are followed.
A redirect that would downgrade `https` → `http` is refused, and credential
headers are stripped when a redirect crosses origins. The one credential the client
can send is the userinfo of a base URL you set (`https://user:pw@mirror/`). The engine
never puts it into the URL a transport sees: it sends it as an `Authorization: Basic`
header per hop. A redirect to the same origin (scheme, host and port), with a relative
or an absolute `Location`, keeps it; one that crosses an origin boundary drops it, and a
`401`/`403` from the target then says so ("the server redirected http→https, which
dropped the base URL's credentials; use an https base URL"). Userinfo in a `Location`
is never used. Transports are told `redirect: "manual"` (`HttpRequest.redirect`): the
engine follows redirects itself, and a response whose `HttpResponse.url` lies on
another origin (a fetch transport that followed one) is rejected as a
`HaushaltNetworkError`. After a redirect, every message about the request (an error status,
`Too many redirects`, a refused downgrade or scheme, a transport failure, `onRetry`'s `url`) names
the `Location` with the base URL's credentials scrubbed as the server sent it, before it is
resolved (resolving percent-encodes an echoed password in a spelling no scrub matches, `'` as
`%27` in a query).

**Plain `http:` gets a warning, not a refusal.** `cleartextProblem(baseUrl, secrets)`
(engine, exported) returns one sentence naming the host (`url.host`, never the userinfo)
and what travels unencrypted — the base URL's credentials when it carries userinfo — or
`undefined` for `https:`, an unparseable URL and loopback hosts (`localhost`,
`127.0.0.0/8`, `::1`). The CLI's `action()` wrapper (`shared.ts`, `warnOnCleartext`)
logs it once per run as a `WARN` record of `bundeshaushalt.http` on stderr, after the options are parsed
and before the first request; `--help`, `--version` and usage errors never get there.

**Base URL validation.** One rule, `baseUrlProblem` ([`validate.ts`](packages/client/src/validate.ts)):
an absolute `http:`/`https:` URL with a host and no query string or fragment,
without surrounding whitespace or inner whitespace/control characters, and with no
`%` in its userinfo that isn't an escape (a literal `%` is written `%25`; the
userinfo is percent-decoded for the Basic-auth header), with no backslash (WHATWG ends an
http(s) host at one while text-based code reads on: `https://u:pw@a.example\@b.example`), and
with the scheme followed by exactly `//` and the host (`http:host`, `http:/host`,
`http:///host`, which WHATWG repairs silently, are refused: `Expected an absolute http(s) URL
("https://" and the host).`). Requests go to the base URL as WHATWG parses it (host lower-cased,
a default port dropped), the reading every check makes; `credentialsIn` reads the userinfo the
same way (it ends at a backslash and starts after the slashes a special scheme skips), so a
refused `http:///alice:pw@host` is echoed with its password as `***`. The
`RequestEngine` constructor applies it through the exported `validateBaseUrl`, so
a library caller passing a bad `baseUrl` (`file:`, `ftp:`, `notaurl`, `https:`,
`https://host/?q=1`) gets a `HaushaltValidationError` from `new
BundeshaushaltClient(...)`, before any request. The CLI's `--base-url`
value-parser (`parseBaseUrl` in [`shared.ts`](apps/cli/src/cli/shared.ts)) calls the same
rule and reports its reason as a usage error naming `--base-url` (exit `1`). The
default transport re-checks the scheme on every hop, redirects included, and
reports that as a `HaushaltNetworkError`.
Userinfo in the base URL (`http://user:pw@mirror/`) is sent as Basic auth (an
`Authorization` header, see Redirects), for a mirror behind a login; every error message shows the URL through
`redactUrl` (`http://***@mirror/...`), so the password never reaches a log. The CLI
also redacts on output: `run.ts` (`redactionFor`, `withRedactedOutput`) takes the exact
userinfo of every URL argument (`credentialsIn`, exported; a base URL is read as a URL however its scheme is typed,
`typedUrlCredentials`: missing, `alice:pw@host`, or mistyped, `http//alice:pw@host` with the
colon left out, whose userinfo is everything between the first slashes and the last `@`) and replaces it with `***` in
everything it prints — commander's usage errors, which echo rejected values (a
`--base-url` with a query, a port typo, an unencoded `#`), and the unknown-command message
for a URL typed where the command goes — so a password with spaces, quotes, `#`, `?` or
`/` is caught as well as an ordinary one. Only a URL with a scheme counts (a
bare `a:b@c` is an account, an id or a User-Agent as often as a credential), except as the
`--base-url` value, where a `user:password@host` typed without its scheme is still a
credential. It is found anywhere in an argument (`urlsWithin`, linear: each `://` found with indexOf,
at most 64 URLs per argument), not only at its start: a value
is checked trimmed, so a padded `" https://u:pw@host"`, one after a dash or after other text
(`--id "F-01 https://…"`, a year `"2024 https://…"`) reached a refusal or commander's echo. A URL typed as `--id` is sent as a query parameter, so the request URL of an
error echoes its userinfo percent-encoded (`id=https%3A%2F%2Fu%3Apw%40host`): that form,
before `%40`, is replaced too (`queryEncodedForms`). The log replaces it in each record's *message*, before the record is cut and
escaped, and writes to the raw stderr: the frame (time, level, topic) is never touched,
and a password with DEL, C1 or bidi characters is matched in its raw form. `redactUrl`
falls back to the same text-based cut (`redactCredentials`, exported) for a value that
doesn't parse as a URL. Behind the exact strings, the userinfo of every URL in a printed text
is replaced too (`redactUrlUserinfo`, in the client's `errors.ts`): one linear pass, each `://`
found with indexOf, which also catches a URL glued onto the one before it
(`https://u:p@x://v:q@w`). The scheme regex it replaced was quadratic on a run of scheme
characters (`a.a.a.…`) in an answer.

**CliDeps / CliIO.** The dependency-injection seam for the CLI
([`io.ts`](apps/cli/src/cli/io.ts)): a client factory plus an I/O object (`out`/`err`).
Lets the whole CLI run in tests with a mocked client and captured output — no
subprocess.

**Error types.** [`errors.ts`](packages/client/src/errors.ts): `HaushaltValidationError`
(an input rejected before any request, `Invalid <name>: <reason>`), `HaushaltApiError`
(non-2xx, carries `status`/`detail`/`url`/`method`/`body`), `HaushaltNotFoundError` (an
`id` the API answered with HTTP 200 and an empty element, `detail: {}`, instead of a 404 — an
income group on the expenses side, `G-1`, or a zero-padded group, `G-05`, whose `meta` is all
`null` too; carries `id`; `GET <url>: no budget element "G-1": the API answered with an empty
element.`; the CLI exits `4`, as for a 404), `HaushaltNetworkError`
(transport failure/timeout), `HaushaltParseError` (bad JSON, or a 2xx body that is
not an object with `meta` and `detail` objects — `GET <url>: unexpected response shape:
expected a JSON object with meta and detail.` — or that holds a
number `JSON.parse` can't carry exactly: out of a double's range (`1e400`), past 2^53 one that
prints differently from how it was written, in any written form (`12345678901234567890` prints
as `12345678901234567000`; `9007199254740992.5`), non-zero and too small (`1e-400`), or a
subnormal (below 2.2250738585072014e-308) that prints differently from how it was written
(`3e-324` prints as `5e-324`) — a double a server printed in its shortest form (`1E23`,
`1.7976931348623157E308`, `5e-324`) prints as the same number and passes — `GET <url>: the
number <N> cannot be represented exactly.`, never a changed value; the budget's amounts, euros
with cents, and its percent shares are far below 2^53 and keep a double's precision), all
extending `HaushaltError`. Every error about an answer names the request, `GET <url>: …` (the
URL asked for, userinfo redacted, `describeUrl`): a Content-Type that is not JSON, an unknown
charset, an empty body, text that is not JSON, the wrong shape, an inexact number, and a body too
large to become one string (512 MB and more, possible only with `maxResponseBytes: 0` or
`--max-response-bytes 0`: `GET <url>: the answer is too large to read as text (N bytes; the
longest string is 536870888 characters).`, an ERROR record of `bundeshaushalt.api`, exit 1, not
"Unexpected error"; an error status with such a body keeps its `HaushaltApiError`, without the
body). Every network failure is a `HaushaltNetworkError` that names the request,
`GET <url> failed: <reason>` (userinfo redacted, the original as `cause`): a timeout, the size
cap, a reset or refused connection, a DNS failure, and whatever an injected transport throws. No
error and no client shows the base URL's password: the engine keeps the base URL in a
real `#private` field (so `console.log(client)`, `util.inspect` and `JSON.stringify`
don't reveal it), every URL in a message goes through `redactUrl` (which also cuts the
userinfo out of a value that doesn't parse), and the base URL's userinfo (as typed, as WHATWG
spells it in a URL, and percent-decoded), and the forms a server echoes it back in (the `Basic`
value, the decoded `user:password`, the password alone from 4 characters: `echoedCredentialForms`;
in a userinfo without a password, `https://TOKEN@mirror/` or `TOKEN:@`, the user name is the
secret, sent as Basic `TOKEN:`), each of them also percent-encoded as a URL writes it,
are scrubbed from error bodies and details, transport error text, the `cause` chain, and the
Content-Type and charset a parse error quotes from a 2xx answer.
An error `detail` is scrubbed again after JSON decoding, before it is cut: a server that
writes the password with an escape (`\/`, an ASCII-only `\u00fc`) hides it from the scrub of
the body as sent. For the same reason `HaushaltApiError.body` is, when it is JSON with an
escape whose decoded text still holds an echoed form, the decoded JSON written again
(`JSON.stringify`: other escapes, no insignificant whitespace) with the forms replaced by
`***`, and `""` for such a body nested too deeply to write again; any other body is kept as
sent (scrubbed).
The CLI replaces the same forms: the `Basic` value and the pair on stdout and stderr, the
password (or token) alone on stderr only, since it may well occur in the data. A redirect `Location` that doesn't parse is a `HaushaltNetworkError`
(`Invalid redirect Location "…" for GET <url>`). Server text in a message (an error
`detail`, a redirect target, a transport's reason) goes through `sanitizeServerText`: it reads
at most the first 16 384 characters, drops whole terminal escape sequences (CSI, and OSC and the
other control strings up to their terminator; a control string ends at the next introducer, so
an unterminated run of them is linear), then the remaining C0/C1 controls, DEL and every format
character (bidi controls, zero-width characters, the soft hyphen), folds whitespace into one
space, and cuts the line at `MAX_SERVER_TEXT_LENGTH` (500) characters, never inside a surrogate
pair (`cutText`), so the message stays well-formed; `HaushaltApiError.body` keeps it all. Every
step is a regex replace, and the answer's repairs (lone surrogates, declared big integers) are
joined in batches (`TextBuilder`), so a 16 MB error detail or millions of repairs fit a small heap. A value an own message quotes from
the user's input (a year, an account, an id) is quoted visibly and cut at
`MAX_QUOTED_LENGTH` (200 characters; `quoteValue`): as `JSON.stringify` quotes it, with DEL,
C1, U+2028/2029 and every format character (a zero-width space, a soft hyphen, a bidi control)
escaped too, so a refused `a\u200bb` never reads like `"ab"`; the value's userinfo is redacted
before the cut, so a cut never leaves part of a password behind, and the "…" of a cut follows
the closing quote. So `err.message` stays bounded for a library caller too. commander's own
echo of a rejected value (`--quota`, `--unit`) is escaped the same way (`escapeCommanderError`
in `run.ts`). The CLI maps a `404` and a `HaushaltNotFoundError` to exit code `4` (an ERROR
record of `bundeshaushalt.api`) and every other error,
usage errors included, to `1`; a `HaushaltValidationError` is logged as an `ERROR`
record of `bundeshaushalt.cli`, like a usage error, and a `HaushaltParseError` (a
malformed answer) as one of `bundeshaushalt.api`, like an error status.

**Input rules.** [`validate.ts`](packages/client/src/validate.ts) holds the library's input
rules as pure, exported functions: a `Problem` returns the reason a value is
invalid, or `undefined`, and `assertValid(name, value, problem)` throws a
`HaushaltValidationError` with `Invalid <name>: <reason>`. The client checks its
inputs with them before any request; the CLI calls the same functions rather than
keeping its own copies, so the same input gives the same outcome on both sides.

**Enum value sets.** `AccountValues`, `QuotaValues`, `UnitValues` — const arrays
that double as runtime CLI choice validators and as TypeScript union types
(`Account`, `Quota`, `Unit`). `MIN_YEAR` (`2012`) is the earliest served year and
`maxYear()` (next year, UTC) the latest accepted one: each summer the portal
publishes the draft budget for the following year.

## Testing

```bash
npm test          # builds, then runs `node --test` over each workspace's dist/test
npm run coverage  # the same tests in one run, with a coverage report
node --test apps/cli/dist/test/cli.test.js   # one file, after a build
```

The client's tests are in `packages/client/test/` (`query`, `http`, `engine`, `client`,
`retry-hook`, `types`), everything that drives the CLI is in `apps/cli/test/`.

- **`query.test.ts`** — query-string serialisation.
- **`http.test.ts`** — the default transport against a real loopback `http.createServer`.
- **`engine.test.ts`** — URL building, JSON decoding, error mapping, 429/503 retry, redirects — mocked transport. Three of its tests (scanNumbers, lone-surrogate repairs and a 16 MB error detail under a 128 MB heap) start a process, so they get 30 s.
- **`client.test.ts`** — the budget-data URL/param mapping and optional-parameter pruning — mocked transport.
- **`types.test.ts`** — a consumer with `exactOptionalPropertyTypes` compiled by `tsc` against the built declarations (it starts a process, so it gets 30 s), and every option given as `undefined` meaning its default.
- **`cli.test.ts`** — command parsing, the expenses/income shortcuts, validation and exit codes — mocked client.
- **`log.test.ts`** — the record helpers of `apps/cli/src/cli/log.ts` on their own (`escapeForRecord`,
  `formatLogRecord`); the CLI-level checks are P23's.
- **`output.test.ts`** — stdout redirected to a file gets every byte or an error (`stdoutWriter`;
  the bin under `ulimit -f`, P26's stdout case, 30 s since it starts a process).
- **`validate.test.ts`** — `assertValid`, `HaushaltValidationError` and how `run()` reports it.
- **`parity.test.ts`** — the same input through the CLI and through the library on one recording mock transport (`parity()` in `apps/cli/test/helpers.ts`) must give the same outcome.
- **`conformance-p*.test.ts`** — the checks shared across the `*-cli` repos (fix plan
  `.reviews/2026-10-05-exploratory/fix-plan.md` in the workspace), one file per pattern, the same
  code in every repo apart from an adapter block at the top: P1 credential redaction in CLI output,
  P2 in library objects and errors, P3 credentials across redirects, P4/P19 base-URL validation
  (P19 skipped: no environment variable), P5 the transport contract (timeout, size cap, body types,
  header shapes, resets), P6 the retry floor, P7 pipes and exit codes (spawns the built bin),
  P8/P9/P13 charset, 2xx body shapes and error classes, P10 unknown param keys and repeated flags,
  P20 the stderr warning for a plain-`http:` base URL (env-variable and other-secret cases
  skipped: no environment variable, no key), P21 the README's relative links (README.md ships
  to npmjs.com, so a link to a document the `files` allowlist leaves out must be an absolute
  GitHub URL), P23 the log records on stderr and `--log-format` (its `USAGE_EXIT` is `1`, `OUTPUT_OPTION`
  undefined: no `-o`; `secretArgv` makes the secret a base-URL password), P24 the input corpus
  (the tokens are `--id` and the enums: the account, `--quota`, `--unit`; there is no free-text
  filter and no list option, so `textInputs` and `listInputs` are empty, saying why), P25 the response corpus (a
  number a double can't carry, a subnormal that prints changed, an empty or malformed answer:
  errors naming the request, never a changed value), P27 big and odd answers (a large flat
  answer, one full of DEL characters and one in two million one-byte chunks print under a small
  heap, or one that escaped would pass
  V8's longest string is an ERROR of `bundeshaushalt.output`; a lone surrogate or invalid bytes
  are replaced with U+FFFD and reported), P28 hostile error answers (the number scan and the
  cleaning of server text linear and within a small heap; the base URL's credentials scrubbed
  from decoded server text; `quotedBody` is undefined, since the client quotes no value from a
  2xx answer, and the redirect-Location case is skipped, since this engine follows redirects:
  the client's D2 test in `engine.test.ts` checks it on the redirects it follows and refuses),
  P29 base-URL credentials (a token userinfo scrubbed, a backslash or a repaired scheme refused,
  requests to the parsed host, the stdout redaction linear and whole for glued URLs; `USAGE_EXIT`
  `1`), P30 output links (all skipped: `HAS_OUTPUT_OPTION` is false, and the adapter has stand-ins
  for the kit's `nodeFilesFor`/`LinkOwners` and a `run` that drops `env`/`files`, so the shared
  body compiles) and P31 the release pipeline (`release.yml` and `tools/sbom/` read as text).
  P26 (`-o` integrity) is left out: there is no `-o`. P24, P25, P27 and P29 read `kitParity`
  (`helpers.ts`), the kit's parity shape, imported as `parity`, so their bodies stay the shared ones.

## Continuous integration

GitHub Actions workflows under `.github/workflows/`:

- **ci.yml** — type-check, build and test on Node 22/24/26 for every push and PR; then pack each
  published app (the CLI and the MCP server), check the pack left nothing behind, install it
  globally with the registry out of reach and run its bins; `interop` runs the MCP server against
  the official client. **images.yml** builds, smoke-tests and scans both container images on every
  push and weekly (see [Container image](#container-image)).
- **release.yml** — on a `v*` tag (made by `npm run bump`), three jobs: `pack` (read-only:
  verify the tag matches `apps/cli/package.json`, the changelog, test,
  `npm pack --workspace apps/cli`, the tarball's and the notes' sha256 as job outputs), `sbom`
  (read-only: the two CycloneDX SBOMs, scoped to the `apps/cli` workspace, with the tool locked
  in `tools/sbom/` and installed with `npm ci --ignore-scripts --prefix tools/sbom`, never
  `npx`), and `release`, the only job with `contents: write`, which checks the digests and runs
  nothing but `gh release create` (tarball, SBOMs, notes). To update the tool, change its
  version in `tools/sbom/package.json` and run `npm install --package-lock-only --ignore-scripts`
  there; like `tools/docs/`, its install is never chained into an npm script.
- **publish.yml** — manual dispatch from the release tag (`gh workflow run publish.yml --ref vX.Y.Z`; the version is the tag's): both release tarballs to npm via OIDC **Trusted Publishing** (no stored `NPM_TOKEN`) with provenance, and both image archives to ghcr.io (see [Container image](#container-image)).
- **docs.yml** — build the project website (`site/`, English and German) with the TypeDoc API docs
  under `/api/`, and deploy both to GitHub Pages on each `v*` tag.
  TypeDoc runs from the isolated, lockfile-pinned `tools/docs/` toolchain because it
  needs the TypeScript 6 compiler API, which TypeScript 7 no longer ships; locally,
  run `npm ci --prefix tools/docs` once before `npm run docs`.

## MCP server (apps/mcp)

`apps/mcp` is the second published app, `@maschinenlesbar.org/bundeshaushalt-mcp` (bin
`bundeshaushalt-mcp`), released in lockstep with the CLI: `npm run bump` bumps every
published app under `apps/` together, one version, one tag. Its npm README is the root
`MCP.md` (prepack packs `<APP>.md` for an app that has one).

| Module | Role |
|---|---|
| `packages/client/src/operations.ts` | The skills' use cases as library functions (getBudgetBreakdown, comparePlanToActual, getBudgetTrend, and lookupBudgetData under them, which turns a 404 or an empty element into the reason: not published yet, or no such element that year, but throws for a 404 that is a web page or one for a past year's planned whole budget, since the endpoint must have moved; the three operations refuse an answer whose figures aren't numbers, a `HaushaltParseError`, rather than compute with it), with their traps built in. Public API of both packages. |
| `packages/log` | The log records (text/jsonl), shared by both apps; `createLogger({ program })`. |
| `src/mcp/tools.ts` | This repo's: the four tools (flat input schemas with limits, no root combinators; one object output schema each; descriptions under 2000 characters), the instructions, the licence, the hints the server's messages give. |
| `src/mcp/api.ts` | This repo's: how the kit reaches the client (`BundeshaushaltClient` as `Client`, `HaushaltError` as `ClientError`, …, `apiBase`). This client is built without credentials, so it exports no `CHECK_CLIENT_OPTIONS`: `config.ts` builds one at start to check `--base-url` and `--user-agent`, so a value the client's constructor refuses is a usage error (exit 2), never a crash. |
| `src/mcp/server.ts` | The McpServer factory, the tool types, `callTool`: deadline (`--call-timeout`, after which a tool has a moment to answer with the part it has read) plus the client's cancellation, cleaned (a text over 2000 characters cut with a mark and `truncated`; a tool that passes long text on purpose allows more with `maxFieldLength`) and fitted answers, `source` naming another origin a redirect fetched the answer from (the limiter notes each hop of this client, which follows redirects), failures as `isError` results (an upstream answer over the 16 MiB read limit says that narrower options don't help, not the result cap's `SIZE_HINT`). |
| `src/mcp/result.ts` | `cleanStrings` (control, bidi, zero-width, tag and other invisible characters dropped in values and keys, an emoji's joiners kept), `fitResult` (answers fitted under `--max-result-chars`: the page's entries dropped first, then long texts cut further, then other lists' entries, which `reason` names; `nextOffset` only for a page that lost entries; a list keeps its first entry, `notes` stay whole, and so do the lists or objects a tool names in `keepWhole` (a snapshot or a dictionary, of which a part would be wrong data; not the page); a tool error when that is not enough, naming the kept ones). |
| `src/mcp/limiter.ts` | One per process around the upstream transport: 2 in flight, 120 a minute, a pause of at most 30 s on 429 for the origin that sent it, a bounded queue; a request they would hold past its deadline refused at once. |
| `src/mcp/http.ts` | node:http adapter for the SDK's `createMcpHandler`: POST /mcp, /healthz, Host and Origin checks (the SDK does neither) and CORS for an allowed origin, 1 MiB body, 8 requests at once, timeouts. |
| `src/mcp/stdio.ts` | stdio that answers the requests it has read when stdin ends, and a line that isn't JSON-RPC with an error (-32700, -32600) and a WARN record. |
| `src/mcp/config.ts`, `run.ts`, `index.ts` | Options (`node:util` parseArgs), argv -> exit code, the bin (console into log records, SIGINT/SIGTERM, stdin's end). |
| `src/mcp/credentials.ts`, `auth.ts` | The credentials hook (api.ts's `findCredentials`; this API needs none) and the secrets redacted from results and records (`Secrets`: a value under 16 characters only as a whole occurrence, not inside a run of letters and digits of any script; a longer one, a token, wherever it stands); the HTTP bearer token of `--auth-token-file` (read once at start: no link, owned by the server's user, mode 600, one token of at least 32 characters, a regular file opened non-blocking, so a FIFO is refused at once instead of blocking the start). |

The protocol is the SDK's: `@modelcontextprotocol/server` 2.5.0, bundled with its core, zod and `@opentelemetry/api` (telemetry stays off)
(prepack). It serves the 2026-07-28 revision and the 2025 handshake (2025-11-25, 2025-06-18)
statelessly, on stdio (`serveStdio`) and HTTP. The SDK bundles AJV 8.18 into its own code to
validate tool arguments against the input schemas; an SBOM doesn't list that copy.

Accepted SDK behaviour on stdio: a client that sends `notifications/initialized` and a request
before the answer to its `initialize` (the MCP lifecycle says it must wait) gets its answers
late, at the next event on the connection, because `serveStdio` decides the protocol era from
the opening exchange. Real clients wait (the official one: three concurrent calls in ~10 ms), so
nothing is worked around here.

**The kit.** Everything in `apps/mcp` but `tools.ts`, `api.ts`, `test/helpers.ts`,
`test/tools.test.ts` and the conformance tests' adapter blocks, plus `packages/log`,
`apps/cli/src/cli/limits.ts`, `tools/image/` (but `smoke.json`), `tools/interop/` (but
`interop.json`), `tools/bump.mjs`, `tools/pack/` and the workflows `ci.yml`, `images.yml`,
`release.yml` and `publish.yml`, is the kit of `create-cli-template` (in the api-cli workspace),
the same in every repository with an MCP server: a fix lands there first and comes here with
`npm run sync-kit -- ../bundeshaushalt-cli` (run in create-cli-template; `--check` lists the
drift).

Tests (`apps/mcp/test`) run in-process over the SDK's InMemoryTransport with raw JSON-RPC (the
kit's `harness.ts`). The rules every server follows are the shared conformance tests
`conformance-m1-…` to `conformance-m12-…` (protocol and tool rules, HTTP, Host and Origin,
stdio with the built bin, config, limiter, result shaping, drain, call errors, MCP.md,
credentials, the HTTP bearer token of `--auth-token-file`: `auth.ts`, required where `api.ts`
exports `HTTP_NEEDS_AUTH_TOKEN = true`, for an API called with a personal account), each with
an adapter block naming this repo's calls and mock answers (this API needs no credentials, so
the credentials tests are skipped); `tools.test.ts` holds this server's
own (the four tools, the traps; the mock portal and the recorded answers are the client's `test/fixtures.ts`). The stdio tests start the built bin (30 s each). `tools/interop/` checks the built server against the official
client 2.5.0 (stdio and HTTP; legacy, auto and pinned 2026-07-28) in ci.yml's `interop` job;
it has its own lockfile and is never installed by the workspace, release or publish runs; the
calls it makes and the mock's answers are in `tools/interop/interop.json`.

## Container image

`tools/image/` builds both apps' images (Dockerfile targets `cli` and `mcp`) from their release
tarballs (`npm pack` output), never from source: `ADD` unpacks it onto distroless Node 24 (Debian 13, `nonroot`, uid 65532), so the image
holds exactly the files npm users get. The base, BuildKit, the test registry, skopeo (local runs
only), syft and grype are pinned in `pins.json`; bump them in the deps round. A Node or Debian
security fix reaches the image only through a new base digest, so it means a patch release.

| Script | What it does |
|---|---|
| `build.mjs` | Multi-arch OCI archive (amd64, arm64), reproducible: no provenance or SBOM attestation, timestamps from `SOURCE_DATE_EPOCH` (default: the HEAD commit's time). Two builds give the same index digest; compare index digests, not files. |
| `push.mjs` | Copies the archive to a registry with skopeo (`--all --preserve-digests`) and checks the digest the registry serves. Used for the local test registry and for ghcr.io. |
| `smoke.mjs` | First checks the image as it ships: its configured user, and the process's uid and gid without `--user`, must be 65532 (the Dockerfile's own `USER 65532:65532`, which holds even on a base without that user). Then runs it read-only, without capabilities, as an arbitrary uid: `--version`, `--help`, a network error, one request to a mock upstream (`smoke.json`), and `docker stop`, which must end a waiting call with 143 in under 5 s. |
| `sbom.mjs` | One CycloneDX SBOM per platform with syft, and with `--gate true` grype over them: a fixable high or critical finding fails. Accepted findings go into `.grype.yaml` with a reason. CI only. |

Locally (colima; the scripts never read your docker config, so no credential helper is asked):

```bash
export DOCKER_HOST=unix://$HOME/.colima/default/docker.sock
npm pack --workspace apps/cli --pack-destination dist-artifacts
node tools/image/build.mjs --app cli --tarball dist-artifacts/<tarball>.tgz --out dist-artifacts/cli.oci.tar
docker run -d -p 127.0.0.1:5000:5000 <registry pin from pins.json>
node tools/image/push.mjs --archive dist-artifacts/cli.oci.tar --to 127.0.0.1:5000/bundeshaushalt-cli:dev
node tools/image/smoke.mjs --app cli --image 127.0.0.1:5000/bundeshaushalt-cli@<index digest>
```

In CI: `images.yml` does all of it on every push and weekly, with the arm64 image smoke-tested on
an arm64 runner and the vulnerability gate. In `release.yml` the job `image` builds from the
checked tarball and records the archive's digest, `image-sbom` makes the SBOMs (no gate: the
scanner's database changes daily), `attest` signs build provenance for the tarball, the archive
and the image index, and the release attaches the archive, the image SBOMs and `SHA256SUMS`.
`publish.yml` publishes the release's own files: both tarballs to npm and both archives to
`ghcr.io/maschinenlesbar-org/bundeshaushalt-cli` and `…/bundeshaushalt-mcp` (with the run's `GITHUB_TOKEN`), each checked
first against the immutable release (`gh release verify-asset`) and the provenance `release.yml`
signed for that tag (`gh attestation verify`).
`apps/cli/test/conformance-p32-image-pipeline.test.ts` (shared) pins these rules.

As PID 1 the bin shim listens for SIGINT, SIGTERM and SIGHUP (`exitOnSignalsAsPid1`): without
a listener the kernel drops them, and `docker stop` would wait 10 s and kill.

## Website

The project website — <https://maschinenlesbar.org/bundeshaushalt-cli/> in English
and <https://maschinenlesbar.org/bundeshaushalt-cli/de/> in German — is built from
`site/` with [Jekyll](https://jekyllrb.com/), [banira](https://sebs.github.io/banira/) web
components and [Fylgja](https://fylgja.dev/) CSS, and deployed by `docs.yml` together with the
TypeDoc API reference under `/api/`. Its content comes from this repository: the README intro
and quick start, the command tree of the built CLI (`site/scripts/cli-reference.mjs`),
`Usage.md`, `GLOSSARY.md` and its German version `GLOSSARY.de.md`, the skills, and the skill
examples in `EXAMPLE.md` and `EXAMPLE.de.md`. The only repo-specific files are
`site/_config.yml` (which also says where the published manifest and the built program are:
`manifest: apps/cli/package.json`, `program: apps/cli/dist/src/cli/program.js`) and
`site/_data/project.yml` (the German intro and the access requirements);
the rest of `site/` is identical in every maschinenlesbar.org CLI, so change it in all of them
together. When the README intro changes, update the German intro in `site/_data/project.yml`.

The build also writes `sitemap.xml`: every page in both languages, and `/api/`. Crawlers
find it through `robots.txt` at the root of maschinenlesbar.org, which only the
organisation website can serve; its `site/_data/sites.yml` lists every site's sitemap, so a
new CLI gets a line there.

Every page carries a description and Open Graph tags for link previews, and the home
pages schema.org JSON-LD (`SoftwareApplication`); the preview image and the icons are the
organisation website's. `site/404.html` is this site's not-found page, in both languages.

```bash
npm run build                        # the CLI, for the command reference
cd site && npm ci && bundle install  # once (Node >= 22.12, Ruby 3.4, Bundler)
npm run serve                        # http://127.0.0.1:4000/bundeshaushalt-cli/
```

## License

Licensed under **[AGPL-3.0-or-later](LICENSE)** — see
**[LICENSING.md](LICENSING.md)**. This project does **not** accept external code
contributions; see **[CONTRIBUTING.md](CONTRIBUTING.md)**.

## The log on stderr

Every diagnostic line on stderr is a log record (`apps/cli/src/cli/log.ts`): a timestamp, a level
(`ERROR`, `WARN`, `INFO`) and a topic, `bundeshaushalt.<area>`. `--log-format text` (the
default) writes it log4j style, `<ISO 8601 UTC> <LEVEL padded to 5> [<topic>] <message>`;
`--log-format jsonl` writes one JSON object per line with exactly `ts`, `level`, `topic`
and `msg`. A record is always one line: `formatLogRecord` runs `escapeForRecord` over
the message (text) or the whole JSON object (jsonl), which writes CR and LF as `\r`/`\n`,
every other C0 control but TAB, DEL and C1 as `\u00XX`, and U+2028, U+2029 and the bidi
controls as `\uXXXX`, so no text that reaches a record, by whatever path (a server's text,
a year, account or id the user typed and the CLI echoes in `Invalid …`), can split it,
forge another one or steer the terminal. Before that a lone surrogate (half a
character, which jq rejects, stopping the whole stream) becomes U+FFFD (`toWellFormed`),
and a message longer than `MAX_RECORD_MESSAGE` (4000 characters, exported) is cut at a
code point and ends in `… (N more characters)`. The areas are `cli` (usage errors, commander's messages, unexpected errors),
`api` (the API's answers: an error status, replaced text (`onWarning`) as `WARN`, and the `--quota actual` hint after a 404 as
`INFO` — chosen from the `--quota` commander parsed, so a redirect that drops the query
string doesn't lose it — and a malformed answer, a `HaushaltParseError`: bad JSON, an empty body, the wrong
shape or content type, an unknown charset, an inexact number),
`http` (network errors, the cleartext warning) and `output` (a failed write to stdout, an answer
too deeply nested or too large to print).
Code logs through `logOf(deps)` and never
writes diagnostics with `io.err` directly. `run()` builds the logger from argv before
commander parses it (`logFormatFromArgv`, used only for the records of a parse error: the
first `--log-format` counts, and the value of one of the program's own value options is skipped, as
commander reads it; a `preAction` hook then sets the format commander parsed, so
`--user-agent --log-format=jsonl` logs text), so commander's own usage errors are records
too: its `error: …` an
ERROR of `cli` (a `(Did you mean …?)` line joined to it), the help it shows after one an
INFO record per line, and the program run without a command (or `help <unknown name>`) an
ERROR "missing command: `bundeshaushalt <subcommand>`" before that help, so every failed
run has an ERROR record (`writeCommanderErr`). The log is built with the run's
redaction (`withRedactedOutput`), which replaces a secret in the message only, before it
is escaped: the frame is never touched, and a secret is kept out of the log in either
format. `--log-format` is
wrapped in `once()` like the other global options. `CliDeps.now` makes the timestamps
testable. stdout carries data only. A failed write to stdout other than a closed pipe
(`handleOutputErrors`, in the bin shim, outside `run()`) is an ERROR record of
`bundeshaushalt.output` (`Could not write to stdout: …`), in the format argv asks for
(`processLogger`). When stdout is a regular file (`> out.json`), `defaultIO.out` writes every
byte itself (`stdoutWriter`, `writeAll`): Node's stream ignored a short write, so a file-size
limit or a full disk cut the output short with exit 0; now EFBIG or ENOSPC reaches stdout's
`error` event and exits 1 (`output.test.ts`, which also runs the bin under `ulimit -f`). Node's own process warnings (`NODE_TLS_REJECT_UNAUTHORIZED=0`) are WARN
records of `bundeshaushalt.cli` too: the bin shim installs `installWarningLog`, which
removes Node's default `warning` listener and logs `(node) <name>: <message>` through the
same logger. In `defaultDeps` a record waits for stdout (`stderrAfterStdout`): it is held
while stdout has a backlog and written, in order, once it is gone, so with `2>&1 |` and a
slow reader it never lands inside the data. Conformance test P23 checks all of this,
and its body is shared across the *-cli repos.
