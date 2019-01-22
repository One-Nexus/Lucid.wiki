> This is an extension of the [`<Component>`](Component) higher-order component

SubComponents differ from Components in the way they are rendered. Normally when you nest a component inside another component, it will still be treated as a component of the parent module. If you want the nested component to be treated as a component of the parent component, you should us `<SubComponent>`:

### Regular Component

```jsx
<Module name='header'>
    <Component name='navigation'>
        <Component name='item'>Nav Item</Component>
    </Component>
</Module>
```

###### Output

```html
<header class="header">
    <div class="header_navigation">
        <div class="header_item">Nav Item</div>
    </div>
</header>
```

### SubComponent

```jsx
<Module name='header'>
    <Component name='navigation'>
        <SubComponent name='item'>Nav Item</SubComponent>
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

----

It should be noted that:

```jsx
<Module name='header'>
    <Component name='navigation'>
        <SubComponent name='item'>Nav Item</SubComponent>
    </Component>
</Module>
```

Is equivalent to:

```jsx
<Module name='header'>
    <Component name='navigation'>
        <Component subComponent={true} name='item'>Nav Item</Component>
    </Component>
</Module>
```