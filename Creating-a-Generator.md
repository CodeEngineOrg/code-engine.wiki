[![CodeEngine](https://engine.codes/img/logos/wide-800px.png)](https://engine.codes)

The [CodeEngine CLI](https://github.com/CodeEngineOrg/code-engine/wiki/Command-Line-Interface) runs a "generator", which is just a [Node module](https://nodejs.org/api/modules.html#modules_file_modules) that configure CodeEngine plugins, sources, destinations, etc.



### Table of Contents
- [Your First Generator](#your-first-generator)
- [Configuring Your Generator](#configuring-your-generator)
- [Using Plugins](#using-plugins)
- [ECMAScript Modules](#ecmascript-modules)



Your First Generator
-----------------------------
CodeEngine generators are Node modules, which means they configure CodeEngine plugins, sources, destinations, etc. Fortunately, CodeEngine uses sensible defaults for every setting, so you don't actually have to configure anything! Your generator won't really _do_ very much though. It'll just copy all files from the `./src` directory to the `./dist` directory.

### Step 1) Setup
Create a new folder anywhere on your computer named "my-first-generator". In that folder, you'll create the following file structure:

```
my-first-generator
  |-- index.ts
  |-- src
       |-- index.html
       |-- img
            |-- photo1.jpg
            |-- photo2.jpg
            |-- photo3.jpg
```

> **NOTE:** We'll be using [TypeScript](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html) for this tutorial, since CodeEngine natively supports TypeScript (no build step needed) and it allows us to use the latest ECMAScript module syntax. Notice that the `index.ts` file above has a `.ts` extension rather than a `.js` extension.

**my-first-generator/index.ts**<br>
For now, let's leave the `index.ts` file empty.  This is your CodeEngine generator, but by leaving it empty, you're just accepting all the CodeEngine defaults.

If you prefer to have _something_ in it, then just add a JavaScript comment, like this:

```javascript
/**
 * This is my first CodeEngine generator!
 * I'm not setting anything though. Just using all the defaults.
 */
```

**my-first-generator/src/index.html**<br>
Edit the `index.html` file to have the following contents:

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

**my-first-generator/src/img**<br>
Copy any 3 image files that you have available, or [snag some photos here](https://www.pexels.com/search/landscape/).  Make sure you save the photos with the names `photo1.jpg`, `photo2.jpg`, and `photo3.jpg`.

### Step 2) Run It!
Open a terminal window and navigate to your "my-first-generator" directory. In that directory, run the `code-engine` command without any arguments.

The output should look something like this:

```
my-first-generator $: code-engine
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

And now if you check your "my-first-generator" folder, you'll see that there's a new sub-folder named "dist", which contains a copy of everything from your "src" directory.  This is the default functionality of a CodeEngine generator.  It copies everything from `./src` to `./dist`.



Configuring Your Generator
-----------------------------
A generator is just a Node module that exports a CodeEngine [`Generator` object](https://github.com/CodeEngineOrg/code-engine-cli/blob/master/src/generator.ts). This is just a plain-old JavaScript object (POJO) that tells CodeEngine which plugins to use, which source(s) to read from, and which destination(s) to write to.

In [the previous tutorial](#your-first-generator), you created a simple generator without any configuration. It just used the default behavior, which copies everything from the `./src` folder to the `./dist` folder.

### Explicit Defaults

**my-first-generator/index.ts**<br>
Just to demonstrate that this _is_ in fact the default behavior, let's edit the `index.ts` file to be more explicit.

```javascript
/**
 * This is my first CodeEngine generator!
 * It just copies everything from the "src" folder to the "dist" folder.
 */
export default {
  source: "src",
  destination: "dist",
};
```

Now run the generator again, using the `code-engine` command without any arguments.  You'll see the same output that you saw previously. That's because it did the exact same thing.

### Glob Patterns
The `source` setting can be a directory path or a [glob pattern](https://en.wikipedia.org/wiki/Glob_(programming)). So if you only want to include certain file types or directories, you can do that.

**my-first-generator/index.ts**<br>
Let's specifically tell CodeEngine that we _only_ want to include HTML files and JPEG images.

```javascript
/**
 * This is my first CodeEngine generator!
 * It just copies HTML files and JPEG images
 * from the "src" folder to the "dist" folder.
 */
export default {
  source: "src/**/*.{html,jpeg,jpg}",
  destination: "dist",
};
```

Now run the generator again.  You'll see the same output that you saw previously. That's because all four of our files match the glob pattern.

Try adding other files to your `src` directory, like maybe a `.txt` file or some `.gif` images, and then run CodeEngine again.  You'll see that CodeEngine ignores those other files.



Using Plugins
-----------------------------
Plugins are what makes CodeEngine so powerful and versatile. CodeEngine's [plugin API](https://github.com/CodeEngineOrg/code-engine/wiki/Writing-a-Plugin) allows you to customize every part of the build process and transform files however you want.

### Importing Plugins
The most common way to use a plugin is to import it from an npm package.  Search for [the `code-engine-plugin` keyword](https://www.npmjs.com/search?q=keywords:code-engine-plugin) on NPM to find CodeEngine plugins that you can use.

Here's an example of importing a plugin and using it in a generator:

```javascript
import somePlugin from "some-plugin";

export default {
  plugins: [
    somePlugin(),
  ]
};
```

### Plugin Options
Many plugins allow you to customize them with options. The options available depend on the plugin. Here's an example of setting some options when using a plugin:

```javascript
import somePlugin from "some-plugin";

export default {
  plugins: [
    somePlugin({
      enableSomeOption: true,
      anotherOption: 250,
      filter: "**/*.html",
    }),
  ]
};
```

In the example above, `enableSomeOption` and `anotherOption` are examples of custom options that plugin may allow you to set.

### The `filter` option
The `filter` option is a very common option that most CodeEngine plugins support. When used, it tells CodeEngine which files to apply the plugin to. For example, a plugin that compresses images should only be applied to image files, and a plugin that checks for broken links in web pages should only be applied to HTML files. Many plugins have sensible default filters, so you don't always need to set the `filter` option yourself.

The `filter` option can be set to a [glob pattern](https://en.wikipedia.org/wiki/Glob_(programming)), as shown in the example above. It can also be set to a [regular expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions). For example, here's a `filter` that matches all `.htm` and `.html` files:

```javascript
import somePlugin from "some-plugin";

export default {
  plugins: [
    somePlugin({
      filter: /\.html?$/
    }),
  ]
};
```

You can also use a custom function that accepts a CodeEngine [`File` object](https://github.com/CodeEngineOrg/code-engine-types/blob/master/src/file.d.ts) and returns `true` if the plugin should apply to that file.  Here's a `filter` that only matches files that are more than 5000 bytes:

```javascript
import somePlugin from "some-plugin";

export default {
  plugins: [
    somePlugin({
      filter: (file) => file.size > 5000
    }),
  ]
};
```

You can even specify multiple filters using an array. The plugin will only apply to files that match **all** of the filter criteria. Here's a `filter` that will only match HTML files under the `www` directory that are at least 5000 bytes:

```javascript
import myPlugin from "some-plugin";

export default {
  plugins: [
    myPlugin({
      filter: [
        "www/**/*",
        /\.html?$/,
        (file) => file.size > 5000
      ]
    }),
  ]
};
```

Another option is to specify separate `include` and `exclude` criteria. Each of these can be a single filter or an array of filters. For example, here's a plugin that will only apply to HTML files in the `www` directory, _unless_ they are over 5000 bytes:

```javascript
import myPlugin from "some-plugin";

export default {
  plugins: [
    myPlugin({
      filter: {
        include: [
          "www/**/*",
          /\.html?$/,
        },
        exclude: (file) => file.size > 5000
      }
    }),
  ]
};
```

### Local Plugins
In addition to importing third-party plugins, many generators will include their own plugins to do things that are specific to that generator.  A common approach is to create a `plugins` directory in your generator and put your custom plugins in there.

```
my-generator
  |-- src
  |-- plugins
  |-- dist
  |-- index.ts
  |-- package.json
```

For example, let's write a simple plugin that adds a footer to all HTML pages.

> **NOTE:** See ["Writing a Plugin"](https://github.com/CodeEngineOrg/code-engine/wiki/Writing-a-Plugin) for details about writing plugins.

**my-generator/plugins/footer.ts**<br>
This plugin injects a `<footer>` element before the closing `</body>` element in HTML files.

```javascript
/**
 * This is a CodeEngine plugin that adds a footer to all HTML pages.
 */
export default function appendFooter(file) {
  if (file.extension === ".html") {
    file.text = file.text.replace(
      "</body>",
      "<footer>Copyright © 2020</footer></body>"
    );
  }

  return file;
}
```

**my-generator/index.ts**<br>
To use the above plugin in your generator, you can import it and add it to the `plugins` array:

```javascript
import appendFooter from "./plugins/footer";

export default {
  plugins: [
    appendFooter,
  ]
};
```

For simple plugins like this one, you can just put the file path in the `plugins` array instead:

```javascript
export default {
  plugins: [
    "./plugins/footer",
  ]
};
```

An alternative approach would have been to inline the plugin directly in the `index.ts` file, like this:

```javascript
export default {
  plugins: [
    {
      filter: "**/*.html",
      processFile(file) {
        file.text = file.text.replace(
          "</body>",
          "<footer>Copyright © 2020</footer></body>"
        );
        return file;
      }
    }
  ]
};
```


ECMAScript Modules
-----------------------------
CodeEngine currently uses CommonJS modules (i.e. `require()`) rather than ECMAScript modules (i.e. `import`) because ECMAScript modules are still an [experimental feature](https://nodejs.org/api/esm.html#esm_ecmascript_modules) of Node.js and are not fully implemented or supported yet.

One of CodeEngine's design goals is to fully leverage modern JavaScript features and syntax. So we look forward to adopting ECMAScript modules as soon as they are [fully-implemented in Node](https://github.com/nodejs/modules/blob/master/doc/plan-for-new-modules-implementation.md) and supported by CodeEngine's major dependencies.

### TypeScript
We recommend that you write your CodeEngine generators and plugins in [TypeScript](https://www.typescriptlang.org/), which is **natively supported by CodeEngine**.  This allows you to use modern ECMAScript syntax like `import` and `export`, and you don't even need a build step to transpile your code to CommonJS. CodeEngine will handle that for you. This also means that when CodeEngine eventually switches to ECMAScript modules internally, you won't need to change anything.

### Other Transpilers
Another option is to write your CodeEngine generators and plugins using ECMAScript module syntax and use a tool like [Babel](https://babeljs.io/), [Rollup](https://rollupjs.org/guide/en/), or [Webpack](https://webpack.js.org/) to transpile your code to CommonJS syntax.

### CommonJS
Another option is to write your CodeEngine generators and plugins in CommonJS syntax, using `module.exports` and `require()` instead of `export` and `import`. No extra build or transpile step is needed.
