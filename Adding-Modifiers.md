Modifiers can be added via an array passed to the [`modifiers` prop](https://github.com/One-Nexus/Lucid/wiki/Module#props), or they can be passed directly as props to the Module/Component (as long as their value is `true`).

```jsx
<Module name='button' modifiers={['large', 'primary']}>Button</Module>
```

...this is equivalent to:

```jsx
<Module name='button' large={true} primary={true}>Button</Module>
```

...which, [in React](https://reactjs.org/docs/jsx-in-depth.html#props-default-to-true), is equivalent to:

```jsx
<Module name='button' large primary>Button</Module>
```

## Incporating Into React Component State

Modifiers can be condiditionally set from some `state` in React. In the below example, the `isDismissed` modifier will be added when the module itself is clicked, by updating the internal React Component state.

```jsx
const MyModule = (props) => {
    const [isDismissed, dismiss] = React.useState(false);

    return (
        <Module name='my-module' isDismissed={isDismissed} onClick={() => dismiss(true)}>
            {props.children}
        </Module>
    );
};
```

...which is shorthand for:

```jsx
const MyModule = (props) => {
    const [isDismissed, dismiss] = React.useState(false);

    return (
        <Module name='my-module' modifiers={[isDismissed ? 'isDismissed' : '']} onClick={() => dismiss(true)}>
            {props.children}
        </Module>
    );
};
```