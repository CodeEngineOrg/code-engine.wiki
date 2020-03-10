[![CodeEngine](https://engine.codes/img/logos/banner.svg)](https://engine.codes)

### Tutorial
- [Adding and Deleting Files](Advanced-Plugins)
- [Multi-Threaded Plugins](Multi-Threaded-Plugins)
- [Accessing All Files](Accessing-All-Files)
- **Automatic Rebuilds**
- [Other Plugin APIs](Other-Plugin-APIs)



Automatic Rebuilds
----------------------------------
In the [previous step of this tutorial](Accessing-All-Files), you created a photo gallery plugin that populates automatically. But you still need to re-run the `code-engine` command every time you add or remove an image. Fortunately, CodeEngine has a "watch" mode that can automatically re-build whenever file changes occur, but we need to enhance our plugin to work with it.

To do this, we'll implement the `watch()` method of the CodeEngine [`Plugin` API](https://github.com/CodeEngineOrg/code-engine-types/blob/master/src/plugin.d.ts).


**my-generator/plugins/photo-gallery.ts**<br>
Here's the code for our photo gallery plugin. Each of the changes is discussed below.

```javascript
/**
 * This is a CodeEngine plugin that populates the photo gallery page.
 */
export default function photoGallery() {
  let galleryPage;
  let imagePaths = new Set();
  let watchCallback;

  return {
    name: "Photo Gallery",

    filter: [
      "index.html",
      "img/*.jpg"
    ],

    async* processFiles(files) {
      // Loop thorugh all the files
      for await (let file of files) {
        if (file.path === "index.html") {
          // This is the photo gallery page.
          // Hold onto it until we've found all the images.
          galleryPage = file;
        }
        else {
          // This is an image file, so store its path
          imagePaths.add(file.path);

          // We're done with this image file
          yield file;
        }
      }

      if (galleryPage) {
        // Now that we've looped through all the files and
        // found all the images, let's build the photo gallery!
        galleryPage.text = galleryPage.text.replace(
          "<ul></ul>",
          buildPhotoGallery(imagePaths)
        );

        yield galleryPage;
      }
    },

    watch(fileChanged) {
      // Store the fileChanged callback function.
      // We can call this function to tell CodeEngine
      // that the photo gallery needs to be re-built.
      watchCallback = fileChanged;
    },

    fileChanged(file) {
      // A file has changed. But was it an image?
      if (file.extension === ".jpg") {

        if (file.change === "deleted") {
          // An image was deleted, so remove it from the list of images
          imagePaths.delete(file.path);
        }

        if (watchCallback && galleryPage) {
          // Clear the photo gallery's contents and mark it as "modified",
          // so CodeEngine will re-read the original contents from disk.
          galleryPage.contents = undefined;
          galleryPage.change = "modified";

          // Tell CodeEngine to re-build the photo gallery
          watchCallback(galleryPage);
        }
      }
    },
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

### Plugin variables
The first thing we've changed is that we moved the `galleryPage` and `imagePaths` variables out of the `processFiles()` method. They're now top-level variables that are available througout the plugin. As you'll see in a moment, this allows us to set these variables in one method and then use them in a different method.

We also added a new variable `watchCallback`, which we'll discuss next.

```javascript
let galleryPage;
let imagePaths = new Set();
let watchCallback;
```

### The `watch()` method
In addition to the `processFiles()` method that our plugin already had, we've added a couple new methods, one of which is `watch()`.  This method is called when CodeEngine is run in `--watch` mode to give your plugin the opportunity to notify CodeEngine about file changes.  For our photo gallery plugin, we want to let CodeEngine know whenever the `index.html` page needs to be re-built because an image has been added/removed.

There are two ways that you can implement the `watch()` method. One way is to use an [asynchronous generator function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Iterators_and_Generators) that `yield`s changes to CodeEngine. The other way is to call a callback function, which CodeEngine passes as the second parameter to the `watch()` method. For our photo gallery plugin, we've chosen the latter method.

Our `watch()` method doesn't actually do very much. It simply stores a reference to the callback function so we can call it later.  All the _real_ work takes place in the `fileChanged()` method.

### The `fileChanged()` method
This method is called whenever a file change is detected, which makes it perfect for determining when an image gets added or removed from the `src/img` folder.

Whenever we detect that an image has been deleted, we remove that image from our `imagePaths` list. And if watch mode is enabled (i.e. we have a `watchCallback` function), then we also notify CodeEngine that the photo gallery (i.e. `index.html`) needs to be re-built.

Setting the `galleryPage.contents` to `undefined` forces CodeEngine to re-read the `index.html` file from disk.  This is important because our plugin relies on having the original file contents with an empty `<ul></ul>` list.

Setting the `galleryPage.change` property to `"modified"` tells CodeEngine how the file has changed. Other possible values are `"created"` or `"deleted"`, neither of which is applicable here.



Running CodeEngine in Watch Mode
-----------------------------------
Your photo gallery plugin now fully supports CodeEngine's watch mode.  To try it out, run the `code-engine` command like this:

```bash
code-engine --watch
```

Now instead of just building the photo gallery once and stopping, CodeEngine will build the gallery and keep running, waiting for file changes.  If you add or remove any of the JPEG images in the `src/img` folder, CodeEngine will automatically re-build the photo gallery.

### Exiting Watch Mode
To exit CodeEngine, press <kbd>Ctrl</kbd> + <kbd>C</kbd> in your terminal window.  Or just close the terminal window.
