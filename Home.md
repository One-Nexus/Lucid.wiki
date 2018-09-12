> A set of Higher-Order Components for rendering UI elements that follow the Synergy naming convention (including BEM)

<img height="66px" src="http://www.onenexus.io/lucid/images/lucid-logo.png" /><br>

* [Overview](#overview)
* [Installation/Setup](#installationsetup)
* [API](#api)

## Overview

* Use for [presentational components](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0)
* Use for rendering [BEM DOM elements](#TODO)
* Use for rendering [Synergy Modules](#TODO)
* Encourages [Functional Components](https://javascriptplayground.com/functional-stateless-components-react/) over Class Components

###### Example (Synergy naming convention)

```jsx
import React from 'react';
import { Module, Component } from 'lucid';

const Accordion = ({name = 'accordion', panels, modifiers}) => (
    <Module name={name} modifiers={modifiers}>
        {panels.map(({title, content}, index) => (
            <Component name="panel" key={index}>
                <Component name="title">{title}</Component>
                <Component name="content">{content}</Component>
            </Component>
        ))}
    </Module>
);

const App = () => (
    <Accordion modifiers={['foo', 'bar']} panels={[
        {title: 'foo', content: 'bar'},
        {title: 'fizz', content: 'buzz'},
    ]} />, 
);

export default App;
```

###### Render output

```html
<div class="accordion-foo-bar">
    <div class="accordion_panel">
        <div class="accordion_title">foo</div>
        <div class="accordion_content">bar</div>
    </div>
    <div class="accordion_panel">
        <div class="accordion_title">fizz</div>
        <div class="accordion_content">buzz</div>
    </div>
</div>
```

### Create a Synergy Module

With Lucid imported, it's now possible to create a module using the Lucid JSX components:

```jsx
<Module name='accordion'>
    <Component name="panel">
        <Component name="title">foo</Component>
        <Component name="content">bar</Component>
    </Component>
    <Component name="panel">
        <Component name="title">fizz</Component>
        <Component name="content">buzz</Component>
    </Component>
</Module>
```

### Make Reusable and Configurable

> We've also added the ability to pass [`modifiers`](What-Is-a-Modifier)

```jsx
const Accordion = ({name = 'accordion', panels, modifiers}) => (
    <Module name={name} modifiers={modifiers}>
        {panels.map(({title, content}, index) => (
            <Component name="panel" key={index}>
                <Component name="title">{title}</Component>
                <Component name="content">{content}</Component>
            </Component>
        ))}
    </Module>
);
```

###### Usage

```html
<div id="react"></div>
```

```jsx
// Accordion content
const panels = [
    {title: 'foo', content: 'bar'},
    {title: 'fizz', content: 'buzz'},
];

// Render Accordion
ReactDOM.render(<Accordion panels={panels} />, document.getElementById('react'));
```

### Adding Interactions

> Head over to the [Module Interactions](Module-Interactions#adding-an-interaction-react) page to learn how to add interactions

## Installation/Setup

> npm install lucid --save

To use Lucid in your project, simply import/require the relevant parts from 'lucid':

###### Basic

```js
import { Module, Component } from 'lucid';
```

###### Complete

```js
import { 
    Synergize, 
    Module, 
    Component, 
    Group, 
    Wrapper 
} from 'lucid';
```

## API

* [`<Module>`](#module)
* [`<Component>`](#component)
* [`<Group>`](#group)
* [`<Wrapper>`](#wrapper)
* [`Synergize`](#synergize)

### `<Module>`

The `<Module>` component is what ultimately renders the module HTML.

* [Props](#props)
* [More Than One Module](#more-than-one-module)
* [Add CSS Class Via Props](#add-css-class-via-props)
* [Dynamic `init` Method](#dynamic-init-method)

#### Props

<table class="table">
    <thead>
        <tr>
            <th>Prop</th>
            <th>Type</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>name</td>
            <td>String</td>
            <td>The name of the module</td>
        </tr>
        <tr>
            <td>tag</td>
            <td>String</td>
            <td>HTML tag to use when rendering the module</td>
        </tr>
        <tr>
            <td>modifiers</td>
            <td>Array</td>
            <td>Modifiers to add to the rendered module</td>
        </tr>
        <tr>
            <td>className</td>
            <td>String</td>
            <td>CSS classes to add to the rendered module</td>
        </tr>
        <tr>
            <td>before</td>
            <td><a href="https://reactjs.org/docs/glossary.html#elements"><code>React&nbsp;Element</code></td>
            <td>Content to render before the module</td>
        </tr>
        <tr>
            <td>after</td>
            <td><a href="https://reactjs.org/docs/glossary.html#elements"><code>React&nbsp;Element</code></td>
            <td>Content to render after the module</td>
        </tr>
        <tr>
            <td>id</td>
            <td>String</td>
            <td>The <code>id</code> HTML attribute to add to the rendered module</td>
        </tr>
        <tr>
            <td>href</td>
            <td>String</td>
            <td>The <code>href</code> HTML attribute</td>
        </tr>
        <tr>
            <td>data&#8209;{attribute}</td>
            <td>String</td>
            <td>Any data-attribute</td>
        </tr>
        <tr>
            <td>on{event}</td>
            <td>Function</td>
            <td>Any valid <a href="https://developer.mozilla.org/en-US/docs/Web/API/GlobalEventHandlers">GlobalEventHandler</a></td>
        </tr>
    </tbody>
</table>

###### Example

```jsx
<Module name='alert'>Alert</Module>
```

###### Output

```jsx
<div class="alert">Alert</div>
```

#### More Than One Module

It's possible to render an element as multiple modules by passing additional module names as props. In order for the `<Module>` component to know what modules exist, you must add them to a global `window.Synergy.modules` object (this object is also [used elsewhere](#dynamic-init-method)):

```js
window.Synergy.modules = {
    alert: {...}
}
```

Now in your React component you can do:

```jsx
<Module name='blockquote' alert>...</Module>
```

###### Output

```html
<div class="blockquote alert">...</div>
```

##### Pass Single Modifier

```jsx
<Module name='blockquote' alert='success'>...</Module>
```

###### Output

```html
<div class="blockquote alert-success">...</div>
```

##### Pass Multiple Modifiers

```jsx
<Module name='blockquote' alert={['box', 'success']}>...</Module>
```

###### Output

```html
<div class="blockquote alert-box-success">...</div>
```

#### Add CSS Class Via Props

It's possible to add CSS classes to an element by passing them as props. In order for the `<Module>` component to know what CSS classes are allowed, you must add them to a global `window.Synergy.CssClassProps` array:

```js
window.Synergy.CssClassProps = ['object', 'inline'];
```

Now in your React component you can do:

```jsx
<Module name='accordion' object>...</Module>

<Module name='button' inline>...</Module>
```

###### Output

```html
<div class="accordion object">...</div>

<div class="button inline">...</div>
```

#### Dynamic `init` Method

You can automatically call an `init` function in the module's [`componentDidMount`](https://reactjs.org/docs/react-component.html#componentdidmount) lifecycle method by attaching the function to the `init` property of the `method` object of your module in a global `window.Synergy.modules` object:

```js
window.Synergy.modules.accordion = {
    methods: {
        init: element => {
            ...
        }
    }
}
```

Now whenever an accordion component is mounted, the above `init` method will be called upon it.

### `<Component>`

A component forms up with other components (typically) to form a Module.

#### Props

<table class="table">
    <thead>
        <tr>
            <th>Prop</th>
            <th>Type</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>name</td>
            <td>String</td>
            <td>The name of the component</td>
        </tr>
        <tr>
            <td>tag</td>
            <td>String</td>
            <td>HTML tag to use when rendering the module</td>
        </tr>
        <tr>
            <td>modifiers</td>
            <td>Array</td>
            <td>Modifiers to add to the rendered module</td>
        </tr>
        <tr>
            <td>className</td>
            <td>String</td>
            <td>CSS classes to add to the rendered module</td>
        </tr>
        <tr>
            <td>on{event}</td>
            <td>Function</td>
            <td>Any valid <a href="https://developer.mozilla.org/en-US/docs/Web/API/GlobalEventHandlers">GlobalEventHandler</a></td>
        </tr>
        <tr>
            <td>{HTML Attribute}</td>
            <td>String</td>
            <td>Any valid HTML attribute</td>
        </tr>
    </tbody>
</table>

###### Example

```jsx
<Module name='accordion'>
    <Component name="panel">
        <Component name="title">foo</Component>
        <Component name="content">bar</Component>
    </Component>
    <Component name="panel">
        <Component name="title">fizz</Component>
        <Component name="content">buzz</Component>
    </Component>
</Module>
```

###### Output

```jsx
<div class="accordion">
    <div class="accordion_panel">
        <div class="accordion_title">foo</div>
        <div class="accordion_content">bar</div>
    </div>
    <div class="accordion_panel">
        <div class="accordion_title">fizz</div>
        <div class="accordion_content">buzz</div>
    </div>
</div>
```

### `<Group>`

> This is an extension of the `<Component>` component

```jsx
<Group>
    <Module name='button'>Button</Module>
    <Module name='button'>Button</Module>
    <Module name='button'>Button</Module>
</Group>
```

###### Output

> Tip: if the `name` property of a Module is a valid HTML tag, then it will render as that tag

```html
<div class="button_group">
    <button class="button">Button</button>
    <button class="button">Button</button>
    <button class="button">Button</button>
</div>
```

### `<Wrapper>`

> This is an extension of the `<Component>` component

```jsx
<Wrapper>
    <Module name='header'>...</Module>
</Wrapper>
```

###### Output

```html
<div class="header_wrapper">
    <header class="header">...</header>
</div>
```

### `Synergize`

The `Synergize` class is used for retrieving exposed module methods and configuration.

```jsx
Accordion.defaultProps = {
    name: 'accordion'
};

class Accordion extends Synergize {
    constructor(props) {
        super(props);

        // Outputs anything found under `window.Synergy.modules.accordion.config`
        console.log(this.config);

        // Outputs anything found under `window.Synergy.modules.accordion.methods`
        console.log(this.methods);

        // References a method from `this.methods` ex: `this.toggle` 
        console.log(this[method]);
    }

    render() {
        return (
            ...
        )
    }
}
```