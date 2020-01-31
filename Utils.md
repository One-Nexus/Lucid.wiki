Utils are essentially utility functions, and the `utils` object is a way to store them. Lucid provides an implicit way to handle passing/exposing utility functions to your Modules.

Pass using [Provider Component](https://github.com/One-Nexus/Lucid/wiki/Provider):

```jsx
<Provider utils={utils}>
  {children}
</Provider>
```

Accessing from within [Module's styles](https://github.com/One-Nexus/Lucid/wiki/Styles):

```js
const styles = ({ utils }) => ({
  ...
});
```

Accessing from within [Module's JSX](hhttps://github.com/One-Nexus/Lucid/wiki/Module#render-function):

```jsx
const MyModule = (props) => (
  <Module styles={styles} {...props}>
    {({ utils }) => {
      ...

      return props.children;
    }}
  </Module>
);
```