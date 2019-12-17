[![CodeEngine](https://engine.codes/img/logos/wide-800px.png)](https://engine.codes)

CodeEngine's [plugin API](https://github.com/CodeEngineOrg/code-engine-types/blob/master/src/plugin.d.ts) allows you to customize every part of the build process. If you've alredy learned the basics of [how to write a plugin](https://github.com/CodeEngineOrg/code-engine/wiki/Writing-a-Plugin), this page will show you some more advanced techniques.



### Table of Contents
- [Your First Plugin](https://github.com/CodeEngineOrg/code-engine/wiki/Writing-a-Plugin)
- [Adding and Deleting Files](#adding-and-deleting-files)
- [Accessing All Files](#accessing-all-files)
- [Automatic Rebuilds](#automatic-rebuilds)
- [Other Plugin APIs](#other-plugin-apis)



Adding and Deleting Files
----------------------------------------
All of [the previous examples](https://github.com/CodeEngineOrg/code-engine/wiki/Writing-a-Plugin) demonstrated how to modify a file. But how do you remove a file? Or create a new one? Or split one file into multiple files? The answer to all of these is the same: just return what you want.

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
All of the examples so far have shown you how to write a plugin that processes one file at a time. However, some plugins will need to access multiple files - or perhaps even _every_ file - to do their job. For that, CodeEngine plugins can implement the `processFiles()` method of [the `Plugin` API](https://github.com/CodeEngineOrg/code-engine-types/blob/master/src/plugin.d.ts).

> **NOTE:** Be sure not to confuse `processFiles()` (plural) with `processFile()` (singular). The plural form receives a list of files, while the singular form receives one file at a time.

### Asynchronous Iteration
The `processFiles()` method receives an [asynchronous iterable](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/asyncIterator), which is like an array, except that its values are populated asynchronously. You can loop through the list of files using a <nobr>[`for await...of` loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for-await...of)</nobr>.

### Asynchronous Generators
[Iterators and generators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Iterators_and_Generators) allow you to write functions that pause and resume themselves as data becomes available to process. This is a very efficient way of looping through large amounts of data (like a bunch of files) without blocking the CPU or consuming massive amounts of memory.

The `processFiles()` method is a great fit for an asynchronous generator, since it needs to process a potentially large list of files that arrive asynchronously. As you'll see in the example below, JavaScript keywords like `await*`, <nobr>`for await...of`</nobr>, and `yield` make it easy to write (and read!) asnchronous generators.

### Photo Gallery Plugin
We're going to extend our [previous tutorial](https://github.com/CodeEngineOrg/code-engine/wiki/Writing-a-Plugin#your-first-plugin) by writing a photo gallery plugin.

Up to now, we've been working with an HTML page that contains a hard-coded photo gallery with three images. This isn't very flexible. Anytime you add or remove an image, you have to remember to update the HTML page. Our photo gallery plugin will solve that by populating the HTML page for us.

**my-generator/src/index.html**</br>
Start by removing the three hard-coded images from the HTML page. Instead, we'll just start with an empty `<ul>` list.

```html
<html>
  <body>
    <h1>My Photo Library</h1>
    <ul></ul>
  </body>
</html>
```

**my-generator/plugins/photo-gallery.ts**<br>
Now create a new file in the `plugins` directory named `photo-gallery.ts`. Here's the code for our plugin:

```javascript
/**
 * This is a CodeEngine plugin that populates the photo gallery page.
 */
export default function photoGallery() {
  return {
    name: "Photo Gallery",

    filter: [
      "index.html",
      "img/*.jpg"
    ],

    async* processFiles(files) {
      let galleryPage;
      let imagePaths = [];

      // Loop thorugh all the files
      for await (let file of files) {
        if (file.path === "index.html") {
          // This is the photo gallery page.
          // Hold onto it until we've found all the images.
          galleryPage = file;
        }
        else {
          // This is an image file, so store its path
          imagePaths.push(file.path);

          // We're done with this image file
          yield file;
        }
      }

      // Now that we've looped through all the files and
      // found all the images, let's build the photo gallery!
      galleryPage.text = galleryPage.text.replace(
        "<ul></ul>",
        buildPhotoGallery(imagePaths)
      );

      yield galleryPage;
    }
  };
}

/**
 * Builds an HTML photo gallery
 */
function buildPhotoGallery(imagePaths) {
  let photoGallery = "<ul>\n";

  for (let imagePath of imagePaths) {
    photoGallery += `<li><img src="${imagePath}"></li>\n`;
  }

  return photoGallery + "</ul>\n";
}
```

This plugin's [`filter` property](https://github.com/CodeEngineOrg/code-engine/wiki/Creating-a-Generator#the-filter-option) is set to process the photo gallery HTML page and all JPEG images. The `processFiles()` method loops thorugh these files, finds the gallery page, and records the paths of all the image files.  It then builds an HTML photo gallery containing all the image paths and inserts it into the page.

A few key things to notice about this plugin:

- `async*` - This marks the `processFiles()` method as an asynchronous generator, which means we can use the [`await`](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Async_await) and [`yield`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/yield) keywords.

- `for await...of` - This lets us loop through the list of files [asynchronously](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for-await...of).

- `yield` - It's important to [yield](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/yield) each file as soon as we're done with it. We yield the image files as soon as we've recorded their path, but we don't yield the HTML file until the end, after we've inserted the photo gallery into the page.

**my-generator/index.ts**<br>
Update the CodeEngine generator to use our new plugin.

```javascript
import appendFooter from "./plugins/footer";
import photoGallery from "./plugins/photo-gallery";

export default {
  plugins: [
    photoGallery(),
    appendFooter({ year: 1999 }),
  ]
};
```

Now run the `code-engine` command, and then check the `dist/index.html` file.

**my-generator/dist/index.html**<br>
Here's our newly-generated photo gallery page. The images are now populated automatically, so you can add new JPEG files to the `src/img` directory and re-generate to see them added here.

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



Automatic Rebuilds
----------------------------------------
In the [previous step](#accessing-all-files), you created a photo gallery plugin that populates automatically. But you still need to re-run the `code-engine` command every time you add or remove an image. Fortunately, CodeEngien has a "watch" mode that can automatically re-build whenever file changes occur, but we need to enhance our plugin to work with it.

TODO



Other Plugin APIs
----------------------------------------
To-do
