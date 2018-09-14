> This is an experimental feature

The `Synergize` class is used for retrieving Window-exposed module methods and configuration.

```jsx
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

Accordion.defaultProps = {
    name: 'accordion'
};

```