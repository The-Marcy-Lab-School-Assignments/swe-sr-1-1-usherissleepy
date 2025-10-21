# swe-sr-1-1

Welcome to your first short response assignment! If the code that you write is what gets your foot in the door for a job interview, how you communicate is what will get you the job. So, treat these assignments seriously! Write your responses as if you were planning on publishing them in a blog for the world to see (and, if you're confident, actually publish them!).

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

Imagine you are teaching a brand new programmer a brief lesson about functions and function calls. Your lesson should have the following components:

* A technical definition ("According to MDN, a function is...").
* An explanation of the concept with an analogy ("You can think of a function a ...")
* An example of the syntax for an arrow function using a JavaScript code block (triple backticks)
* An explanation of the syntax using the terms **arrow function**, **parameter**, **code block**, **return statement**, and **call/invoke**.

Below, we've provided an outline for your response but feel free to modify it as you see fit.

### Response

According to Google, a function is a “reusable block of code that performs a specific task.” This basically means you can write it once, and use it whenever you want, and it saves you the headache of typing the same code over and over to have it do something.

Picture a function like a vending machine. You put in your choice like for example say the chips you want are option E3. You would put in "E" and "3" and then the machine vends and the chips come out. A function works similarly, you give it some type of input (the parameter), it works its magic and gives you back the result you wanted.

Check out this example:

const addNumbers = (a, b) => {
  return a + b;
};

Here is an arrow function called addNumbers.  The parameters here are a and b, which we replace for number values when the function in invoked. Then inside the curly braces, it adds them up and returns the sum.

To use it, Invoke it like this:

addNumbers(3, 5);

That’ll give you an 8. So, basically, functions are life-savers when you’re trying not to repeat yourself. 
