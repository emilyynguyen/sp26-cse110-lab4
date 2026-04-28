1. What was the bug?
   - There isn't a restraint in the num1 and num2 variables, so you can input a String. Additionally, because it wasn't explicitly declared, the addition isn't working since it'll add the Strings together (and 2 + 3 = 23 rather than 5).
2. How would you fix it? Include a screenshot of your fix. Name it fix.png (or whatever image extension you would like to use) and add it to your expand/screenshots directory.
   - The fix I made was forcing the num1 and num2 variables to be Number variables (using Number()). 