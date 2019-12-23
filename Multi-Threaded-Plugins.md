[![CodeEngine](https://engine.codes/img/logos/banner.svg)](https://engine.codes)

### Tutorial
- [Adding and Deleting Files](Advanced-Plugins)
- **Multi-Threaded Plugins**
  - [Refactor the Plugin](#refactor-the-plugin)
  - [Passing Options](#passing-options)
- [Accessing All Files](Accessing-All-Files)
- [Automatic Rebuilds](Automatic-Rebuilds)
- [Other Plugin APIs](Other-Plugin-APIs)



Multi-Threaded Plugins
----------------------------------
CodeEngine uses [worker threads](https://nodejs.org/api/worker_threads.html#worker_threads_worker_threads) to speed-up build times by processing many files simultaneously across multiple threads. If you want your plugin to be able to take advantage of multi-threading, then you need to meke one small change to it.

Rather than implementing the `processFile()` method directly in the `Plugin` object, you should instead implement it in a separate file and just reference it, like this:

```
processFile: "/path/to/my/script.js"
```

By setting `processFile` to a file path rather than a function, CodeEngine will automatically load your script into each of its worker threads instead of the main thread.

### Refactor the Plugin
Let's return to the plugin that we wrote in the [previous tutorial](Plugin-Options) and refactor it to support multi-threading.

**my-generator/plugins/process-file.ts**<br>
Move the implementation of the `processFile()` method out of the `footer.ts` file and into its own file.

> **NOTE:** We've hard-coded the year to "2020" for now. We'll show you how to make this dynamic in the next step.

```javascript
/**
 * This is the implementation of the `processFile()` method
 * the Append Footer plugin.
 */
export default function processFile(file) {
  file.text = file.text.replace(
    "</body>",
    `<footer>Copyright © 2020</footer></body>`
  );

  return file;
}
```

**my-generator/plugins/footer.ts**<br>
Update your plugin to reference the `process-file.ts` file.

```javascript
import { join } from "path";

/**
 * This is a CodeEngine plugin that adds a copyright footer to all HTML pages.
 */
export default function appendFooter(options = {}) {
  const year = options.year || new Date().getFullYear();

  return {
    name: "Append Footer",

    filter: options.filter || "*.html",

    processFile:  join(__dirname, "process-file.ts")
  };
}
```

We've [`path.join()`](https://nodejs.org/api/path.html#path_path_join_paths) and the Node.js [`__dirname` variable](https://nodejs.org/api/modules.html#modules_dirname) to set our plugin's `processFile` property to the full path of the `process-file.ts` file. CodeEngine will automatically import this file into all of its worker threads.

Now run the `code-engine` command.  You'll see that your plugin still works the same as before. The difference is that it's now running on multiple worker threads rather than the main thread.



Passing Options
-------------------------------------
To Do

> Sorry, but this part of the tutorial hasn't been written yet
