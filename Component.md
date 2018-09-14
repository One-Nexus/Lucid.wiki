A component (in the Synergy context, not to be confused with React components) forms up with other components (typically) to form a Module.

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
            <td><code>name</code></td>
            <td><code>String</code></td>
            <td>The name of the component</td>
        </tr>
        <tr>
            <td><code>[tag='div']</code></td>
            <td><code>String</code></td>
            <td>HTML tag to use when rendering the component</td>
        </tr>
        <tr>
            <td><code>[modifiers]</code></td>
            <td><code>Array</code></td>
            <td>Modifiers to add to the rendered component</td>
        </tr>
        <tr>
            <td><code>[className]</code></td>
            <td><code>String</code></td>
            <td>CSS classes to add to the rendered component</td>
        </tr>
        <tr>
            <td><code>[on{event}]</code></td>
            <td><code>Function</code></td>
            <td>Any valid <a href="https://developer.mozilla.org/en-US/docs/Web/API/GlobalEventHandlers">GlobalEventHandler</a> (you must use camelCase <a href="https://reactjs.org/docs/handling-events.html">to be compatible with React</a>)</td>
        </tr>
        <tr>
            <td><code>[{HTML&nbsp;Attribute}]</code></td>
            <td><code>String</code></td>
            <td>Any valid HTML attribute</td>
        </tr>
    </tbody>
</table>

###### Example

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

###### Output

```jsx
<div class="accordion">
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