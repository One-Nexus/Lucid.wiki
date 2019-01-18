> A set of higher-order components for rendering Synergy modules

<img height="66px" src="http://www.onenexus.io/lucid/images/lucid-logo.png" /><br>

* [Overview](#overview)
* [Installation/Setup](#installationsetup)
* [API](#api)

## Overview

* Use for [presentational components](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0)
* Use for rendering [Synergy Modules](#TODO)
* Use for rendering [BEM DOM elements](#TODO)
* Encourages [Functional Components](https://javascriptplayground.com/functional-stateless-components-react/) over Class Components
* Naturally enforces a better architecture

###### Example

```jsx
import React from 'react';
import { Module, Component } from '@onenexus/lucid';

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

###### App Render output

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
npm install --save @onenexus/lucid
```

###### Basic

```js
import { Module, Component } from '@onenexus/lucid';
```

###### Complete

```js
import { 
    Synergize, 
    Module, 
    Group, 
    Wrapper, 
    Component,
    SubComponent
} from '@onenexus/lucid';
```

> Tip: make `Module` and `Component` globally available so all your React components can easily utilise them

### Setup For Working With BEM

> If your project doesn't already use BEM, you don't need to read this section

In BEM, what Synergy refers to as a `Module` is known as a `Block`, and what's referred to as a `Component` in Synergy is referred to as an `Element` in BEM, and they both have `modifiers`. Thus, Lucid can be used for projects that use BEM, and can be used to generate BEM HTML.

#### 1. Generate Separate Class For Each Modifier

When using BEM, it is typical to use separate classes for each modifier:

###### Without Separate Classes

```html
<div class="btn--large--primary">...</div>
```

###### With Separate Classes (Typical BEM)

```html
<div class="btn btn--large btn--primary">...</div>
```

Lucid can be told to generate separate classes to accommodate this typical BEM convention.

###### Manually Set For Each Use

```jsx
<Module separateClasses={true} name='btn' large primary / >
```

###### Set Via `Window.Synergy` Object

By assigning the value `separateClasses` to a global `window.Synergy` object, it will be picked up automatically by Lucid.

> [Learn more](#TODO) about this convention

```js
window.Synergy = Synergy || {};

Synergy.separateClasses = true;
```

#### 2. Update Component/Modifier Glue

In BEM, the glue to chain components (elements in BEM) to modules (blocks in BEM) is `__`, and the glue to chain modifiers to modules/components (blocks/modifiers) is `--`, which differ from the default Synergy glue values. Lucid can be told to render your modules using different glue.

##### Manually Set For Each Use

```jsx
<Module modifierGlue='--' componentGlue='__' name='card' primary>
    <Component name='title' large>Card Title</Component>
</Module>
```

##### Set Via `Window.Synergy` Object

By assigning the values to a global `window.Synergy` object, they will be picked up automatically by Lucid.

> [Learn more](#TODO) about this convention

```js
window.Synergy = Synergy || {};

Object.assign(Synergy, {
    componentGlue: '__'
    modifierGlue: '--'
});
```

#### 3. Update API

> Note that you must know what you are doing here, because `Element` already exists in web APIs, so you probably won't want to overwrite it - consider importing it as something other than `Element`

```js
import { Module as Block, Component as Element } from 'lucid';

const Accordion = ({name = 'accordion', panels, modifiers}) => (
    <Block name={name} modifiers={modifiers}>
        {panels.map(({title, content}, index) => (
            // Whilst we can now use `Element` to be like BEM, this is bad
            // because we have overwritten the `Element` keyword
            <Element name="panel" key={index}>
                <Element name="title">{title}</Element>
                <Element name="content">{content}</Element>
            </Element>
        ))}
    </Block>
);
```

## API

* [`<Module>`](Module)
* [`<Wrapper>`](Wrapper)
* [`<Group>`](Group)
* [`<Component>`](Component)
* [`<SubComponent>`](SubComponent)
* [`Synergize`](Synergize)