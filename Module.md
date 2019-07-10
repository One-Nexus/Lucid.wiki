* [Styles Prop](#styles-prop)

## Styles Prop

The `styles` props is where you pass your object/function which contains the styles for your UI module.

###### `styles` as object

```jsx
const styles = {
  ...
}

<Module styles={styles}>
  ...
</Module>
```

###### `styles` as function

```jsx
const styles = ({ context, state, element }) => ({
  ...
});

<Module styles={styles}>
  ...
</Module>
```