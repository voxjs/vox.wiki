### VOX

**`vox()`**

<sup>**TYPE**</sup>  
`Function`

<sup>**PARAMETERS**</sup>  
`{ el: string | Element } ?`

<sup>**RETURNS**</sup>  
`{ init: Function, exit: Function }`

<sup>**DESCRIPTION**</sup>  


**`vox.api`**

<sup>**TYPE**</sup>  
`Object`

<sup>**DESCRIPTION**</sup>  

**`vox.config`**

<sup>**TYPE**</sup>  
`Object`

<sup>**DESCRIPTION**</sup>  

**`vox.version`**

<sup>**TYPE**</sup>  
`string`

<sup>**DESCRIPTION**</sup>  

&#8206;

### DIRECTIVES

**`vox`**

<sup>**SYNTAX**</sup>  
`vox="{ ... }"`

<sup>**DESCRIPTION**</sup>  
Creates a new [component]().

``` html
<div vox="{
  foo: 1,
  get bar() {
    return this.foo * 10;
  }
}">
  <div vox="{ cupcake: '🧁' }">
    ...
  </div>
</div>
```

&#8206;

**`vox:for`**

<sup>**SYNTAX**</sup>  
`vox:for="(item in items)"`  
`vox:for="(item of items)"`  
`vox:for="(item, index) in items"`  
`vox:for="(item, key, index) in items"`  
<sub>*Parentheses are optional.*</sub>

<sup>**DESCRIPTION**</sup>  
Renders an element multiple times.  
Can be used with arrays, objects and integers (`>= 0`).

``` html
<ol vox="{ items: [ '🌮', '🍩', '☕️' ] }">
  <li vox:for="(item, i) in items">
    ...
  </li>
</ol>
```

&#8206;

**`vox:if`**

<sup>**SYNTAX**</sup>  
`vox:if="(condition)"`  
<sub>*Parentheses are optional.*</sub>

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

**`vox:el`**

<sup>**SYNTAX**</sup>  
`vox:el="(name)"`  
<sub>*Parentheses are optional.*</sub>

<sup>**DESCRIPTION**</sup>  
Registers a reference to an element on the global [`els`]() object.

&#8206;

**`vox:init`**

<sup>**SYNTAX**</sup>  
`vox:init="{ ... }"`  
<sub>*Braces (code block) are optional.*</sub>

<sup>**DESCRIPTION**</sup>  

``` html
<div vox:init="console.log('🎉')">
  ...
</div>
```

&#8206;

**`vox:aria`**

<sup>**SYNTAX**</sup>  
`vox:aria="{ ... }"`  
`vox:aria:name="(expression)"`  
<sub>*Parentheses are optional.*</sub>

<sup>**DESCRIPTION**</sup>  

&#8206;

**`vox:attr`**

**`vox:class`**

**`vox:event`**

**`vox:focus`**

**`vox:run`**

**`vox:style`**

**`vox:exit`**

<sup>**SYNTAX**</sup>  
`vox:exit="{ ... }"`  
<sub>*Braces (code block) are optional.*</sub>

<sup>**DESCRIPTION**</sup>  

``` html
<div vox:exit="console.log('💩')">
  ...
</div>
```

&#8206;

**`vox:skip`**