
> This is an extension of the [`<Module>`](Module) higher-order component

```jsx
<Wrapper>
    <Module name='header'>...</Module>
</Wrapper>
```

###### Output

> Wraps modules within a `wrapper` module that has a modifier matching the name of the modules contained within the group

```html
<div class="wrapper-header">
    <header class="header">...</header>
</div>
```