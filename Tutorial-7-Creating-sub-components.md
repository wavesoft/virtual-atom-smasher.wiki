When your views are becoming more complex, it's usually a good idea to start breaking down the components in sub-components. In this tutorial we are going to explain how to embed such a component.

## Step 1 - Create a DOM Container

The first thing you will need to do is to allocate some space for the new component. If you are using a view, create a placeholder element:

```html
<div class="com-placeholder">
</div>
```

Or create dynamically create a new element like this:

```javascript
var placeholderDom = $('<div></div>');
```

This element is going to be used by the component to build it's 

## Step 2 - Instance your component

Having your container ready, you can now instance your component:

```javascript
var com = R.instanceComponent( "component.name", placeholderDOM );
```

***

[[Continue to Tutorial 8|Tutorial-8-Processing-histogram-data]]
