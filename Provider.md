The `Provider` Component is used to pass data to your Modules through [React's Context](https://reactjs.org/docs/context.html). Lucid uses the Provider for [themes](ttps://github.com/One-Nexus/Lucid/wiki/Themes#using-theme-provider-component) and [utils](https://github.com/One-Nexus/Lucid/wiki/Utils).

```jsx
<Provider theme={theme} utils={utils}>
  {children}
</Provider>
```

In your [Module's styles](https://github.com/One-Nexus/Lucid/wiki/Styles):

```js
const styles = ({ theme, utils }) => ({
  ...
});
```

In your [Module's JSX](https://github.com/One-Nexus/Lucid/wiki/Module#render-function):

```jsx
const MyModule = (props) => (
  <Module styles={styles} {...props}>
    {({ theme, utils }) => {
      // some logic using `theme`/'utils'...

      return props.children;
    }}
  </Module>
);
```