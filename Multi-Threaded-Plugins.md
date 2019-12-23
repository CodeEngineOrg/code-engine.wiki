[![CodeEngine](https://engine.codes/img/logos/banner.svg)](https://engine.codes)

### Tutorial
- [Adding and Deleting Files](Advanced-Plugins)
- **Multi-Threaded Plugins**
  - [When to use Multi-Threading](#when-to-use-multi-threading)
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



When to use Multi-Threading
---------------------------------
Multi-threading can significantly improve build times by processing multiple files concurrently, but that doesn't mean it should be used for every plugin. There is some overhead involved in synchronizing multiple threads and transferring files back and forth between the main thread and worker threads, so you want to be sure that this overhead doesn't outweigh the benefits of concurrent processing.

Simple plugins (like the one in this tutorial) are usually not good candidates for multi-threading. Our "Append Footer" plugin only performs a single `String.replace()` call, which takes only a few milliseconds &mdash; less than the time it wold take to transfer a file from the main thread to a worker thread &mdash; so it wouldn't make sense to use multi-threading for this plugin.


### ✔ Use Multi-Threading
As a general rule, multi-threading is a good fit for any plugin that performs non-trivial [CPU bound](https://en.wikipedia.org/wiki/CPU-bound) processing. Examples include:

  - Compressing or processing images
  - Compiling or transpiling code
  - Linting or validating files


### ❌ Don't Use Multi-Threading
Multi-threading is _not_ a good fit for plugins that perform simple processing (less than 50ms) or processing that is primarily [I/O bound](https://en.wikipedia.org/wiki/I/O_bound) or [memory bound](https://en.wikipedia.org/wiki/Memory_bound_function). Examples include:

  - Writing files to the hard drive or network
  - Loading a large dataset into memory
  - Fetching data from a URL
  - Calling APIs



Refactor the Plugin
---------------------------------
Let's return to the plugin that we wrote in the [previous tutorial](Plugin-Options) and refactor it to support multi-threading. As [explained above](#when-to-use-multi-threading), this plugin is actually **not a good fit for multi-threading**, but for the purpose of this tutorial, let's just pretend that it's a more complicated plugin that warrants multi-threading. 😉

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
Our plugin [accepts options](Plugin-Options) that allow users to customize the year shown in the copyright. But now that we've refactored the plugin, that option no longer works. The reason is that the `appendFooter()` function and its `options` argument exist in the main thread, not in the worker threads where our `processFiles()` function runs. We need a way to pass options from the main thread to the worker threads.

To pass options (or any data you want) to the worker threads, you need to set the `processFile` property to a [`ModuleDefinition` object](https://github.com/CodeEngineOrg/code-engine-types/blob/master/src/module-definition.d.ts), like this:

```javascript
processFile: {
  // The path of the JavaScript file
  moduleId: "/path/to/my/script.js",

  // Any data you want to pass
  data: {
    foo: "bar",
    answer: 42,
  }
}
```

By setting the `data` property, you're telling CodeEngine to pass that data to the worker threads.

**my-generator/plugins/footer.ts**<br>
Let's modify our plugin to pass the `year` option to the worker threads.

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

    processFile: {
      moduleId: join(__dirname, "process-file.ts"),
      data: { year }
    }
  };
}
```

**my-generator/plugins/process-file.ts**<br>
We also need modify worker thread script to accept the options and use the `year` option in the copyright.

```javascript
export default ({ year }) =>
  /**
   * This is the implementation of the `processFile()` method
   * the Append Footer plugin.
   */
  function processFile(file) {
    file.text = file.text.replace(
      "</body>",
      `<footer>Copyright © ${year}</footer></body>`
    );

    return file;
  }
```

And now if you run the `code-engine` command, you'll see that our plugin correctly uses the `year` option in the copyright footer.
