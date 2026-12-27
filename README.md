SWYNEX VLSI Internship – Task 1

Specify Logic – Digital Controller

1. Project Overview

This project focuses on understanding and specifying the logic of a simple Digital Controller using digital logic design concepts.

2. Objective

The main objective is to identify the input signals, define the output conditions, prepare a truth table, and validate the expected output.

3. Input and Output Signals

Inputs:

- Reset
- Enable
- A
- B

Output:

- Y

4. Boolean Expression

The Boolean expression for the designed logic is:

Y = Reset' · Enable · A · B

The output becomes HIGH (1) only when:

- Reset = 0
- Enable = 1
- A = 1
- B = 1

For all other input combinations, the output is LOW (0).

5. Truth Table

A truth table was prepared covering all 16 possible input combinations of Reset, Enable, A, and B.

Reset| Enable| A| B| Y
0| 0| 0| 0| 0
0| 0| 0| 1| 0
0| 0| 1| 0| 0
0| 0| 1| 1| 0
0| 1| 0| 0| 0
0| 1| 0| 1| 0
0| 1| 1| 0| 0
0| 1| 1| 1| 1
1| 0| 0| 0| 0
1| 0| 0| 1| 0
1| 0| 1| 0| 0
1| 0| 1| 1| 0
1| 1| 0| 0| 0
1| 1| 0| 1| 0
1| 1| 1| 0| 0
1| 1| 1| 1| 0

6. Clock and Reset Assumptions

- The design is combinational logic.
- No clock signal is required.
- Reset is active HIGH.
- When Reset = 1, output Y = 0.
- When Reset = 0, normal logic operation takes place.

7. Validation

Three test cases were manually checked using the truth table.

Test Case| Inputs (Reset, Enable, A, B)| Expected Output| Result
1| 0, 1, 1, 1| 1| PASS
2| 1, 1, 1, 1| 0| PASS
3| 0, 1, 1, 0| 0| PASS

Note: These results are based on manual truth-table validation, not hardware simulation.

8. Learning Outcomes

Through this task, I learned:

- Basic digital logic design.
- Identifying input and output signals.
- Writing Boolean expressions.
- Preparing truth tables.
- Understanding reset and enable conditions.
- Performing basic logic validation.

9. Conclusion

This task helped me understand the fundamentals of digital logic specification and validation. It improved my knowledge of Boolean expressions, truth tables, and combinational logic design.


