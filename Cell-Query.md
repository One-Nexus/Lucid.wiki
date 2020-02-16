Lucid implements [Cell-Query (CQ)](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/Cell-Query), which is a representation of stylistic decisions in the form of plain keys and values, with relation to [Modules](https://github.com/One-Nexus/Lucid/wiki/Module) and [Components](https://github.com/One-Nexus/Lucid/wiki/Component). This means that Lucid Modules can be styled purely by plain keys and values, as opposed to, say, some styles that use functions and operators, like so:

```js
const styles = {
  myComponent: {
    ...
  },

  anotherComponent: ({ state }) => ({
    color: state.active ? 'red' : 'blue',
    ...
  })
}
```

Using CQ, this could be re-written as JSON:

```json
{
  "myComponent": {
    ...
  },

  "anotherComponent": {
    "color": "blue",

    "is-active": {
      "red"
    }
    ...
  }
}
```

> See the [CQ Expressions section](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/Cell-Query#cq-expressions) for available expressions within the keys

CQ is ideal to store in your [module's configuration](https://github.com/One-Nexus/Lucid/wiki/Config) (which *should* just be plain keys and values), where [Lucid can read the configuration and subsequently apply any CQ as inline styles](https://github.com/One-Nexus/Lucid/wiki/Config#retreiving-cosmetic-styles-from-config).

See CQ in action with more context:

* [Using State](https://github.com/One-Nexus/Lucid/wiki/State#using-cell-query-expressions)
* [Using Context](https://github.com/One-Nexus/Lucid/wiki/Context#using-cell-query-expressions)