The `mdl-options` attribute is used for many custom elements. It is used to set options at design-time; it is not bindable, so any options set this way cannot be changed in code.

This page documents the JSON parser in general. See the documentation for each custom element to learn about what specific options the element uses.

As a whole, `mdl-options` is a "sloppy JSON" object. It needs to look JSON-ish, but it can handle some code that would break a normal JSON parser.

### Booleans

Any truthy value will work for boolean values. The following two buttons are equivalent:

```HTML
<mdl-button mdl-options="{raised:true}">One</mdl-button>
<mdl-button mdl-options="{raised:1}">Two</mdl-button>
```

### Quotes

HTML attributes can normally be wrapped in either single or double quotes. The following two buttons will parse correctly:

```HTML
<mdl-button mdl-options="{raised:true}">One</mdl-button>
<mdl-button mdl-options='{raised:true}'>Two</mdl-button>
```

However, if one or more of the values in the JSON is a string, the string value itself must be double-quoted, which means the attribute as a whole must be single-quoted. Future versions of the parser may loosen this requirement.

```HTML
<mdl-menu-items mdl-options='{position:"bottom-left"}'>
  <li repeat.for="oneMenuItem of menuItems">${oneMenuItem}</li>
</mdl-menu-items>
```
