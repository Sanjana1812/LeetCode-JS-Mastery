# LeetCode-JS-Mastery
My journey through the 30 Days of JavaScript LeetCode challenge, focusing on core logic, closures, and state management.

Day 1: Create Hello World Function
The Logic
Outer Function: Acts as a "Factory" (createHelloWorld).

Inner Function: The "Sub-function" (f) that actually does the work.

Key Concept: Higher-Order Functions. The outer function returns the inner function itself, not just the result.

My Real-World Analogy
Think of a Vending Machine Factory. The outer function builds the machine. Once the machine is built and shipped, it doesn't matter what button the customer presses—it always returns "Hello World".


Question:
Write a function createHelloWorld. It should return a new function that always returns "Hello World".

Solution:
function createHelloWorld() {
    function f() {       // subfunction (f)
        return "Hello World";   // output
    }
    return f;            // returns the sub function to main program 
}
