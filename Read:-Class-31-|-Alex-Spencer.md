# Read: Class 31 | Alex Spencer

## Article: A Simple React Router v4 Tutorial

### Material(s): https://blog.pshrmn.com/simple-react-router-v4-tutorial/

- React Router is broken into three packages, `react-router`, `react-router-dom`, and `react-router-native`. Important to note that we'll almost never use the first, `react-router`.
- Within the packages, specifically within `react-router-dom`, you should use `<BrowserRouter>`. 
- **History**: Each router creates a history object, which keeps track of the current location, and then re-renders the website whenever that changes. 
- `<Route>` is a very important concept, and is core to understanding. "Anywhere that you want to only render content based on the location’s pathname, you should use a `<Route>` element."
- `<Switch>` will iterate over its children elements (the routes) and only render the first one that matches the current pathname.
- What does the `<Route>` render? 
   * They have three primary props. 
     1. component: "A React component. When a route with a component prop matches, the route will return a new element whose type is the provided React component"
     2. render: "A function that returns a React element 5. It will be called when the path matches. This is similar to component, but is useful for inline rendering and passing extra props to the element."
     3. children: "A function that returns a React element. Unlike the prior two props, this will always be rendered, regardless of whether the route’s path matches the current location."
- `<Link>`: Links are the elements of react that prevent the entire page from re-rendering on each button click. 