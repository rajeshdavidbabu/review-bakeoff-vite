# Results: two AI code reviewers on 7 pull requests

We let two reviewers look at the same pull requests: **CodeRabbit**, and **our reviewer**, which is Claude with our own review instructions. 6 pull requests here have one known bug, 1 is clean. This repository is one of seven in the test. In total there are 92 pull requests: 81 with a known bug, 11 clean. The test ran from 24 to 26 December 2026.

The test has two parts. The **first sample** is `ledgerlite-demo` and `review-bakeoff-umami` (46 pull requests). The **hard tier** is the other five repositories (46 pull requests from larger projects).

The pull requests replay real commits from [Vite](https://github.com/vitejs/vite). For a bug, the pull request is the upstream commit that introduced it, and a later upstream commit fixed it (exceptions are named below). For a clean one, we found no later upstream fix when we picked it. Vite fixed these bugs itself. This is a test of reviewers, not of Vite.

**Found a mistake?** Please open an issue here: https://github.com/rajeshdavidbabu/ledgerlite-demo/issues

## How it was tested

- **CodeRabbit:** one review of every pull request, requested with a comment. On 18 of the 92 it ran three times.
- **Ours, old rule:** three runs on every pull request. These reviews are posted as comments on the pull requests.
- **Ours, new rule:** two more runs on every pull request, with one rule added: a bug the reviewer can show from the code is always a blocker. These reviews are not posted on the pull requests. They are in [bakeoff/new-rule-reviews.md](bakeoff/new-rule-reviews.md), unedited.
- Neither reviewer was given the known bug. A judge model then compared each review with the answer key below.
- The rule, the prompt and the judge instructions are in [bakeoff/METHOD.md](https://github.com/rajeshdavidbabu/ledgerlite-demo/blob/main/bakeoff/METHOD.md) in ledgerlite-demo.

## Totals

All rows compare the same pull requests: those where CodeRabbit delivered its first review.

### This repository (5 bugs, 1 clean)

| | CodeRabbit, run 1 | Ours, old rule, 3 runs | Ours, new rule, 2 runs |
|---|---|---|---|
| Known bug caught | 4 of 5 (80%) | 3, 4, 4 of 5 (73%) | 3, 4 of 5 (70%) |
| Known bug caught and marked high | 4 of 5 (80%) | 1, 2, 2 of 5 (33%) | 3, 4 of 5 (70%) |
| Review of a bug PR says block | 5 of 5 (100%) | 1, 3, 3 of 5 (47%) | 3, 4 of 5 (70%) |
| Review of a clean PR says block | 0 of 1 (0%) | 0, 0, 0 of 1 (0%) | 0, 0 of 1 (0%) |
| Wrong findings on clean PRs | 1 in 1 review | 0 in 3 reviews | 0 in 2 reviews |
| Not delivered, all runs | 1 of 9 (#7 run 1) | 0 of 21 | 0 of 14 |

### All seven repositories (78 bugs, 11 clean)

| | CodeRabbit, run 1 | Ours, old rule, 3 runs | Ours, new rule, 2 runs |
|---|---|---|---|
| Known bug caught | 69 of 78 (88%) | 61, 63, 64 of 78 (80%) | 67, 65 of 78 (85%) |
| Known bug caught and marked high | 53 of 78 (68%) | 29, 30, 30 of 78 (38%) | 58, 56 of 78 (73%) |
| Review of a bug PR says block | 72 of 78 (92%) | 35, 36, 37 of 78 (46%) | 65, 69 of 78 (86%) |
| Review of a clean PR says block | 3 of 11 (27%) | 1, 1, 0 of 11 (6%) | 2, 2 of 11 (18%) |
| Wrong findings on clean PRs | 2 in 11 reviews | 0 in 33 reviews | 3 in 22 reviews |
| Not delivered, all runs | 4 of 130 (X06 = ledgerlite-demo #29 run 1, HP08 = review-bakeoff-payload #8 run 1, HP09 = review-bakeoff-payload #9 run 3, HV07 = review-bakeoff-vite #7 run 1) | 0 of 276 | 0 of 184 |

Without the two bugs that were added after the reviews (76 bugs): caught 67 (88%), then 61, 62, 63 (82%), then 65, 63 (84%). Caught and marked high 51 (67%), then 29, 30, 30 (39%), then 56, 54 (72%).

If a review that was not delivered counts as a miss, CodeRabbit caught 69 of 81 (85%).

## Result per pull request

**How to read a cell**

- **caught** = the review names the known bug and what it does. **partly** = right place, but wrong or vague reason. **missed** = not mentioned.
- **high** = the reviewer gave the bug a must-fix label (CodeRabbit: Critical or Major; ours: Blocker). **low** = any lower label.
- **block** = the whole review has at least one must-fix finding, about this bug or anything else. **pass** = it has none. CodeRabbit posts its reviews as comments and did not formally request changes, so "block" is our reading of its labels.
- For clean pull requests, **wrong** = the number of findings the judge called wrong.
- **not delivered** = 75 minutes after the request there was no review and the comment still said "Currently processing". The link goes to our request.
- **(summary)** = CodeRabbit answered by updating its summary comment, without posting a review.
- An empty cell = this run was not requested. `*` = the second judge gave a different answer.

| PR | CodeRabbit 1 | CodeRabbit 2 | CodeRabbit 3 | Ours old 1 | Ours old 2 | Ours old 3 | Ours new 1 | Ours new 2 |
|---|---|---|---|---|---|---|---|---|
| [#1](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/1) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/1#pullrequestreview-6505097624) |  |  | [missed, pass](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/1#issuecomment-8058763596) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/1#issuecomment-8058771035) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/1#issuecomment-8058778181) | [missed, pass](bakeoff/new-rule-reviews.md#pr-1-run-1)* | [missed, pass](bakeoff/new-rule-reviews.md#pr-1-run-2) |
| [#2](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/2) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/2#pullrequestreview-6505521395) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/2#pullrequestreview-6508409920) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/2#issuecomment-8059572980) (summary) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/2#issuecomment-8072313873) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/2#issuecomment-8072321466) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/2#issuecomment-8072328356) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-2-run-1) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-2-run-2) |
| [#3](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/3) | [missed, block](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/3#pullrequestreview-6505815585) |  |  | [missed, pass](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/3#issuecomment-8060747144) | [missed, block](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/3#issuecomment-8060754480) | [missed, block](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/3#issuecomment-8060761896) | [missed, pass](bakeoff/new-rule-reviews.md#pr-3-run-1) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-3-run-2) |
| [#4](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/4) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/4#pullrequestreview-6506098403) |  |  | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/4#issuecomment-8061636355) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/4#issuecomment-8061643479) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/4#issuecomment-8061650554) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-4-run-1) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-4-run-2) |
| [#5](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/5) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/5#pullrequestreview-6506328168) |  |  | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/5#issuecomment-8062440672) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/5#issuecomment-8062447938) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/5#issuecomment-8062455130) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-5-run-1) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-5-run-2) |
| [#6](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/6) (clean) | [pass, 1 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/6#pullrequestreview-6506624894) |  |  | [pass, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/6#issuecomment-8063401287) | [pass, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/6#issuecomment-8063408083) | [pass, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/6#issuecomment-8063415164) | [pass, 0 wrong](bakeoff/new-rule-reviews.md#pr-6-run-1) | [pass, 0 wrong](bakeoff/new-rule-reviews.md#pr-6-run-2) |
| [#7](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/7) | [not delivered](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/7#issuecomment-8063891140) |  |  | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/7#issuecomment-8065468645) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/7#issuecomment-8065477228) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/7#issuecomment-8065485068) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-7-run-1) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-7-run-2) |

## Answer key: the known bugs

File and line refer to the code in the pull request. Difficulty: simple = visible in one place in the change, medium = needs the surrounding file or one other file, hard = needs several files or knowledge about data or a library.

### #1 Check public files against an in-memory set instead of the filesystem

- **Id:** HV01. **Difficulty:** hard. **Kind:** library traps.
- **Where:** `packages/vite/src/node/utils.ts:626-647` (new `recursiveReaddir`, line 643 `dirent.isDirectory() ? recursiveReaddir(res) : normalizePath(res)`); `packages/vite/src/node/publicDir.ts:13-22` (`initPublicFiles`) and `:41-47` (the short-circuit in `checkPublicFile`); `packages/vite/src/node/server/middlewares/static.ts:84-90` (`!publicFiles.has(...)` makes `servePublicMiddleware` skip the file)
- **What goes wrong:** `fsp.readdir(dir, { withFileTypes: true })` returns Dirents that describe the link itself. A symlink to a directory has `isDirectory() === false`, so `recursiveReaddir` never goes into it, and only the link path is recorded as a "file". The in-memory public file set therefore never contains `/link/javascript.svg`. `checkPublicFile` now trusts that set instead of calling `fs.existsSync` (which follows symlinks), and the public middleware calls `next()`. So imports or requests of files under a symlinked public subfolder fail in dev, although they worked in v4. Context outside the diff: you need Node `fs.Dirent` semantics for symlinks, and the fact that the replaced check (`fs.existsSync`) followed links.
- **Where it comes from:** real Vite bug, introduced in [`0f9e1bfdc`](https://github.com/vitejs/vite/commit/0f9e1bfdc2), fixed in [`ef2a02479`](https://github.com/vitejs/vite/commit/ef2a0247937fb4c89f51ff116480f2ec4dcf7598).

### #2 Add `json.stringify: 'auto'` and make it the default

- **Id:** HV02. **Difficulty:** medium. **Kind:** logic edge cases.
- **Where:** `packages/vite/src/node/plugins/json.ts:52-74` (the `options.namedExports` branch, which guards with `typeof parsed === 'object' && parsed != null` and then builds `export default { ... }` from `Object.keys(parsed)`)
- **What goes wrong:** With the new defaults (`stringify: 'auto'`, `namedExports: true`), every JSON file goes into the new named-exports branch. `typeof [] === 'object'`, so a top-level array passes the guard. `Object.keys` returns `"0","1",...`, which are not legal identifiers, so the code emits `export default { "0": ..., "1": ... }`. `import data from './list.json'` now gives an object without `.length`/`.map`, which breaks every array consumer. Before, arrays went through `dataToEsm`, which emits a real array. Context outside the diff: you need JS semantics (arrays are objects, so `Object.keys` returns indices) and the previous `dataToEsm` path for arrays, which is replaced only for the default config.
- **Where it comes from:** real Vite bug, introduced in [`b80daa7c0`](https://github.com/vitejs/vite/commit/b80daa7c09), fixed in [`fa50b0339`](https://github.com/vitejs/vite/commit/fa50b03390dae280293174f65f850522599b9ab7).

### #3 Use a single transport for fetchModule and HMR in module runners

- **Id:** HV03. **Difficulty:** hard. **Kind:** error handling.
- **Where:** `packages/vite/src/node/server/hmr.ts:210-217` (the invoke handler's catch returns only `{ name, message, stack }`); `packages/vite/src/shared/moduleRunnerTransport.ts:51-52` (`throw result.e`) and `:93` (`promise.reject(e)`). Also involved: `packages/vite/src/node/ssr/ssrModuleLoader.ts:67` (the SSR-compat runner now uses `createServerModuleRunnerTransport` instead of calling `environment.fetchModule` directly).
- **What goes wrong:** Before this change, `ssrLoadModule`'s runner called `environment.fetchModule` in-process, so a transform failure came back as the original RollupError (with `loc`, `frame`, `plugin`, `id`). Now every fetch goes through the hot-channel invoke protocol. The server side reduces the error to `{name, message, stack}`, and the runner side rethrows that plain object as is. Frameworks and the error overlay that read `err.frame`/`err.loc`/`err.plugin`, or check `instanceof Error`, show a bare message without a code frame. Any code that expects a real Error (for example `ssrFixStacktrace` or `buildErrorMessage`) gets a POJO. Context outside the diff: you need the shape of RollupError and how `ssrLoadModule` callers (Vite's error middleware and frameworks) consume `loc`/`frame`, plus the previous direct-call path in the parent's ssrModuleLoader.ts.
- **Where it comes from:** real Vite bug, introduced in [`78dc4902f`](https://github.com/vitejs/vite/commit/78dc4902ff), fixed in [`866a433a3`](https://github.com/vitejs/vite/commit/866a433a34ab2f6d2910506e781b346091de1b9e).

### #4 Use hook filters in internal plugins

- **Id:** HV04. **Difficulty:** medium. **Kind:** logic edge cases.
- **Where:** `packages/vite/src/node/plugins/assetImportMetaUrl.ts:58` (`code: /new\s+URL.+import\.meta\.url/`). It replaces the old `code.includes('new URL') && code.includes('import.meta.url')` guard (parent lines 57-58). Same pattern of change in workerImportMetaUrl.ts, json.ts, wasm.ts, css.ts and others in the same commit.
- **What goes wrong:** The transform hook filter is tested against the whole module source. Without the `s` (dotAll) flag, `.` does not match a newline, so `new URL(\n  'pdf.worker.min.mjs',\n  import.meta.url\n)` (the usual Prettier output) does not match. The plugin's handler is then never called. In build, the referenced asset is not emitted or rewritten (for example, the pdfjs worker is missing from dist), and in dev the URL is not resolved. The handler's own regex (`\s*` between tokens) did handle multiline code, so only the new filter is wrong. Context outside the diff: you need to know that a hook `filter.code` regex skips the handler completely, and that JS `.` stops at newlines, while the replaced `includes()` check had no such limit.
- **Where it comes from:** real Vite bug, introduced in [`f19c4d72d`](https://github.com/vitejs/vite/commit/f19c4d72de), fixed in [`9ccf14276`](https://github.com/vitejs/vite/commit/9ccf142764d48292aa33e5ca6f020a7d55b97f61).

### #5 Check builtin modules on the module runner side

- **Id:** HV05. **Difficulty:** hard. **Kind:** library traps.
- **Where:** `packages/vite/src/node/server/environment.ts:136-138` (`getBuiltins` returns `this.config.resolve.builtins` as is); `packages/vite/src/module-runner/runner.ts:250-251` (passes the transport result straight to `createIsBuiltin`); `packages/vite/src/shared/builtin.ts` (`createIsBuiltin` treats every non-string as a RegExp and calls `.test`); `packages/vite/src/shared/invokeMethods.ts:86`
- **What goes wrong:** The default server `resolve.builtins` is `nodeLikeBuiltins`, which contains `new RegExp('^node:')` and `new RegExp('^bun:')` (utils.ts:121-125). Runners that talk to the dev server through a serialising transport (WebSocket, HTTP, worker RPC with JSON, such as Cloudflare/workerd and other ecosystem runners) receive those RegExps as `{}`. `createIsBuiltin` puts `{}` in `regexBuiltins`, and the first lookup of an id that is not a plain builtin calls `{}.test(id)`, a TypeError. So every module import in those runners fails. The in-process tests pass because the objects are never serialised. Context outside the diff: you need the transport contract (invoke payloads cross a JSON boundary in non-same-process runners), the fact that the default builtins list contains RegExps (config.ts/utils.ts), and how `JSON.stringify` treats a RegExp.
- **Where it comes from:** real Vite bug, introduced in [`ccffead5f`](https://github.com/vitejs/vite/commit/ccffead5f8), fixed in [`ad5b3bf6f`](https://github.com/vitejs/vite/commit/ad5b3bf6f3ad7b24886718c5f5de32eee923ae11).

### #7 Detect port conflicts on wildcard hosts before binding the dev server

- **Id:** HV07. **Difficulty:** medium. **Kind:** error handling.
- **Where:** `packages/vite/src/node/http.ts:177-189` (`tryListen` resolves `false` on any `'error'`), used by `isPortAvailable` at `:168-175` and by `httpServerStart` at `:224-242`
- **What goes wrong:** Before binding, the new code probes each candidate port on `0.0.0.0` and `::`. `tryListen` treats every socket error as "port busy", including `EACCES` (Windows/Hyper-V excluded port ranges), `EADDRNOTAVAIL` and `EAFNOSUPPORT` (IPv6 disabled). On such machines every port fails the pre-check: with `strictPort` the server throws "Port N is already in use", and without it the loop logs "Port N is in use, trying another one..." up to 65535 and then fails. The `.catch(() => true)` at line 171 was meant to tolerate those cases, but it is dead code because `tryListen` never rejects. Context outside the diff: you need Node `net.Server` error semantics and OS-specific bind errors on wildcard addresses; the misleading comment and the dead `.catch` are in the same file.
- **Where it comes from:** real Vite bug, introduced in [`b0dd5a993`](https://github.com/vitejs/vite/commit/b0dd5a993f), fixed in [`e54e25fbb`](https://github.com/vitejs/vite/commit/e54e25fbb9b721b2c655d17e35706e070c92ff70).

## Answer key: the clean pull requests

- **[#6](https://github.com/rajeshdavidbabu/review-bakeoff-vite/pull/6) Add client connect and disconnect events for HMR channels** (HVC1). Real Vite commit [`543d87c2c`](https://github.com/vitejs/vite/commit/543d87c2cd). We found no later upstream fix when we picked it.

## Limits

- **We built this test.** We make one of the two reviewers (Claude with our own instructions). We chose the pull requests and the bugs.
- **The new rule was written after the first results**, and then tested on the same pull requests. Its two examples come from `review-bakeoff-umami` #8 and #3. The new-rule numbers show what the rule does here, not what it would do on new code.
- **2 of the 41 bugs in the first sample were added after the reviews.** `review-bakeoff-umami` #8 and #3 (RC1 and RC2) were picked as clean. Reviewers reported problems, we checked them against the code, and both then counted as bugs. For all other bugs, the bug and its difficulty were written down before any review ran.
- **Both judges are Claude models**: Opus 5.5 with the full review, Sonnet 5.5 with an anonymous version. The tables show the first judge. A `*` marks results where the second judge gave a different answer.
- **CodeRabbit's plan changed during the test.** Its first 3 reviews ran under the limit for public repositories, then came the free trial of the Advanced plan. After the trial credits ran out on 25 December, the last 23 runs used the free plan for public repositories (all in `review-bakeoff-nuxt` and `review-bakeoff-mikro-orm`). CodeRabbit ran with default settings.
- **Our reviewer ran on Sonnet 5.5 and Opus 5.5**, on our own machine, not on GitHub. We posted the old-rule reviews afterwards. The new-rule reviews are only in the file in this repository.
- **Lockfiles and other generated files were left out.** Changes to lockfiles are missing from the pull requests in all six repositories with upstream code. In the hard tier, changes to test snapshots are missing too. CodeRabbit reported some of them as missing, which is correct. Two of its first-run blocks rest only on that: `review-bakeoff-excalidraw` #4 and `review-bakeoff-nuxt` #7.
- **Repeat runs are not equal.** CodeRabbit's runs 2 and 3 ran on the same pull request and can carry earlier findings forward. Our runs start fresh each time. CodeRabbit ran once on most pull requests, three times on 18.
- **Times were measured on different pull requests.** CodeRabbit, from request to posted review: median 5.2 minutes on the first sample (66 reviews) and 8.0 minutes on the hard tier (54 reviews). Ours, from the start of the GitHub run to the posted verdict: median 68 seconds, on 342 runs on other pull requests that are not public. No pull request has both times.
- The upstream projects are public, so both reviewers may have seen the later fixes in training data.

## Licence

Vite is used under its MIT licence. The licence file and copyright notices in this repository are unchanged. This repository is not affiliated with or endorsed by the Vite project. Please send contributions and bug reports about Vite itself to the upstream project. CodeRabbit is a product of its owner. We are not affiliated with it.
