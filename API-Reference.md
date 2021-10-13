### Attributes

**`vox`**
``` html
<div vox="{
  foo: 1,
  get bar() {
    return this.foo * 10;
  }
}">
  <div vox="{ baz: 3 }">
    ...
  </div>
</div>

<script>
  vox.api.dialog = () => ({
    open: false,
    toggle() {
      this.open = !this.open;
    }
  });
</script>
<div vox="dialog()">
  ...
</div>
```

**`vox:for`**
``` html
<ol vox="{ items: [ '🌮', '🍩', '☕️' ] }">
  <li vox:for="(item in items)">
    ...
  </li>
</ol>
```

**`vox:if`**

**`vox:el`**

**`vox:init`**

**`vox:attr`**

**`vox:class`**

**`vox:event`**

**`vox:focus`**

**`vox:run`**

**`vox:style`**

**`vox:exit`**

**`vox:skip`**