[![CodeEngine](https://engine.codes/img/logos/wide-800px.png)](https://engine.codes)

Plugins are what makes CodeEngine so powerful and versatile. CodeEngine's [plugin API](https://github.com/CodeEngineOrg/code-engine-types/blob/master/src/plugin.d.ts) allows you to customize every part of the build process and transform files however you want.



### Table of Contents
- [Your First Plugin](#your-first-plugin)
- [`Plugin` Objects](#plugin-objects)
- [Plugin Options](#plugin-options)
- [Adding and Deleting Files](#adding-and-deleting-files)
- [Accessing All Files](#accessing-all-files)
- [Other Plugin APIs](#other-plugin-apis)


Your First Plugin
-----------------------------
The simplest CodeEngine plugin is just a function that accepts a [`File` object](https://github.com/CodeEngineOrg/code-engine/wiki/Files). The function can do whatever it wants to the file before returning it, such as changing its contents or metadata.

### Step 1) Setup
We need to create a CodeEngine [generator](https://github.com/CodeEngineOrg/code-engine/wiki/Creating-a-Generator) so we can use the plugin that we're about to create.  So start-off by creating a new folder anywhere on your computer named "my-generator". In that folder, you'll create the following file structure:

```
my-generator
  |-- index.ts
  |-- plugins
       |-- footer.ts
  |
  |-- src
       |-- index.html
       |-- img
            |-- photo1.jpg
            |-- photo2.jpg
            |-- photo3.jpg
```

> **NOTE:** We'll be using [TypeScript](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html) for this tutorial, since CodeEngine natively supports TypeScript (no build step needed) and it allows us to use the latest ECMAScript module syntax. Notice that the `index.ts` and `footer.ts` files above have `.ts` extensions rather than `.js` extensions.

**my-generator/index.ts**<br>
This file is This is your CodeEngine generator. See ["Creating a Generaor"](https://github.com/CodeEngineOrg/code-engine/wiki/Creating-a-Generator) for details about how generators work.

This generator just tells CodeEngine to use your plugin.

```javascript
export default {
  plugins: [
    "./plugins/footer.ts"
  ]
};
```

**my-generator/plugins/footer.ts**<br>
This file is your CodeEngine plugin. It exports a function that accepts a [`File` object](https://github.com/CodeEngineOrg/code-engine/wiki/Files). If the file is an HTML file, then it inserts a `<footer>` tag just before the closing `</body>` tag. The footer contains a copyright notice with the current year.

```javascript
const currentYear = new Date().getFullYear();

/**
 * This is a CodeEngine plugin that adds a copyright footer to all HTML pages.
 */
export default function appendFooter(file) {
  if (file.extension === ".html") {
    file.text = file.text.replace(
      "</body>",
      `<footer>Copyright © ${currentYear}</footer></body>`
    );
  }

  return file;
}
```

**my-generator/src/index.html**<br>
This is an HTML page that shows a photo library. Notice that there is no `<footer>` in this file. Our plugin (above) will insert a footer for us.

```html
<html>
  <body>
    <h1>My Photo Library</h1>
    <ul>
      <li><img src="img/photo1.jpg"></li>
      <li><img src="img/photo2.jpg"></li>
      <li><img src="img/photo3.jpg"></li>
    </ul>
  </body>
</html>
```

**my-generator/src/img**<br>
Copy any 3 image files that you have available into this folder. Or [snag some photos here](https://www.pexels.com/search/landscape/).  Make sure you save the photos with the names `photo1.jpg`, `photo2.jpg`, and `photo3.jpg`.

### Step 2) Run It!
Open a terminal window and navigate to your "my-generator" directory. In that directory, run the `code-engine` command without any arguments.

The output should look something like this:

```
my-generator $: code-engine
 ______            __          ______
|   ___|          |  |        |   ___|               __
|  |     _____  __|  | _____  |  |_    __ __  _____ |__| __ __  _____
|  |    |  _  ||  _  ||  __ | |   _|  |  \  ||  _  ||  ||  \  ||  __ |
|  |___ | |_| || |_| ||  __|  |  |___ |     || |_| ||  ||     ||  __|
|______||_____||_____||_____| |______||__\__||___  ||__||__\__||_____|
                                             |_____|
           build tool | code generator | static site builder
                                v0.0.6

input:  4 files (255.61 KB)
output: 4 files (255.61 KB)
time:   0.0130 seconds
```

And now if you check your "my-generator" folder, you'll see that there's a new sub-folder named "dist", which contains a copy of everything from your "src" directory.  If you open the `dist/index.html`, you'll see that your plugin worked! It added the `<footer>` tag to the end of the file.

**my-generator/dist/index.html**<br>

```html
<html>
  <body>
    <h1>My Photo Library</h1>
    <ul>
      <li><img src="img/photo1.jpg"></li>
      <li><img src="img/photo2.jpg"></li>
      <li><img src="img/photo3.jpg"></li>
    </ul>
  <footer>Copyright © 2019</footer></body>
</html>
```



`Plugin` Objects
------------------------
In the [tutorial above](#your-first-plugin), your plugin was just a JavaScript function. That's all you need for many plugins - especially simple ones.  But another option is to use a [`Plugin` object](https://github.com/CodeEngineOrg/code-engine-types/blob/master/src/plugin.d.ts) instead. `Plugin` objects give you a bit more control and allow your plugin to to tap into more parts of the CodeEngine build process.


### Refactor the Plugin

**my-generator/plugins/footer.ts**<br>
Edit your plugin script to export a `Plugin` object rather than a function. Other than the different syntax, this plugin does exactly the same thing as before. Exporting a function is just shorthand for exporting a `Plugin` object with a `processFile()` method:

```javascript
const currentYear = new Date().getFullYear();

/**
 * This is a CodeEngine plugin that adds a copyright footer to all HTML pages.
 */
export default {
  processFile(file) {
    if (file.extension === ".html") {
      file.text = file.text.replace(
        "</body>",
        `<footer>Copyright © ${currentYear}</footer></body>`
      );
    }

    return file;
  }
};
```

**my-generator/index.ts**<br>
We also need to make a change to the CodeEngine generator. Previously we simply referenced our plugin using its file path, but that only works when the plugin exports a function. Now that it exports an object, we need to `import` it explicitly and then use it.

```javascript
import appendFooter from "./plugins/footer";

export default {
  plugins: [
    appendFooter
  ]
};
```

If you run `code-engine` now, you'll see that it works exactly the same as before. All we did was refactor our plugin to use different syntax.  Next we'll add some new functionality.


### Adding a `name`
Now that we have a `Plugin` object, we set some additional properties. Let's start by giving our plugin a user-friendly name.

**my-generator/plugins/footer.ts**<br>
The `name` property lets you set a user-friendly name for your plugin. This name will be used in logs and error messages if anything ever goes wrong in your plugin. It makes it easier for people to track-down the cause of problems.

```javascript
const currentYear = new Date().getFullYear();

/**
 * This is a CodeEngine plugin that adds a copyright footer to all HTML pages.
 */
export default {
  name: "Append Footer",                          // <--- New line

  processFile(file) {
    if (file.extension === ".html") {
      file.text = file.text.replace(
        "</body>",
        `<footer>Copyright © ${currentYear}</footer></body>`
      );
    }

    return file;
  }
};
```

### Using a `filter`
We currently have an `if` statement in our plugin that checks the file extension to ensure that we only add the `<footer>` to HTML files. This works, but it's inefficient. A better option is to tell CodeEngine that our plugin only cares about HTML files. That way, CodeEngine doesn't waste time sending other types of files - like our JPEG images - to the plugin.

That's exactly what the `filter` property does. It lets us specify a [glob pattern](https://en.wikipedia.org/wiki/Glob_(programming)), [regular expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions), or custom filter function that limits which files CodeEngine sends to our plugin. For more information about filters, [click here](https://github.com/CodeEngineOrg/code-engine/wiki/Creating-a-Generator#the-filter-option).


**my-generator/plugins/footer.ts**<br>
Let's add a `filter` property to our plugin. And now that we know that CodeEngine will _only_ send HTML files to our plugin, we can also remove the `if` statement, which simplifies our code.

```javascript
const currentYear = new Date().getFullYear();

/**
 * This is a CodeEngine plugin that adds a copyright footer to all HTML pages.
 */
export default {
  name: "Append Footer",

  filter: "*.html",

  processFile(file) {
    file.text = file.text.replace(
      "</body>",
      `<footer>Copyright © ${currentYear}</footer></body>`
    );

    return file;
  }
};
```



Plugin Options
------------------------
In the [tutorial above](#plugin-objects), you created a plugin that exports a [`Plugin` object](https://github.com/CodeEngineOrg/code-engine-types/blob/master/src/plugin.d.ts). This is fine for plugins that are only ever used by you.  But if you want publish your plugin to NPM and allow other people to use it, then you probably want to allow them to customize its behavior. That means your plugin needs to accept options.

The **recommended pattern** for CodeEngine plugins that are published as NPM packages is to export a function that accepts options and returns a [`Plugin` object](https://github.com/CodeEngineOrg/code-engine-types/blob/master/src/plugin.d.ts).

### Refactor the Plugin
Let's refactor our "Append Footer" plugin to accept a few options. Namely, lets allow people to customize the `filter` property, and the copyright year.

**my-generator/plugins/footer.ts**<br>
Modify the plugin to export a function that accepts an options object. Notice that we provide default options, so the plugin will still work, even if no options are provided.

```javascript
/**
 * This is a CodeEngine plugin that adds a copyright footer to all HTML pages.
 */
export default function appendFooter(options = {}) {
  // Use the specified year, or fallback to the current year
  const year = options.year || new Date().getFullYear();

  return {
    name: "Append Footer",

    // Use the specified filter, or fallback to our default filter
    filter: options.filter || "*.html",

    processFile(file) {
      file.text = file.text.replace(
        "</body>",
        `<footer>Copyright © ${year}</footer></body>`
      );

      return file;
    }
  };
}
```

**my-generator/index.ts**<br>
We also need to make a change to the CodeEngine generator. Now that our plugin exports a function instead of an object, we need to call that function. We don't have to provide any options, since our plugin has defaults, but let's go ahead and set some options anyway.

```javascript
import appendFooter from "./plugins/footer";

export default {
  plugins: [
    appendFooter({
      year: 1999
    })
  ]
};
```

If you run `code-engine` now, you'll see that our plugin runs with the options that we specified in the generator.

**my-generator/dist/index.html**<br>
Because we explicitly set the `year` option to 1999, the copyright footer will always use that year instead of the current year.

```html
<html>
  <body>
    <h1>My Photo Library</h1>
    <ul>
      <li><img src="img/photo1.jpg"></li>
      <li><img src="img/photo2.jpg"></li>
      <li><img src="img/photo3.jpg"></li>
    </ul>
  <footer>Copyright © 1999</footer></body>
</html>
```



Adding and Deleting Files
----------------------------------------
All of the examples so far have demonstrated how to modify a file. But how do you remove a file? Or create a new one? Or split one file into multiple files? The answer to all of these is the same: just return what you want.

CodeEngine plugins are pure functions. That is, they accept input and return output. The output _may_ be the same file that was received as input, but it doesn't have to be. You can return a new file, multiple files, or nothing at all.

### Creating a New File
Let's start by demonstrating how to create a new file.  For example, you may create a plugin that minifies CSS files, and you want your plugin to return _both_ the original CSS file and the new minified file.  Here's how that might look:

```javascript
/**
 * This is a CodeEngine plugin that minifies CSS files.
 * It returns the original (un-minified) file as well as the new (minified) file.
 */
export default function minifyCSS() {
  return {
    name: "Minify CSS",

    filter: "**/*.css",

    processFile(file) {
      // The minified file will have the same path,
      // but with a ".min.css" extension
      let path = file.path.replace(/\.css$/, ".min.css");

      // Minify the CSS using some third-party minifier library
      let text = minify(file.text);

      // Create a new file
      let minifiedFile = { path, text };

      // Return the original file and the minified file
      return [file, minifiedFile];
    }
  };
}
```

Notice that instead of just returning the original file, we returned an array containing the original file and a new file.  The new file is a [`FileInfo` object](https://github.com/CodeEngineOrg/code-engine/wiki/Files#fileinfo-objects).

### Deleting a File
Perhaps your plugin needs to delete a file. That is, the file shouldn't be sent to any of the following plugins, and it shouldn't be written to the destination. In that case, simply don't return the file from your plugin.

Here's an example of a plugin that blocks drafts in production mode, but allows them in local development mode:

```javascript
/**
 * This is a CodeEngine plugin that prevents drafts from being published
 * when in production mode, but allows them in dev mode.
 */
export default function drafts(file, context) {
  if (context.dev || !file.metadata.draft) {
    return file;
  }
}
```

This plugin checks for a `draft` flag on the [`File.metadata` object](https://github.com/CodeEngineOrg/code-engine/wiki/Files#file-objects) to determine if a file is a draft. It also checks the `dev` flag of the [`Context` object](https://github.com/CodeEngineOrg/code-engine-types/blob/master/src/context.d.ts) to determine whether CodeEngine is running in development mode or production mode.  If the `dev` flag is true, or the `draft` flag is false, then the file is returned, which means it will continue being processed by other plugins and eventually written to the destination. Otherwise, the plugin doesn't return the file, which stops it from being processed or written.



Accessing All Files
----------------------------------------
To-do



Other Plugin APIs
----------------------------------------
To-do
