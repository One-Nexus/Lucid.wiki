* [Props](#props)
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
            <td><code>String</code></td>
            <td>HTML tag to use when rendering the module</td>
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
            <td><code>[on{event}]</code></td>
            <td><code>Function</code></td>
            <td>Any valid <a href="https://developer.mozilla.org/en-US/docs/Web/API/GlobalEventHandlers">GlobalEventHandler</a> (you must use camelCase <a href="https://reactjs.org/docs/handling-events.html">to be compatible with React</a>)</td>
        </tr>
        <tr>
            <td><code><a href="#styleparser">[styleParser]</a></code></td>
            <td><code>Function</code></td>
            <td>Function to parse and apply styles</td>
        </tr>
        <tr>
            <td><code><a href="#styles">[styles]</a></code></td>
            <td><code>Array</code></td>
            <td>Array of parameters to pass to the function defined by <code>styleParser</code></td>
        </tr>
        <tr>
            <td><code><a href="#init">[init]</a></code></td>
            <td><code>Function</code></td>
            <td>Function to call on rendered HTML element</td>
        </tr>
    </tbody>
</table>

### `styleParser`

This property is used to pass a function which would be used to style the component, based off the values passed from the [`styles` prop](#styles), and gets invoked like so:

```jsx
styleParser(node, ...props.styles)
```

...allowing your `styleParser` function to contain any number of parameters as long as the first parameter expects the HTML element of the rendered component.

> [`Polymorph`](https://github.com/One-Nexus/Polymorph) was built to be used as a `styleParser` function to be used with Lucid

Instead of having to pass this prop every time, you can assign your `styleParser` function to `window.Synergy.styleParser` where it will automatically be picked up by the `<Module>` component.

### `styles`

> An array of values to be passed as parameters for the [`styleParser` function](#styleparser)

### `init`

> A function that will be called when the component renders, where the first and only parameter will be the HTML element of the rendered component

```js
init(node)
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

##### Pass Single Modifier

```jsx
<Module name='blockquote' Alert='success'>...</Module>
```

###### Output

```html
<div class="blockquote alert-success">...</div>
```

##### Pass Multiple Modifiers

```jsx
<Module name='blockquote' Alert={['box', 'success']}>...</Module>
```

###### Output

```html
<div class="blockquote alert-box-success">...</div>
```

## Add CSS Class Via Props

It's possible to add CSS classes to an element by passing them as props. In order for the `<Module>` component to know what CSS classes are allowed, you must add them to a global `window.Synergy.CssClassProps` array:

```js
window.Synergy.CssClassProps = ['object', 'inline'];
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

If `window.Synergy.CssClassProps` wasn't defined (or it didn't contain the relevant values), `object` and `inline` would instead be treated as modifiers, and the output would be:

```html
<div class="accordion-object">...</div>

<div class="button-inline">...</div>
```

## Dynamic `init` Method

> This feature is experimental

You can automatically call an `init` function in the module's [`componentDidMount`](https://reactjs.org/docs/react-component.html#componentdidmount) lifecycle method by attaching the function to the `init` property of the `method` object of your module in a global `window.Synergy.modules` object:

```js
window.Synergy.modules.accordion = {
    methods: {
        init: element => {
            ...
        }
    }
}
```

Now whenever an accordion component is mounted, the above `init` method will be called upon it.