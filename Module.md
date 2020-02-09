## Overview

A Module is a [React Function Component](https://reactjs.org/docs/components-and-props.html#function-and-class-components) that returns a `<Module>` instance.

###### Quick Look

```jsx
import React from 'react';
import { Module } from '@onenexus/lucid';

const Button = (props) => <Module name='button' {...props}>{props.children}</Module>

export default Button;
```

```jsx
import React from 'react';
import { Module } from '@onenexus/lucid';
import { Logo, Navigation } from 'modules';

const Header = (props) => (
  <Module name='header' {...props}>
    <Logo />
    <Navigation />
  </Module>
);

export default Header;
```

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
      <td>The name of the Module to be used when rendering to the DOM (if not passed a unique name in the format <code>module-1</code> will be used)</td>
    </tr>
    <tr>
      <td><a href="https://github.com/One-Nexus/Lucid/wiki/Styles"><code>[styles]</code></a></td>
      <td><code>(Object|Function|Array)</code></td>
      <td>Your Module's styles</td>
    </tr>
    <tr>
      <td><a href="https://github.com/One-Nexus/Lucid/wiki/Config"><code>[config]</code></a></td>
      <td><code>(Object|Function)</code></td>
      <td>Your Module's configuration</td>
    </tr>
    <tr>
      <td><a href="https://github.com/One-Nexus/Lucid/wiki/Themes"><code>[theme]</code></a></td>
      <td><code>(Object|Function)</code></td>
      <td>Your project's/UI's theme</td>
    </tr>
    <tr>
      <td><a href="#using-content-prop"><code>[content]</code></a></td>
      <td><code><a href="https://reactjs.org/docs/glossary.html#elements">React&nbsp;Element</a></code></td>
      <td>The content to render within the Module (instead of passing a child/children elements)</td>
    </tr>
    <tr>
      <td><a href="https://github.com/One-Nexus/Lucid/wiki/DOM-Rendering#changing-rendered-html-tag"><code>[tag='div']</code></a></td>
      <td><code>(String|<a href="https://reactjs.org/docs/glossary.html#elements">React&nbsp;Element</a>)</code></td>
      <td>HTML tag or React Component to use when rendering the Module</td>
    </tr>
    <tr>
      <td><a href="https://github.com/One-Nexus/Lucid/wiki/DOM-Rendering#supplying-own-react-component"><code>[component]</code></a></td>
      <td><code><a href="https://reactjs.org/docs/glossary.html#elements">React&nbsp;Element</a></code></td>
      <td>You can supply a React Component to render instead a div/HTML tag</td>
    </tr>
    <tr>
      <td><code>[id]</code></td>
      <td><code>String</code></td>
      <td>Standard <code>id</code> HTML attribute (<a href="https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/id">learn more</a>)</td>
    </tr>
    <tr>
      <td><code>[className]</code></td>
      <td><code>String</code></td>
      <td>CSS classes to add to the rendered Component</td>
    </tr>
    <tr>
      <td><code>[href]</code></td>
      <td><code>String</code></td>
      <td>Standard <code>href</code> attribute for <a href="https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a">anchor tags</a> - adding this prop will automatically set <code>tag</code> to <code>a</code></td>
    </tr>
    <tr>
      <td><code>[data-{attribute}]</code></td>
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
      <td>If you wish for Lucid to not output any CSS class names to the DOM, disable this option (<a href="https://github.com/One-Nexus/Lucid/wiki/DOM-Rendering#generate-css-classes">can be set globally</a>)</td>
    </tr>
    <tr>
      <td><code>[singleClass=false]</code></td>
      <td><code>Boolean</code></td>
      <td>If you wish for Lucid to generate separate classes for each <a href="https://github.com/One-Nexus/Lucid/wiki/DOM-Rendering#modifiers">modifier</a>, enable this option (<a href="https://github.com/One-Nexus/Lucid/wiki/DOM-Rendering#single-class">can be set globally</a>)</td>
    </tr>
    <tr>
      <td><code>[componentGlue='__']</code></td>
      <td><code>String</code></td>
      <td>The glue to connect Component names to other Components/the parent Module in the generated CSS class names (<a href="https://github.com/One-Nexus/Lucid/wiki/DOM-Rendering#customize-naming-convention">can be set globally</a>)</td>
    </tr>
    <tr>
      <td><code>[modifierGlue='--']</code></td>
      <td><code>String</code></td>
      <td>The glue to connect <a href="https://github.com/One-Nexus/Lucid/wiki/DOM-Rendering#modifiers">modifiers</a> to Modules/components in the generated CSS class names (<a href="https://github.com/One-Nexus/Lucid/wiki/DOM-Rendering#customize-naming-convention">can be set globally</a>)</td>
    </tr>
  </tbody>
</table>

### Using `content` Prop

> You can use the `content` prop instead of passing a child/children elements

```jsx
import React from 'react';
import { Module } from '@onenexus/lucid';

const Button = (props) => <Module name='button' content={props.children} {...props} />

export default Button;
```

## Render Function

By supplying a function to render within `<Module>`, you can access the following properties from within your Module's JSX: 

* [Theme](https://github.com/One-Nexus/Lucid/wiki/Themes)
* [Config](https://github.com/One-Nexus/Lucid/wiki/Config)
* [Context](https://github.com/One-Nexus/Lucid/wiki/Context)
* [Utils](https://github.com/One-Nexus/Lucid/wiki/Utils)

```jsx
const MyModule = (props) => (
  <Module styles={styles} {...props}>
    {({ theme, config, context, utils }) => {
      ...

      return props.children;
    }}
  </Module>
);
```