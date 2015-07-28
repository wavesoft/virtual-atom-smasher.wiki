After some time you will realise that its rather difficult to keep-up with hand-crafted DOM elements. VAS engine uses [mustache.js](https://github.com/janl/mustache.js/) as it's template engine, that you can easily use in your customisation package.

## Step 1 - Create your template

The template files are usually located in the `src/tpl` folder, so let's start by creating a new template file. Create the file `src/tpl/backdrop.html` with the following content:

```html
<div class="floating-text">{{message}}</div>
```

Also update your stylesheet with the following class:

```css
.floating-text {
	font-size: 24px;
	left: 10px;
	top: 10px;
	font-weight: bold;
	position: absolute;
}
```

## Step 2 - Loading the template

In order to be able to use your template you will need to feed it in the template engine. To do so, you will first need to load it's contents in a buffer and then call the `.loadTemplate( buffer )` method to load it.

For the first task, the `text` plugin from Require.js can be used. This plug-in loads the contents of a particular file and returns it's contents. So, first we should add a dependency to the `text!../tpl/backdrop.html` to load the template as a dependency.

```javascript
define([ ... , 'text!../tpl/backdrop.html' ], function( ...
```

In the function constructor you can then use the `loadTemplate` function to load it.

```javascript
...
// Load template to the template engine
this.loadTemplate( Template );
...
```

Do not forget to call the `.renderView` method in order to actually render the template to the DOM window. Putting them all together we have something like this:

```javascript
define([ 'require', 'vas/core/base/components', 'vas/core/registry', 'text!../tpl/backdrop.html' ], 
       function( require, C, R, Template ) {

   var MyBackdrop = function( hostDOM ) {
      C.Backdrop.call(this, hostDOM);
      hostDOM.addClass("custom-backdrop");

      // Load template to the template engine
      this.loadTemplate( Template );
      // Render view
      this.renderView();

   }

   MyBackdrop.prototype = Object.create( C.Backdrop.prototype );
   R.registerComponent( "backdrop.login", MyBackdrop );
});
```

***

[[Continue to Tutorial 6|Tutorial-6-Receiving-Events]]