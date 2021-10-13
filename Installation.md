Installing vox is as easy as 1-2-3. *Literally*.

### 1. Add the script to your page.

##### CDN

``` html
<script src="https://unpkg.com/@voxjs/vox"></script>
```
If you choose to [`defer`&#8599;](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script#attr-defer) this script, you have to add [`type="module"`&#8599;](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script#attr-type) to any inline scripts that depend on vox.

##### NPM

`npm install @voxjs/vox`

``` javascript
import vox from '@voxjs/vox';
```

### 2. Add some vox attributes to your markup.

``` html
<div vox="{ open: false }">
  <button vox:onclick="open = !open">
    click
  </button>
  <div vox:if="open">
    ...
  </div>
</div>
```
[Learn more about `vox` attributes &#8594;](https://github.com/voxjs/vox/wiki/API-Reference#attributes)

### 3. Initialize vox.

``` javascript
const app = vox();
app.init();
```

[Learn more about the `vox()` function &#8594;](https://github.com/voxjs/vox/wiki/API-Reference)
