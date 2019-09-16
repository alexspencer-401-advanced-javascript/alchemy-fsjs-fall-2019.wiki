# Read: Class 01 | Outline and Notes

## Article 1: A Gentle Introduction to JavaScript Test Driven Development
### Material(s) | https://jrsinclair.com/articles/2016/gentle-introduction-to-javascript-tdd-intro/

### What is TDD?

"TDD is an approach to writing software where you write tests before you write application code.”

According to the source material, TDD is a matter of three steps: 
1. Red: Write a failing test
2. Green: Make the test pass
3. Refactor: Optimize the code, ensuring it still passes the test(s)

### Test Driven Development (TDD) may seem tedious, but what are the supporting reasons to engage TDD?

1. It engages a developer’s thought process: The idea here is that engaging in TDD brings clarity to the issue at hand, and therefore, expedites the actual time required to write the necessary code. It provides clarity by assisting the developer in further understanding what problem they’re trying to solve. 
2. It assists with debugging: TDD doesn’t prevent bugs, but makes them easier to track down. 
3. It makes coding more enjoyable

## Article 2: What is V8?
### Material(s) | https://v8.dev/, https://www.freecodecamp.org/news/understanding-the-core-of-nodejs-the-powerful-chrome-v8-engine-79e7eb8af964/

### What is V8? 

"V8 is Google’s open source high-performance JavaScript and WebAssembly engine, written in C++”. V8 is used specifically in Node.js and Chrome (it is Chrone’s JavaScript engine after all), and it implements ECMAScript and WebAssembly. 

From the article, 'Understanding How the Chrome V8 Engine Translates JavaScript into Machine Code,' we learn that Google's V8 engine converts high-level coding languages into lower-level, or machine code that can broadly be understood by microprocessors. V8 is not the only engine that does this. Firefox built SpiderMonkey, and JavaScript Core (Nitro) was developed by Apple, used in Safari. 

## Video 1: What is NPM?
### Material(s) | https://docs.npmjs.com/about-npm/index.html

Broadly, Node Package Manager (npm) is the world’s largest package manager, built as the default package manager for the runtime environment Node.js. Packages are ‘bits of reusable code, or modules’, and a directory with one or more file, inclusive of a package.json, which includes meta data about the package. The packages are generally small, and therefore, apps can use many packages, each of which solves a particular problem well. 

npm can be represented by:
1. The npm website
2. The npm registry
3. The npm client manager: a way for developers to publish the code to the npm directory. 

npm has a large variety of server-side packages, but also has browser and front-end packages as well. 





