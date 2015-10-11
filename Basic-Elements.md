## Button

While buttons may seem like the simple starting point for a UI library, they are actually quite rich in functionality. 

```html
<mdl-button mdl-options='{}' disabled=''>
   Contents
</mdl-button>
```

**Attributes**

The `disabled` attribute is bindable. You can use a variable in your view model to change the state. Example below.

The `mdl-options` attribute lets you set the properties of the button at design-time. These attributes are not live-bound to variables, so they cannot be changed by your script.

The contents of the button can be either text (entered directly) or an icon (using another custom element).

**mdl-options**
<table>
  <tr><th>key</th><th>Value type</th><th>Result</th></tr>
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

```

## Icon

. . .

## Menu

. . .

## Progress bar

. . . 

## Spinner

. . . 

## Range slider
 
. . .