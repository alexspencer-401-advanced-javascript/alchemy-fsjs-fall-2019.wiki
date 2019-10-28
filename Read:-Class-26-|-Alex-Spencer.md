# Read: Class 26 | Alex Spencer

## Article: React Hello World/Introducing JSX/Rendering Elements

### Material(s): https://reactjs.org/docs/hello-world.html

- You can write in JSX, which isn't a string or HTML, but looks like this `const element = <h1>Hello, world!</h1>;`
- React doesn't require the use of JSX, but many folx find it helpful as it allows working with UI code inside of JS. 
- Within JSX, you can use template literal notation, or call functions inside of declared variables, which can all be rendered using ReactDOM. 
- You can use JSX as expressions too, which means you can use them inside of if statements, loops, etc.
- React.createElement() helps to write error free code as it essentially creates an element that is an object, including type and props. 
- Unlike DOM elements, React elements are plan objects, React DOM then handles updating the DOM to reflect the React elements!
- Like the components we built previously, you have to put a `<div id="root"></div>` into your HTML so that you can render React DOM to a particular place. Then when you want to render React DOM, you need to do something like the following: `ReactDOM.render(element, document.getElementById('root'));`
- "React elements are immutable. Once you create an element, you can’t change its children or attributes. An element is like a single frame in a movie: it represents the UI at a certain point in time."
- Importantly, React DOM only updates what is necessary. I.e. it goes and compares the DOM to be rendered to what is already rendered. 


