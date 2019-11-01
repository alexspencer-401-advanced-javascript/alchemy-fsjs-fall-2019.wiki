# Read: Class 29 | Alex Spencer

## Article: These are the concepts you should know in React.js (after you learn the basics)

### Material(s): https://www.freecodecamp.org/news/these-are-the-concepts-you-should-know-in-react-js-after-you-learn-the-basics-ee1d2f4b8030/

- The Component Lifecycle: 
   * Mounting: `componentDidMount()`
   * Updating: `componentDidUpdate()`. Once in updating, it stays here perpetually until it is unmounted, and removed from the DOM. 
   * Unmounting: `componentWillUnmount()`
- Components can only be in one stage at a time. 
- Lifecycle, more details. 
   * **Mounting**: When you have a class-based method (now there are functional components), you have a constructor. Typically, you initialize the component state in the constructor. "Next, the component runs the `getDerivedStateFromProps`." There is limited use for this. Then, and this is important, **the render stage occurs, which is when the component is mounted to the DOM.** "Lastly, the `componentDidMount` method runs. Here is where you would do any asynchronous calls to databases or directly manipulate the DOM if you need. Just like that, our component is born."
   * **Updating**: This simply occurs every time a component has state or props updated. "Like in mounting, `getDerivedStateFromProps` is called (but no constructor this time!)." Next, `shouldComponentUpdate` runs, during which you can compare two important things. Old state/props with new state/props. "You can determine if your component should re-render or not by returning true or false." By doing so, you can make components more efficient and can use `shouldComponentUpdate' based on a truthy or fasly. React then runs the `componentDidUpdate` and can use it to make async calls to manipulate the DOM. 
   * **Unmounting**: Basically you kill DOM elements and `componentWillUnmount()` runs. During this period, you can use this method to close up any open connections (e.g. websockets). 
