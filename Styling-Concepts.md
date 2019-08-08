* [Overview](#overview)
* [Passing Styles](#passing-styles)
* [Pass Styles to Reference DOM Node](#pass-styles-to-reference-dom-node)
* [State](#state)
* [Context](#context)
* [Previous Value](#previous-value)
* [Pseudo States/Elements](#pseudo-stateselements)
* [Media Queries](#media-queries)
* [Other Cool Stuff](#other-cool-stuff)

## Overview

The styles prop of [`<Module>`](https://github.com/One-Nexus/Lucid/wiki/Module) is what accepts the styles object/function. 

###### Styles as an Object

If you don't need to apply styles to any elements based off the parent's state/props or context, your styles can exist as an object:

```js
const styles = {
  ...
}
```

###### Styles as a Function

If you need to apply styles to any element based off the parent's state/props or context, your styles should exist as a function that returns an object:

```js
const styles = ({ context, state }) => ({
  ...
});
```

###### Styles as a Function (Complete)

```js
const styles = ({ context, state, theme, config, element }) => ({
  ...
});
```

## Passing Styles

Styles can either be in snake-case or camelCase:

```js
const styles = {
  fontSize: '14px',
  'padding-bottom': '1em',
  ...
}
```

### Passing Styles To Child Components

As all components should have a `name` prop, you can map styles to components using the value of the `name` prop as a key. As with the main `styles` object/function, styles for components can also exist as either an object or a function, depending on whether or not you need supply styles based off any state/props or context.

```jsx
const styles = {
  myComponent: {
    ...
  },

  anotherComponent: ({ state }) => ({
    color: state.active ? 'red' : 'blue',
    ...
  })
}
```

#### Nesting/Cascading Component Styles

Whilst when using Lucid it's recommend to use [`context`](#context) to determine parent context, you can also nest component styles within parent components to simulate *cascading* (similar to how context is determined in CSS).  

In the following example, the styles for `anotherComponent` will only be applied when the component is a child of `myComponent`:

```jsx
const styles = {
  anotherComponent: {
    color: 'red'
  },

  myComponent: {
    anotherComponent: {
      color: 'blue'
    })
  }
}

const MyModule = (props) => (
  <Module styles={syles}>
    <Component name='myComponent'>
      <Component name='anotherComponent'>I'm blue</Component>
    </Component>

    <Component name='anotherComponent'>I'm Red</Component>
  </Module>
);
```

The same outcome could also be achieved without cascading using `context` (recommended):

```js
const styles = {
  anotherComponent: ({ context }) => ({
    color: context.myComponent ? 'blue' : 'red'
  })
}
```

...or:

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

You can also pass functions instead of objects as normal:

```jsx
const styles = {
  anotherComponent: {
    color: 'red'
  },

  myComponent: ({ state }) => ({
    ...(state.active && {
      anotherComponent: {
        color: 'blue'
      })
    })
  })
}
```

The same outcome could also be achieved without cascading using `context` (recommended):

```js
const styles = {
  anotherComponent: ({ context }) => ({
    color: context.myComponent && context.myComponent.active ? 'blue' : 'red'
  })
}
```

...or:

```js
const styles = {
  anotherComponent: ({ context }) => ({
    color: 'red',

    ...(context.myComponent && {
      ...(context.myComponent.active && {
        color: 'blue'
      })
    })
  })
}
```

##### In-Depth Example

###### HTML

Consider some simple HTML showing elements with stateful classes (`active` and `highlight`):

```html
<div class="myModule">
  <div class="myComponent active">
    <div class="content highlight">Some content</div>
  </div>
</div>
```

###### CSS

You could apply some styles using plain CSS, such as:

> This wouldn't be considered 'good' CSS, it's just to demonstrate basic principles

```css
.myModule .content {
  color: grey;
}

.myModule .myComponent.active .content.highlight {
  color: blue;
}
```

###### Sass

... or by using Sass + nesting:

> ...again, this level of nesting isn't good, but just to demonstrate...

```scss
.myModule {
  .content {
    color: grey;
  }

  .myComponent {
    &.active {
      .content {
        &.highlight {
          color: blue;
          font-weight: bold;
        }
      }
    }
  }
}
```

###### ES6 + Lucid (using context - recommended)

The above outcome can be simulated using Lucid and [`context`](#context):

```jsx
const styles = {
  content: ({ context, state }) => ({
    color: 'grey',

    ...(state.highlight && context.myComponent && context.myComponent.active && {
      color: 'red',
      fontWeight: 'bold'
    })
  })
}

const MyModule = () => (
  <Module styles={styles}>
    <Component name='myComponent' active>
      <Component name='content' highlight>Some content</Component>
    </Component>
  </Module>
);
```

###### ES6 + Lucid (using nesting)

```jsx
const styles = {
  content: {
    color: 'grey'
  },

  myComponent: ({ state }) => ({
    ...(state.active && {
      content: ({ state }) => ({
        ...(state.highlight && {
          color: 'red',
          fontWeight: 'bold'
        })
      })
    })
  })
}
```

### Simulating Sass Ampersand Parent-Selector Referencing

In Sass, you can [reference parent selectors using the ampersand character](http://thesassway.com/intermediate/referencing-parent-selectors-using-ampersand). Using ES6's object spread syntax, you can simulate this use-case:

##### Sass

```scss
.wrapperElement {
  font-size: 14px;
  padding-bottom: 1em;

  .someClass & {
    font-size: 18px;
    color: red;
  }
}
```

##### ES6 JavaScipt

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
  
  ...(state.active && {
    backgroundColor: 'red',
    color: 'white'
  }),

  ...(state.isHovered && {
    backgroundColor: 'green',
    color: 'white'
  })
})
```

### Pass Array of Styles

You can pass an array of styles, nested infinitely, which will be executed in order of sequence.

```js
const styles = [
  {...}, 
  ({ state}) => ({...}), 
  [...]
];
```

This is useful for retreiving [cosmetic stylistic properties](https://github.com/One-Nexus/Lucid/wiki/Creating-a-Styled-Module#retreiving-cosmetic-styles-from-config) from things like [`config`](https://github.com/One-Nexus/Lucid/wiki/Creating-a-Styled-Module#config) and [`state`](#state):

```js
const styles = ({ config, state }) => [{
  // some styles
}, config, state];
```

### Passing Styles To Sub-Components

> [Please see the SubComponent page](https://github.com/One-Nexus/Lucid/wiki/SubComponent)

## Pass Styles to Reference DOM Node

It's possible to pass styles to a reference DOM node. This is generally not recommended, but can be useful in some situations. To do this, choose a key name and assign an array, where the first value is a function that returns the DOM node, and the second value is a styles object:

```js
const styles = ({ element }) => ({
  parentNode: [() => element.parentNode, {
    marginBottom: '10px'
  }],
  body: [() => document.body, {
    overflow: 'hidden'
  }]
})
```

## State

The `state` parameter is used to provide both the `state` and `props` of the desired component. To access a component's state, you should pass the state as a prop to the component.

```jsx
const styles = {
  myComponent: ({ state }) => ({
    ...(state.active && {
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
      <Component name='myComponent' active={isActive} foo={props.alpha}>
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

```js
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

### Sass Equivalent

This concept is very similar to using the ampersand (&) in Sass, the difference is that instead of the state coming from class names, it comes from actual React `state`:

```scss
.myModule {
  &.alpha {
    // ...some styles
  }

  .myComponent {
    &.active {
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
  <div class="myComponent active foo">
    ...
  </div>
</div>
```

### Using Keyword

You can avoid using functions to access state by using keywords in your styles object. The above initial example can be re-written as:

> Prepend the state's/prop's name with `is-`

```js
const styles = {
  myComponent: {
    'is-active': {
      // ...some styles
    },
    'is-foo': {
      // ...some styles
    }
  }
}
```

This is useful for [configuration](https://github.com/One-Nexus/Lucid/wiki/Creating-a-Styled-Module#config), and [using configuration to store cosmetic sylistic properties](https://github.com/One-Nexus/Lucid/wiki/Creating-a-Styled-Module#retreiving-cosmetic-styles-from-config).

#### Accessing Parent's State

You can access the state/prop of the parent element by using `with-` instead of `-is`:

```jsx
const styles = {
  myComponent: {
    'with-foo': {
      // ...some styles
    }
  }
}

const MyModule = (props) => (
  <Module styles={styles} {...props}>
    <Component name='myComponent'>{props.children}</Component>
  </Module>
);
```

```jsx
<MyModule foo />
```

> Learn how to use this concept in conjunction with [context keywords](#using-keyword-1)

## Context

The `context` parameter is used to provide both `state` and `props` from parent components/modules within the module. All parent state and props will be merged into this object at the top level, with the closest parent component taking precedence. You can access state and props of specific parents via `context.NAME`, where `NAME` is the value of the `name` prop of the desired component.

### Accessing Parent Props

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

#### Sass Equivalent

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

### Accessing Parent State

To access a parent's state, you should pass the state as a prop to the component and access it through `context`:

```jsx
const styles = {
  fizz: ({ context }) => ({
    ...(context.active && {
      // ...some styles
    })
  }),

  buzz: ({ context }) => ({
    // ...if you want to be more specific:
    ...(context.myParent.active && {
      // ...some styles
    })
  })
}

const MyModule = (props) => {
  const [isActive, setActive] = useState(false);

  return (
    <Module styles={styles} onClick={() => setActive(!isActive)}>
      <Component name='myParent' active={isActive}>
        <Component name='fizz'>Fizz</Component>
        <Component name='buzz'>Buzz</Component>
      </Component>
    </Module>
  );
}
```

> You can also pass state as props to `<Module>` and access them via `context`

### Accessing Context Object Within a Module's JSX

Rather than passing props down to your module ([prop-drilling](https://kentcdodds.com/blog/prop-drilling)) you can access all information about all parent modules/componets via the `context` object. To access this object within your module's JSX, pass a function as the content when using [`<Module>`](https://github.com/One-Nexus/Lucid/wiki/Module), as seen in the following example: 

###### Sample Context

> Here we will wrap a `<MyModule>` instance with some other elements, utilising state and props

```jsx
import AnotherModule from '../AnotherModule';
import MyModule from '../MyModule';

const MyContainer = (props) => {
  const [isPartyTime, setPartyTime] = useState(false);

  React.useEffect(() => {
    setTimeout(() => setPartyTime(true), 2000);
  });

  return (
    <AnotherModule partyTime={isPartyTime}>
      <MyModule>MyModule</MyModule>
    </AnotherModule>
  );
}
```

###### Module With Render Props

> Now within MyModule we can test for any context without having to manually pass it down [use with caution - in general it is probably best to explicitly pass down what you need]

```jsx
const MyModule = (props) => (
  <Module styles={styles} {...props}>
    {({ context }) => {
      // some logic using `context`...
      console.log(context.MyContainer);
      console.log(context.MyContainer.state.isFirstChild);
      console.log(context.MyContainer.children.length);
      console.log(context.AnotherModule);
      console.log(context.AnotherModule.partyTime);

      return props.children;
    }}
  </Module>
);
```

> Note that using render props with `<Module>` also [exposes the module's `config` object](https://github.com/One-Nexus/Lucid/wiki/Creating-a-Styled-Module#accessing-evaluated-config-within-a-modules-jsx)

### Using Keyword

You can avoid using functions to access context by using keywords in your styles object. The above initial example can be re-written as:

> Prepend the component's name with `with-`

```jsx
const styles = {
  myComponent: {
    color: 'blue',

    'with-someParent': {
      color: 'red',
    }
  }
}

const MyModule = (props) => (
  <Module styles={styles} {...props}>
    <Component name='someParent'>
      <Component name='myComponent'>I will have red text</Component>
    </Component>

    <Component name='myComponent'>I will have blue text</Component>
  </Module>
);
```

This is useful for [configuration](https://github.com/One-Nexus/Lucid/wiki/Creating-a-Styled-Module#config), and [using configuration to store cosmetic sylistic properties](https://github.com/One-Nexus/Lucid/wiki/Creating-a-Styled-Module#retreiving-cosmetic-styles-from-config).

#### Accessing Parent's State

You can access the state/prop of the parent element by [prepending the state's name with `-is`](#using-keyword):

```jsx
const styles = {
  myComponent: {
    'with-someParent': {
      'is-active': {
        // ...some styles
      }
    }
  }
}

const MyModule = (props) => (
  <Module styles={styles} {...props}>
    <Component name='someParent' active={props.active}>
      <Component name='myComponent'>I will have red text</Component>
    </Component>

    <Component name='myComponent'>I will have blue text</Component>
  </Module>
);
```

```jsx
<MyModule active />
```

You can use this concept to an infinite depth, utilising other concepts such as [`hover`](#hover):

> This example is part of a hypothetical accordion that would mask text content until its parent `content` component is hovered (there would be better ways to do this, but its just for demo purposes)

```jsx
const styles = {
  ...,

  text: {
    'with-panel': {
      'is-spoiler': {
        'background': 'grey'
      }
    }

    'with-content': {
      'is-hovered': {
        'with-panel': {
          'is-spoiler': {
            'background': 'initial'
          }
        }
      }
    }
  }
}

const Accordion = ({ panels, toggle, spoiler, ...props }) => (
  <Module styles={styles} {...props}>
    {panels.map(({ title, content }) => {
      const [active, toggle] = useState(false);

      return (
        <Component name='panel' active={active} spoiler={props}>
          <Component name='title' onClick={() => toggle(!active)}>
            {title}
          </Component>
          <Component name='content'>
            <Component name='text'>{content}</Component>
          </Component>
        </Component>
      );
    })}
  </Module>
);
```

```jsx
<MyModule spoiler />
```

## Previous Value

You can access the previous value of a property by passing the value as a function and passing a `prev` parameter:

```js
const styles = {
  display: (prev) => prev === 'none' ? 'block' : 'none'
}
```

## Pseudo States/Elements

Lucid provides several APIs to simulate pseudo states/selectors, all other ones not provided can still be "hacked".

* [Hover](#hover)
* [First/Last Child](#firstlast-child)
* [Before/After](#beforeafter)
* ["Hack" all others](#hack-all-others)

### Hover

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

#### Apply Styles Based on Parent Hover

In the below example we will apply styles to the `target` component when the `wrapper` component is hovered.

```jsx
<Module styles={styles}>
  <Component name='wrapper'>
    <Component name='target'>...</Component>
  </Component>
</Module>
```

##### Using Context (recommended)

```js
const styles = {
  target: ({ context }) => ({
    ...(context.wrapper.isHovered && {
      // some styles
    })
  })
}
```

##### Using Cascading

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

### First/Last Child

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

### Before/After

You can simulate the before/after pseudo elements by passing the `:before` and `:after` keywords. Note that this will create an actual DOM node, unlike the real thing. Before using this feature, consider simply adding a new compoent to your module.

> Note that you do __not__ need to pass a `content` property for this to work, unlike the real thing

```js
const styles = {
  ':after': {
    // ... some styles
  },

  targetComponent: ({ state }) => ({
    ':before': {
      // ... some styles
    }
  })
}
```

The `:before` and `:after` elements can be styled based off [`state`](#state) and [`context`](#context) like regular [Modules](https://github.com/One-Nexus/Lucid/wiki/Module)/[Components](https://github.com/One-Nexus/Lucid/wiki/Module):

```js
const styles = {
  targetComponent: ({ state }) => ({
    ...,
  
    ':before': ({ state, context }) => ({
      // ... some styles
    })
  })
}
```

#### Passing [React Element](https://reactjs.org/docs/rendering-elements.html)

```js
import Button from '../components/button';

const styles = {
  ':before': {
    content: <Button>Some Button</Button>,
    // ... some styles
  },
  
  targetComponent: ({ state }) => ({
    ':after': {
      content: <h3>Some Heading</h3>,
      // ... some styles
    },
    // ... some styles
  })
}
```

#### Nesting

Whilst it's not recommended to do this, you can nest `:before`/`:after` elements within other `:before`/`:after` elements:

```js
const styles = {
  targetComponent: ({ state }) => ({
    ...,
  
    ':before': {
      // ... some styles

      ':after': {
        // ... some styles
      }
    }
  })
}
```

This isn't so much a 'feature' of Lucid per se, but more of a side-effect of how it's built.

### "Hack" all Others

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

This allows you to essentially determine any CSS pseudo state.

## Media Queries

Using ES6’s object spread syntax combined with the [matchMedia web API](https://developer.mozilla.org/en-US/docs/Web/API/Window/matchMedia), you can easily simulate media queries with just plain JavaScript:

```js
const styles = {
  display: 'flex',

  ...(window.matchMedia('(max-width: 960px').matches && {
    display: 'block'
  })
}
```

Combined with Lucid’s API you could make this much nicer by creating a utility function, and use it like so:

```js
const styles = ({ theme }) => ({
  display: 'flex',
  
  // You would need to define `theme.media()`
  ...(theme.media('medium') && {
    display: 'block'
  })
});
```

## Other Cool Stuff

Being able to access the underlying DOM node also allows you to do some other cool things as well, such as applying styles based on form input validation:

```js
const styles = {
  input: ({ element }) => ({
    color: someValidator(element) ? 'green' : 'red'
  })
}
```

You can also improve an element's accessibility by adding/removing aria-attributes:

```js
const styles = {
  input: ({ element }) => {
    element.setAttribute('aria-invalid', !someValidator(element));

    return {
      color: someValidator(element) ? 'green' : 'red'
    }
  }
}
```

> These things are very much a case of just because you *can*, doesn't mean you *should* - ensure you are confident you know what you're doing before considering something like the above