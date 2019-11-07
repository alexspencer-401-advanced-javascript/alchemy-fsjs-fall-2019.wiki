# Read: Class 33 | Alex Spencer

## Article: Building Your Own Hooks

### Material(s): https://reactjs.org/docs/hooks-custom.html

- Prior to hooks, and specifically, custom hooks, sharing logic between components was done with render props and higher order components. 
- "A custom Hook is a JavaScript function whose name starts with ”use” and that may call other Hooks." Example of a non custom hook would be `friendStatus`, and the custom hook would be `useFriendStatus`. 
- Start hooks with 'use'. 
- Two components that use the same hooks do not share state. That is isolated. This is because each call to a hook is an isolated state. 