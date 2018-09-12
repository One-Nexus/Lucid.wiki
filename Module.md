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