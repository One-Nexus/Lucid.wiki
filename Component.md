> Components are an extension of [Modules](https://github.com/One-Nexus/Lucid/wiki/Module)

A component forms up with other components (typically) to form a [Module](https://github.com/One-Nexus/Lucid/wiki/Module).

* [Props](#props)

## Props

> Please see the [`<Module>` page](https://github.com/One-Nexus/Lucid/wiki/Module) for available inherited props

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
      <td>The name of the component - this is required to map styles from the context</td>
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

> [Learn more about SubComponents](https://github.com/One-Nexus/Lucid/wiki/SubComponent)

```jsx
<Module name='header'>
    <Component name='navigation'>
        <Component subComponent={true} name='item'>Nav Item</Component>
    </Component>
</Module>
```

The above is identical to:

```jsx
<Module name='header'>
    <Component name='navigation'>
        <SubComponent name='item'>Nav Item</SubComponent>
    </Component>
</Module>
```