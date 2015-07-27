Before you start contributing to the `Virtual Atom Smasher` game, it might be good idea to introduce you with a couple of terms that you will frequently see. If you want you can skip this chapter, but have it in your bookmarks in case you will need some help.

## "AMD Modules"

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

