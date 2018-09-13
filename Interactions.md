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
* [Define New Interaction Method](#define-new-interaction-method)
* [Using Classes](#using-classes)
* [Using Classes with Dynamic Methods](#dynamic-methods--configuration)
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
    const panel = event.target.parent('panel');

    panel.modifier('active', 'toggle');
};

...
```

#### Using ES6 . Classes

###### Import Existing Interaction Method

```jsx
import { toggle } from 'accordion.js';

class Accordion extends React.Component {
    render() {
        return (
            <Module name='accordion' {...this.props}>
                {this.props.panels.map(({ title, content }, index) => (
                    <Component name='panel' key={index}>
                        <Component name='title' ref={node => toggle(node)}>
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

###### Moving Into The React Component

```jsx
class Accordion extends React.Component {
    toggle(event) {
        ...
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
        // Outputs anything found under `window.Synergy.modules.accordion.config`
        console.log(this.config);

        // Outputs anything found under `window.Synergy.modules.accordion.methods`
        console.log(this.methods);

        // References a method from `this.methods` ex: `this.toggle` 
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

> The below example is just a proof-of-concept showing how to achieve the same functionality as a method by using native React tools, leaving Lucid to only handle the raw rendering the of HTML output.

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