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

###### Example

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

### Adding Interactions

> See the [Interactions](Interactions) page to learn how to add interactions

## Installation/Setup

```
npm install lucid --save
```

To use Lucid in your project, simply import/require the relevant higher-order components from 'lucid':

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

> Tip: make `Module` and `Component` globally available so all your React components can easily utilise them

### Setup For Working With BEM

In BEM, what Synergy refers to as a `Module` is known as a `Block`, and what's referred to as a `Component` in Synergy is referred to as an `Element` in BEM, and they both have `modifiers`. Thus, Lucid can be used for projects that use BEM.

```js
// Note that you must know what you are doing here, because `Element` 
// already exists in web APIs, so you probably won't want to overwrite it.
// You can still generate DOM elements with BEM syntax using the standard
// `Module` and `Component` components
import { Module as Block, Component as Element } from 'lucid';

// If window.Synergy doesn't exist this will error, but you
// can just create a new window.Synergy object in this case
window.Synergy.componentGlue = '__';
window.Synergy.modifierGlue  = '--';

const Accordion = ({name = 'accordion', panels, modifiers}) => (
    <Block name={name} modifiers={modifiers}>
        {panels.map(({title, content}, index) => (
            // Whilst we can now use `Element` to be like BEM, this is bad
            // because we have overwritten `Element` keyword
            <Element name="panel" key={index}>
                <Element name="title">{title}</Element>
                <Element name="content">{content}</Element>
            </Element>
        ))}
    </Block>
);
```

###### Sample Output

```html
<div class="accordion--foo--bar">
    <div class="accordion__panel">
        <div class="accordion___title">foo</div>
        <div class="accordion___content">bar</div>
    </div>
    <div class="accordion_panel">
        <div class="accordion__title">fizz</div>
        <div class="accordion__content">buzz</div>
    </div>
</div>
```

## API

* [`<Module>`](Module)
* [`<Component>`](Component)
* [`<Group>`](Group)
* [`<Wrapper>`](Wrapper)
* [`Synergize`](Synergize)