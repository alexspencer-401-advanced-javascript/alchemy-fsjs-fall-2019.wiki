# Read: Class 27 | Alex Spencer

## React Testing and Deployment

## Article(s): Components and Props

### Material(s): https://reactjs.org/docs/components-and-props.html

- "Components let you split the UI into independent, reusable pieces, and think about each piece in isolation."
- In many ways, components are like JavaScript functions. They can accept arbitrary inputs, which in the case of React are props.
- This 
`function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}` is the same as `class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}`
- It's also best practice to split up components to keep everything easy to read. 
- Also important, props are **read-only.** 