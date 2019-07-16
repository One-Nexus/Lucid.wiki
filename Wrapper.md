Sometimes, you may find yourself requiring a wrapper (or [a way to group](https://github.com/One-Nexus/Lucid/wiki/Group)) certain modules. Lucid provides a `<Wrapper>` component to be used in such scenarios. Consider a wrapped `<Header>` module:

```jsx
<Wrapper>
  <Header />
</Wrapper>
```

Styles can be provided to the `Wrapper` component from a child module, so long as there is just a single child:

```jsx
const styles = {
  backgroundColor: '#444444',
  color: 'white',
  padding: '10px',

  wrapper: {
    position: 'absolute',
    top: '20px'
  }
}

const Header = (props) => (
  <Module styles={styles}>{props.children}</Module>
);

export default Header;
```

> If you find yourself doing this, consider refactoring your header to include a wrapper component

You can utilise the usual features of Lucid on the Wrapper component:

```jsx
<Wrapper flush>
  <Header />
</Wrapper>
```

```jsx
const styles = {
  backgroundColor: '#444444',
  color: 'white',
  padding: '10px',

  wrapper: ({ state }) => ({
    position: 'absolute',
    top: state.flush ? '0' : '20px'
  })
}

const Header = (props) => (
  <Module styles={styles}>{props.children}</Module>
);

export default Header;
```

...or alternatively:

```jsx
const styles = ({ context }) => ({
  backgroundColor: '#444444',
  color: 'white',
  padding: '10px',

  wrapper: {
    position: 'absolute',
    top: context.wrapper.flush ? '0' : '20px'
  }
});

...
```