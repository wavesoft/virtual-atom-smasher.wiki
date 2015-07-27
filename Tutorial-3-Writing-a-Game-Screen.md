In this section we are going to explain step-by-step how to create a game UI component and how to register it in the game.

## Step 1 - Create an empty definition

We are going to start from scratch, therefore you will need to start with an empty definition file. As all the AMD modules, you will need to start with an empty AMD definition:

```javascript
define([], function() {
   var MyComponent = function() {
   }
});
```

## Step 2 - Subclass from `vas/core/base/component`

All UI components in the game are derived classes from the base `vas/core/base/component`. Therefore, since we are going to create an UI component, we also need to subclass from that. To do that in javascript you just need to import all the prototype methods from the parent class and to call the parent constructor with the child instance, like this.

Also, all the `Component` instances, require as a first argument a reference to a DOM element where the component should design it's UI. Therefore, we change the above definition like this:

```javascript
define([ 'vas/core/base/component' ], function( Component ) {
   var MyComponent = function( hostDOM ) {
      // 2) Call parent constructor
      Component.call(this, hostDOM);
   }
   // 1) Import parent component prototype methods
   MyComponent.prototype = Object.create( Component.prototype );
   // Return component definition
   return MyComponent;
});
```

## Step 3 - Register your component

Each component 