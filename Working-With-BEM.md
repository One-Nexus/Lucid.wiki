In BEM, what Synergy refers to as a `Module` is known as a `Block`, and what's referred to as a `Component` in Synergy is referred to as an `Element` in BEM, and they both have `modifiers`. Thus, Lucid can be used for projects that use BEM, and can be used to generate BEM HTML.

## 1. Generate Separate Class For Each Modifier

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

#### Manually Set For Each Use

```jsx
<Module multipleClasses={true} name='btn' large primary>Button</Module>
```

#### Set Via `Window.Synergy` Object

By assigning the value `multipleClasses` to a global `window.Synergy` object, it will be picked up automatically by Lucid.

> [Learn more](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/Synergy-Values#7-synergy-contract) about this convention

```js
window.Synergy = window.Synergy || {};

Synergy.multipleClasses = true;
```

## 2. Update Component/Modifier Glue

In BEM, the glue to chain components (elements in BEM) to modules (blocks in BEM) is `__`, and the glue to chain modifiers to modules/components (blocks/modifiers) is `--`, which differ from the default Synergy glue values. Lucid can be told to render your modules using different glue.

#### Manually Set For Each Use

```jsx
<Module modifierGlue='--' componentGlue='__' name='card' primary>
    <Component name='title' large>Card Title</Component>
</Module>
```

#### Set Via `Window.Synergy` Object

By assigning the values to a global `window.Synergy` object, they will be picked up automatically by Lucid.

> [Learn more](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/Synergy-Values#7-synergy-contract) about this convention

```js
window.Synergy = window.Synergy || {};

Object.assign(Synergy, {
    componentGlue: '__'
    modifierGlue: '--'
});
```

## 3. Update API

> Note that you must know what you are doing here, because `Element` already exists in web APIs

```jsx
import { Module as Block, Component as Element } from 'lucid';

const Accordion = ({ name = 'accordion', panels, modifiers }) => (
    <Block name={name} modifiers={modifiers}>
        {panels.map(({ title, content }, index) => (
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

#### A Better Approach...

Lucid exports a `BEM` object that allows you to safely use an API that resembles BEM.

```jsx
import { BEM } from 'lucid';

const Accordion = ({ name = 'accordion', panels, modifiers }) => (
    <BEM.Block name={name} modifiers={modifiers}>
        {panels.map(({ title, content }, index) => (
            <BEM.Element name="panel" key={index}>
                <BEM.Element name="title">{title}</BEM.Element>
                <BEM.Element name="content">{content}</BEM.Element>
            </BEM.Element>
        ))}
    </BEM.Block>
);
```