PHASE 1: CORE JAVASCRIPT (FOUNDATIONS & LOGIC)

Core Focus: For every core topic, aim to understand five angles: Core Concepts, Common Confusions, Problem-Solving Mindset, Practice Exercises, and Real-World Usage.


1. VARIABLES & SCOPE

Declarations: Understand why const is used for values that never change (e.g., 3.14), let is used for values that change over time (e.g., a game score), and var is generally avoided.

Why var Causes Bugs: It attaches to the window object, is function-scoped rather than block-scoped (leaking out of if blocks), and allows redeclaration with the same name without throwing an error.

Scope Rules: Understand Global Scope (accessible anywhere outside curly braces), Block Scope (respected by let inside {}), and Function Scope (accessible within the nearest parent function).


2. DATA TYPES & TYPE SYSTEM

Primitives vs. Reference Types: Understand that copying a reference type (like an array) copies the reference rather than creating an independent copy. Mutating the copy also affects the original.

Truthy & Falsy Values: Learn the falsy values (0, false, "", null, undefined, NaN, document.all) and use the !!value shortcut to check truthiness.

undefined vs. null: undefined is assigned by default by JavaScript, whereas null is assigned manually.

Type Coercion Confusion: Understand why "5" + 1 evaluates to "51" (string concatenation), while "5" - 1 evaluates to 4 (string converted to a number).


3. OPERATORS & CONTROL FLOW

Operator Families: Master Arithmetic Operators (+, -, *, /, %, **), Comparison Operators (==, ===, <, >, <=, >=, !=, !==), Logical Operators (&&, ||, !), and the Ternary Operator (? :).

Decision Making: Build conditional logic using if-else statements.


4. LOOPS

Choosing the Right Loop: Use a for loop when you know the start, end, and step change (e.g., counting from 1 to 10). Use a while loop when you only know the stopping condition (e.g., looping until a specific item is found).

Edge Cases: Practice reverse loops (e.g., counting down from 10 to 1) to avoid off-by-one and comparison-sign mistakes.


5. FUNCTIONS (THE CORE OF JAVASCRIPT)

Syntax & Hoisting: Compare Function Declarations (which are hoisted and can be called before they appear in code) against Function Expressions (which are not hoisted the same way) and Arrow Functions.

Parameters: Learn Default Parameters, Rest Parameters (...val to collect extra arguments into an array), and Early Return patterns.

First-Class & Higher-Order Functions: Treat functions as values by storing them in variables, passing them as arguments, or returning them from other functions.

Pure vs. Impure Functions: Pure Functions do not mutate external state, whereas Impure Functions modify outside variables.

Lexical Scoping: Inner functions have access to variables defined in their outer physical scope.

Closures: Understand how a function returning another function can remember and use a variable from its parent function. Used for counters and reusable calculators like a discount generator.

IIFE (Immediately Invoked Function Expression): Used to isolate private variables so they cannot be accessed from outside.

Arrow vs. Regular Functions: Understand that arrow functions should not be used as object methods when you need the this keyword, as arrow functions do not have their own this binding.


6. ARRAYS

Basic Mutations: push (add to end), pop (remove from end), shift (remove from start), unshift (add to start).

splice vs. slice: splice modifies the original array (removing or inserting elements), while slice returns a new array of selected elements without changing the original.

Ordering: reverse mutates the original array, and sort requires a comparator ((a, b) => a - b for ascending, b - a for descending) because plain sort() converts numbers to strings and sorts alphabetically.

Iteration & Transformation:

forEach: Loops over every item without returning a new array.

map: Returns a new array of the same length by transforming each element.

filter: Returns a new array containing only elements that satisfy a condition.

reduce: Collapses an array into a single accumulated value (e.g., summing numbers).

some & every: Return true or false depending on whether at least one or all elements pass a condition.

Destructuring & Spread: Extract array items into variables (let [a, b] = arr) and clone or merge arrays safely using ...arr.


7. OBJECTS

Object Destructuring: Extract deeply nested properties directly into standalone variables (a pattern heavily used in React and backend code).

Iteration: Loop over objects using for...in, Object.keys(), and Object.entries().

Copying Objects: Clone objects using the spread operator ({ ...obj }) or Object.assign(), and understand when deep cloning is needed.