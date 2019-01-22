
> This is an extension of the [`<Module>`](Module) higher-order component

The `<Wrapper>` component is used for wrapping a module where you need a relationship between the wrapper and the module.

```jsx
<Wrapper>
    <Module name='header'>...</Module>
</Wrapper>
```

###### Output

> Wraps modules within a `wrapper` module that has a modifier matching the name of the module contained within the group

```html
<div class="wrapper-header">
    <header class="header">...</header>
</div>
```