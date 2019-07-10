## Overview

Lucid works off the idea of your project having a collection of UI modules, which in today's age is pretty much a given anyway. If you're familiar with BEM, you can consider a module a BEM `Block`, but really, a module is any abstract reusable UI component with a specific purpose. Subsequently, modules are composed of child `components` (and sometimes [`sub-components`](#TODO) if required).

A styled module with Lucid is a `<Module>` with a passed `styles` props:

```jsx
<Module styles={...}>
  My Module
</Module>
```

`<Module>` outputs a `div` to the DOM ([you can specify which HTML tag to use](#TODO)), so unlike other solutions that require a dedicated `<Provider>` component, the `provider` of styles here is simultaneously the parent div of your UI module, keeping your JSX cleaner.

Instead of using `<div>`s with `className` props for child elements of your module, you should use `<Component>`s with `name` props. This way, Lucid can apply styles based off internal properties rather than rely on DOM class names (in which case you would need a dedicated CSS naming convention, cluttering up your JSX).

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

This keeps your JSX more semantic from a human perspective (what's more intuitive to the average human: 'div' and 'class', or 'component' and 'name'?). You are stil welcome to use `div`s and any other tags instead of `Component` within your module, you will just not be able to  style them with Lucid.

## Changing Rendered HTML Tag

> A component with no `name` prop will use the value of an existing `tag` prop instead

```jsx
<Module styles={styles} tag='form'>
  <Component tag='fieldset'>
    <Component tag='label'>...</Component>
    <Component tag='input'>...</Component>
  </Component>
  ...
</Module>
```

## Allowed Module/Component Props that Affect the DOM

* Any valid event handler (camel-cased to support React) e.g `onClick`
* Any `data-` attribute
* `className`
* `href`
* `id`

If you need to pass any other attributes to be rendered to the DOM, you should pass them to the `attributes` prop:

```jsx
<Module styles={styles} tag='form' attributes={{ method: 'post'}}>
  ...
</Module>
```

Whilst this isn't the best DX (you'd ideally be able to pass attribute directly), it keeps the bundle size down as it avoids having to keep a list of valid HTML attributes in the source.

## Styles Prop

* [Overview](#TODO)
* [Passing Styles](#TODO)
* [Passing Styles to Components](#TODO)
* [Pass Styles to Reference DOM Node](#TODO)
* [State](#TODO)
* [Context](#TODO)
* [Previous Value](#TODO)
* [Pseudo States/Elements](#TODO)
* [Other Cool Stuff](#TODO)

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

It's possible to pass styles to a reference DOM node; this is mostly useful for simulating certain pseudo selectors, amongst other things. To do this, choose a key name and assign an array, where the first value is a function that returns the DOM node, and the second value is a styles object:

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

* [Hover](#TODO)
* [First/Last Child](#TODO)
* [Next/Previous Sibling](#TODO)
* [Before/After](#TODO)
* ["Hack" all others](#TODO)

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

###### Using Context

```js
const styles = {
  target: ({ context }) => ({
    ...(context.wrapper.isHovered && {
      // some styles
    })
  })
}
```

###### Using Cascading

```js
const styles = {
  wrapper: {
    ':hover': {
      target: {
        // some styles
      }
    }
  }
}
```

###### Using Cascading with State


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

#### Next/Previous Sibling

You can apply styles to either the next or previous sibling element by using the `:nextSibling` and `:prevSibling` keywords:

```js
const styles = {
  target: {
    ':nextSibling': {
      // ... some styles
    },
    ':prevSibling': {
      // ... some styles
    }
  }
}
```

You can also access the elements themselves (the DOM nodes) through `state`, and pass them as [reference elements](#TODO):

```js
const styles = {
  target: ({ state }) => ({
    'nextSibling': [() => state.nextSibling, {
      // ... some styles
    },
    'prevSibling': [() => state.previousSibling, {
      // ... some styles
    }
  })
}
```

#### Before/After

You can simulate the before/after pseudo elements by passing the `:before` and `:after` keywords. Note that this will create an actual DOM node, unlike the real thing. You can nest before/after elements to generate more DOM nodes, but it's not recommended (just add the components to your module).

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

###### Nested

```js
const styles = {
  target: {
    ':before': {
      content: <div>You can pass any valid React element as content</div>,

      ':after': {
        content: 'Or you can just pass a string',
        ...
      }
    },
  }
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