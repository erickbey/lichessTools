# Lichess Tools load and execution workflow

This is the current browser execution order for a normal Lichess page. It describes what is known from the manifest and source code, and is intended as a guide for future performance changes.

## High-level sequence

```text
Browser matches a Lichess URL
        |
        v
Manifest loads base scripts at document_start
        |
        v
Manifest loads tool classes and resources at document_start
        |
        v
lichessTools-init.js creates the LiChessTools instance
        |
        v
init.js calls loadTool(...) for every registered tool, in explicit order
        |
        v
init.js calls lichessTools.init()
        |
        v
init() creates API/state, reads localStorage options, then calls every tool.init()
        |
        v
At document_end, lichessTools-start.js waits for window.site.info
        |
        v
start(window.site) assigns the Lichess site object and waits for lichess.load
        |
        v
applyOptions() reads current options and calls every tool.start(), in load order
        |
        v
Tools install hooks, listeners, timers, wrappers, UI, and optional resources
```

## 1. Browser and manifest loading

The manifest matches `lichess.org`, `lichess.dev`, and `testy.lichess.dev` pages. At `document_start`, it loads the base runtime, including:

- `scripts/cash.min.js`
- `scripts/cash.extra.js`
- `scripts/lichess-icons.js`
- `scripts/lichessTools.js`

The larger tool content-script block also loads helper scripts, every tool's `tool.js`, tool CSS, and `scripts/lichessTools-init.js`. The tool classes are defined before the initializer runs. The relevant manifest entries begin around [`manifest.json`](/home/erick/Documents/lichessTools/manifest.json:15) and the initializer is loaded at [`manifest.json`](/home/erick/Documents/lichessTools/manifest.json:216).

The manifest also exposes the ChessOps and D3 module bundles as web-accessible resources. They are imported by their tools when needed rather than imported directly by the main runtime.

## 2. Runtime construction

`lichessTools-init.js` creates the singleton:

```js
window.lichessTools = new LiChessTools(window, cash);
```

The constructor stores the page window and DOM helper, initializes communication, creates a random token, and removes the global icon object. See [`scripts/lichessTools-init.js`](/home/erick/Documents/lichessTools/scripts/lichessTools-init.js:1) and the constructor in [`scripts/lichessTools.js`](/home/erick/Documents/lichessTools/scripts/lichessTools.js:2).

## 3. Tool registration

The initializer calls `loadTool()` for every tool in a deliberate order. Each call:

1. Instantiates the tool class.
2. Adds it to `this.tools` and indexes it by class name.
3. Merges its translations into the global translation table.
4. Verifies that each declared dependency was already loaded.

The order and complete registration list are in [`scripts/lichessTools-init.js`](/home/erick/Documents/lichessTools/scripts/lichessTools-init.js:3). The implementation is [`loadTool()`](/home/erick/Documents/lichessTools/scripts/lichessTools.js:3158).

At this point, tool constructors and metadata exist even though most feature behavior has not started.

## 4. Initial initialization

`lichessTools.init()` runs before the Lichess site object is ready. It:

1. Stores the current page URL in `data-page-href`.
2. Initializes the API helper.
3. Registers a `pagehide` handler for network-log storage.
4. Reads options from `localStorage` into `currentOptions`.
5. Calls every tool's `init()` concurrently without awaiting one tool before starting the next.

The current implementation is [`init()`](/home/erick/Documents/lichessTools/scripts/lichessTools.js:3197). This is an important distinction: `init()` currently runs for every tool, regardless of its preference or page.

## 5. Waiting for Lichess

At document end, `scripts/lichessTools-start.js` waits until `window.site.info` exists. It then calls `lichessTools.start(window.site)`. This avoids starting feature code before the Lichess site object is available.

See [`scripts/lichessTools-start.js`](/home/erick/Documents/lichessTools/scripts/lichessTools-start.js:1).

## 6. Site assignment and option application

`start(lichess)`:

1. Marks the start time for profiling.
2. Returns if the site object is missing.
3. Assigns `this.lichess`.
4. Awaits `lichess.load`.
5. Logs the age of the Lichess site code.
6. Calls `applyOptions()`.
7. Installs a storage listener so option changes can reapply tool configuration.

See [`start()`](/home/erick/Documents/lichessTools/scripts/lichessTools.js:3218).

## 7. Tool startup order

`applyOptions()` obtains the current options, handles temporary disable/reenable behavior, and then loops through `this.tools` in registration order. For each tool it:

1. Validates that declared dependencies exist.
2. Validates that dependencies with `start()` have already run.
3. Awaits the tool's `start()` method.
4. Marks the tool as `ranStart`.
5. Records its startup duration for the debug performance table.

The loop is in [`applyOptions()`](/home/erick/Documents/lichessTools/scripts/lichessTools.js:3380).

Most tools implement preference and page checks inside `start()`. A typical pattern is:

```js
const value = lt.currentOptions.getValue('featureName');
if (!value) return;
if (!this.isRelevantPage()) return;
```

This means the tool method itself still executes even when it quickly exits.

## 8. What tools do during startup

Depending on the tool, `start()` may:

- wrap or replace Lichess functions;
- subscribe to `lt.pubsub` or Lichess UI events;
- register DOM event handlers and observers;
- start `setInterval()` or delayed timers;
- add or remove UI elements and CSS classes;
- initialize network/storage/database integrations;
- create or destroy Stockfish state;
- lazily import D3 or ChessOps;
- configure global fixes or communication behavior.

The effects are generally cleaned up by a later `start()` call when options change, but cleanup is tool-specific.

## 9. Option changes and repeated startup

When settings change, the storage listener triggers a debounced `applyOptions()`. This calls every tool's `start()` again in the same order. Tools are expected to remove old listeners, clear timers, undo wrappers, and remove generated UI before applying the new state.

This repeated-start behavior is why idempotency and cleanup are important before changing lifecycle or page routing.

## Key architectural observations

- Script loading, tool registration, initialization, and feature activation are separate phases, but the current system loads and instantiates nearly everything up front.
- `init()` does not currently use page or preference gating.
- `start()` is the main feature-activation phase and already contains many local page checks.
- Dependency order is enforced by registration order and `ranStart` checks rather than by a dynamically resolved dependency graph.
- The existing debug output reports tool startup durations, which can help validate future changes.
