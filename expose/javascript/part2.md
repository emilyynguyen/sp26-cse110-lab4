1. What is printed at line 12?
   - 3 
   - i is declared with var on line 6, which means it is function-scoped, not block-scoped. After the loop finishes, i still exists in the function's scope with the value 3.
2. What is printed at line 13?
   - 150
   - var is function-scoped, after the loop finishes, discountedPrice still exists and has the last value it was assigned. 
3. What is printed at line 14?
   - After the loop completes, finalPrice holds the last value assigned to it on line 8 during the final iteration.
4. What will this function return?
   - The function still runs perfectly, it just doesn't print anything to the console. You need to log the return value to see it in the output.
5. What happens at line 12?
   - ReferenceError: i is not defined
   - Since i is declared with let, it's block-scoped to the for-loop.
6. What will happen at line 13?
   - discountedPrice is not defined
   - Since discountedPrice is declared with let, it's block-scoped to the for-loop.
7. What will happen at line 14?
   - 150
   - finalPrice is scoped outside of the loop, so it's accessible anywhere in the function after it was defined.
8. What will this function return?
   - The function still runs perfectly, it just doesn't print anything to the console. You need to log the return value to see it in the output.
9. What will happen at line 11?
   - ReferenceError: i is not defined
   - i is declared with let, so it's block-scoped. 
10. What will happen at line 12?
    - 3
    - length is declared with const on line 4. length is 3 for the input [100, 200, 300].
11. What will this function return?
    - The function still runs perfectly, it just doesn't print anything to the console. You need to log the return value to see it in the output.
  
---

12. Notation:
    - Accessing the value of the name property in the student object
      - student.name
    - Accessing the value of the Grad Year property in the student object
      - student['Grad Year']
    - Calling the function for the greeting property in the student object
      - student.greeting()
    - Accessing the name property of the object in the Favorite Teacher property in student
      - student['Favorite Teacher'].name
    - Access index zero in the array of the courseLoad property of the student object
      - student.courseLoad[0]
  
---

13. Arithmetic
    - '3' + 2 = 32. 
      - '+' with a string = concatenation, computer thinks 2 == '2'
    -  '3' - 2 = 1 
       -  '3' turns into a number since - has no string meaning
    -  3 + null = 3
       - null == 0 in numeric context
    - '3' + null = 3null
      - '+' with a string = concatenation, computer thinks null == 'null'
    - true + 3 = 4
      - true == 1 in numeric context
    - false + null = 0
      - false == 0, null == 0
    - '3' + undefined = NaN
      - undefined == NaN, so any math with it == NaN
  
14. Comparison
    - '2' > 1 = true
      - '2' == 2, 2 > 1 is true
    - '2' < '12' = false
      - Both are strings, so '2' > '1'
    - 2 == '2' = true
      - == turns '2' == 2
    - 2 === '2' = false 
      - === checks type
    - true == 2 = false
      - true == 1, so 1 == 2 is false
    - true === Boolean(2) = true
      - Boolean(2) = true

---

15. == vs ===
    - == is looser equality that compared values after coercing types to match. === is stricter where they compare value and type with no coercion. 

---

16. If the function above is called with the following parameters modifyArray([1,2,3], doSomething), what will be the result?
    - result: [2, 4, 6]
    - The loop runs 3 times
        1. i = 0
           - array[i] = 1
           - callback(array[i]) -> doSomething = 1 * 2
           - newArr = 2  
        2. i = 1
           - array[i] = 2
           - callback(array[i]) -> doSomething = 2 * 2
           - newArr = 4 
        3. i = 2
           - array[i] = 3
           - callback(array[i]) -> doSomething = 3 * 2
           - newArr = 6 

---

19. What is the output?
    - 1 4 3 2