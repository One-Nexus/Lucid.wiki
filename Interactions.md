* [Overview](#overview)
* [New Element Prototype Properties/Methods](#new-element-prototype-propertiesmethods)
* [Adding an Interaction](#adding-an-interaction)

## Overview 

An `interaction` is a method that is called when a defined user interaction occurs on a module or component.

Example interactions/methods:

* `toggle`
* `show`
* `hide`
* `open`
* `close`

Typically, an interaction will either add or remove a modifier on the target module/component to toggle a different UI state (open, visible etc...).

###### Basic Example Using a Standard Function

Given the following markup:

```html
<div class="module1">
    <div class="module1_component">Call Method onClick</div>
</div>
```

And the following interaction/method:

```js
function method(event) {
    event.target.classList.add('module1_component-foo');
}
```

Calling the above method `onClick` of `module1_component` would yield the following HTML:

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

> This makes interacting with the elements using [sQuery](https://github.com/One-Nexus/sQuery) and/or [Polymorph](https://github.com/One-Nexus/Polymorph) more user-friendly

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

A module `interaction method` can be added in several ways:

* [Import Existing Interaction Method](#import-existing-interaction-method)
* [Import Existing `init` Function](#import-existing-init-function)
* [Define New Interaction Method](#define-new-interaction-method)
* [Using ES6 Classes](#using-es6-classes--squery)
* [No Method - Using React State & Refs](#using-react-state--refs)

#### Import Existing Interaction Method

```jsx
import { toggle } from './accordion.js';

const Accordion = ({name = 'accordion', panels, modifiers}) => (
    <Module name={name} modifiers={modifiers}>
        {panels.map(({title, content}, index) => (
            <Component name="panel" key={index}>
                <Component name="title" onClick={toggle}>{title}</Component>
                <Component name="content">{content}</Component>
            </Component>
        ))}
    </Module>
);
```

#### Import Existing `init` Function

Traditional JavaScript plugins have you target one or more DOM elements and call an `init` function (or equivalent thereof) upon them to initialise their functionality.

This can be done using Lucid using the [`init` prop](https://github.com/One-Nexus/Lucid/wiki/Module#propsinit) of the [`<Module>` higher-order component](Module) (assuming the first parameter of your plugin is the DOM node to provide functionality to):

```jsx
import accordion from './accordion.js';

const Accordion = ({name = 'accordion', panels, modifiers}) => (
    <Module name={name} modifiers={modifiers} init={accordion}>
        {panels.map(({title, content}, index) => (
            <Component name="panel" key={index}>
                <Component name="title">{title}</Component>
                <Component name="content">{content}</Component>
            </Component>
        ))}
    </Module>
);
```

#### Define New Interaction Method

```jsx
const toggle = event => {
    const panel = event.target.closest('.accordion_panel');

    panel.classList.toggle('accordion_panel-active');
};

const Accordion = ({name = 'accordion', panels, modifiers}) => (
    <Module name={name} modifiers={modifiers}>
        {panels.map(({title, content}, index) => (
            <Component name="panel" key={index}>
                <Component name="title" onClick={toggle}>{title}</Component>
                <Component name="content">{content}</Component>
            </Component>
        ))}
    </Module>
);
```

###### Using sQuery

> [Learn more about sQuery](https://github.com/One-Nexus/sQuery)

```jsx
const toggle = event => {
    event.target.parent('panel').modifier('active', 'toggle');
};

...
```

#### Using ES6 Classes + sQuery

> [Learn more about sQuery](https://github.com/One-Nexus/sQuery)

```jsx
class Accordion extends React.Component {
    toggle(event) {
        event.target.parent('panel').modifier('active', 'toggle');
    }

    render() {
        return (
            <Module name='accordion' {...this.props}>
                {this.props.panels.map(({ title, content }, index) => (
                    <Component name='panel' key={index}>
                        <Component name='title' onClick={this.toggle}>
                            {title}
                        </Component>
                        <Component name='content'>{content}</Component>
                    </Component>
                ))}
            </Module>
        )
    }
}
```

#### Using React State & Refs

> The below example is just a proof-of-concept showing how to achieve the same functionality as a method by using native React tools, leaving Lucid to only handle the raw rendering the of HTML output - this is shown to highlight to superfluousness of using React's state to manage trivial UI interactions. 

```jsx
class Accordion extends React.Component {
    constructor(props) {
        super(props);

        // Setup panels array
        this.panels = [];

        // Set default state
        this.state = { activePanel: null };
    }

    toggle(index) {
        this.setState({ 
            activePanel: (this.panels[index] === this.state.activePanel) ? null : this.panels[index]
        });
    }

    isActive(index) {
        return (this.panels[index] === this.state.activePanel) ? true : false;
    }

    render() {
        return (
            <Module {...this.props}>
                {this.props.panels.map(({ title, content }, index) => (
                    <Component name='panel' 
                        key={index} 
                        ref={ref => this.panels[index] = ref}
                        modifiers={this.isActive(index) ? 'active' : false}
                    >
                        <Component name='title' onClick={this.toggle.bind(this, index)}>
                            {title}
                        </Component>
                        <Component name='content'>{content}</Component>
                    </Component>
                ))}
            </Module>
        )
    }
}

Accordion.defaultProps = {
    name: 'accordion'
};
```