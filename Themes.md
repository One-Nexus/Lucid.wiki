A theme is a JavaScript object that should contain things like:

* Reusable colors
* Reusable font-sizes, font-styles etc.
* Style patterns (vertical-rhythm, positioning etc.)
* Stylistic utility functions

### Theme as Object

If you don't need to access the theme's own propeties within the theme, then your theme can exist as a plain object:

```js
const theme = {
  colors {
    primary: 'red',
    secondary: 'blue'
  },
  sizes: {
    small: '9px',
    large: '18px'
  }
}

const styles = ({ state, context, theme }) => ({
  color: theme.colors.primary,
  ...
});
```

### Theme as Function

If you need to access the theme's own properties within the theme, then your theme can exist as a function, taking a `theme` parameter:

```js
const theme = (theme) => ({
  colors {
    primary: 'red',
    secondary: 'blue'
  },
  sizes: {
    small: '9px',
    large: '18px'
  },
  someProperty: () => theme.colors.primary
});

const styles = ({ state, context, theme }) => ({
  color: theme.someProperty,
  ...
});
```

### Passing Themes

There are several ways to utilise themes when using Lucid, depending on your setup and/or preference. You can utiliste all available methods simultaneously and the theme values will be merged together (in the priority of [Mannual](#passing-manually) > [Provider](#using-theme-provider-component) > [Window](#using-window)).

#### Passing Manually

You can pass your theme to the `theme` prop of `<Module>`:

```jsx
import { Module, Component } from '@onenexus/lucid';
import styles from './styles';
import theme from 'path/to/theme';

const MyModule = () => (
  <Module styles={styles} theme={theme}>
    ...
  </Module>
);

export default MyModule;
```

#### Using Theme Provider Component

You can wrap your modules within a `<Provider>` component, passing your theme to the `theme` prop:

```jsx
import { Provider } from '@onenexus/lucid';
import theme from 'path/to/theme';
import MyModule from './modules/MyModule';

const App = () => (
  <Provider theme={theme}>
    <MyModule />
  </Provider>
);
```

#### Using Window

By assigning your theme to `window.theme`, it will be picked up automatically by `<Module>` and `<Component>`:

```jsx
import theme from 'path/to/theme';
import MyModule from './modules/MyModule';

window.theme = theme;

const App = () => (
  <MyModule />
);
```

### Configure Modules Via Theme

If your modules have their own configuration, you can set this at the theme level (any [theme level](#passing-themes)) by passing your configuration under the `modules` key:

> You must pass a `name` prop when using `<Module>` to utilise this feature

```jsx
const theme = (theme) => ({
  colors: {
    primary: 'red',
    secondary: 'blue'
  }
  modules: {
    'my-module': {
      someProp: () => theme.colors.secondary,

      'my-component': {
        fontFamily: 'Comic Sans MS'
      }
    }
  }
});

const config = {
  someProp: 'purple'
}

const styles = ({ config }) => ({
  color: config.someProp // will be 'blue' (theme.colors.secondary)
});

const MyModule = () => (
  <Module name='my-module' styles={styles} config={config} theme={theme}>
    <Component name='my-component'>
      This component will be 'Comic Sans MS'
    </Component>
    ...
  </Module>
);
```

Combined with the [dynamic cosmetic properties](#retreiving-cosmetic-styles-from-config) feature, this allows you to create distinctly different versions of the same module without changing the source code (as used above with the `fontFamily` property).