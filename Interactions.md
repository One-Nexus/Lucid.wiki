* [Overview](#overview)
* [Adding an Interaction](#adding-an-interaction)

## Overview 

An `interaction` is a method that is called when a defined user interaction occurs on a module or component.

Example interactions/methods:

* `toggle`
* `show`
* `hide`
* `open`
* `close`

Typically, an interaction will either add or remove a [`modifier`](#TODO) on the target module/component.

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

## Adding an Interaction

A module `interaction method` can be added in several ways:

* [Import Existing Interaction Method](#import-existing-interaction-method)
* [Import Existing `init`-Style Function](#import-existing-init-style-function)
* [Define New Interaction Method](#define-new-interaction-method)
* [Using ES6 Classes](#using-es6-classes--squery)
* [Using ES6 Classes with Dynamic Methods](#dynamic-methods--configuration)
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

#### Import Existing `init`-Style Function

Traditional JavaScript plugins have you target one or more DOM elements and call an `init` function (or equivalent thereof) upon them to initialise their functionality.

This can be done using Lucid using the [`init` prop](#TODO) of the [`<Module>` higher-order component](Module) (assuming the first parameter of your plugin is the DOM node to provide functionality to):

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

#### Dynamic Methods & Configuration

> This is an experimental feature

```jsx
class Accordion extends Synergize {
    render() {
        // Outputs the result of `window.Synergy.modules.accordion.config`
        console.log(this.config);

        // Outputs the result of `window.Synergy.modules.accordion.methods`
        console.log(this.methods);

        // References a method from `this.methods` e.g: `this.toggle` 
        console.log(this[method]);

        return (
            <Module name={this.config.name} {...this.props}>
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

Accordion.defaultProps = {
    name: 'accordion'
};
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