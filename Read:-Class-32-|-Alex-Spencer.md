# Read: Class 32 | Alex Spencer

## Article: Hooks at a Glance

### Material(s): https://reactjs.org/docs/hooks-overview.html

- Bottom line, hooks allow you to use state without needing to use class components. 
- `useState` is a hook! 
- "`useState` returns a pair: the current state value and a function that lets you update it."
- "It’s similar to `this.setState` in a class, except it doesn’t merge the old and new state together."
- "The array destructuring syntax lets us give different names to the state variables we declared by calling useState"
- What are hooks? 
   * Basically, hooks are functions that allow you to 'hook' into a component's state. 
- "Hooks don’t work inside classes — they let you use React without classes."
- Effect Hook: 
   * "The Effect Hook, useEffect, adds the ability to perform side effects from a function component." For example, this is how you do `componentDidMount()` and other component functions. 
- Two Primary Hook Rules: 
   1. "Only call Hooks at the top level. Don’t call Hooks inside loops, conditions, or nested functions."
   2. "Only call Hooks from React function components. Don’t call Hooks from regular JavaScript functions"