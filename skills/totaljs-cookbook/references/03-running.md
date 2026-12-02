# 3. Running, debug and release

`index.js`:

```js
require('total5');
const options = {};
options.release = process.argv.includes('--release') || process.argv.includes('release');
Total.run(options);
```

| Command | Mode | Note |
|---|---|---|
| `node index.js` | debug | port **8000**, the watcher recompiles changed JavaScript (controllers, actions, modules, definitions); views are read fresh on every request |
| `node index.js release` | release | views are cached, HTML is minified |

- In debug mode you **don't need to restart** the server after editing files — the watcher does it on its own (see "After a change" below). When `config` changes, the watcher restarts the whole process.
- A numeric argument sets the port: `node index.js 8001`.
- The debug runner creates `index.js.json`, `index.js.map` and `index.pid` in the project root → they belong in `.gitignore`.
- In production the app can listen on a unix socket: `options.unixsocket = '/path/app.socket'; options.unixsocket777 = true;`

### After a change: what is reloaded and how to know

The watcher of the debug mode treats two kinds of files differently:

| What changed | What happens | In the log |
|---|---|---|
| JavaScript that must be recompiled: `controllers/`, `actions/`, `schemas/`, `modules/`, `definitions/`, `plugins/` | the application is restarted with the new code | a line `--- UPD --- [ 2026-01-15 10:20:44 ] --------> /actions/items.js` |
| A view (`views/`) | nothing is restarted, the next request renders the new view | nothing |
| A static file (`public/`) | served as it is on the next request | nothing |
| `config` | the whole process is restarted | the start banner again |

The log is the output of the debug process: the terminal it runs in, or the file the output is written to (for example `logs/debug.log`).

- **After editing JavaScript, wait for its `UPD` line** and for the port to answer again before testing. The restart usually takes a few seconds, but a busy watcher can take much longer, so a fixed pause is a guess: a test that runs too early silently checks the old code and "passes" or "fails" for the wrong reason.
- **After editing only a view or a static file, test at once.** There will be no line in the log to wait for.
- Save a real change: the watcher looks for changed content, and `touch` alone may not be noticed.
- A restart empties everything kept in the memory of the process: `MAIN`, `CACHE`, the counters of `BLOCKED()` and cached sessions. A test of a rate limit has to finish between two restarts.
- `ON('ready')` runs again after every restart, so a handler of it must be safe to repeat.

```bash
# before the edit: how many times the log already mentions the file
count=$(grep -c '/actions/items.js' logs/debug.log)

# ... edit actions/items.js ...

# wait until the watcher picked up this change and the application answers again
until [ "$(grep -c '/actions/items.js' logs/debug.log)" -gt "$count" ]; do sleep 2; done
until curl -s -o /dev/null http://localhost:8000/; do sleep 2; done
```

### Running code in a live application: `runtime.js`

A file `runtime.js` saved in the root of the application (next to `index.js`) is **run once inside the running process, without a restart**. The framework looks for it every 5 seconds, deletes it and evaluates its content as server-side code. It needs `total5` 0.0.20 or newer and works in debug and release mode.

Use it for one-off work on a live application: to look at what is in memory (`MAIN`, `REPO`), to call an action, to refresh loaded data or to repair a value. A restart would empty `MAIN` and `CACHE`; this script doesn't.

```js
// runtime.js: runs once in the running application, then the file is gone
var output = {};
output.products = MAIN.products ? MAIN.products.length : 0;
output.version = CONF.version;

// The script has no session: a protected action needs an identity, otherwise it answers 401
var ai = new User({ id: 'ai', name: 'AI', sa: true });

ACTION('Items|refresh').user(ai).callback(function(err, response) {
	output.refresh = err ? err.toString() : response;

	// The script returns nothing, so the result is written to a file (or to the log with console.log)
	Total.Fs.writeFile(PATH.root('runtime.json'), JSON.stringify(output, null, '\t'), NOOP);
});
```

- **It runs once.** The file is deleted before the code runs. To run the code again, save the file again. In a cluster only one process takes it.
- **Wait for it.** The file is picked up within about 5 seconds, and a file changed less than a second ago is left for the next check (it may still be being written). The file disappearing means the code started; then read the output.
- **The content is the body of a function.** All globals are there (`CONF`, `MAIN`, `DATA`, `ACTION`, `FUNC`, `MODS`…) and so is `require` for Node.js built-ins. A relative `require('./file')` is resolved against the framework, not the project, so build paths with `PATH.root()`. There is no top-level `await`: use callbacks, `.then()` or wrap the code in `(async function() { … })();`.
- **A protected action needs an identity.** An action with `user`, `sa` or `permissions` fails with `401` when it is called without a session. Pass one with `.user(new User({ id: 'ai', name: 'AI', sa: true }))` ([section 8](08-actions.md), "Calling a protected action without a request").
- **Nothing is returned.** Write the result to a file or to the log. A thrown error is reported through `Total.error()` and the application keeps running; an error inside a callback or a promise is yours to catch.
- **Nothing is undone.** Whatever the script changes in memory stays until the next restart, and what it writes to the database stays for good.
- The debug watcher ignores `.js` files in the root, so saving `runtime.js` does not restart the application.
- `$script : maintenance.js` in `config` changes the filename (relative to the root). An empty value turns the feature off ([section 25](25-security.md)).

`runtime.js` is not a place for application code. Anything that should survive a restart belongs in `definitions/`, `modules/`, `actions/` or a plugin.

> **Gotcha:** don't start Total.js via `node -e "require('total5'); Total.run()"`. The `flow-flowstream.js` module reads `process.argv[1]`, which doesn't exist with `-e`, and the app crashes. Always run a file.

Recommended `.gitignore`:

```
index.js.json
index.js.map
index.pid
runtime.js
tmp/
public/download/
```
