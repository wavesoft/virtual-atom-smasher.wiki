When your views are becoming more complex, it's usually a good idea to start breaking down the components in sub-components. In this tutorial we are going to explain how to embed such a component.

## Step 1 - Create a DOM Container

The first thing you will need to do is to allocate some space for the new component. For our example, we are going to put a 3D spinning globe as a background.  

To start with, add a new element in your template:

```html
<div class="globe-host">
</div>
```

And update it's style in order to be always centered:

```less
.globe-host {
   position: absolute;
   left: 50%; top: 50%;
   width: 500px; height: 500px;
   transform: translateX(-250px) translateY(-250px);
   -webkit-transform: translateX(-250px) translateY(-250px);
   -moz-transform: translateX(-250px) translateY(-250px);
}
```

## Step 2 - Instance your component

Having your container ready, we are going to instantiate a globe component inside that container:

```javascript
var com = R.instanceComponent( "widget.globe3d", this.select(".globe-host") );
```

In addition, you will need to forward the UI events (ex. onWillShow, onShown, etc..) to the globe. To do so, you can use the function [`.forwardVisualEvents( component )`](http://wavesoft.github.io/doc/vas/module-core_base_component-Component.html#forwardVisualEvents).

So, your code should look like this:

```javascript
// Instantiate a globe component
var com = R.instanceComponent( "widget.globe3d", this.select(".globe-host") );
// Forward visual events arriving in my component to the globe
this.forwardVisualEvents( com );
```

***

[[Continue to Tutorial 8|Tutorial-8-Processing-histogram-data]]