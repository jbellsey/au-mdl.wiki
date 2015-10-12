## Button

While buttons may seem like the simple starting point for a UI library, they are actually quite rich in functionality. 

```html
<mdl-button mdl-options='{}' disabled.bind=''>
   Contents
</mdl-button>
```

**Attributes**

The `disabled` attribute is bindable. You can use a variable in your view model to change the state. Example below.

The `mdl-options` attribute lets you set the properties of the button at design-time. These attributes are not live-bound to variables, so they cannot be changed by your script.

The contents of the button can be either text (entered directly) or an icon (using another custom element).

**mdl-options**
<table>
  <tr><th>Key</th><th>Value type</th><th>Result</th></tr>
  <tr><td><code>fab</code></td><td>bool</td><td><code>mdl-button--fab</code></td></tr>
  <tr><td><code>fabMini</code></td><td>bool</td><td><code>mdl-button--fab mdl-button--mini-fab</code></td></tr>
  <tr><td><code>raised</code></td><td>bool</td><td><code>mdl-button--raised</code></td></tr>
  <tr><td><code>icon</code></td><td>bool</td><td><code>mdl-button--icon</code></td></tr>

  <tr><td><code>colored</code></td><td>bool</td><td><code>mdl-button--colored</code></td></tr>
  <tr><td><code>primary</code></td><td>bool</td><td><code>mdl-button--primary</code></td></tr>
  <tr><td><code>accent</code></td><td>bool</td><td><code>mdl-button--accent</code></td></tr>
  <tr><td><code>ripple</code></td><td>bool</td><td><code>mdl-js-ripple-effect</code></td></tr>
</table>

**Examples**

```html
<!-- Colored FAB button with ripple -->
<mdl-button mdl-options="{fab:true, colored:true, icon:true, ripple:true}">
   <mdl-icon>add</mdl-icon>
</mdl-button>

<!-- Accent-colored raised button with ripple -->
<mdl-button mdl-options="{raised:true, accent:true, ripple:true}">Button</mdl-button>

<!-- Colored icon button, can be disabled in script -->
<mdl-button mdl-options="{colored:true, icon:true}" disabled.bind="moodButtonDisabled">
   <mdl-icon>mood</mdl-icon>
</mdl-button>
```

## Icon

This custom element is a trivial pass-through to the MDL code. It has no options and no bindable properties.

A full list of icons is provided [here](https://www.google.com/design/icons/).

```html
<mdl-icon>add</mdl-icon>

<!-- Equivalent MDL code -->
<i class="material-icons">add</i>
```


## Menu

A menu is a combination element, made up of one button and one list of menu items.

Here is an example:

```html
<mdl-menu>
    <mdl-button mdl-options='{raised:true, accent:true, ripple:true, icon:true}'>
        <mdl-icon>more_vert</mdl-icon>
    </mdl-button>
    <mdl-menu-items mdl-options='{position:"bottom-left"}'>
        <mdl-menu-item repeat.for="item of menuItems">${item}</mdl-menu-item>
    </mdl-menu-items>
</mdl-menu>
```

Inside an `mdl-menu` element you must have exactly one `mdl-button` and one `mdl-menu-items` element.

To disable a menu item, set the `disabled` attribute on its associated `mdl-menu-item`. This can be bound to a variable in your view model. Note that in this example, `menuItems` is an array of objects, not an array of strings.

```html
<mdl-menu-item repeat.for="item of menuItems" disabled.bind="item.disabled">${item.text}</mdl-menu-item>
```
```javascript
var menuItems = [
    {text: 'tessier',    disabled: false},
    {text: 'ashpool',    disabled: true},
    {text: 'wintermute', disabled: false}
];
```

**mdl-options**

On the `mdl-menu` element, only one option is allowed. It is not required.

<table>
  <tr><th>Key</th><th>Value type</th><th>Result</th></tr>
  <tr><td><code>id</code></td><td>string</td><td>See below</td></tr>
</table>

If you set the `id` key in the `mdl-options` object, it will be used to create a matching `for` attribute on the `ul`. The ID you specify will be prefixed with 'mdl-menu-'. If you omit this attribute, a unique ID will be generated for you.

On the `mdl-menu-items` element, you may optionally specify these keys:

<table>
  <tr><th>Key</th><th>Value type</th><th>Result</th></tr>
  <tr><td><code>ripple</code></td><td>bool</td><td><code>mdl-js-ripple-effect</code></td></tr>
  <tr><td><code>position</code></td><td>string</td><td>See below</td></tr>
</table>

The `position` key must be set to one of these values: `top-left`, `top-right`, `bottom-left`, `bottom-right`. The default is `bottom-left`.

## Progress bar

The progress bar element takes no options, but has two bindable properties: `progress` and `buffer`. If you do not specify a value for either of these properties, the progress bar will be _indeterminate_.

```html
<!-- Progress bar with indeterminate progress -->
<mdl-progress></mdl-progress>

<!-- Progress bar with progress set in JS -->
<mdl-progress progress.bind="myProgress"></mdl-progress>
```

## Spinner

The spinner element takes one option and has one bound property.

<table>
  <tr><th>Key</th><th>Value type</th><th>Result</th></tr>
  <tr><td><code>singleColor</code></td><td>bool</td><td><code>mdl-spinner--single-color</code></td></tr>
</table>

You can also bind to `active`. This takes a boolean value which, when truthy (or omitted), sets the `is-active` class on the spinner. Setting it to false will hide the spinner. (You might prefer to use `show.bind`, which is more idiomatic Aurelia.)

```html
<!-- Spinner component -->
<mdl-spinner></mdl-spinner>

<!-- Single color, disabled -->
<mdl-spinner mdl-options="{singleColor:1}" active.bind="false"></mdl-spinner>
```

## Range slider

This custom element creates an HTML `<input type="range">` element. 

First, an example. This slider contains all of the available options, which are explained below.

```html
<mdl-slider 
  min.bind="0" max.bind="sliderMax" step.bind="2" tabIndex.bind="10"
  value.two-way="sliderValue"></mdl-slider>
```

**Bindable properties**
There are five bindable properties available on a slider element:

<table>
  <tr><th>Attribute</th><th>Binding type</th></tr>
  <tr><td><code>min</code></td><td>one-way</td></tr>
  <tr><td><code>max</code></td><td>one-way</td></tr>
  <tr><td><code>step</code></td><td>one-way</td></tr>
  <tr><td><code>tabindex</code></td><td>one-way</td></tr>
  <tr><td><code>value</code></td><td>two-way</td></tr>
</table>


