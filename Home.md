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

* [`<Module>`](Module)
* [`<Component>`](Component)
* [`<Group>`](Group)
* [`<Wrapper>`](Wrapper)
* [`Synergize`](Synergize)