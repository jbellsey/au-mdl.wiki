## Layout

The layout options are complex. Hold onto your hats.

This page, like most of the docs for this plugin, does not substitute for the
documentation of [MDL](http://getmdl.io/componenets/index.html) itself. 
Please consult that page for more information.

### Main structure ###

All (?) layouts are structured similarly:

```html
<mdl-layout>

    <!-- header-->
    <mdl-layout-header></mdl-layout-header>

    <!-- drawer-->
    <mdl-layout-drawer></mdl-layout-drawer>

    <!-- main-->
    <mdl-layout-content></mdl-layout-content>

</mdl-layout>
```

Inside the three main components (header, drawer, main) there are many options and
many sub-elements.

### Basic layout options

The main layout element (`mdl-layout`) takes an `mdl-options` attribute with one or
more of these keys:

 <table>
   <tr><th>Key</th><th>Value type</th><th>Result</th></tr>
   <tr><td><code>fixedDrawer</code></td><td>bool</td><td><code>mdl-layout--fixed-drawer</code></td></tr>
   <tr><td><code>fixedHeader</code></td><td>bool</td><td><code>mdl-layout--fixed-header</code></td></tr>
   <tr><td><code>fixedTabs</code></td><td>bool</td><td><code>mdl-layout--fixed-tabs</code></td></tr>
 </table>
 
### Screen options

Many of the sub-elements accept a key on the `mdl-options` attribute to indicate how to respond to
scree-size. The following keys are available.

 <table>
   <tr><th>Key</th><th>Value type</th><th>Result</th></tr>
   <tr><td><code>largeScreenOnly</code></td><td>bool</td><td><code>mdl-layout--large-screen-only</code></td></tr>
   <tr><td><code>smallScreenOnly</code></td><td>bool</td><td><code>mdl-layout--small-screen-only</code></td></tr>
 </table>

Note that not all elements accept these options; consult the docs below for details.


### Header 

The `mdl-layout-header` element must contain one or more `mdl-layout-header-row` elements. It also
accepts several options:

 <table>
   <tr><th>Key</th><th>Value type</th><th>Result</th></tr>
   <tr><td><code>transparent</code></td><td>bool</td><td><code>mdl-layout__header--transparent</code></td></tr>
   <tr><td><code>scroll</code></td><td>bool</td><td><code>mdl-layout__header--scroll</code></td></tr>
   <tr><td><code>waterfall</code></td><td>bool</td><td><code>mdl-layout__header--waterfall</code></td></tr>
   <tr><td>Screen options</td><td></td><td>See above</td></tr>
 </table>
 
Each `mdl-layout-header-row` element can contain these sub-elements:

* `mdl-layout-title`: Typically, this just contains text
* `mdl-layout-spacer`: This should be an empty element
* `mdl-layout-nav`: This should contain a list of `<a>` elements

The `mdl-layout-header-row` and `mdl-layout-nav` elements can optionally have an `mdl-options` 
attribute for screen options only. See above.

Here is a full sample of the `mdl-layout-header` section.

```html
<!-- header: two rows with waterfall option -->
<mdl-layout-header mdl-options="{waterfall:1}">

    <mdl-layout-header-row>
        <mdl-layout-title>Main title</mdl-layout-title>

        <mdl-layout-spacer></mdl-layout-spacer>

        <mdl-layout-nav>
            <a repeat.for="oneMenuItem of menuItems" href="#">Link</a>
        </mdl-layout-nav>
    </mdl-layout-header-row>

    <!-- second row (hidden on scroll) -->
    <mdl-layout-header-row>

        <mdl-layout-spacer></mdl-layout-spacer>

        <mdl-layout-nav>
            <a repeat.for="oneMenuItem of secondLevelMenuItems" href="#">Link</a>
        </mdl-layout-nav>
    </mdl-layout-header-row>

</mdl-layout-header>

```

### Drawer

The drawer is typically fairly simple. The `mdl-layout-drawer` element can contain
these sub-elements:

* `mdl-layout-title`: Typically, this just contains text
* `mdl-layout-nav`: This should contain a list of `<a>` elements

```html
<!-- drawer-->
<mdl-layout-drawer>

    <mdl-layout-title>Pullout</mdl-layout-title>

    <mdl-layout-nav>
        <a repeat.for="oneMenuItem of menuItems" href="#">Link</a>
    </mdl-layout-nav>
</mdl-layout-drawer>
```

### Main contents

The main contents of a layout element are contained in the `mdl-layout-content` element.

This element accepts an `mdl-options` attribute for screen options only (see above).

It has no limitation on what it contains.

### Samples

(Full samples are needed here.)