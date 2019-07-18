* [Overview](#overview)
* [Changing Rendered HTML Tag](#changing-rendered-html-tag)
* [Supplying Own React Component](#supplying-own-react-component)
* [DOM-Affecting Props](#dom-affecting-props)
* [Styles Prop](#styles-prop)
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

## Styles Prop

* [Overview](#overview-1)
* [Passing Styles](#passing-styles)
* [Passing Styles to Components](#passing-styles-to-components)
* [Pass Styles to Reference DOM Node](#pass-styles-to-reference-dom-node)
* [State](#state)
* [Context](#context)
* [Previous Value](#previous-value)
* [Pseudo States/Elements](#pseudo-stateselements)
* [Other Cool Stuff](#other-cool-stuff)

### Overview

The styles prop of `<Module>` is what accepts the styles object/function. 

###### Styles as an Object

If you don't need to apply styles to any element based off the parent's state/props or context, your styles can exist as an object.

```js
const styles = {
  ...
}
```

###### Styles as a Function

If you need to apply styles to any element based off the parent's state/props or context, your styles should exist as a function ethat returns an object.

```js
const styles = ({ context, state }) => ({
  ...
});
```

### Passing Styles

Styles can either be in snake-case or camelCase:


```js
const styles = {
  fontSize: '14px',
  'padding-bottom': '1em',
  ...
}
```

#### Simulated Cascading

Using ES6's object spread syntax, you can simulate cascading like so:

```js
const styles = {
  fontSize: '14px',
  'padding-bottom': '1em',
  
  ...(someCondition && {
    fontSize: '18px',
    color: 'red'
  })
}
```

This allows you to group multiple styles together based off some condition, that would typically come from state/props or context:

```js
const styles = ({ state }) => ({
  backgroundColor: 'transparent',
  color: '#424242',
  
  ...(state.isActive && {
    backgroundColor: 'red',
    color: 'white'
  }),

  ...(state.isHovered && {
    backgroundColor: 'green',
    color: 'white'
  })
})
```

#### Pass Array of Styles

You can pass an array of styles, nested infinitely, which will be executed in order of sequence.

```js
const styles = [
  {...}, 
  ({ state}) => ({...}), 
  [...]
];
```

This is useful for retreiving [cosmetic stylistic properties](#retreiving-cosmetic-styles-from-config) from things like [`config`](#config) and [`state`](#state):

```js
const styles = ({ config, state }) => [{
  // some styles
}, config, state];
```

### Passing Styles To Components

As all components should have a `name` prop, you can map styles to components using the value of the `name` prop as a key. As with main `styles` object/function, styles for components can also exist as either an object or a function, depending on whether or not you need supply styles based off any state/props or context.

```jsx
const styles = {
  myComponent: {
    // ..some styles
  },

  anotherComponent: ({ state }) => ({
    color: state.isActive ? 'red' : 'blue',
    ...
  })
}
```

#### Cascading Styles

Cascading styles with Lucid comes in two flavours; *actual* and *simulated*.

##### Actual Cascading

In the below example, the styles for `anotherComponent` will only be applied when the component is a child of `myComponent`.

```jsx
const styles = {
  anotherComponent: {
      color: 'red'
  },

  myComponent: {
    anotherComponent: {
      color: 'blue'
    })
  },
}

const MyModule = (props) => (
  <Module styles={syles}>
    <Component name='myComponent'>
      <Component name='anotherComponent'>I'm blue</Component>
    </Component>

    <Component name='anotherComponent'>I'm Red</Component>
  </Modle>
);
```

The same outcome could also be achieved without cascading using `context`:

```js
const styles = {
  anotherComponent: ({ context }) => ({
      color: context.myComponent ? 'blue' : 'red'
  })
}
```

##### Simulated Cascading

Using ES6's object spread syntax, you can simulate cascading like so:

```js
const styles = {
  anotherComponent: ({ context }) => ({
      color: 'red',

      ...(context.myComponent && {
        color: 'blue'
      })
  })
}
```

### Pass Styles to Reference DOM Node

It's possible to pass styles to a reference DOM node; this is mostly useful for [simulating certain pseudo selectors](#pseudo-stateselements), amongst other things. To do this, choose a key name and assign an array, where the first value is a function that returns the DOM node, and the second value is a styles object:

```js
const styles = ({ element }) => ({
  parentNode: [() => element.parentNode, {
    color: 'red'
  }],
  body: [() => document.body, {
    overflow: 'hidden'
  }]
})
```

### State

The `state` parameter is used to provide both the `state` and `props` of the desired component. To access a component's state, you should pass the state as a prop to the component.

```jsx
const styles = {
  myComponent: ({ state }) => ({
    ...(state.isActive && {
      // ...some styles
    }),
    ...(state.foo && {
      // ...some styles
    })
  })
}

const MyModule = (props) => {
  const [isActive, setActive] = useState(false);

  return (
    <Module styles={styles} onClick={() => setActive(!isActive)}>
      <Component name='myComponent' isActive={isActive} foo={props.alpha}>
        ...
      </Component>
    </Module>
  );
}
```

```jsx
<MyModule alpha />
```

If your styles object instead exists as a function, you can style the parent `<Module>` based off its own props as well:

```jsx
const styles = ({ state }) => {{
  ...(state.alpha && {
    // ...some styles
  }),

  myComponent: ({ state }) => ({
    ...
  })
}}
```

```jsx
<MyModule alpha />
```

##### Sass Equivalent

This concept is very similar to using the ampersand (&) in Sass, the difference is that instead of the state coming from class names, it comes from actual React `state`:

```scss
.myModule {
  &.alpha {
    // ...some styles
  }

  .myComponent {
    &.isActive {
      // ...some styles
    }
    &.foo {
      // ...some styles
    }
  }
}
```

```html
<div class="myModule alpha">
  <div class="myComponent isActive foo">
    ...
  </div>
</div>
```

### Context

The `context` parameter is used to provide both `state` and `props` from parent components/modules within the module. All parent state and props will be merged into this object at the top level, with the closest parent component taking precedence. You can access state and props of specific parents via `context.NAME`, where `NAME` is the value of the `name` prop of the desired component.

#### Accessing Parent Props

```jsx
const styles = {
  fizz: ({ context }) => ({
    ...(context.foo && {
      // ...some styles
    }),
    ...(context.bar && {
      // ...some styles
    })
  }),

  buzz: ({ context }) => ({
    // ...if you want to be more specific:
    ...(context.myParent.foo && {
      // ...some styles
    }),
    ...(context.myParent.bar && {
      // ...some styles
    })
  })
}

const MyModule = (props) => (
  <Module styles={styles}>
    <Component name='myParent' foo={props.alpha} bar={props.beta}>
      <Component name='fizz'>Fizz</Component>
      <Component name='buzz'>Buzz</Component>
    </Component>
  </Module>
);
```

```jsx
<MyModule alpha beta />
```

> You can also pass props to `<Module>` and access them via `context`

##### Sass Equivalent

This concept is very similar to using the ampersand (&) in Sass, the difference is that instead of the context coming from parent class names, it comes from actual React `context`:

```scss
.fizz {
  .foo & {
    // ...some styles
  }

  .bar & {
    // ...some styles
  }
}
```

```scss
.buzz {
  // ...if you want to be more specific:
  .myParent.foo & {
    // ...some styles
  }

  .myParent.bar & {
    // ...some styles
  }
}
```

```html
<div>
  <div class="myParent foo bar">
    <div class="fizz">Fizz</div>
    <div class="buzz">Buzz</div>
  </div>
</div>
```

#### Accessing Parent State

To access a parent's state, you should pass the state as a prop to the component and access it through `context`:

```jsx
const styles = {
  fizz: ({ context }) => ({
    ...(context.isActive && {
      // ...some styles
    })
  }),

  buzz: ({ context }) => ({
    // ...if you want to be more specific:
    ...(context.myParent.isActive && {
      // ...some styles
    })
  })
}

const MyModule = (props) => {
  const [isActive, setActive] = useState(false);

  return (
    <Module styles={styles} onClick={() => setActive(!isActive)}>
      <Component name='myParent' isActive={isActive}>
        <Component name='fizz'>Fizz</Component>
        <Component name='buzz'>Buzz</Component>
      </Component>
    </Module>
  );
}
```

> You can also pass state as props to `<Module>` and access them via `context`

### Previous Value

You can access the previous value of a property by passing the value as a function and passing a `prev` parameter:

```js
const styles = {
  display: (prev) => prev === 'none' ? 'block' : 'none'
}
```

### Pseudo States/Elements

Lucid provides several APIs to simulate pseudo states/selectors, all other ones not provided can still be "hacked".

* [Hover](#hover)
* [First/Last Child](#firstlast-child)
* [Before/After](#beforeafter)
* ["Hack" all others](#hack-all-others)

#### Hover

Hover styles can be applied using either the `:hover` keyword as a key, or by accessing the `isHovered` property of `state`:

```js
const styles = ({ state }) => ({
  color: state.isHovered ? 'red' : 'blue',

  ...(state.isHovered && {
    // ...some styles
  }),

  myComponent: {
    ':hover': {
      // ...some styles
    }
  }
});
```

##### Apply Styles Based on Parent Hover

In the below example we will apply styles to the `target` component when the `wrapper` component is hovered.

```jsx
<Module styles={styles}>
  <Component name='wrapper'>
    <Component name='target'>...</Component>
  </Component>
</Module>
```

###### Using Context (recommended)

```js
const styles = {
  target: ({ context }) => ({
    ...(context.wrapper.isHovered && {
      // some styles
    })
  })
}
```

###### Using [Simulated Cascading](#simulated-cascading)

```js
const styles = {
  wrapper: ({ state }) => ({
    ...(state.isHovered && {
      target: {
        // some styles
      }
    })
  })
}
```

#### First/Last Child

You can determine if an element is either the first or last child of its parent by accessing the `isFirstChild` and `isLastChild` properties of `state`.

```js
const styles = {
  target: ({ state }) => ({
    ...(state.isFirstChild && {
      // some styles
    }),
    ...(state.isLastChild && {
      // some styles
    })
  })
}
```

The above is syntactic sugar for:

```js
const styles = {
  target: ({ element }) => ({
    ...(element === element.parentNode.firstChild && {
      // some styles
    }),
    ...(element === element.parentNode.lastChild && {
      // some styles
    })
  })
}
```

#### Before/After

You can simulate the before/after pseudo elements by passing the `:before` and `:after` keywords. Note that this will create an actual DOM node, unlike the real thing. Before using this feature, consider simply adding a new compoent to your module.

> Note that you do __not__ need to pass a `content` property for this to work, unlike the real thing

```js
const styles = {
  target: ({ state }) => ({
    ':before': {
      // ... some styles
    },
    ':after': {
      // ... some styles
    },
  })
}
```

#### "Hack" all Others

You can access the underlying DOM node of modules/components which means you can do things like:

```js
const styles = {
  target: ({ element }) => ({
    ...(element.matches(':focus') && {
      // ...some styles
    })
  })
}
```

### Other Cool Stuff

Being able to access the underlying DOM node also allows you to do some other cool things as well, such as applying styles based on form input validation:

```js
const styles = {
  input: ({ element }) => ({
    color: someValidator(element) ? 'green' : 'red'
  })
}
```

You can also make elements accessible by adding aria-attributes:

```js
const styles = {
  input: ({ element }) => {
    element.setAttribute('aria-invalid', someValidator(element) ? 'false' : 'true');

    return {
      color: someValidator(element) ? 'green' : 'red'
    }
  }
}
```

> These things are very much a case of just because you *can*, doesn't mean you *should* - ensure you are confident you know what you're doing before considering somethinglike the above

## Config

Lucid provides an API for easily providing configuration to your module's styles (which is useful if your styles and config exist in separate files):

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

Note that as props can be accessed through `state`, the above is equivalent to:

###### styles.js

```js
export default ({ state }) => ({
  color: state.config.someProperty ? 'red' : 'blue'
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

A theme is JavaScript object that should contain things like:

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