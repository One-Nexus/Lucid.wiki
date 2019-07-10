SubComponents differ from Components in the way they are treated. Normally when you nest a component inside another component, it will still be treated as a component of the parent module. If you want the nested component to be treated as a component of the parent component, you should us `<SubComponent>`.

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