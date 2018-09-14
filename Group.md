> This is an extension of the [`<Module>`](Module) higher-order component

```jsx
<Group>
    <Module name='button'>Button</Module>
    <Module name='button'>Button</Module>
    <Module name='button'>Button</Module>
</Group>
```

###### Output

> Wraps modules within a `group` module that has a modifier matching the name of the modules contained within the group

```html
<div class="group-button">
    <button class="button">Button</button>
    <button class="button">Button</button>
    <button class="button">Button</button>
</div>
```