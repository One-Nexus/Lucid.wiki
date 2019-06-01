* [Props](#props)
* [Configuration](#configuration)
* [More Than One Module](#more-than-one-module)
* [Add CSS Class Via Props](#add-css-class-via-props)
* [Dynamic `init` Method](#dynamic-init-method)

## Props

<table class="table">
    <thead>
        <tr>
            <th>Prop</th>
            <th>Type</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>name</code></td>
            <td><code>String</code></td>
            <td>The name of the module</td>
        </tr>
        <tr>
            <td><code>[tag='div']</code></td>
            <td><code>(String|<a href="https://reactjs.org/docs/glossary.html#elements">React&nbsp;Element)</code></td>
            <td>HTML tag or React Component to use when rendering the module</td>
        </tr>
        <tr>
            <td><code>[modifiers]</code></td>
            <td><code>Array</code></td>
            <td>Modifiers to add to the rendered module</td>
        </tr>
        <tr>
            <td><code>[className]</code></td>
            <td><code>String</code></td>
            <td>CSS classes to add to the rendered module</td>
        </tr>
        <tr>
            <td><code>[before]</code></td>
            <td><a href="https://reactjs.org/docs/glossary.html#elements"><code>React&nbsp;Element</code></td>
            <td>Content to render before the module</td>
        </tr>
        <tr>
            <td><code>[after]</code></td>
            <td><a href="https://reactjs.org/docs/glossary.html#elements"><code>React&nbsp;Element</code></td>
            <td>Content to render after the module</td>
        </tr>
        <tr>
            <td><code>[id]</code></td>
            <td><code>String</code></td>
            <td>The <code>id</code> HTML attribute to add to the rendered module</td>
        </tr>
        <tr>
            <td><code>[href]</code></td>
            <td><code>String</code></td>
            <td>The <code>href</code> HTML attribute</td>
        </tr>
        <tr>
            <td><code>[data&#8209;{attribute}]</code></td>
            <td><code>String</code></td>
            <td>Any data-attribute</td>
        </tr>
        <tr>
            <td><code>[on{Event}]</code></td>
            <td><code>Function</code></td>
            <td>Any valid <a href="https://developer.mozilla.org/en-US/docs/Web/API/GlobalEventHandlers">GlobalEventHandler</a> (you must use camelCase <a href="https://reactjs.org/docs/handling-events.html">to be compatible with React</a>)</td>
        </tr>
        <tr>
            <td><code><a href="#propscomponentprops">[componentProps]</a></code></td>
            <td><code>Object</code></td>
            <td>Props to pass to the component that is rendered by <code>&lt;Module></code> (i.e <code>Props.tag</code>)</td>
        </tr>
        <tr>
            <td><code><a href="#propsmodifierglue">[modifierGlue='-']</a></code></td>
            <td><code>String</code></td>
            <td>The glue to use when attaching modifiers to modules/components</td>
        </tr>
        <tr>
            <td><code><a href="#propscomponentglue">[componentGlue='_']</a></code></td>
            <td><code>String</code></td>
            <td>The glue to use when attaching modifiers to modules/components</td>
        </tr>
        <tr>
            <td><code><a href="#propsmultipleclasses">[multipleClasses]</a></code></td>
            <td><code>Boolean</code></td>
            <td>Used to generate separate classes for each modifier instead of chaining them to a single class</td>
        </tr>
        <tr>
            <td><code><a href="#propsconfig">[config]</a></code></td>
            <td><code>Object</code></td>
            <td>Configuration to use for module</td>
        </tr>
        <tr>
            <td><code><a href="#propsinit">[init]</a></code></td>
            <td><code>Function</code></td>
            <td>Function to call on rendered DOM element</td>
        </tr>
        <tr>
            <td><code><a href="#propsstyleparser">[styleParser]</a></code></td>
            <td><code>Function</code></td>
            <td>Function to parse and apply styles</td>
        </tr>
        <tr>
            <td><code><a href="#propsstyles">[styles]</a></code></td>
            <td><code>Array</code></td>
            <td>Array of parameters to pass to the function defined by <code>styleParser</code></td>
        </tr>
        <tr>
            <td><code><a href="#propsui">[ui]</a></code></td>
            <td><code>*</code></td>
            <td>Placeholder property for <a href="https://github.com/One-Nexus/Synergy">Synergy framework</a></td>
        </tr>
    </tbody>
</table>

### `Props.componentProps`

For performance reasons, `<Module>` only accepts the Props defined above. If you need to pass additional props to the component rendered by `<Module>` (e.g. if you pass another React component for `Props.tag` and need to pass some props to that component), you can pass them via this property.

```jsx
<Module name='foo' tag={SomeComponent} componentProps={somePropsObject}>
    ...
</Module>
```

Above, the keys in `somePropsObject` will be used as props for `SomeComponent`.

### `Props.modifierGlue`

> [This value can be changed globally](https://github.com/One-Nexus/Lucid/wiki#set-via-windowsynergy-object-1)

```jsx
<Module name='foo' modifierGlue='--' bar>My Module</Module>
```

###### Output

```html
<div class="foo--bar">My Module</div>
```

### `Props.componentGlue`

> This must be set on `<Module>` and not `<Component>`

> [This value can be changed globally](https://github.com/One-Nexus/Lucid/wiki#set-via-windowsynergy-object-1)

```jsx
<Module name='foo' componentGlue='__'>
    <Component name='bar'>My Component</Component>
</Module>
```

###### Output

```html
<div class="foo">
    <div class="foo__bar">My Component</div>
</div>
```

### `Props.multipleClasses`

> This must be set on `<Module>` and not `<Component>`

> [This value can be changed globally](https://github.com/One-Nexus/Lucid/wiki/Working-With-BEM#set-via-windowsynergy-object)

```jsx
<Module name='foo' fizz buzz multipleClasses={true}>
    My Module
</Module>
```

###### Output

```html
<div class="foo foo-fizz foo-buzz">
    My Module
</div>
```

### `Props.config`

> For more information, see the [Configuration](#configuration) section

#### `Props.config.name`

> Overwrite the value of `props.name` when rendering the module (this allows the name used to reference the Module internally to be different from the name used when rendering the Module to the DOM)

###### Example

```jsx
<Module name='foo' config={{ name: 'namespaced-foo' }}>My Module</Module>
```

###### Output

```html
<div class="namespaced-foo">My Module</div>
```

### `Props.init`

> A function that will be called when the component renders, where the first and only parameter will be the HTML element of the rendered component

```js
init(node)
```

> [See an example](https://github.com/One-Nexus/Lucid/wiki/Interactions#import-existing-init-function)

> [You can also call `init` functions on modules dynamically](#dynamic-init-method)

### `Props.styleParser`

This property is used to pass a function which would be used to style the component, based off the values passed from the [`styles` prop](#propsstyles), and gets invoked like so:

```jsx
styleParser(node, ...props.styles)
```

...allowing your `styleParser` function to contain any number of parameters as long as the first parameter expects the HTML element of the rendered component.

> [`Polymorph`](https://github.com/One-Nexus/Polymorph) was built to be used as a `styleParser` function to be used with Lucid

Instead of having to pass this prop every time, you can assign your `styleParser` function to `window.Synergy.styleParser` where it will automatically be picked up by the `<Module>` component.

#### Dynamic `styleParser` Parameters

Rather than passing the parameters for the `styleParser` function via [`Props.styles`](#propsstyles), Lucid can fetch values from the `Window` object and pass them in a pre-defined manner (to correspond with [Polymorph](https://github.com/One-Nexus/Polymorph)'s signature). If `Props.styles` is not set, the `styleParser` function will be executed like so:

```js
styleParser(node, window[MODULE_NAME].layout, config, ui);
```

* `config` will be the [module's configuration](#configuration)
* `ui` will be the result of either `Props.ui` or `window.ui`

...`window[MODULE_NAME].layout` will be manually set by you prior to invoking the module - see the [`styles` parameter of the `Polymorph()`](https://github.com/One-Nexus/Polymorph/wiki/Polymorph()) function for more information

### `Props.styles`

> An array of values to be passed as parameters for the [`styleParser` function](#styleparser)

### `Props.ui`

The only current usage this property has is to pass data to `styleParser` function calls as the fourth parameter. See the [`Props.styleParser`](#propsstyleparser) section for more information.

## Configuration

Each Synergy module can have its own configuration that can be utilised in various ways. Configuration can be retrieved from the Window object automatically and/or passed via the [config property](#propsconfig). If both are found, they will be merged (with `Props.config` taking precedence).

* Config is attached to the rendered DOM node
* Config is passed to [`styleParser`](#propsstyleparser) function as the third parameter

###### Example

```jsx
// Some default pre-existing config attached to `Window`
// - `foo` must match whatever value you pass to `Props.name` on `<Module>`
window.foo.config = {
    fizz: 'buzz',
    someData: [1, 6, 35, 9]
}

// some custom config
const config = {
    fizz: 'bang',
    someData: window.foo.config.someData.concat([11]),
    someMethod: () => { ... }
}
```

```jsx
// As the `name` value is `foo`, it will fetch data from `window.foo.config`
<Module name='foo' config={config} id='myModule'>My Module</Module>
```

After rendering the module on the page you can now do:

```js
var element = document.getElementById('myModule');

element.config.fizz; // returns 'bang'
element.config.someData; // returns [1, 6, 35, 9, 11]
element.config.someMethod(); // executes `someMethod()`
```

## More Than One Module

It's possible to render an element as multiple modules by passing additional module names as props, ensuring that the first letter is capitalised.

```jsx
<Module name='blockquote' Alert>...</Module>
```

###### Output

```html
<div class="blockquote alert">...</div>
```

#### Pass Single Modifier

```jsx
<Module name='blockquote' Alert='success'>...</Module>
```

###### Output

```html
<div class="blockquote alert-success">...</div>
```

#### Pass Multiple Modifiers

```jsx
<Module name='blockquote' Alert={['box', 'success']}>...</Module>
```

###### Output

```html
<div class="blockquote alert-box-success">...</div>
```

#### Additional Modules & `styleParser`

> This feature was introduced for the [Synergy framework](https://github.com/One-Nexus/Synergy) but can be utilised independently

If you utilise the [`styleParser`](#propsstyleparser) property, or use [Polymorph](https://github.com/One-Nexus/Polymorph), then when you pass additional modules you will likely also want them to be styled as that module.

Lucid handles this use-case and requires only a bit of setup to work. Here's the relevant code from Lucid to handle this behaviour:

```js
Object.keys(props).forEach(prop => {
    const fistLetter = prop[0];

    if (fistLetter === fistLetter.toUpperCase()) {
        if (window[prop] && window[prop].layout && window[prop].config) {
            node.namespace = node.namespace || window[prop].config.name || prop;

            styleParser(node, window[prop].layout, window[prop].config, ui);
        }
    }
});
```

<sup>Reference: [/lucid/src/utilities/refHandler.js](https://git.io/fh2zP)</sup>

From the above code, it can be identified that the following needs to exist for `styleParser` to work on the additionally applied module:

* Layout object/function for the additionally applied module, which should be attached to `window.MODULE_NAME.layout` (this needs to be done manually)
  - this will be passed as the second parameter to `styleParser`
* Configuration object) for the additionally applied module, which should be attached to `window.MODULE_NAME.config` (this needs to be done manually)
  - this will passed as the third parameter to `styleParser`
* `MODULE_NAME` must have a capitalised first letter

You'll also notice a `ui` reference in the above code; this is passed in `<Module>`'s `constructor` method, and will either be the result returned from [Props.ui](#propsui), `window.ui`, or `undefined` - with the value being passed as the fourth parameter to the `styleParser`.

##### Example

```js
window.ui = {
    colors: {
        primary: 'red',
        secondary: 'blue'
    }
}

window.Alert = {
    layout: {
        display: 'block'
    },
    config: {
        color: 'red'
    }
}
```

```jsx
<Module name='blockquote' Alert>...</Module>
```

Now when the above `<Module>` component is rendered, the [styleParser](#propsstyleparser) function will be executed like so:

```js
// `node` is the rendered DOM element of `<Module>`
styleParser(node, window.Alert.layout, window.Alert.config, window.ui);
```

Naturally without knowing what `styleParser` does there is no result to show here, however for more context you can check out [Polymorph](https://github.com/One-Nexus/Polymorph), which was built as a `styleParser` function for `Lucid`.

For an example of where this feature is used consider looking at the [Synergy framework](https://github.com/One-Nexus/Synergy), which is a toolkit consisting of Lucid, [Polymorph](https://github.com/One-Nexus/Polymorph) and [sQuery](https://github.com/One-Nexus/sQuery).

## Add CSS Class Via Props

It's possible to add CSS classes to an element by passing them as props. In order for the `<Module>` component to know what CSS classes are allowed, you must add them to a global `window.Synergy.CSSClassProps` array:

```js
window.Synergy.CSSClassProps = ['object', 'inline'];
```

Now in your React component you can do:

```jsx
<Module name='accordion' object>...</Module>

<Module name='button' inline>...</Module>
```

###### Output

```html
<div class="accordion object">...</div>

<div class="button inline">...</div>
```

If `window.Synergy.CSSClassProps` wasn't defined (or it didn't contain the relevant values), `object` and `inline` would instead be treated as modifiers, and the output would be:

```html
<div class="accordion-object">...</div>

<div class="button-inline">...</div>
```

## Dynamic `init` Method

You can automatically call an `init` function on the rendered DOM element in the module's [`componentDidMount`](https://reactjs.org/docs/react-component.html#componentdidmount) lifecycle method by attaching the function to the `init` property of your module's global object. This object needs to be created manually:

> This will only take effect if [Props.init](#propsinit) is not defined

```js
window.accordion = {
    init: node => {
        // do something with `node`
        ...
    }
}
```

```jsx
<Module name='accordion'>...</Module>
```

Now whenever a `<Module>` component with a `name` value of `accordion` is mounted, the `window.accordion.init` method will be called upon the rendered DOM element. This is equivalent to passing the same function to the `<Module>`'s `init` prop.