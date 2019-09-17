# Read: Class 02 | Outline & Notes 

## Article 1: Functional Programming In JavaScript — With Practical Examples (Part 1)

### Material(s): https://www.freecodecamp.org/news/functional-programming-in-js-with-practical-examples-part-1-87c2b0dbc276/

### What is Functional Programming (FP)?

- Writing programs using purely functions, mostly small, digestible functions that can be frequently reused. 
- There are some rather robust challenges posed by FP:
    * How to handle if/else?
    * How to handle null exceptions?
    * Ensuring function reusability 
    * Keeping data passed in functions the same
    * How does chaining work? 
- Fantasy Land Spec: 
    * A prominent spec that explains just how each JS function/class should behave
    * These are done through libraries, of which there are many: "monet.js, barely-functional, folktalejs, ramda-fantasy (based on Ramda), immutable-ext (based on ImmutableJS), Fluture and more."

### What Are Some Common FP Techniques?
- Functors: "Any class or data type that stores a value and implements a map." **map**
- Monads: Monads are also functors, but they can implement more than just map. In total, they do **map, ap, of, and chain** methods. 
- Maybe Monad: Implements a monad spec, but can handle null and undefined cases. 
- Currying: Solution to the problem of chaining functions together that take different numbers of parameters. Currying converts a function that takes two parameters into a function that only takes one. 
- Either Monad: When chaining functions, either monad comes into play when a function throws an error, it stops, so we can see exactly where that error occurred. 