1. What is printed by line 9?
   - values added:  20
   - Since add is true, the if-statement runs normally.
2. What is printed by line 13?
   - final result:  20
   - Execution falls through to line 13 after the if-statement finishes. Since var is function-scoped, it's accessible anywhere.
3. Why should you NOT use var?
   - The var keyword used to provide its variable with function scope. This means that regardless of the block it is defined in, it can be accessed anywhere inside the function it is defined in. This led to naming conflicts and scoping issues. 
4. What is printed by line 9?
   - values added:  20
   - Since add is true, the if-statement runs normally.
5. What is printed by line 13?
   - Line 13 throws a ReferenceError: result is not defined 
   - Now that result is declared with let, it is block-scoped, meaning it only exists inside the {} where it was created.
6. What is printed by line 9?
   - Line 9 throws a TypeError: Assignment to constant variable
   - The code never even reaches line 9. On line 5, result is declared as const and assigned 0. Then on line 7, it tries to reassign result = num1 + num2 — but const variables cannot be reassigned after their initial declaration.
7. What is printed by line 13?
   - Nothing, since the TypeError from line 7 crashes the function entirely.