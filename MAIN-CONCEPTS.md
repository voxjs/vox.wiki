### COMPONENTS

A vox component is a plain object associated with a section of markup.

You can create new components directly in HTML, using the [`vox`]() directive.

``` html
<div vox="{}"></div>
```

You can also extend the [`vox.api`]() object with new components and reference them by name in HTML.

``` js
vox.api.dialog = {};
```
``` html
<div vox="dialog"></div>
```

Components can be represented as [factory functions &#8599;](https://medium.com/javascript-scene/javascript-factory-functions-with-es6-4d224591a8b1) in order to be infinitely customizable and reusable.

``` js
vox.api.dialog = (...args) => ({});
```
``` html
<div vox="dialog()"></div>
```

&#8206;

### HOOKS

**`init()`**

<sup>**DESCRIPTION**</sup>  
Called after the component is created, when all data is available, before any bindings are applied.

``` js
vox.api.component = {
  init() {
    console.log('init', this);
  }
};
```

&#8206;

**`exit()`**

<sup>**DESCRIPTION**</sup>  
Called before the component is permanently destroyed.

``` js
vox.api.component = {
  exit() {
    console.log('exit', this);
  }
};
```

&#8206;

### CONTEXT

A vox context is a collection of data and functionality.

Inside functions, `this` always refers to the current context, which can either be the app context or an element context.

##### APP

The app context is the global context of your application. It is created once, when you first initialize vox. Any data that exists in this context is also available from all other contexts created within your application.

You can add your own global data by accessing the [`vox.api.app`]() component.

``` js
vox.api.app.lang = 'en';
```
``` html
<html vox:lang="lang">
  ...
</html>
```

##### ELEMENT

Every element initialized by vox has a corresponding context. This context provides access to data declared with the [`vox`]() directive, both on the element itself and on its ancestor elements.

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

**`app`**

<sup>**TYPE**</sup>  
`Object (Proxy)`

<sup>**DESCRIPTION**</sup>  
A readonly reference to the global app context.

**`el`**

<sup>**TYPE**</sup>  
`Element`

<sup>**DESCRIPTION**</sup>  
A readonly reference to the current element.  
In the app context, this property is `null`.

**`els`**

<sup>**TYPE**</sup>  
`Object (Proxy)`

<sup>**DESCRIPTION**</sup>  
A readonly object of elements registered with the [`vox:el`]() directive.

&#8206;

### METHODS

**`emit()`**

<sup>**PARAMETERS**</sup>  
`event: string`  
`detail?: any`

<sup>**RETURNS**</sup>  
`undefined`

<sup>**DESCRIPTION**</sup>  
Creates and dispatches a bubbleable, cancelable browser event.

**`vox()`**

<sup>**PARAMETERS**</sup>  
`q: number | string | Element`

<sup>**RETURNS**</sup>  
`context: Object (Proxy) | undefined`

<sup>**DESCRIPTION**</sup>  
Retrieves any element's vox context.  
If `q` is `undefined`, it returns the current context.  
If `q` is a positive integer, it travels up the DOM tree `q` times and returns the last element's context.  
If `q` is a string, it invokes `document.querySelector(q)` and returns the selected element's context.  
If `q` is an element, it returns the element's context.  
In all other cases, it returns `undefined`.

**`watch()`**

<sup>**PARAMETERS**</sup>  
`expression: string`  
`callback: Function`

<sup>**RETURNS**</sup>  
`unwatch: Function`

<sup>**DESCRIPTION**</sup>  
Watches an expression for changes.  
The callback takes the expression's new and old values as parameters.