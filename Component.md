A component (in the Synergy context, not to be confused with React components) forms up with other components (typically) to form a Module.

* [Props](#props)
* [Example](#example)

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
            <td>The name of the component</td>
        </tr>
        <tr>
            <td><code>[tag='div']</code></td>
            <td><code>(String|<a href="https://reactjs.org/docs/glossary.html#elements">React&nbsp;Element)</code></td>
            <td>HTML tag or React Component to use when rendering the module</td>
        </tr>
        <tr>
            <td><code>[modifiers]</code></td>
            <td><code>Array</code></td>
            <td>Modifiers to add to the rendered component</td>
        </tr>
        <tr>
            <td><code>[className]</code></td>
            <td><code>String</code></td>
            <td>CSS classes to add to the rendered component</td>
        </tr>
        <tr>
            <td><code>[on{Event}]</code></td>
            <td><code>Function</code></td>
            <td>Any valid <a href="https://developer.mozilla.org/en-US/docs/Web/API/GlobalEventHandlers">GlobalEventHandler</a> (you must use camelCase <a href="https://reactjs.org/docs/handling-events.html">to be compatible with React</a>)</td>
        </tr>
        <tr>
            <td><code>[{HTML&nbsp;Attribute}]</code></td>
            <td><code>String</code></td>
            <td>Any valid HTML attribute</td>
        </tr>
        <tr>
            <td><code><a href="#propsmodule">[module]</code></a></td>
            <td><code>String</code></td>
            <td>The name of the module to use when rendering the component</td>
        </tr>
        <tr>
            <td><code><a href="#propssubcomponent">[subComponent]</code></a></td>
            <td><code>Boolean</code></td>
            <td>Determine whether the rendered element should be treated as a <a href="https://github.com/One-Nexus/Lucid/wiki/SubComponent">SubComponent</a></td>
        </tr>
        <tr>
            <td><code><a href="#propscomponentprops">[componentProps]</a></code></td>
            <td><code>Object</code></td>
            <td>Props to pass to the component that is rendered by <code>&lt;Module></code> (i.e <code>Props.tag</code>)</td>
        </tr>
    </tbody>
</table>

### `Props.module`

If this value is not passed, the module name will be retrieved from the parent `<Module>`'s context (if it exists). This allows you to either overwrite the context's module name, or use the `<Component>` component without a parent `<Module>`.

```jsx
// this won't work as there is no known module name
<Component name='foo'>Foo</Component>
```

```jsx
// this will work as it will retrieve `fizz` from the context
<Module name='fizz'>
    <Component name='foo'>Foo</Component>
</Module>
```

```jsx
// this will also work as we are explicitly passing a `module` value
<Component name='foo' module='fizz'>Foo</Component>
```

### `Props.subComponent`

> [Learn more](https://github.com/One-Nexus/Lucid/wiki/SubComponent)

```jsx
<Module name='header'>
    <Component name='navigation'>
        <Component subComponent={true} name='item'>Nav Item</Component>
    </Component>
</Module>
```

###### Output

```html
<header class="header">
    <div class="header_navigation">
        <div class="header_navigation_item">Nav Item</div>
    </div>
</header>
```

### `Props.componentProps`

For performance reasons, `<Component>` only accepts the Props defined above. If you need to pass additional props to the component rendered by `<Component>` (e.g. if you pass another React component for `Props.tag` and need to pass some props to that component), you can pass them via this property.

```jsx
<Component name='foo' tag={SomeComponent} componentProps={somePropsObject}>
    ...
</Component>
```

Above, the keys in `somePropsObject` will be used as props for `SomeComponent`.

## Example

```jsx
<Module name='accordion'>
    <Component name="panel">
        <Component name="title">foo</Component>
        <Component name="content">bar</Component>
    </Component>
    <Component name="panel">
        <Component name="title">fizz</Component>
        <Component name="content">buzz</Component>
    </Component>
</Module>
```

###### Output

```jsx
<div class="accordion">
    <div class="accordion_panel">
        <div class="accordion_title">foo</div>
        <div class="accordion_content">bar</div>
    </div>
    <div class="accordion_panel">
        <div class="accordion_title">fizz</div>
        <div class="accordion_content">buzz</div>
    </div>
</div>
```