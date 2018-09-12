A component forms up with other components (typically) to form a Module.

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
            <td>The name of the component</td>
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
            <td>on{event}</td>
            <td>Function</td>
            <td>Any valid <a href="https://developer.mozilla.org/en-US/docs/Web/API/GlobalEventHandlers">GlobalEventHandler</a></td>
        </tr>
        <tr>
            <td>{HTML Attribute}</td>
            <td>String</td>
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