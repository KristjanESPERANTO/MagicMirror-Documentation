# Logger

The MagicMirror contains a convenience wrapper for logging. Currently, this
logger is a simple proxy to the original `console.log` methods. But it might get
additional features in the future.

**Examples:**

```js
Log.info("info");
Log.log("log");
Log.error("error");
```

By default, the logger is only available in the core module file. If you want to
use the logger in the `node_helper.js`, import it at the beginning of the file:

```js
import Log from "logger";
```

A helper written as CommonJS (see [node helper](node-helper.md#commonjs-legacy))
uses `const Log = require("logger");` instead.

Remember: Much of the JavaScript code is run in the electron front-end or
browser, so check the those consoles for log output as well.
