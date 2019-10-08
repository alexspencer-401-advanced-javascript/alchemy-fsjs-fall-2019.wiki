# Read: Class 17 | Alex Spencer

## Article: Making CLI app with ease using commander.js and Inquirer.js

### Material(s): https://itnext.io/making-cli-app-with-ease-using-commander-js-and-inquirer-js-f3bbd52977ac

- There are two main ways to access command arguments and making CLI apps more user-friendly. 
   1. Commander.js :: node module that helps parse process.argv.
   2. Inquirer.js :: aids in the design of the CLI application. 
- Inquirer basically accepts a list of questions, and makes it so that the CLI application becomes interactive. It initiates a promise, and resolves that promise once the user has answered all of the questions listed in the CLI application. 
- In general, commander.js and inquirer.js are used in conjunction with one another to make the CLI application more enjoyable for the user. 

## Article: Interactive Command-line Prompts with Inquirer.js

### Material(s): https://alligator.io/nodejs/interactive-command-line-prompts/

- Inquirer not only allows you to ask questions to your user in the CLI, but also present them with other formats. 
   * Lists: fixed set of options the user can choose from. 
   * Raw List: displays a list of choices, but also allows user to enter the index of their choice. 
   * Expandable List: displays an expanded list to the user when they click on certain determined keys. 
   * Checkbox: the user can use arrow keys to navigate across the checkboxes, and can make a selection using the `space` bar. 
   * Password: produces hidden user input.