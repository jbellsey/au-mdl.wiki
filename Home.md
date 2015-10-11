# AU-MDL

This plugin enables the use of Google's [Material Design Lite](http://getmdl.io) library (MDL) with [Aurelia](http://aurelia.io) projects.

There are two ways to use the plugin. 

## Option 1: Write stock MDL code

If you want to write MDL code yourself, you can do so with very little effort. 

All Aurelia views are generated dynamically. This means that the MDL JavaScript will not be applied properly unless you use the technique described here. Your DOM elements will be created, but the dynamic effects (such as ripples, menus, etc.) will not work.

Thus, to use stock MDL code in your views, you need to decorate your view-model code like this:

```javascript
import {mdlView} from "jbellsey/au-mdl";

@mdlView
class MyViewModel {
    // ... do your thing
}
```

Your view can use MDL code as documented on [getmdl.io](http://getmdl.io). No modifications are needed here.
```html
<template>
  <button class="mdl-button mdl-js-button mdl-button--icon mdl-js-ripple-effect" id="more-button">
    <i class="material-icons">more_vert</i>
  </button>
  <ul class="mdl-menu mdl-js-menu mdl-menu--bottom-right mdl-js-ripple-effect" for="more-button">
    <li class="mdl-menu__item">Case</li>
    <li class="mdl-menu__item">Molly</li>
    <li disabled class="mdl-menu__item">Armitage</li>
  </ul>
</template>
```

The `@mdlView` decorator will install an `attached()` handler, in which the essential JavaScript is installed. If your view model already implements that handler, it will not be overwritten; it will instead be decorated with the MDL support code, which will run after your code.

No other code changes are necessary. Use the MDL library as documented, and be happy. Be sure to use the decorator on every view that contains MDL code. (You may wish to call Aurelia's `globalResources()` method, so that you don't have to use `import` in every view-model.)

The rest of this documentation is to support the second method of using MDL code. 

## Option 2: Use the custom elements

This plugin also provides a way to use MDL with a bit more abstraction. This may appeal to you if you prefer JSON over BEM. 

For example, here is a button built with stock MDL code:

```HTML
<button class="mdl-button mdl-js-button mdl-button--fab mdl-js-ripple-effect mdl-button--colored">
  <i class="material-icons">add</i>
</button>
```

The same button can be built with custom elements provided by this plugin:

```HTML
<mdl-button mdl-options="{raised:true, colored:true, ripple:true, fab:true}">
  <mdl-icon>add</mdl-icon>
</mdl-button>
```

There is typically less typing with the custom elements, but that's neither a pro nor a con. The reason to use custom elements is for simplicity. Also, some of the custom elements provide bindings for dynamic updating. The `mdl-options` attribute you see above is used for static settings which are chosen at design-time. Bound attributes can change at run-time:

```HTML
<mdl-progress progress.bind="loadedPercent" buffer.bind="bufferPercent"></mdl-progress>
```

Further documentation on the custom elements is available via links in the sidebar.