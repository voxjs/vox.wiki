### VOX

&#8206;

<code>**vox**()</code>

<sup>**TYPE**</sup>  
`Function`

<sup>**PARAMETERS**</sup>  
`{ el: string | Element } ?`

<sup>**RETURNS**</sup>  
`{ init: Function, exit: Function }`

<sup>**DESCRIPTION**</sup>  
Creates two functions to initialize/uninitialize elements.

* controls all `[vox]` elements and their descendants:

``` js
const { init, exit } = vox();
```

* controls the `#app` element and its descendants:

``` js
const { init, exit } = vox({ el: '#app' });
```

&#8206;

<code>vox.**api**</code>

<sup>**TYPE**</sup>  
`Object`

<sup>**DESCRIPTION**</sup>  
An object of named components available inside `vox` directives.

``` js
vox.api.counter = () => ({
  count: 0,
  decrement() {
    count--;
  },
  increment() {
    count++;
  }
});
```

&#8206;

<code>vox.api.**app**</code>

<sup>**TYPE**</sup>  
`Object`

<sup>**DESCRIPTION**</sup>  
An extendable component for the global app context.

``` js
vox.api.app.log = (x) => {
  console.log({ [x]: x });
};
```

&#8206;

<code>vox.**config**</code>

<sup>**TYPE**</sup>  
`Object`

<sup>**DESCRIPTION**</sup>  
`vox` configuration (currently empty).

&#8206;

<code>vox.**version**</code>

<sup>**TYPE**</sup>  
`string`

<sup>**DESCRIPTION**</sup>  
`vox` version in use.

``` js
if (parseInt(vox.version) > 0) {
  // ...
} else {
  // ...
}
```

&#8206;

### DIRECTIVES

&#8206;

<code>**vox**</code>

<sup>**SYNTAX**</sup>  
`vox="{ ... }"`

<sup>**DESCRIPTION**</sup>  
Creates a new component.

``` html
<div vox="{ cupcake: '🧁' }">
  ...
</div>
```

&#8206;

<code>vox:**for**</code>

<sup>**SYNTAX**</sup>  
`vox:for="(item in items)"`  
`vox:for="(item of items)"`  
`vox:for="(item, index) in items"`  
`vox:for="(item, key, index) in items"`  
<sub>*Parentheses are optional.*</sub>

<sup>**DESCRIPTION**</sup>  
Renders an element any number of times.  
Supports arrays, objects, strings and integers `>= 0`.

``` html
<ol vox="{ items: [ '🌮', '🍩', '☕️' ] }">
  <li vox:for="(item, i) in items">
    ...
  </li>
</ol>
```

``` html
<div vox:for="(number in 10)">
  ...
</div>
```

&#8206;

<code>vox:**if**</code>

<sup>**SYNTAX**</sup>  
`vox:if="(condition)"`  
<sub>*Parentheses around condition are optional.*</sub>

<sup>**DESCRIPTION**</sup>  
Conditionally renders an element.

``` html
<div vox="{ x: 10 }">
  <div vox:if="(x > 0)">
    ...
  </div>
</div>
```

&#8206;

<code>vox:**is**</code>

<sup>**SYNTAX**</sup>  
`vox:is="(name)"`  
<sub>*Parentheses around name are optional.*</sub>

<sup>**DESCRIPTION**</sup>  
Registers a reference to an element on the global `els` object.

``` html
<input vox:is="('foo')"/>
<input vox:is="('bar')"/>

<div vox:init="{
  console.log(els.foo);
  console.log(els.bar);
}">
  ...
</div>
```

&#8206;

<code>vox:**init**</code>

<sup>**SYNTAX**</sup>  
`vox:init="{ ... }"`  
<sub>*Braces around code block are optional.*</sub>

<sup>**DESCRIPTION**</sup>  
Executes a piece of code when an element is initialized (<q>mounted</q>).

``` html
<div vox:init="console.log('🎉')">
  ...
</div>
```

