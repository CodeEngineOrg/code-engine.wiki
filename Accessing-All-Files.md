[![CodeEngine](https://engine.codes/img/logos/banner.svg)](https://engine.codes)

### Tutorial
- [Adding and Deleting Files](Advanced-Plugins)
- [Multi-Threaded Plugins](Multi-Threaded-Plugins)
- **Accessing All Files**
  - [Asynchronous Iteration](#asynchronous-iteration)
  - [Asynchronous Generators](#asynchronous-generators)
  - [Writing a Photo Gallery Plugin](#writing-a-photo-gallery-plugin)
- [Automatic Rebuilds](Automatic-Rebuilds)
- [Other Plugin APIs](Other-Plugin-APIs)



Accessing All Files
----------------------------------------
All of the examples so far have shown you how to write a plugin that processes one file at a time. However, some plugins will need to access multiple files - or perhaps even _every_ file - to do their job. For that, CodeEngine plugins can implement the `processFiles()` method of [the `Plugin` API](https://github.com/CodeEngineOrg/code-engine-types/blob/master/src/plugin.d.ts).

> **NOTE:** Be sure not to confuse `processFiles()` (plural) with `processFile()` (singular). The plural form receives a list of files, while the singular form receives one file at a time.



Asynchronous Iteration
--------------------------------------
The `processFiles()` method receives an [asynchronous iterable](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/asyncIterator), which is like an array, except that its values are populated asynchronously. You can loop through the list of files using a <nobr>[`for await...of` loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for-await...of)</nobr>.



Asynchronous Generators
---------------------------------------
[Iterators and generators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Iterators_and_Generators) allow you to write functions that pause and resume themselves as data becomes available to process. This is a very efficient way of looping through large amounts of data (like a bunch of files) without blocking the CPU or consuming massive amounts of memory.

The `processFiles()` method is a great fit for an asynchronous generator, since it needs to process a potentially large list of files that arrive asynchronously. As you'll see in the example below, JavaScript keywords like `await*`, <nobr>`for await...of`</nobr>, and `yield` make it easy to write (and read!) asnchronous generators.



Writing a Photo Gallery Plugin
----------------------------------------
We're going to extend our [previous tutorial](Multi-Threaded-Plugins) by writing a photo gallery plugin.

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

      if (galleryPage) {
        // Now that we've looped through all the files and
        // found all the images, let's build the photo gallery!
        galleryPage.text = galleryPage.text.replace(
          "<ul></ul>",
          buildPhotoGallery(imagePaths)
        );

        yield galleryPage;
      }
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

This plugin's [`filter` property](Creating-a-Generator#the-filter-option) is set to process the photo gallery HTML page and all JPEG images. The `processFiles()` method loops thorugh these files, finds the gallery page, and records the paths of all the image files.  It then builds an HTML photo gallery containing all the image paths and inserts it into the page.

A few key things to notice about this plugin:

- `async*` - This marks the `processFiles()` method as an asynchronous generator, which means we can use the [`await`](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Async_await) and [`yield`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/yield) keywords.

- `for await...of` - This lets us loop through the list of files [asynchronously](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for-await...of).

- `yield` - It's important to [yield](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/yield) each file as soon as we're done with it. We yield the image files as soon as we've recorded their path, but we don't yield the HTML file until the end, after we've inserted the photo gallery into it.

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
Here's our newly-generated photo gallery page. The images are now populated automatically, so you can add new JPEG files to the `src/img` directory and re-run CodeEngine to see them added here.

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
