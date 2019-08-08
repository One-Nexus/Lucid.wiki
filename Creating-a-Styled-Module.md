* [Overview](#overview)
* [Changing Rendered HTML Tag](#changing-rendered-html-tag)
* [Supplying Own React Component](#supplying-own-react-component)
* [DOM-Affecting Props](#dom-affecting-props)
* [Styling Concepts](#styling-concepts)
* [Config](#config)
* [Themes](#themes)

## Overview

Lucid works off the idea of your project having a collection of UI modules, which in today's age isn't a new concept. If you're familiar with BEM, you can consider a module a BEM `Block`, but really, a module is any abstract reusable UI component with a specific purpose. Subsequently, modules are composed of child `components` (and sometimes [`sub-components`](https://github.com/One-Nexus/Lucid/wiki/SubComponent) if required).

A styled module with Lucid is a `<Module>` React component with a passed [`styles` prop](#styles-prop):

```jsx
<Module styles={...}>
  My Module
</Module>
```

[`<Module>`](https://github.com/One-Nexus/Lucid/wiki/Module) outputs a `div` to the DOM ([you can specify which HTML tag to use](#changing-rendered-html-tag)), so unlike other solutions that require a dedicated `<Provider>` component, the `provider` of styles here is simultaneously the parent div of your UI module, keeping your JSX cleaner (as the element would exist anyway).

Instead of using `<div>`s with `className` props for child elements of your module, you should use [`<Component>`s](https://github.com/One-Nexus/Lucid/wiki/Component) with `name` props. This way, Lucid can apply styles based off internal properties rather than relying on DOM class names (in which case you would need a dedicated CSS naming convention, cluttering up your JSX).

```jsx
<Module styles={...}>
  My Module

  <Component name='myComponent'>
    A child component
  </Component>
  <Component name='myComponent'>
    A child component
  </Component>
</Module>
```

...as opposed to something like:

```jsx
<Provider styles={...}>
  <div className='myModule'>
    My Module

    <div className="myModule__myComponent">
      A child component
    </div>
    <div className="myModule__myComponent">
      A child component
    </div>
  </div>
</Provider>
```

This keeps your JSX more semantic from a human perspective (what's more intuitive to the average human: 'div' and 'className', or 'component' and 'name'?). You are still welcome to use `div`s and any other tags instead of `Component` within your module, you will just not be able to style them with Lucid.

### Useful Guides/Articles

* [Beautiful `state` & `context` based styling with React](https://medium.com/@ESR360/beautiful-state-context-based-styling-with-react-css-in-js-781a14cb2f9b)

## Changing Rendered HTML Tag

By default, `<Module>` and `<Component>` will render a `<div>` tag to the DOM. You can specify a different HTML tag to use by passing the tag name to a `tag` prop:

```jsx
<Module styles={styles} tag='section'>
  <Component name='heading' tag='h3'>Heading</Component>
  <Component name='text' tag='p'>Some text</Component>
</Module>
```

A component with no `name` prop will use the value of an existing `tag` prop instead:

```jsx
<Module styles={styles} tag='form'>
  <Component tag='fieldset'>
    <Component tag='label'>...</Component>
    <Component tag='input'>...</Component>
  </Component>
  ...
</Module>
```

This effectively lets you style tags (scoped to the module) the same way you can style components:

```jsx
const styles = {
  fieldset: {
    // ...some styles
  },
  label: {
    // ...some styles
  },
  input: {
    // ...some styles
  },
  p {
    // ...some styles
  }
}
```

> Supplying a `href` prop without a `tag` prop will automatically render an [anchor element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a)

## Supplying Own React Component

You can supply a React component to render instead a div/HTML tag, as long as the component you supply ultimatly renders *something* to the DOM (whatever Component you supply here must have a [`current` property on its `ref`](https://reactjs.org/docs/refs-and-the-dom.html#accessing-refs) that has a DOM node as its value):

```jsx
<Module styles={styles} component={MyReactComponent}>
  ...
</Module>
```

If you need to supply some props to this component, you can pass the value as an array; the first item being your component, and the second item being your props (as an object):


```jsx
<Module styles={styles} component={[MyReactComponent, { myProp: 'myValue' }]}>
  ...
</Module>
```

This is useful for wrapping UI modules you may take from third parties (e.g. [react-table](https://www.npmjs.com/package/react-table)).

## DOM-Affecting Props

In order to keep bundle size down, the Lucid Components accept the following DOM-affecting props:

* Any valid event handler ([camel-cased to support React](https://reactjs.org/docs/handling-events.html)) e.g `onClick`
* Any `data-` attribute
* `className`
* `href`
* `id`

If you need to pass any other props/attributes to be rendered to the DOM, you should pass them to the `attributes` prop:

```jsx
<Module styles={styles} tag='form' attributes={{ method: 'post'}}>
  ...
</Module>
```

Whilst this isn't the best DX (you'd ideally be able to pass attribute directly), it keeps the bundle size down as it avoids having to keep a list of valid HTML attributes in the source.

### Generate CSS Classes

Lucid by default doesn't output any class names to the DOM, but it can be told to do so. By default, when Lucid is told to generate class names it will use the BEM naming convention; the convention used can be loosley configured.

> Pass the `generateClasses` property to your [module's configuration](#config)

```jsx
const config = {
  generateClasses: true,
  ...
}

const MyModule = () => (
  <Module name='my-module' styles={...} config={config}>
    <Component name='my-component'>My Component</Component>
  </Module>
);
```

###### Output

```html
<div class="my-module">
  <div class="my-module__my-component">My Component</div>
</div>
```

#### Modifiers

Props which have a boolean value of `true` will be treated as `modifieirs`.

```jsx
const MyModule = () => (
  <Module name='my-module' styles={...} config={config} alpha>
    <Component name='my-component' fizz buzz>My Component</Component>
  </Module>
);
```

###### Output

```html
<div class="my-module--alpha">
  <div class="my-module__my-component my-module__my-component--fizz my-module__my-component--buzz">
    My Component
  </div>
</div>
```

##### Single Class

Instead of generating separate classes for each modifier, you can instead generate a single class.

> Pass the `singleClass` property to your [module's configuration](#config)

```js
const config = {
  generateClasses: true,
  singleClass: true,
  ...
}

...
```

###### Output

```html
<div class="my-module--alpha">
  <div class="my-module__my-component--fizz--buzz">
    My Component
  </div>
</div>
```

#### Customize Naming Convention

You can customize both the component glue (default: `__`) and modifer glue (default: `--`):

```jsx
const config = {
  generateClasses: true,
  singleClass: true,
  componentGlue: '_',
  modifierGlue: ' '
  ...
}

const MyModule = () => (
  <Module name='my-module' styles={...} config={config} fizz>
    <Component name='my-component' foo bar>My Component</Component>
  </Module>
);
```

###### Output

```html
<div class="my-module fizz">
  <div class="my-module_my-component foo bar">My Component</div>
</div>
```

### Generated Data-Attributes

By default, Lucid will output a `data-module` attribute for `<Modules>`, and a `data-component` attribute for `<Components>`:

```jsx
const MyModule = () => (
  <Module name='my-module'>
    <Component name='my-component'>
      <SubComponent name='my-subComponent'>
        ...
      </SubComponent>
    </Component>
  </Module>
)
```

###### Output

> `<SubComponents>` will output a boolean `data-sub-component` attribute

```html
<div data-module="my-module">
  <div data-component="my-component">
    <div data-component="my-subComponent" data-sub-component>
      ...
    </div>
  </div>
</div>
```

To disable this feature, pass a `disableDataAttributes` property to your [module's configuration](#config):

```js
const config = {
  disableDataAttributes: true,
  ...
}
```

## [Styling Concepts](https://github.com/One-Nexus/Lucid/wiki/Styling-Concepts)

* [Overview](https://github.com/One-Nexus/Lucid/wiki/Styling-Concepts#overview)
* [Passing Styles](https://github.com/One-Nexus/Lucid/wiki/Styling-Concepts#passing-styles)
* [Pass Styles to Reference DOM Node](https://github.com/One-Nexus/Lucid/wiki/Styling-Concepts#pass-styles-to-reference-dom-node)
* [State](https://github.com/One-Nexus/Lucid/wiki/Styling-Concepts#state)
* [Context](https://github.com/One-Nexus/Lucid/wiki/Styling-Concepts#context)
* [Previous Value](https://github.com/One-Nexus/Lucid/wiki/Styling-Concepts#previous-value)
* [Pseudo States/Elements](https://github.com/One-Nexus/Lucid/wiki/Styling-Concepts#pseudo-stateselements)
* [Other Cool Stuff](https://github.com/One-Nexus/Lucid/wiki/Styling-Concepts#other-cool-stuff)

## Config

Lucid provides an API for easily providing configuration to your module's styles (which is useful if your styles and config exist in separate files, or if you use [themes](#themes)):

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

When using [`themes`](#themes), you can provide additional (or custom) configuration to your modules at run-time. Your module's configuration can also exist as a function instead of an object. This means that the final evaluated config for a given module (the config exposed to your styles) is likely to be different from the config reference you import and pass to the `config` prop (but doesn't have to be).

In some cases, you may wish to access your module's configuration within the module's JSX in addition to accessing it within the module's styles. This is possible using render props when using [<Module>](https://github.com/One-Nexus/Lucid/wiki/Module):

###### Normal (No Config Access)

```jsx
const myModule = (props) => (
  <Module styles={styles} config={config} {...props}>
    {myContent}
  </Module>
);
```

###### Render Props (Config Access)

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

> Note that using render props with `<Module>` also [exposes the module's `context` object](#TODO)

### Retreiving Cosmetic Styles From Config

As configuration can often map directly to CSS properties (e.g `color`, `fontSize`, `fontFamily` etc...), it's possible for you to pass your module's configuration object (if it has one) to a [styles array](#pass-array-of-styles):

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

## Themes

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