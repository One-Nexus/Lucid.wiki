## Props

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
      <td><code>[name]</code></td>
      <td><code>String</code></td>
      <td>The name of the module to be used when rendering to the DOM (if not passed a unique name in the format <code>module-1</code> will be used)</td>
    </tr>
    <tr>
      <td><a href="https://github.com/One-Nexus/Lucid/wiki/Creating-a-Styled-Module#styles-prop"><code>[styles]</code></a></td>
      <td><code>(Object|Function|Array)</code></td>
      <td>Your module's styles</td>
    </tr>
    <tr>
      <td><a href="https://github.com/One-Nexus/Lucid/wiki/Creating-a-Styled-Module#config"><code>[config]</code></a></td>
      <td><code>(Object|Function)</code></td>
      <td>Your module's configuration</td>
    </tr>
    <tr>
      <td><a href="https://github.com/One-Nexus/Lucid/wiki/Creating-a-Styled-Module#themes"><code>[theme]</code></a></td>
      <td><code>(Object|Function)</code></td>
      <td>Your project's/UI's theme</td>
    </tr>
    <tr>
      <td><a href="https://github.com/One-Nexus/Lucid/wiki/Creating-a-Styled-Module#changing-rendered-html-tag"><code>[tag='div']</code></a></td>
      <td><code>(String|<a href="https://reactjs.org/docs/glossary.html#elements">React&nbsp;Element</a>)</code></td>
      <td>HTML tag or React Component to use when rendering the module</td>
    </tr>
    <tr>
      <td><a href="https://github.com/One-Nexus/Lucid/wiki/Creating-a-Styled-Module#supplying-own-react-component"><code>[component]</code></a></td>
      <td><code>(<a href="https://reactjs.org/docs/glossary.html#elements">React&nbsp;Element</a>|Array)</code></td>
      <td>You can supply a React component to render instead a div/HTML tag</td>
    </tr>
    <tr>
      <td><code>[id]</code></td>
      <td><code>String</code></td>
      <td>Standard <code>id</code> HTML attribute (<a href="https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/id">learn more</a>)</td>
    </tr>
    <tr>
      <td><code>[className]</code></td>
      <td><code>String</code></td>
      <td>CSS classes to add to the rendered component</td>
    </tr>
    <tr>
      <td><code>[href]</code></td>
      <td><code>String</code></td>
      <td>Standard <code>href</code> attribute for <a href="https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a">anchor tags</a> - adding this prop will automatically set <code>tag</code> to <code>a</code></td>
    </tr>
    <tr>
      <td><code>[data-attribute]</code></td>
      <td><code>String</code></td>
      <td>Any <a href="https://developer.mozilla.org/en-US/docs/Learn/HTML/Howto/Use_data_attributes">data-attribute</a></td>
    </tr>
    <tr>
      <td><code>[on{Event}]</code></td>
      <td><code>Function</code></td>
      <td>Any valid <a href="https://developer.mozilla.org/en-US/docs/Web/API/GlobalEventHandlers">GlobalEventHandler</a> (you must use camelCase <a href="https://reactjs.org/docs/handling-events.html">to be compatible with React</a>)</td>
    </tr>
    <tr>
      <td><code>[attributes]</code></td>
      <td><code>Object</code></td>
      <td>If you need to send any other attributes to the rendered DOM node, you can pass them here</td>
    </tr>
    <tr>
      <td><code>[generateClasses=true]</code></td>
      <td><code>Boolean</code></td>
      <td>If you wish for Lucid to not output any CSS class names to the DOM, enable this option (<a href="#global-props">can be set globally</a>)</td>
    </tr>
    <tr>
      <td><code>[singleClass=false]</code></td>
      <td><code>Boolean</code></td>
      <td>If you wish for Lucid to generate separate classes for each <a href="https://github.com/One-Nexus/Lucid/wiki/Creating-a-Styled-Module#modifiers">modifier</a>, enable this option (<a href="#global-props">can be set globally</a>)</td>
    </tr>
    <tr>
      <td><code>[componentGlue='__']</code></td>
      <td><code>String</code></td>
      <td>The glue to connect component names to other components/the parent module in the generated CSS class names (<a href="#global-props">can be set globally</a>)</td>
    </tr>
    <tr>
      <td><code>[modifierGlue='--']</code></td>
      <td><code>String</code></td>
      <td>The glue to connect <a href="https://github.com/One-Nexus/Lucid/wiki/Creating-a-Styled-Module#modifiers">modifiers</a> to modules/components in the generated CSS class names (<a href="#global-props">can be set globally</a>)</td>
    </tr>
  </tbody>
</table>

### Global Props

Certain props can be set globally (as specified in the above table) - this is so you can avoid having to pass the same props to every `<Module>` instance, where you need to change Lucid's default behaviour. To pass a prop globally, you can create a [theme](https://github.com/One-Nexus/Lucid/wiki/Creating-a-Styled-Module#themes), and pass the values to your theme, instead of as props to `<Module>`.

###### Example

```js
const theme = {
  singleClass: true,
  componentGlue: '_',
  modifierGlue: '-',
  ...
}
```

> [Learn how to pass your theme to modules](https://github.com/One-Nexus/Lucid/wiki/Creating-a-Styled-Module#passing-themes)