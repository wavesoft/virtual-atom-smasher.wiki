In this section we are going to rewrite the log-in screen background, just to familiarise with the structure of the project. This screen component is named `backdrop.login`. 

*NOTE:* Using the same process you can change any other component in the VAS game. All the currently used screen components can be found in the [Screens.md Document](https://github.com/wavesoft/virtual-atom-smasher/blob/master/doc/Screens.md).

## Step 1 - Create an empty definition

We are going to start from scratch, therefore you will need to start with an empty definition file. As all the AMD modules, you will need to start with an empty AMD definition.

Start by pasting the following text in the file `src/js/custom_screen.js` in your customisations repository:

```javascript
define([], function() {
   var MyBackdrop = function() {
   }
});
```

Don't forget to update the `src/main.js` file in order to load your custom screen upon loading the customisations package:

```javascript
define(
   [
      // Write your dependencies here
      "./js/custom_screen.js"
   ],
   // It's not really useful to add an argument in the function, since
   // our module is not returning anything, so just ignore it for now...
   function( ) {
   ...
```

## Step 2 - Subclass from `Component`

All UI components in the game are derived classes from a base class that provides the interface for implementing the screen view. In our case, the `backdrop.login` screen is derived from the `Backdrop` class exposed by the `vas/core/base/components` module.

To subclass in javascript you just need to import all the prototype methods from the parent class and to call the parent constructor with the child instance, like this:

```javascript
define([ 'vas/core/base/components' ], function( C ) {
   var MyBackdrop = function( hostDOM ) {
      // 2) Call parent constructor
      C.Backdrop.call(this, hostDOM);
   }
   // 1) Import parent component prototype methods
   MyBackdrop.prototype = Object.create( C.Backdrop.prototype );
});
```

## Step 3 - Register your component

Each component is registered in a global `Registry` with their name. When the game needs a particular component it will look it up in the registry and then instantiate it. In addition, registered elements can be overwritten by newer ones, or by ones with higher priority.

We are going to explore the latter feature and we are going to **replace** the original `backdrop.login` screen, with our own:

```javascript
define([ 'vas/core/base/components', 'vas/core/registry' ], function( C, R ) {
   var MyBackdrop = function( hostDOM ) {
      // 2) Call parent constructor
      C.Backdrop.call(this, hostDOM);
   }
   // 1) Import parent component prototype methods
   MyBackdrop.prototype = Object.create( C.Backdrop.prototype );
   // 3) Register component
   R.registerComponent( "backdrop.login", MyBackdrop );
});
```

## Step 4 - Put some graphics

So far we have successfully created and registered a blank screen. Now let's try and put a background image!

In the function constructor, the argument `hostDOM` points to a DOM element that we should use for implementing the view graphics. The simplest thing we could do is to define the style of the `hostDOM`, like this:

```javascript
define([ 'vas/core/base/components', 'vas/core/registry' ], function( C, R ) {
   var MyBackdrop = function( hostDOM ) {
      // 2) Call parent constructor
      C.Backdrop.call(this, hostDOM);
      // 4) Style the component
      hostDOM.css("background-image", "url(modules/vas/basic/img/blackboard.jpg)");
   }
   // 1) Import parent component prototype methods
   MyBackdrop.prototype = Object.create( C.Backdrop.prototype );
   // 3) Register component
   R.registerComponent( "backdrop.login", MyBackdrop );
});
```

*NOTE:* The `hostDOM` argument is jQuery-wrapped, which mans that you can use it as-is in all the jQuery functions.

## Step 5 - Putting a custom image

Ok, we can use resources hosted by the project, or externally in another source, but how could you use resources that you have uploaded yourself?

Find an image that you like and place it in the `src/img` folder of your customisations repository. Let's say that you called that image `background.jpg`.

We are going to use the `require` dependency, that provides the mechanism to automatically discover the URL of our new image:

```javascript
define([ 'require', 'vas/core/base/components', 'vas/core/registry' ], function( require, C, R ) {
   var MyBackdrop = function( hostDOM ) {
      // 2) Call parent constructor
      C.Backdrop.call(this, hostDOM);
      // 4) Style the component
      hostDOM.css("background-image", "url(" + require.toUrl('../img/background.jpg') + ")");
      hostDOM.css("background-size", "cover");
   }
   // 1) Import parent component prototype methods
   MyBackdrop.prototype = Object.create( C.Backdrop.prototype );
   // 3) Register component
   R.registerComponent( "backdrop.login", MyBackdrop );
});
```

## Step 6 - Using CSS

It might be ok to use the `.css()` function to style a simple DOM element, but when things get complicated, you are definitely going to need a `.css` document for that. 

When the customisation is loaded, the VAS engine will load the customisation stylesheet from `src/css/style.css`. So let's try to move the style information from the javascript code to a new `.less` file.

Create a new file in `src/css/backdrop.less` and move the CSS information there:

```less
.custom-backdrop {
   background-image: url(../img/background.jpg);
   background-size: cover;
}
```

Don't forget to import your customisation in the main `src/css/style.less` file:

```less
@import "backdrop.less";
```

You can now change the javascript file to this:

```javascript
define([ 'require', 'vas/core/base/components', 'vas/core/registry' ], function( require, C, R ) {
   var MyBackdrop = function( hostDOM ) {
      // 2) Call parent constructor
      C.Backdrop.call(this, hostDOM);
      // 4) Style the component
      hostDOM.addClass("custom-backdrop");
   }
   // 1) Import parent component prototype methods
   MyBackdrop.prototype = Object.create( C.Backdrop.prototype );
   // 3) Register component
   R.registerComponent( "backdrop.login", MyBackdrop );
});
```

*NOTE:* Don't forget to re-build the `.css` file using the `update-css.sh` script in the customisations root folder.

***

[[Continue to Tutorial 5|Tutorial-5-Using-Templates]]