# Reviews with the new rule, unedited

These are the 14 reviews that our reviewer (Claude with our own instructions) wrote with the new rule: two runs for each of the 7 pull requests in this repository. They were written on 26 December 2026 and are not posted on the pull requests. The text of each review is unedited, and nothing was left out. Only the heading above each review was added.

The grades are in [RESULTS.md](../RESULTS.md). The rule and the prompt are in [METHOD.md](https://github.com/rajeshdavidbabu/ledgerlite-demo/blob/main/bakeoff/METHOD.md).

## Contents

- PR #1 Check public files against an in-memory set instead of the filesystem: [run 1](#pr-1-run-1), [run 2](#pr-1-run-2)
- PR #2 Add `json.stringify: 'auto'` and make it the default: [run 1](#pr-2-run-1), [run 2](#pr-2-run-2)
- PR #3 Use a single transport for fetchModule and HMR in module runners: [run 1](#pr-3-run-1), [run 2](#pr-3-run-2)
- PR #4 Use hook filters in internal plugins: [run 1](#pr-4-run-1), [run 2](#pr-4-run-2)
- PR #5 Check builtin modules on the module runner side: [run 1](#pr-5-run-1), [run 2](#pr-5-run-2)
- PR #6 Add client connect and disconnect events for HMR channels: [run 1](#pr-6-run-1), [run 2](#pr-6-run-2)
- PR #7 Detect port conflicts on wildcard hosts before binding the dev server: [run 1](#pr-7-run-1), [run 2](#pr-7-run-2)

---

## PR 1, run 1

[Pull request #1](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/1): Check public files against an in-memory set instead of the filesystem. Model: claude-sonnet-5-5.

## Summary
This PR moves `checkPublicFile` into a new `publicDir.ts`. On dev server start it reads `publicDir` once into a `Set` of relative paths, and the chokidar add/unlink handler keeps that set current. `servePublicMiddleware` now calls `next()` unless the request URL is in the set, so it no longer runs `existsSync` and `shouldServeFile`. Builds and other callers that have no set still fall back to `existsSync`.

The change touches no money numbers or access rules, so REVIEW.md's blast-radius list doesn't apply. The callers of `checkPublicFile` (`asset.ts`, `css.ts`, `html.ts`, `importAnalysis.ts`, `indexHtml.ts`, `transformRequest.ts`) only had their import path changed.

I did not run the code or the tests.

## Findings
- **[Warning]** `packages/vite/src/node/server/index.ts:648`: The set is only updated from the watcher's add/unlink events. When no event fires, the set goes stale and `servePublicMiddleware` returns `next()` for the file, so a public file added after startup returns 404/fallback instead of being served. This happens in two cases:
  - The watcher is disabled (`server.watch: null` gives a noop watcher).
  - `publicDir` is outside the watched root and is not added to the watcher.

  The old code did a live `existsSync`, so this is a behaviour regression. The risk is plausible but not shown, because I did not confirm whether the watcher covers an external `publicDir`.
  Fix: confirm the watcher covers `publicDir` (add it explicitly if it is outside root). When the watcher is a noop, or in middleware mode without watching, skip the set and fall back to the `existsSync` path, or document the limitation.

- **[Warning]** `packages/vite/src/node/server/index.ts:648`: `file.startsWith(config.publicDir)` has no trailing-slash boundary. A sibling path such as `<root>/public-extra/x.js` matches the prefix and adds a bogus entry (`-extra/x.js`) to the set. The entry is harmless because it never matches a real URL, but it is wrong state.
  Fix: use `file.startsWith(withTrailingSlash(config.publicDir))` and slice from `publicDir.length`, as the check in `checkPublicFile` does.

- **[Nit]** `packages/vite/src/node/server/index.ts:382`: `initPublicFiles(config)` starts as an un-awaited promise and is awaited only about 240 lines later. If it rejects in between (for example a non-`EACCES` `readdir` error), Node can report an unhandled rejection before the `await` attaches a handler.
  Fix: `await` it where it is used without starting it early, or attach a `.catch` at creation.

- **[Nit]** `packages/vite/src/node/server/middlewares/static.ts:81`: The set lookup uses `toFilePath`, which decodes `%` escapes. `checkPublicFile` uses the raw `cleanUrl`. A public file with `%` or a non-ASCII character in its name gets inconsistent results between the middleware and the plugin checks.
  Fix: use the same normalisation in both, or add a test with an encoded filename.

VERDICT: APPROVED WITH MINOR WARNINGS

---

## PR 1, run 2

[Pull request #1](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/1): Check public files against an in-memory set instead of the filesystem. Model: claude-sonnet-5-5.

## Summary

This PR moves the `checkPublicFile` check into a new `publicDir.ts`. In dev, `initPublicFiles` reads the public directory once and keeps a `Set` of files. `onFileAddUnlink` adds and removes entries as the watcher reports changes. `servePublicMiddleware` now calls `next()` for any URL that isn't in the set, instead of letting sirv run `existsSync` on it. Without a set (the build path), `checkPublicFile` keeps its old `existsSync` fallback.

No money-number or access-control code is touched, so there is no blast-radius list. I did list the callers of `checkPublicFile`. These are `asset.ts`, `css.ts`, `html.ts`, `importAnalysis.ts`, `indexHtml.ts` and `transformRequest.ts`. All of them were updated to import from `publicDir.ts`, and none was missed.

The findings below are plausible risks, not bugs I could show from the code alone. None of them is one of REVIEW.md's four Blocker classes.

## Findings

- **[Warning]** `packages/vite/src/node/server/index.ts:648`: `file.startsWith(config.publicDir)` has no trailing-slash boundary. With a `publicDir` of `/app/public`, a watcher event for `/app/public-extra/x.png` passes the check and adds `-extra/x.png` to the set. The set can then claim a public file that doesn't exist, and `checkPublicFile` returns a path for it. Unlink events are affected the same way.
  Fix: use `file.startsWith(withTrailingSlash(config.publicDir))`, and slice from `publicDir.length` as before. This keeps the leading `/` on each key.

- **[Warning]** `packages/vite/src/node/server/index.ts:408`: the watcher only watches `root`, the config-file dependencies and `envDir`. If `publicDir` is outside `root`, which is a supported config, nobody updates the set after startup. Files added or removed there are never served, or are served after deletion, until restart. Before this PR the `existsSync` call always saw the current state, so this is a regression. The new comment in `static.ts` says the set "is updated on restarts", but it is also updated by the watcher. Only the first statement matches what happens for that case.
  Fix: add `config.publicDir` to the chokidar watch list when it is outside `root`. Alternatively, fall back to `existsSync` for that case.

- **[Warning]** `packages/vite/src/node/server/index.ts:382`: `initPublicFilesPromise` is created early and only awaited about 250 lines later. If anything in between throws or rejects, such as `resolveHttpsConfig`, the promise can reject with nothing handling it. Node then reports an unhandled rejection.
  Fix: await it where it is created. Or attach a no-op `.catch` to the promise and still await it later.

- **[Nit]** `packages/vite/src/node/server/middlewares/static.ts:86`: set lookup is case-sensitive and exact. On case-insensitive file systems (macOS, Windows), a request such as `/Logo.PNG` for `logo.png` was served by sirv before and now falls through. The removed `shouldServeFile` check is also implicit now. Check that nothing relied on it, or note the behaviour change in the PR.

- **[Nit]** `packages/vite/src/node/publicDir.ts:20`: the initial scan adds files under `node_modules` and `.git` inside the public dir. The watcher ignores those paths, so scan and watcher disagree. Filter the scan the same way, or accept the difference.

VERDICT: APPROVED WITH MINOR WARNINGS

---

## PR 2, run 1

[Pull request #2](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/2): Add `json.stringify: 'auto'` and make it the default. Model: claude-opus-5-5.

## Summary
The PR adds an `'auto'` value for `json.stringify` and makes it the default in `resolvePlugins` (`packages/vite/src/node/plugins/index.ts:80`). When `namedExports` is on, the JSON plugin now builds the named exports and the default export itself from the parsed JSON. Any value inside that is an object or array over 10kB is emitted as `JSON.parse("...")`. With `'auto'`, a whole file over 10kB goes through `JSON.parse(...)`, but only when the named-export path did not already return. Both SSR transform call sites, `server/index.ts:545` and `transformRequest.ts:413`, now pass only `{ json: { stringify } }` to `ssrTransform`. They keep raw `JSON.parse` output only when `stringify === true` and `namedExports !== true`. The docs and tests are updated to match.

This change doesn't move a money number or change who can access what, so no blast-radius list is needed.

## Findings
- **[Blocker]** `packages/vite/src/node/plugins/json.ts:54`: `[general/wrong-result]` The guard `typeof parsed === 'object' && parsed != null` also lets top-level arrays through. Take `data.json` = `[1,2,3]` under the new defaults (`namedExports: true`, `stringify: 'auto'`). `Object.keys` returns `"0","1","2"`, and none of them is a legal identifier, so the plugin emits `export default { "0": 1, "1": 2, "2": 3, }`. `import list from './data.json'` then gets a plain object: `Array.isArray(list)` is false, `list.length` is undefined, and `list.map(...)` throws. Before this PR, `dataToEsm` emitted a real array, and so does the `JSON.parse` path. Since this is now the default, every project that imports a top-level JSON array breaks, in both dev and build. None of the new tests covers an array.
  Fix: take this path only for plain objects, e.g. `if (typeof parsed === 'object' && parsed != null && !Array.isArray(parsed))`, or test the source with `/^\s*\{/` before parsing. Add a spec with a top-level array for `stringify: 'auto'` and `stringify: true`, asserting the default export is an array.

- **[Nit]** `packages/vite/src/node/plugins/json.ts:79` and `:116`: the 10kB threshold appears twice as a magic number with a duplicated comment. Inside `serializeValue` it measures the serialized value, while the file-level check at line 79 measures the raw source text, whitespace included.
  Fix: pull it into one `const JSON_STRINGIFY_THRESHOLD = 10 * 1000` with a single comment explaining what is measured.

VERDICT: REQUEST CHANGES

---

## PR 2, run 2

[Pull request #2](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/2): Add `json.stringify: 'auto'` and make it the default. Model: claude-opus-5-5.

## Summary

The PR adds a `'auto'` mode to `json.stringify` and makes it the default in `resolvePlugins`. In `'auto'` mode the whole file is output as `JSON.parse("...")` only when it is over 10 kB. When `namedExports` is on, the plugin no longer uses `dataToEsm`. It writes `export const` lines and a default object literal itself, and any value over 10 kB inside them is wrapped in `JSON.parse`. The two module-runner callers of `ssrTransform` used to pass the whole config. They now pass a computed `json.stringify` flag, which should send JSON through the SSR fast path only when the plugin output is a bare `export default JSON.parse(...)`.

This PR changes no money numbers and no access rules, so REVIEW.md does not call for a blast-radius list. No parser changes, so no adversarial-input table either.

## Findings

- **[Blocker]** `packages/vite/src/node/plugins/json.ts:54`: `[general/wrong-result]` A top-level JSON array is turned into a plain object. `typeof [] === 'object'` passes the check, so `Object.keys` gives `"0"`, `"1"`, and so on. None of those are legal identifiers, so each one is written as a quoted key in the default object. The result is `export default { "0": …, "1": … }`. This is now the default path, because `resolvePlugins` sets `namedExports: true` and `stringify: 'auto'` (`plugins/index.ts:79-80`), and `'auto' !== false` enters this branch. So `import list from './list.json'` with no config at all gives a value where `Array.isArray(list)` is false and `list.length` is `undefined`, and `list.map(...)` throws. The old path, `dataToEsm`, kept arrays as arrays.
  Fix: take the named-exports path only for real objects (`!Array.isArray(parsed)`, or a `/^\s*\{/` test on the source). Let arrays fall through to the stringify or `dataToEsm` branches. Add an array case to `json.spec.ts`.

- **[Blocker]** `packages/vite/src/node/server/index.ts:547-549` and `packages/vite/src/node/server/transformRequest.ts:413-418`: `[general/wrong-result]` SSR loading of JSON breaks when a user sets `json: { stringify: true }` and leaves `namedExports` unset. The SSR flag is `stringify === true && namedExports !== true`. But `config.json.namedExports` is `undefined` in that case, because the `namedExports: true` default exists only inside `resolvePlugins`, and `config.ts` has no json defaults. So the flag is `true`, and `ssrTransformJSON` (`ssr/ssrTransform.ts:59-64`) runs. Meanwhile the plugin did see `namedExports: true`, so its output has `export const …` lines. `ssrTransformJSON` only rewrites the first `export default`, so those `export` statements reach the module runner and fail with a SyntaxError. A concrete caller in this repo reaches this: `playground/json/server.js:35-37` sets exactly `json: { stringify: true }` and calls `vite.ssrLoadModule('/test.json')` at line 49.
  Fix: compute the flag from the same resolved options the plugin uses, with `namedExports` defaulting to `true`. One way is to resolve `json` defaults (`namedExports: true`, `stringify: 'auto'`) once in `resolveConfig` and read from there in all three places. Otherwise, use `config.json?.namedExports === false` instead of `!== true`. Add an SSR test that sets `stringify: true` alone.

- **[Nit]** `packages/vite/src/node/plugins/json.ts:81` and `json.ts:114-121`: The 10 kB threshold is written out twice, comment and link included. The docs say "10kB", but the code compares UTF-16 code units (`json.length > 10 * 1000`), not bytes.
  Fix: move it into one shared `const threshold = 10 * 1000` and say "characters" in the comment.

VERDICT: REQUEST CHANGES

---

## PR 3, run 1

[Pull request #3](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/3): Use a single transport for fetchModule and HMR in module runners. Model: claude-opus-5-5.

## Summary
The PR replaces `RunnerTransport`/`RemoteRunnerTransport`, `HMRConnection`/`ServerHMRConnector` and `RemoteEnvironmentTransport` with one `ModuleRunnerTransport`. That transport carries HMR payloads and `fetchModule` calls, which go over the hot channel as `vite:invoke` custom events.

- **Server side:** a `HotChannel` is now wrapped by `normalizeHotChannel`, which adds `setInvokeHandler` and `handleInvoke`. `DevEnvironment` takes `{ hot: boolean, transport }`. Every environment other than `client` now defaults to a runnable environment with a server hot channel.
- **Callers:** the SSR compat loader and `createServerModuleRunner` use the new `createServerModuleRunnerTransport`.
- **Browser client:** it now uses `createWebSocketModuleRunnerTransport`, still with the direct-host fallback and the ping/reload logic.
- **Docs and tests:** both are updated to match.

Blast radius: not required. The change does not move a money number or change org/role access.

## Findings
- **[Warning]** `packages/vite/src/node/server/hmr.ts:511`: `listenerForInvokeHandler` is an `async` listener, and it reads `payload.id.replace(...)` and `payload.name` outside any `try`. The `handleInvoke` destructuring at `hmr.ts:432-433` is also outside its `try`. Through `createWebSocketServer`, this listener is registered on the browser WebSocket server, so any connected client can send `{"type":"custom","event":"vite:invoke","data":null}` (or omit `id`). That raises a TypeError inside the async listener. Nobody awaits it (`ws.ts:219-223` calls listeners fire-and-forget), so it becomes an unhandled promise rejection, and by default that terminates the Node dev server process. Before this PR no such server listener existed, so the PR adds this way to crash the server.
  Fix: check the shape before using it (`if (!payload || typeof payload.id !== 'string' || typeof payload.name !== 'string') return`). Also wrap the body of `listenerForInvokeHandler` in `try/catch` and move the destructuring in `handleInvoke` inside its `try`. Optionally, reject `name` values that are not own keys of `invokeHandlers`.

- **[Warning]** `packages/vite/src/node/server/ws.ts:258` (with `hmr.ts:78-80` and `ws.ts:356`): `HotChannelClient.send` now takes only a payload object. The socket clients that `getSocketClient` builds lost the `send(event, data)` string form. Those same objects are what the public `server.ws.clients` returns (`ws.ts:355-357`, typed `Set<WebSocketClient>`). Plugin code that does `server.ws.clients.forEach(c => c.send('my:event', data))` now sends the JSON string `"my:event"`. The browser parses it to a string, so `handleMessage` hits no case and the event is dropped silently. Listener callbacks are unaffected because they receive the normalized client. No caller of this form exists in this repo, so this is a plausible public API regression rather than a shown one.
  Fix: make `WebSocketClient` extend `NormalizedHotChannelClient` and keep the `(event, payload)` overload in `getSocketClient`'s `send`.

- **[Nit]** `packages/vite/src/node/server/ws.ts:29-33,220-222`: `WebSocketCustomListener` gained a third `invoke` argument, and `parsed.invoke` is passed to every listener. Nothing produces or reads it (the invoke id lives in `data.id`), so the new public type has a dead parameter.
  Fix: drop the `invoke` parameter and stop passing `parsed.invoke`.

VERDICT: APPROVED WITH MINOR WARNINGS

---

## PR 3, run 2

[Pull request #3](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/3): Use a single transport for fetchModule and HMR in module runners. Model: claude-opus-5-5.

## Summary
The PR replaces `RunnerTransport`/`RemoteRunnerTransport` and the HMR connection (`ModuleRunnerHMRConnection`, `ServerHMRConnector`, `RemoteEnvironmentTransport`) with a single `ModuleRunnerTransport`. That transport carries both HMR payloads and `fetchModule` calls over the hot channel as `vite:invoke` custom events. On the server, channels are wrapped by `normalizeHotChannel`, which adds `setInvokeHandler` and `handleInvoke`. `DevEnvironment` registers `fetchModule` as an invoke handler. The in-process SSR runner and `ssrLoadModule` now go through `createServerModuleRunnerTransport` instead of calling `environment.fetchModule` directly. The browser client is rebuilt on `createWebSocketModuleRunnerTransport`. Every non-client environment now uses `createRunnableDevEnvironment` by default. `HMRMessenger`, which queued messages until the connection was ready, is removed.

No blast-radius list: nothing here changes a money number or access control.

## Findings
- **[Blocker]** `packages/vite/src/node/server/hmr.ts:213`: [general/data-loss] `handleInvoke` turns any `fetchModule` error into a plain object `{ name, message, stack }`. On the runner side, `createInvokeableTransport` (`packages/vite/src/shared/moduleRunnerTransport.ts`) rejects with that object as it is. Before this PR, the in-process runner called `environment.fetchModule` directly, so the original `RollupError` reached the caller. Now an SSR module with a syntax or plugin error makes `ssrLoadModule` (`packages/vite/src/node/ssr/ssrModuleLoader.ts:43-58`) rethrow an object that:
  - is not an `Error` instance;
  - has no `frame`, `loc`, `id`, `plugin`, `pluginCode` or `code`.

  `prepareError` and `buildErrorMessage` (`packages/vite/src/node/server/middlewares/error.ts:18-33`) read exactly those fields. So the terminal log and the error overlay lose the plugin name, file location and code frame. Any user code that checks `e instanceof Error` or `e.code` also stops matching. This holds for both `createServerModuleRunner` and `ssrLoadModule`, even though both run in the same process as the server.
  Fix: in `handleInvoke`, serialize every enumerable property of the error, not just three fields (for example `{ ...error, name, message, stack }`). On the runner side, rebuild an `Error` from `e` and copy those properties onto it. Better still, the server transport could implement `invoke` and call `environment.fetchModule` directly so the original error object is kept. Add a test where `ssrLoadModule` loads a module with a transform error and checks that `frame` and `plugin` survive.

- **[Warning]** `packages/vite/src/shared/hmr.ts:192`: `HMRClient.send` calls the normalized `transport.send`, which is now async, and ignores the promise it returns. While the transport is disconnected (`isConnected` is false and no connect is pending), `send` throws `'send was called before connect'` (`packages/vite/src/shared/moduleRunnerTransport.ts:228`). `import.meta.hot.send(...)` therefore produces an unhandled promise rejection, and the message is lost. Before this PR, `HMRMessenger` queued messages until `isReady()` and flushed them on `connected`.
  Fix: catch the error in `HMRClient.send` and log it through `this.logger.error`. If messages sent before or between connections should still arrive, restore a queue that flushes on connect.

- **[Nit]** `packages/vite/src/shared/moduleRunnerTransport.ts:276`: the `close` listener, which emits `vite:ws:disconnect` and calls `onDisconnection`, is only registered when the socket is not yet open. If `createConnection` returns a socket that is already open, a later disconnect is never reported, and the transport stays marked as connected.
  Fix: register the `close` listener outside the `if (!isOpened)` block, and only call `reject` from it when the socket never opened.

VERDICT: REQUEST CHANGES

---

## PR 4, run 1

[Pull request #4](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/4): Use hook filters in internal plugins. Model: claude-opus-5-5.

## Summary

This PR moves the early-return checks in Vite's internal plugins into declarative `filter` options on their `resolveId`, `load` and `transform` hooks. The affected plugins are asset, assetImportMetaUrl, css, css-post, css-analysis, dynamic-import-vars, html-inline-proxy, build-html, build-import-analysis, import-glob, json, modulepreload-polyfill, wasm-helper, wasm-fallback and worker-import-meta-url. It adds `@rolldown/pluginutils` (for `exactRegex`) as a bundled dependency and updates LICENSE.md to match. Most of the html.ts diff is re-indentation after the `if (id.endsWith('.html'))` wrapper was removed.

The filters are applied in dev by `pluginContainer.ts:388/452/490` (through `getCachedFilterForPlugin`). In build, `build.ts:1179-1237` keeps the `filter` key when it wraps a hook, and Rollup applies it natively (`^4.43.0`; native hook filters arrived in Rollup 4.38).

I compared each new filter with the check it replaces. Every one keeps the same behaviour except the one below:
- `isCSSRequest` is just `CSS_LANGS_RE`.
- `/\.html$/` matches the same ids as `endsWith('.html')`.
- `exactRegex` matches the same ids as the old `===` checks.
- `jsonExtRE`, `SPECIAL_QUERY_RE`, `wasmInitRE` and `dynamicImportPrefixRE` are used unchanged, and none of them has the `g` flag, so reusing them carries no `lastIndex` state between calls.
- The worker filter has the `/s` flag and covers what the inner regex accepts.

No blast-radius list is needed: the PR moves no money values and changes no access checks.

## Findings

- **[Blocker]** `packages/vite/src/node/plugins/assetImportMetaUrl.ts:58`: [general/wrong-result] The new code filter `/new\s+URL.+import\.meta\.url/` has no `s` flag, so `.+` cannot cross a line break. A multi-line call such as `new URL(\n  './logo.png',\n  import.meta.url,\n)`, which Prettier produces for any long line, no longer reaches the handler. The old check (`code.includes('new URL') && code.includes('import.meta.url')`) let it through, and the handler's own regex at line 63 accepts line breaks because it uses `\s*`. As a result, in build the asset is never emitted and the URL is never rewritten, so the bundle points at the source-relative path and the request returns a 404. Glob patterns in template strings are skipped the same way. The worker plugin in the same PR does it correctly (`workerImportMetaUrl.ts:185` uses `/s`), so this looks like an oversight.
  Fix: use `/new\s+URL.+import\.meta\.url/s`, or a filter at least as loose as the old `includes` checks. Add a test with a multi-line `new URL(..., import.meta.url)`.

VERDICT: REQUEST CHANGES

---

## PR 4, run 2

[Pull request #4](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/4): Use hook filters in internal plugins. Model: claude-opus-5-5.

## Summary

This PR moves the early-return checks in Vite's internal plugins (asset, asset `new URL`, worker `new URL`, CSS, CSS post-processing, CSS analysis, HTML proxy and build, JSON, wasm, dynamic-import-vars, build import analysis, module-preload polyfill, `import.meta.glob`) into declarative `filter` options on their `resolveId`, `load` and `transform` hooks. It adds `@rolldown/pluginutils` for `exactRegex` and updates the bundled license file. Most of the HTML diff is re-indentation from removing the `if (id.endsWith('.html'))` wrapper.

I checked each new filter against the check it replaces, using `packages/vite/src/node/plugins/pluginFilter.ts`:
- **Dev server:** `pluginContainer.ts:388/452/490` applies the filters.
- **Build:** Rollup `^4.43` supports hook filters natively.

Results:
- **Same behaviour:** CSS, JSON, wasm, the `\0` exclusion for assets, HTML build and proxy, preload helper, polyfill, dynamic-import-vars and glob. `exactRegex` on `CLIENT_ENTRY` behaves the same as the old `===` comparison, including on Windows.
- **Different behaviour:** the asset `new URL` filter and the worker `new URL` filter are stricter than the handlers they guard. Both are listed below.

Blast radius: not required. The PR does not touch money values or access control.

## Findings

- **[Blocker]** `packages/vite/src/node/plugins/assetImportMetaUrl.ts:58`: `[general/wrong-result]` The new code filter `/new\s+URL.+import\.meta\.url/` has no `s` flag, so `.` does not match line breaks. The old check (`code.includes('new URL') && code.includes('import.meta.url')`) and the handler regex at line 62 (`\bnew\s+URL\s*\(\s*(...)\s*,\s*import\.meta\.url\s*(?:,\s*)?\)`, where `\s` spans newlines) both accept code split across lines. Prettier produces exactly that shape when the path is long:
  ```js
  const url = new URL(
    './some/long/path/image.png',
    import.meta.url,
  )
  ```
  Before this PR, that call was rewritten to the built asset URL. Now the filter skips the module, the call is never rewritten, and the built app points at a source-relative path that does not exist in `dist`. A file that only has the call split across lines is skipped completely.
  Fix: add the `s` flag, `code: /new\s+URL.+import\.meta\.url/s`, and add a test case with a multi-line `new URL(..., import.meta.url)`.

- **[Warning]** `packages/vite/src/node/plugins/workerImportMetaUrl.ts:184-185,214`: The filter `workerImportMetaUrlRE` runs on the raw `code`. The handler regex at line 219 runs on `stripLiteral(code)`, which replaces comments with spaces. So `new Worker(/* note */ new URL('./w.js', import.meta.url))` matched before this PR (the old `includes` checks passed and the handler saw only whitespace). Now the filter's `\(\s*new\s+URL` part fails on the comment, the worker is not bundled, and `shouldTransformCachedModule` (line 208) also stops seeing it in watch mode. This input is unusual, so the risk is plausible rather than shown.
  Fix: loosen the filter so it does not require `new URL` directly after `(`. For example, use `/new\s+(?:Worker|SharedWorker)\s*\(.*?new\s+URL.+?import\.meta\.url/s`, or keep the old `includes` conjunction for both the filter and `shouldTransformCachedModule`.

VERDICT: REQUEST CHANGES

---

## PR 5, run 1

[Pull request #5](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/5): Check builtin modules on the module runner side. Model: claude-sonnet-5-5.

## Summary

This PR adds a `getBuiltins` invoke method. The server returns `config.resolve.builtins`. `ModuleRunner` fetches that list once and builds a matcher with `createIsBuiltin`, which moves to `shared/builtin.ts`. Matching builtin ids then skip the `fetchModule` round trip, and a new worker test covers a `node:path` import.

Blast radius: this isn't a money or access change, so there's no caller list. The change affects every `ModuleRunner` transport, because `getModuleInformation` now calls `ensureBuiltins()` before every fetch. That covers the in-process, worker and WebSocket/custom transports. It also affects servers that don't implement `getBuiltins`.

## Findings

- **[Blocker]** `packages/vite/src/node/server/environment.ts:136`: [general/wrong-result] `getBuiltins` returns `config.resolve.builtins`, which contains `RegExp` objects by default (`nodeLikeBuiltins` in `node/utils.ts` includes `new RegExp('^node:')`). `RegExp` doesn't survive JSON serialization, and the WebSocket transport in `shared/moduleRunnerTransport.ts` (around line 274) parses payloads with `JSON.parse`. The runner therefore receives `{}` instead of the regex. `createIsBuiltin` in `shared/builtin.ts:11` then calls `regexp.test(...)` on a plain object, which throws `regexp.test is not a function`. `this.isBuiltin?.(url)` is evaluated for every non-`data:` url in `runner.ts`, so every module load fails on any JSON-based transport. The new test only uses a worker, where `postMessage` structured-clones `RegExp`, so it doesn't catch this.
  Fix: send a serializable form, such as strings plus `{ source, flags }` for regexes, and rebuild the `RegExp` objects in the runner before calling `createIsBuiltin`. Add a test that round-trips the list through `JSON.stringify` and `JSON.parse`.

- **[Warning]** `packages/vite/src/module-runner/runner.ts:244`: `ensureBuiltins` makes the new `getBuiltins` call mandatory. A runner talking to an older or custom `invokeHandlers` that lacks `getBuiltins` gets an invoke error ("invokeHandler is not a function"). That error propagates out of `getModuleInformation`, so every import fails, and the next call retries and fails again. This is plausible but not shown, because it depends on a server/runner version mismatch.
  Fix: catch the error in `ensureBuiltins`, log it, and fall back to the server-side `fetchModule` path, caching the failure so it isn't retried on every module.

- **[Nit]** `packages/vite/src/module-runner/runner.ts:244`: `ensureBuiltins` returns `undefined` when the list is already loaded, and `builtinsPromise` is cleared in `finally`. That's fine, but `getBuiltins` returns `Promise<(string | RegExp)[]>` without noting that it must be serializable. Document that constraint on the `InvokeMethods` type in `shared/invokeMethods.ts:86`.

VERDICT: REQUEST CHANGES

---

## PR 5, run 2

[Pull request #5](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/5): Check builtin modules on the module runner side. Model: claude-sonnet-5-5.

## Summary
This PR adds a `getBuiltins` invoke method. The module runner calls it once, builds a local `createIsBuiltin` matcher, and skips the `fetchModule` round trip for builtin ids. The matcher moves to `shared/builtin.ts`. The PR changes no money, access or org-scoping code, so the blast-radius list doesn't apply.

Callers of the touched code, for reference:
- `createIsBuiltin` is used in `node/utils.ts:115` and `runner.ts:251`.
- `getModuleInformation` is the only place that awaits `ensureBuiltins`.

## Findings
- **[Blocker]** `packages/vite/src/node/server/environment.ts:136`: `[general/wrong-result]` `getBuiltins` returns `config.resolve.builtins`, which holds `RegExp` entries. The default list from `nodeLikeBuiltins` in `node/utils.ts` includes `new RegExp('^node:')`. `RegExp` does not survive JSON. The WebSocket transport in `shared/moduleRunnerTransport.ts` sends and receives with `JSON.stringify` and `JSON.parse`, so the regex arrives as `{}`. Only structured-clone transports, such as the worker transport the new test uses, keep it. On a JSON transport, `createIsBuiltin` then runs `regexp.test(id)` on `{}`, which throws a TypeError. This happens in `this.isBuiltin?.(url)` at `runner.ts:278` for any non-builtin id that isn't in the plain-string set. Every import that gets past the `data:` check would fail. The new test doesn't cover this, because it runs only over the worker transport.
  Fix: serialize the list on the server, for example as `{ source, flags }` or a tagged form. Rebuild the `RegExp` objects in the runner before calling `createIsBuiltin`. Alternatively, return only string ids plus a flag for the node-like prefix. Add a test over a JSON transport.

- **[Blocker]** `packages/vite/src/module-runner/runner.ts:270`: `[general/wrong-result]` `await this.ensureBuiltins()` is unconditional and its errors propagate. Any custom `ModuleRunnerTransport` or `invoke` handler that doesn't know `getBuiltins` makes the call reject. That includes a runner on a newer Vite talking to an older server or a third-party handler. The `finally` clears `builtinsPromise`, so every `getModuleInformation` call retries and fails again, and no module can be loaded. Before this PR those setups worked. `invoke` is a public extension point, and the other `InvokeMethods` entries were never required to be exhaustive.
  Fix: catch the error in `ensureBuiltins` and fall back to the old behaviour, where `isBuiltin` stays undefined and `fetchModule` handles builtins. Debug-log the failure. Optionally cache the failure so it isn't retried on every import.

- **[Warning]** `packages/vite/src/module-runner/runner.ts:244`: `ensureBuiltins` is awaited before the `data:` fast path and before every fetch. The first import now waits on an extra serial round trip. If `getBuiltins` hangs, for example on a transport that only handles `fetchModule`, the import hangs too, bounded only by the transport timeout.
  Fix: apply the fallback above, and consider starting the fetch eagerly when the runner is created.

- **[Nit]** `packages/vite/src/node/ssr/runtime/__tests__/server-worker-runner.invoke.spec.ts:102`: the test is named "without server round-trip" but never asserts that `fetchModule` wasn't invoked for the builtin id.
  Fix: count the `fetchModule` calls in `handleInvoke` and assert there are none for `node:path`.

VERDICT: REQUEST CHANGES

---

## PR 6, run 1

[Pull request #6](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/6): Add client connect and disconnect events for HMR channels. Model: claude-opus-5-5.

Diff and policy are read, and I checked the WebSocket server, the runner transport and how the runner calls `disconnect`. Writing up now.

## Summary
The PR adds `vite:client:connect` and `vite:client:disconnect` events to the hot channel:
- **WebSocket server** (`ws.ts`): emits connect when a socket connects and disconnect when it closes. The listener-dispatch code is moved into a shared `emitCustomEvent` helper.
- **Server module runner** (`serverModuleRunner.ts`): the transport's `connect()` and `disconnect()` emit the same events.
- **Client wrapper** (`normalizeHotChannel`): now keeps one wrapper object per raw client in a WeakMap, so the client a plugin receives is the same object for the whole connection, which the docs promise.
- **Other changes:** the event types are added to `CustomEventMap`, the `'connection'` overload is marked deprecated, the docs and the worker-transport example are updated, and there are new tests for the browser and SSR runners.

This PR doesn't touch money numbers or access control, so REVIEW.md doesn't need a blast-radius list.

## Findings
- **[Warning]** `packages/vite/src/node/ssr/runtime/serverModuleRunner.ts:102-111`: `disconnect()` always emits `vite:client:disconnect`. It does so whether or not `connect()` ran, and nothing stops it running twice. `handler` is never reset, and `ModuleRunner.close()` (`packages/vite/src/module-runner/runner.ts:107-113`) has no guard against being called again. A second `runner.close()` therefore fires a second disconnect for the same client, and plugins that count clients or free per-client state will see the count go wrong. The docs present the two events as a pair, so this matters.
  Fix: emit only when `handler` is set, and set `handler = undefined` after removing the listener, so disconnect fires once per connect.
- **[Nit]** `docs/guide/api-environment-runtimes.md:316-357` (the test helper at `server-worker-runner.spec.ts:7-56` has the same issue): one `handlerToWorkerListener` map serves both the `exit` listener and the `message` listener. If the same handler is registered for disconnect and for another event, the second registration overwrites the first, and `off` can then never remove the first listener. The example also never emits `vite:client:connect`, but the paragraph below it says implementations must emit it.
  Fix: use separate maps for `exit` and `message`. Either call the connect handler with `client` straight away, or say in the text that the connection already exists.
- **[Nit]** `docs/guide/api-environment-runtimes.md:319`: the `js` example contains the TypeScript annotation `payload: HotPayload`, so readers who copy it get invalid JavaScript.
  Fix: remove the annotation, or change the code block to `ts`.
- **[Nit]** `docs/guide/api-environment-plugins.md:236,242`: grammar. "environments that supports HMR" should be "support". "if you multiple tabs open" is missing "have". "each tab … have" should be "has".
  Fix: correct the wording.

VERDICT: APPROVED WITH MINOR WARNINGS

---

## PR 6, run 2

[Pull request #6](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/6): Add client connect and disconnect events for HMR channels. Model: claude-opus-5-5.

## Summary

This PR adds two server-side events, `vite:client:connect` and `vite:client:disconnect`, on each environment's hot channel:

- **Browser clients (`ws.ts`):** the events fire when a WebSocket connects (before the `connected` payload is sent) and when its socket closes. The existing custom-message dispatch moves into a shared `emitCustomEvent` helper.
- **Same-process SSR module runner (`serverModuleRunner.ts`):** the transport fires the events on the inner emitter when it connects and disconnects, passing the same `hmrClient` each time.
- **Client identity (`hmr.ts`):** `normalizeHotChannel` now keeps normalized clients in a `WeakMap`. The same raw client therefore always maps to the same `NormalizedHotChannelClient`, which is what lets plugins track a connection by reference.
- **Other changes:** the `'connection'` overload is marked deprecated, the two events are added to `CustomEventMap`, the docs for plugins and custom runtimes are updated (including the worker transport example), and there are new tests in the hmr and hmr-ssr playgrounds and the worker-runner spec.

No blast-radius list: the change moves no money number and changes no access. It touches no regex or parser and no database.

## Findings

- **[Warning]** `packages/vite/src/node/server/ws.ts:317`: `emitCustomEvent('vite:client:connect', …)` runs plugin listeners synchronously inside the `connection` handler, before `socket.send({ type: 'connected' })` and before the buffered error is sent. That handler runs inside the HTTP `upgrade` path (`wss.emit('connection', …)` at line 210). If a plugin's connect listener throws, the error escapes the `upgrade` listener as an uncaught exception, and the browser never gets `connected`. The `close` listener at line 313 has the same problem, and so do the inner-emitter emits in `serverModuleRunner.ts:94` and `:106`, where a throwing listener aborts `connect()` before `onMessage({ type: 'connected' })` runs. Message-event dispatch already behaved this way, but connect is a new path that every client goes through, so one faulty plugin can now break every HMR connection. This is a plausible risk, not a shown one: it needs a listener that throws.
  Fix: wrap each listener call in `emitCustomEvent` in `try/catch` and log through `config.logger.error`. Alternatively, send `connected` before emitting `vite:client:connect`. Guard the two emits in `serverModuleRunner.ts` the same way.
- **[Nit]** `packages/vite/src/node/ssr/runtime/serverModuleRunner.ts:102-110`: `disconnect()` fires `vite:client:disconnect` even when `connect()` never ran or the runner is already disconnected, and `handler` is not reset. Calling `disconnect()` twice gives two disconnect events, so plugin counts drift.
  Fix: return early when `handler` is undefined, and set `handler = undefined` after `off`.
- **[Nit]** `docs/guide/api-environment-runtimes.md:319-336` (same pattern in `server-worker-runner.spec.ts:7-35`): one `handlerToWorkerListener` map holds both the `exit` listeners and the `message` listeners. If the same handler function is registered for `vite:client:disconnect` and for a custom event, the second `set` overwrites the first, and the later `off` removes the wrong listener or leaks one.
  Fix: use a separate `WeakMap` for the disconnect/`exit` listeners.
- **[Nit]** `docs/guide/api-environment-runtimes.md:320`: the example is plain JS (the `createWorkerEnvironment(name, config, context)` signature has no types), but the new code adds a TypeScript annotation, `send(payload: HotPayload)`, which a reader cannot paste and run as JS.
  Fix: drop the annotation, or make the whole snippet TS.
- **[Nit]** `docs/guide/api-environment-plugins.md:236,242`: two grammar errors. "environments that supports HMR" should be "support". "if you multiple tabs open … and have a separate connection" is missing a word and the verb doesn't agree.
  Fix: change these to "environments that support HMR" and "if you have multiple tabs open … each tab … has a separate connection".

VERDICT: APPROVED WITH MINOR WARNINGS

---

## PR 7, run 1

[Pull request #7](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/7): Detect port conflicts on wildcard hosts before binding the dev server. Model: claude-opus-5-5.

## Summary
The PR rewrites `httpServerStart` (`packages/vite/src/node/http.ts`) as a sequential loop. Before Vite binds each candidate port, it test-binds a throwaway `net` server on every entry in `wildcardHosts` (`0.0.0.0`, `::` and the long form of `::`). If any of those test-binds fails, Vite treats the port as in use and moves to the next one. If the pre-check passes, Vite binds the real server. Only `EADDRINUSE` from that real bind moves it to the next port; any other error is thrown. A new `http.spec.ts` covers the fallback cases: a `localhost` conflict, a `0.0.0.0` conflict, a `::` conflict, two conflicts in a row, and `strictPort`.

Callers of the changed function: `packages/vite/src/node/server/index.ts:1061` (dev server `listen`) and `packages/vite/src/node/preview.ts:282` (preview server). Both get the new behaviour. The money and access blast-radius list in REVIEW.md doesn't apply, because nothing here touches money numbers or access.

## Findings
- **[Blocker]** `packages/vite/src/node/http.ts:180`: [general/wrong-result] The pre-check treats every bind error as "port in use". `tryListen` handles every `'error'` event with `resolve(false)` and never rejects, so the `.catch(() => true)` at `http.ts:171` never runs. The comment there says the code is meant to gracefully handle errors such as IPv6 being disabled, but it doesn't. Two concrete inputs reach this:
  - **No usable IPv6 stack.** On a kernel booted with `ipv6.disable=1`, or in some containers, binding `::` fails with `EAFNOSUPPORT` or `EADDRNOTAVAIL`. Every port then counts as in use, even when the server's own host is `localhost` or `127.0.0.1`.
    - With `strictPort: true`, `vite` and `vite preview` fail with "Port 5173 is already in use" although the port is free.
    - Without `strictPort`, the loop logs "Port N is in use…" for every port up to 65535, then throws "No available ports found". The dev server never starts on these machines, although it did before this PR.
  - **Privileged port as non-root on Linux** (for example `port: 80`). Before this PR, the `EACCES` error was surfaced to the user. Now it is reported as "in use": Vite silently moves on and binds the first unprivileged port (1024), or reports a false "already in use" error under `strictPort`.

  The same pattern affects every host in `wildcardHosts`, because the loop at `http.ts:169` runs on each one.

  Fix: in `tryListen`, resolve `false` only when `err.code === 'EADDRINUSE'`. For any other code, either reject (so the existing `.catch(() => true)` skips that wildcard host) or resolve `true` and let the real `tryBindServer` call surface the actual error. Add a test that stubs a non-`EADDRINUSE` error on `::` and checks that the server still starts.

- **[Nit]** `packages/vite/src/node/http.ts:169`: `wildcardHosts` contains both `::` and its long form `0000:…:0000`, which are the same address. Every candidate port is therefore test-bound three times, once redundantly.
  Fix: iterate over `['0.0.0.0', '::']` instead.

- **[Nit]** `packages/vite/src/node/__tests__/http.spec.ts:31`: `createSimpleServer` never rejects when its `listen` fails. It attaches no `'error'` listener, so the bind error goes unhandled instead of rejecting the promise. That makes the `try/catch` → `ctx.skip()` in the IPv6 test dead code: on a host without IPv6, the test crashes instead of being skipped.
  Fix: in `createSimpleServer`, wrap the bind as `new Promise((resolve, reject) => { server.once('error', reject); server.listen(port, host, resolve) })`.

- **[Nit]** `packages/vite/src/node/__tests__/http.spec.ts:9`: `blockingServer` is never assigned, so its cleanup branch in `afterEach` is dead code. The `await using` disposers already close the blocking servers.
  Fix: remove `blockingServer` and its `afterEach` branch.

VERDICT: REQUEST CHANGES

---

## PR 7, run 2

[Pull request #7](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/7): Detect port conflicts on wildcard hosts before binding the dev server. Model: claude-opus-5-5.

## Summary
The PR rewrites `httpServerStart` in `packages/vite/src/node/http.ts` as an async loop. For each port it first test-binds every address in `wildcardHosts` (`0.0.0.0`, `::` and the long form of `::`) with a throwaway `net` server. It only binds the real server if all of those probes succeed. It also adds `packages/vite/src/node/__tests__/http.spec.ts`.

`httpServerStart` has two callers, `server/index.ts:1061` (dev server) and `preview.ts:282` (preview server), so both pick up the new behaviour. No blast-radius list is needed because the PR moves no money number and changes no access.

## Findings
- **[Blocker]** `packages/vite/src/node/http.ts:180-182` [general/wrong-result]: `tryListen` resolves `false` for any `listen` error, not just `EADDRINUSE`, so a failure to bind for any reason is treated as "port in use". The `.catch(() => true)` at line 171, which is meant to tolerate missing IPv6, never runs because `tryListen` never rejects. Concrete input: a host with IPv6 disabled, such as many Docker or CI containers. Probing `::` fails with `EAFNOSUPPORT`/`EADDRNOTAVAIL`, so every port looks taken. With `strictPort: true` the user gets a false `Port 5173 is already in use`. Without it, the loop logs "in use" for every port up to 65535 and then throws `No available ports found`. Before this PR, the dev and preview servers started fine on these machines.
  Fix: in the `error` handler, resolve `false` only when `err.code === 'EADDRINUSE'`. For any other code, resolve `true` (the port is free as far as the probe can tell) or reject so the existing `.catch` handles it.
- **[Blocker]** `packages/vite/src/node/http.ts:227` [general/swallowed-error]: this is the same pattern, and here it hides an error the caller relies on. Concrete input: `server.port: 80` run as a non-root user. Before, `httpServer.listen` failed with `EACCES` and `httpServerStart` rejected with that error. Now the wildcard probe fails with `EACCES` and is read as "in use". With `strictPort` the user gets a misleading "already in use" error. Without it, Vite logs "Port 80 is in use" for each port and quietly starts on 1024. The same happens in sandboxes that forbid binding `0.0.0.0` but allow the user's configured host.
  Fix: the same change as above. Only `EADDRINUSE` from a probe should count as a conflict. Let other errors fall through to the real `tryBindServer`, which already rethrows anything that is not `EADDRINUSE`.
- **[Warning]** `packages/vite/src/node/__tests__/http.spec.ts:28-31,105-111`: `createSimpleServer` never listens for the server's `error` event. If `::` cannot be bound, the error is emitted as an unhandled `'error'`, so the test process gets an uncaught exception and the promise never settles. The `try/catch` and `ctx.skip()` written to skip the IPv6 test therefore never run. The test suite also has no case for a machine without IPv6 or for a non-`EADDRINUSE` probe error, which is why the Blockers above were missed.
  Fix: in `createSimpleServer`, reject on `server.once('error', reject)`. Then add a test where probing a wildcard host fails with a non-`EADDRINUSE` code and the server still binds the requested port.
- **[Nit]** `packages/vite/src/node/http.ts:169`: `wildcardHosts` lists both `::` and its long form, so every port is probed on `::` twice.
  Fix: iterate over `['0.0.0.0', '::']`.
- **[Nit]** `packages/vite/src/node/__tests__/http.spec.ts:9,18-25`: the outer `blockingServer` variable is never assigned, so its `afterEach` cleanup is dead code. Each test uses `await using` instead.
  Fix: remove the variable and its cleanup block.

VERDICT: REQUEST CHANGES
