### COMPONENTS

A vox component is a plain object associated with a section of markup.

Components can have any data and functionality.

Using the `vox` directive, you can create new anonymous components directly in HTML.

``` html
<div vox="{}">
  ...
</div>
```

You can also extend the `vox.api` object with custom named components and reference them by name in HTML.

``` js
vox.api.component = {};
```
``` html
<div vox="component">
  ...
</div>
```

Components can be represented as [factory functions &#8599;](https://medium.com/javascript-scene/javascript-factory-functions-with-es6-4d224591a8b1) for extra customizability and reusability.

``` js
vox.api.component = () => ({});
```
``` html
<div vox="component()">
  ...
</div>
```

&#8206;

### HOOKS

&#8206;

<code>**init**()</code>

<sup>**DESCRIPTION**</sup>  
Called after the component is created, when all data is available, before any bindings are applied.

``` js
vox.api.component = {
  init() {
    console.log('init 👋');
  }
};
```

&#8206;

<code>**exit**()</code>

<sup>**DESCRIPTION**</sup>  
Called before the component is permanently destroyed.

``` js
vox.api.component = {
  exit() {
    console.log('exit 👋');
  }
};
```

&#8206;

### CONTEXT

A vox context is a collection of data and functionality.

Inside functions, `this` always refers to the current context, which can either be the app context or an element context.

The app context is the global context of your application. It is created once, when you first initialize vox. Any data that exists in this context is also available in all other contexts created within your application.

You can add your own global data by accessing the `vox.api.app` component.

``` js
vox.api.app.lang = 'en';
```
``` html
<html vox:lang="lang">
  ...
</html>
```

Every element initialized by vox has a corresponding context. This context provides access to data declared with the `vox` directive, both on the element itself and on its ancestor elements.

``` html
<div vox="{
  x: 0,
  y: 1,
  get z() {
    return this.x + 1;
  }
}">
  x is <var vox:text="(x)"></var> (0)
  y is <var vox:text="(y)"></var> (1)
  z is <var vox:text="(z)"></var> (1)
  <div vox="{ x: 1 }">
    x is <var vox:text="(x)"></var> (1)
    y is <var vox:text="(y)"></var> (1)
    z is <var vox:text="(z)"></var> (2)
  </div>
</div>
```

Additionally, there are a few properties and methods that are available in all contexts.

&#8206;

### PROPERTIES

&#8206;

<code>this.**app**</code>

<sup>**TYPE**</sup>  
`Object (Proxy)`

<sup>**DESCRIPTION**</sup>  
A readonly reference to the global app context.

&#8206;

<code>this.**el**</code>

<sup>**TYPE**</sup>  
`Element`

<sup>**DESCRIPTION**</sup>  
A readonly reference to the current element.  
In the app context, this property is `null`.

&#8206;

<code>this.**els**</code>

<sup>**TYPE**</sup>  
`Object (Proxy)`

<sup>**DESCRIPTION**</sup>  
A readonly object of elements registered with the `vox:is` directive.

&#8206;

### METHODS

&#8206;

<code>this.**emit**()</code>

<sup>**PARAMETERS**</sup>  
`event: string`  
`detail?: any`

<sup>**DESCRIPTION**</sup>  
Creates and dispatches a bubbleable, cancelable browser event.

&#8206;

<code>this.**vox**()</code>

<sup>**PARAMETERS**</sup>  
`q: number | string | Element`

<sup>**RETURNS**</sup>  
`context: Object (Proxy)`

<sup>**DESCRIPTION**</sup>  
Retrieves an element's vox context.

* if `q` is `undefined`, it returns the current context;  
* if `q` is a positive integer, it travels up the DOM tree `q` times and returns the last element's context;  
* if `q` is a string, it invokes `document.querySelector(q)` and returns the selected element's context;  
* if `q` is an element, it returns the element's context.
