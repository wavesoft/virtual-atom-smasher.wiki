Before you start contributing to the `Virtual Atom Smasher` game, it might be good idea to introduce you with a couple of terms that you will frequently see. If you want you can skip this chapter, but have it in your bookmarks in case you will need some help.

## What are AMD modules?

This project uses [Require.js](http://requirejs.org) in order to organise the big number of components. If you are not familiar with `require.js`, it's an automatic dependency resolution and loading library for javascript. Simply put, it provides the framework to write reusable, "autonomous" javascript modules and it offers the means to describe dependencies between them.

For example, let's say that you are writing a module that contains a single function that clears the entire page. In the [Asynchronous Module Definition (AMD)](https://github.com/amdjs/amdjs-api/wiki/AMD) format, you will write something like this:

```javascript
define([], function() {

   // Define the module
   var MyModule = {
      clearPage: function() {
         // TODO: Clear page
      }
   };

   // Return what this module exposes
   return MyModule;
});
```

Now, let's say that you need jQuery to clear the page, you can define a requirement. To do so, specify the name of the module that you depend in the array argument of the `define` function. Whatever that module exports will be available as an argument in the callback function:

```javascript
define([ 'jquery' ], function( $ ) {
```

We can now use jQuery:

```javascript
define([ 'jquery' ], function( $ ) {

   // Define the module
   var MyModule = {
      clearPage: function() {
         // Clear page
         $("body *").remove();
      }
   };

   // Return what this module exposes
   return MyModule;
});
```

## Where are the VAS modules are located?

Frequently you will need to look for the source of a module... by knowing how the files are organised in the project you can find the `.js` file at no time.

To start with, all the modules are located in the `src/modules` folder. Inside there, there are eight major `packages` under which all the other modules are located:

 1. __`core`__ - Where reusable, project-wide code is located
 2. __`extern`__ - Where all the external libraries are located (see the next section for an important note)
 3. __`tootr`__ - Where the run-time code for the `TootR` procedural presentation framework is located
 4. __`tootr_editor`__ - Where the editor interface for the `TootR` system is located
 5. __`vas/core`__ - Where the VAS game base classes and core logic is located
 6. __`vas/base`__ - Where the default implementation of the VAS game interface is located
 7. __`vas/3d`__ - Where the 3D implementation of the VAS game interface is located
 8. __`vas/media`__ - Where the VAS multimedia are located

In each one of these packages, there are one or more sub-folders and one file, called `main.js`. The latter is the *entry point* to the package. This means that when the package `core` is loaded, the `require.js` library will load the `core/main.js` file. This file should optionally depend on one or more modules from that package in order to load them at the same time.

The sub-folders commonly found in a package are the following:

 1. __`/js`__ - Where the javascript code for this module is located
 2. __`/css`__ - Where the CSS styling files are located
 3. __`/img`__ - Where the images are located
 4. __`/fonts`__ - Where the WebFonts are located
 5. __`/css`__ - Where the CSS styling files are located

This means, that if you are looking for the `vas/core/registry` module, it should be located on the `vas/core` package, and the `registry.js` should be located in it's `js` folder : __`vas/core/js/registry.js`__

### External Libraries

It's important to note that all the external libraries are not referred-to with the `extern/` prefix, but rather directly with their name. (For example just `jquery` and not `extern/jquery`). This was done in order to provide backwards-compatibility with older versions of the code and with some external libraries that expect to find the libraries without any prefix.

Now in their turn, since some libraries have additional resources, such as css files or images, each library is registered as yet another package. Take for example the `quill` library: In the `extern/main.js` file it's registered like this:

```javascript
require.config({
   packages: [
      ...
      {
         'name'     : 'quill',
         'location' : 'extern/quill/js',
         'main'     : 'quill-0.19.8.min'
      },
      ...
   ]
   ...
});
```

This means that when the dependency `quill` is requested, the file `extern/quill/js/quill-0.19.8.min.js` will be loaded.

But the `quill` library also needs some css definitions. Therefore it's css files are located in the `extern/quill/css` subfolder.

