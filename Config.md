Lucid provides an API for easily providing configuration to your module's styles (which is useful if your styles and config exist in separate files, or if you use [themes](https://github.com/One-Nexus/Lucid/wiki/Themes)):

###### config.js

```js
export default {
  someProperty: true
}
```

###### styles.js

```js
export default ({ config }) => ({
  color: config.someProperty ? 'red' : 'blue'
});
```

###### index.js

```jsx
import styles from './styles.js';
import config from './config.js';

const MyModule = () => (
  <Module styles={styles} config={config}>
    ...
  </Module>
);
```

### Accessing Evaluated Config Within a Module's JSX

When using [`themes`](https://github.com/One-Nexus/Lucid/wiki/Themes), you can provide additional (or custom) configuration to your modules at run-time. Your module's configuration can also exist as a function instead of an object. This means that the final evaluated config for a given module (the config exposed to your styles) is likely to be different from the config reference you import and pass to the `config` prop (but doesn't have to be).

In some cases, you may wish to access your module's final evaluated configuration within the module's JSX in addition to accessing it within the module's styles. This is possible using a [render function](https://github.com/One-Nexus/Lucid/wiki/Module#render-function) when using [`<Module>`](https://github.com/One-Nexus/Lucid/wiki/Module):

###### Normal (No Config Access)

```jsx
const myModule = (props) => (
  <Module styles={styles} config={config} {...props}>
    {myContent}
  </Module>
);
```

###### Render Function (Config Access)

```jsx
const myModule = (props) => (
  <Module styles={styles} config={config} {...props}>
    {({ config }) => {

      // some logic using `config`...

      return myContent;
    }}
  </Module>
);
```

> Note that using a [render function](https://github.com/One-Nexus/Lucid/wiki/Module#render-function) with `<Module>` also exposes the module's  [`context` object](https://github.com/One-Nexus/Lucid/wiki/Context#accessing-context-object-within-a-modules-jsx) and [`theme` object](https://github.com/One-Nexus/Lucid/wiki/Themes#accessing-theme-from-within-jsx)

### Retreiving Cosmetic Styles From Config

As configuration can often map directly to CSS properties (e.g `color`, `fontSize`, `fontFamily` etc...), it's possible for you to pass your module's configuration object (if it has one) to a [styles array](https://github.com/One-Nexus/Lucid/wiki/Styles#pass-array-of-styles):

> [Learn more about this convention](https://levelup.gitconnected.com/css-at-scale-cosmetic-vs-layout-properties-a1c8acc875d7)

```jsx
const config = {
  fontSize: '12px',
  someNoneCSSProp: true,
  color: 'purple',
  myComponent: {
    color: 'green',
    anotherGeneralProp: false
  }
}

const styles = ({ config }) => {
  const layout = {
    // some non-cosmetic style properties
    position: 'relative',

    myComponent: {
      display: 'flex'
    }
  }
  
  // return an array passing the config as one of the values
  return [config, layout];
}

const MyModule = () => (
  <Module styles={styles} config={config}>
    <Component name='myComponent'>
      ...
    </Component>
    <Component name='myComponent'>
      ...
    </Component>
  </Module>
);
```