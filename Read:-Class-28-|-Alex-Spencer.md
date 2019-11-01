# Read: Class 28 | Alex Spencer

## Article: Understanding React `setState`

### Material(s): https://css-tricks.com/understanding-react-setstate/

- React components have state, or rather, CAN have state. And the UI is changed based on the React state. When state changes, so does the UI. 
- "`setState()` is the only legitimate way to update state after the initial state setup."
- Reconciliation: the process of reconciliation is how React updates the DOM. When setState is triggered, React re-renders the DOM tree. 
- "`Object.assign()` is used to copy data from a source object to a target object. If the data being copied from the source to the target all have same keys, the last object wins.
- Working with setState(), remember these things: 
   * "Update to a component state should be done using `setState()`"
   * "You can pass an object or a function to `setState()`"
   * "Pass a function when you can to update state multiple times"
   * "Do not depend on `this.state` immediately after calling `setState()` and make use of the updater function instead."