&#8206;

<code>vox:«**_name_**»</code>

<sup>**SYNTAX**</sup>  
`vox:name="(expression)"`  
<sub>*Parentheses around expression are optional.*</sub>

<sup>**DESCRIPTION**</sup>  
Binds a JavaScript property to an expression.  
Supports all lowercase properties and some [extras](https://github.com/voxjs/vox/blob/main/src/utils.js#L22) as well.

``` html
<div vox="{ open: false }">
  <button vox:disabled="(open)">
    click
  </button>
  <div vox:hidden="(!open)">
    ...
  </div>
</div>
```

&#8206;

<code>vox:**aria**</code>

<sup>**SYNTAX**</sup>  
`vox:aria="{ ... }"`  
`vox:aria:name="(expression)"`  
<sub>*Parentheses around expression are optional.*</sub>

<sup>**DESCRIPTION**</sup>  
Binds an `aria` attribute to an expression.

``` html
<div vox="{ disabled: true, expanded: false }">
  <button vox:aria="{ disabled, expanded }">
    click
  </button>
</div>
```

``` html
<div vox="{ active: false }">
  <button vox:aria:pressed="(active)">
    click
  </button>
</div>
```

&#8206;

<code>vox:**attr**</code>

<sup>**SYNTAX**</sup>  
`vox:attr="{ ... }"`  
`vox:attr:name="(expression)"`  
<sub>*Parentheses around expression are optional.*</sub>

`.camel` converts the kebab-case attribute name into camelCase.

<sup>**DESCRIPTION**</sup>  
Binds an attribute to an expression.

``` html
<div vox="{ auto: 'off' }">
  <input vox:attr="{
    autocapitalize: auto,
    autocomplete: auto
  }"/>
</div>
```

``` html
<svg vox:attr:view-box.camel="(`0 0 ${x} ${y}`)">
  ...
</svg>
```

&#8206;

<code>vox:**class**</code>

<sup>**SYNTAX**</sup>  
`vox:class="(expression)"`  
`vox:class:name="(expression)"`  
<sub>*Parentheses around expression are optional.*</sub>

`.camel` converts the kebab-case class name into camelCase.

<sup>**DESCRIPTION**</sup>  
Binds a class name to an expression.  
Supports strings, objects and mixed arrays.

``` html
<div vox="{ a: 1, b: false }">
  <div vox:class="[ { alpha: a, bravo: b }, 'charlie' ]">
    ...
  </div>
</div>
```

``` html
<div vox="{ active: false }">
  <div vox:class:active="(active)">
    ...
  </div>
</div>
```

&#8206;

<code>vox:**event**</code>

<sup>**SYNTAX**</sup>  
`vox:event="{ ... }"`  
`vox:event:name="{ ... }"`  
`vox:onevent="{ ... }"`  
<sub>*Braces around code block are optional.*</sub>

`.camel` converts the kebab-case event name into camelCase;  
`.window` `.win` attaches the event handler to the `window` object;  
`.document` `.doc` attaches the event handler to the `document` object;  
`.prevent` calls `event.preventDefault()`;  
`.stop` calls `event.stopPropagation()`;  
`.outside` `.out` listens for the event outside the element;  
`.self` only continues code execution if `event.target` is the element itself;  
`.«button»` only continues code execution if a certain mouse button is pressed **\***;  
`.«key»` only continues code execution if a certain key is pressed **\*\***;  
`.«modifier»` only continues code execution if a certain modifier key is pressed **\*\*\***;  
`.repeat` only continues code execution if a certain key is being held down;  
`.capture` sets the event listener's `capture` option to `true`;  
`.once` sets the event listener's `once` option to `true`;  
`.passive` sets the event listener's `passive` option to `true`.

**\*&#160;&#160;&#160;&#160;** `.back` `.forward` `.left` `.middle` `.mid` `.right`  
**\*\*&#160;&#160;** `.delete` `.del` `.down` `.enter` `.escape` `.esc` `.left` `.right` `.space` `.tab` `.up`  
**\*\*\*** `.alt` `.ctrl` `.meta` `.shift`

<sup>**DESCRIPTION**</sup>  
Attaches an event handler to an element.

``` html
<button vox:event="{
  mouseover: (event) => {
    console.log('wait for it...');
  },
  click: (event) => {
    console.log('click! 💥');
  }
}">
  click
</button>
```

``` html
<div vox:event:my-event.win="{
  console.log(el);
  console.log(event.currentTarget);
  console.log(event.detail);
}">
  ...
</div>
```

``` html
<img src="https://picsum.photos/100" vox:onload="console.log('🎆')"/>
```

&#8206;

<code>vox:**focus**</code>

<sup>**SYNTAX**</sup>  
`vox:focus="(condition)"`  
<sub>*Parentheses around condition are optional.*</sub>

<sup>**DESCRIPTION**</sup>  
Conditionally focuses an element.

``` html
<div vox="{ active: false }">
  <textarea vox:focus="(active)">
    ...
  </textarea>
</div>
```

&#8206;

<code>vox:**html**</code>

<sup>**SYNTAX**</sup>  
`vox:html="(expression)"`  
<sub>*Parentheses around expression are optional.*</sub>

<sup>**DESCRIPTION**</sup>  
Binds an element's `innerHTML` to an expression.

``` html
<div vox="{ x: 3 }">
  <span vox:html="(`<var>${x}</var>`)"></span>
</div>
```

&#8206;

<code>vox:**run**</code>

<sup>**SYNTAX**</sup>  
`vox:run="{ ... }"`  
<sub>*Braces around code block are optional.*</sub>

<sup>**DESCRIPTION**</sup>  
Executes a piece of code immediately and every time its data changes.

``` html
<div vox="{ x: 0 }" vox:run="console.log(x)">
  <button vox:onclick="(x++)">
    click
  </button>
</div>
```

&#8206;

<code>vox:**style**</code>

<sup>**SYNTAX**</sup>  
`vox:style="(expression)"`  
`vox:style:name="(expression)"`  
<sub>*Parentheses around expression are optional.*</sub>

<sup>**DESCRIPTION**</sup>  
Binds an inline style to an expression.  
Supports strings, objects and mixed arrays.

``` html
<div vox:style="(`color: ${accent};`)">
  ...
</div>
```

``` html
<div vox="{ color: 'pink', background: 'black' }">
  <div vox:style="{ color, background }">
    ...
  </div>
</div>
```

``` html
<div vox:style:font-size="(1.25 + 'em')">
  ...
</div>
```

&#8206;

<code>vox:**text**</code>

<sup>**SYNTAX**</sup>  
`vox:text="(expression)"`  
<sub>*Parentheses around expression are optional.*</sub>

<sup>**DESCRIPTION**</sup>  
Binds an element's `textContent` to an expression.

``` html
<div vox="{ x: 3 }">
  <span vox:text="(x)"></span>
</div>
```

&#8206;

<code>vox:**exit**</code>

<sup>**SYNTAX**</sup>  
`vox:exit="{ ... }"`  
<sub>*Braces around code block are optional.*</sub>

<sup>**DESCRIPTION**</sup>  
Executes a piece of code when an element is uninitialized (<q>unmounted</q>).

``` html
<div vox:exit="console.log('💩')">
  ...
</div>
```

&#8206;

<code>vox:**skip**</code>

<sup>**SYNTAX**</sup>  
`vox:skip`  
`vox:skip="(condition)"`  
<sub>*Parentheses around condition are optional.*</sub>

<sup>**DESCRIPTION**</sup>  
Skips an element and its descendants from initialization.  
Optionally, evaluates an expression before an element is initialized and conditionally skips it and its descendants.

``` html
<div vox:skip>skip!</div>
<div vox:skip="(0)">don't skip!</div>
<div vox:skip="(1)">skip!</div>
```
