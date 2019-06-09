* [Overview](#overview)
* [New Element Prototype Properties/Methods](#new-element-prototype-propertiesmethods)
* [Adding an Interaction](#adding-an-interaction)

## Overview 

An `interaction` is a function that is called when a defined user interaction occurs on a module or component.

Example interactions/methods:

* `toggle`
* `show`
* `hide`
* `open`
* `close`

Typically, an interaction will either add or remove a [modifier](https://github.com/One-Nexus/Synergy/wiki/Modules,-Components-and-Modifiers#modifiers) on the target module/component to toggle a different UI state (open, visible etc...).

###### Basic Example Using a Standard Function

Given the following HTML:

```html
<div class="module1">
    <div class="module1_component">Call Method onClick</div>
</div>
```

And the following interaction:

```js
function method(event) {
    event.target.classList.add('module1_component-foo');
}
```

Calling the above interaction `onClick` of `module1_component` would yield the following HTML:

```html
<div class="module1">
    <div class="module1_component module1_component-foo">Call Method onClick</div>
</div>
```

###### Using sQuery

> [Learn more about sQuery](https://github.com/One-Nexus/sQuery)

```js
function method(event) {
    event.target.addModifier('foo');
}
```

## New Element Prototype Properties/Methods

When rendering a DOM element with Lucid, it attaches some new properties and methods to the Prototype of the rendered DOM element.

> This makes [interacting with Modules/Components](#adding-an-interaction) more user-friendly

### Properties

* [Element.Prototype.isFirstChild](#isFirstChild)
* [Element.Prototype.isLastChild](#isLastChild)

#### isFirstChild

> Returns whether the element is the first child of its parent

```
@returns Boolean
```

###### Example

```jsx
<Module name='foo' init={init}>
    <Component name='bar' id="first">...</Component>
    <Component name='bar' id="last">...</Component>
</Module>
```

After the components have been mounted you can now do:

```js
console.log(document.getElementById('first').isFirstChild); // returns true
console.log(document.getElementById('last').isFirstChild); // returns false
```

#### isLastChild

> Returns whether the element is the last child of its parent

```
@returns Boolean
```

###### Example

```jsx
<Module name='foo' init={init}>
    <Component name='bar' id="first">...</Component>
    <Component name='bar' id="last">...</Component>
</Module>
```

After the components have been mounted you can now do:

```js
console.log(document.getElementById('first').isLastChild); // returns false
console.log(document.getElementById('last').isLastChild); // returns true
```

### Methods

Check back soon

## Adding an Interaction

An interaction can be handled using native DOM methods, or by using [React Hooks](https://reactjs.org/docs/hooks-intro.html). It's recommended to use React Hooks to follow React's best practices.

#### Using React Hooks

* Requires the [`useState` Hook](https://reactjs.org/docs/hooks-state.html)
* State (`isOpen`) is passed to `open` parameter
    * This parameter acts as a [`modifier`](https://github.com/One-Nexus/Lucid/Adding-Modifiers)
* The `setState` function (`toggle`) is called on the user-driven event (`onClick`), updating the state to the opposite of what it previously was (`!isOpen`), effectivelly "toggling" the accordion panel

```jsx
const Accordion = ({ panels }) => (
  <Module name='accordion' styles={styles}>
    {panels.map(({ heading, content }) => {
      const [isOpen, toggle] = useState(false);

      return (
        <Component name='panel' open={isOpen}>
          <Component name='heading' onClick={() => toggle(!isOpen)}>{heading}</Component>
          <Component name='content'>{content}</Component>
        </Component>
      );
    })}
  </Module>
);
```

#### Native DOM Methods

> This is not recommended because it manipulates the DOM directly; if React ever re-renders your component, its virtual DOM will be out of sync with the real DOM which can manifest in undesired ways

```jsx
const toggle = event => {
    const panel = event.target.closest('.accordion_panel');

    panel.classList.toggle('accordion_panel-open');
};

const Accordion = ({name = 'accordion', panels, modifiers}) => (
    <Module name={name} modifiers={modifiers}>
        {panels.map(({title, content}) => (
            <Component name='panel'>
                <Component name='title' onClick={toggle}>{title}</Component>
                <Component name='content'>{content}</Component>
            </Component>
        ))}
    </Module>
);
```

###### Using sQuery

> [Learn more about sQuery](https://github.com/One-Nexus/sQuery)

```jsx
const toggle = event => {
    event.target.parent('panel').toggleModifier('open');
};

...
```