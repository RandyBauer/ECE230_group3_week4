# Lab 04 - SOP/POS and KMaps

# Group 3: Randy Bauer, Gage Magras

In this lab, you’ve learned how to apply KMaps, Sum Of Products and Products of
sums to simplify digital logic equations. Then, you’ve proven out that they work
using an implemented design on your Basys3 boards.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Lab Summary

We practiced creating a naive equation from a truth table. We also generated a K-Map from the same truth table which gives us minimized SOP and POS equations to use in lieu of the naive equation. In the further reading we learned better conventions for drawing groups within the K-Map so that only variable is changing with each bit shift. We also learned that a donut is torus shaped. 

## Lab Questions

### Why are the groups of 1’s (or 0’s) that we select in the KMap able to go across edges?

When shift across edges, only one variable is changing so it is permissible to draw groupings across the edges.

### Why are the names Sum of Products and Products of Sums?

The naming conventions describe the operations assemble the equation. The minterms (1's) are "products" that are created with AND relationships and each minterm is summed with OR operators. The maxterms (0's) are "sums" that are created with OR relationships and each maxterm is multiplied with AND operators.

### Open the test.v file – how are we able to check that the signals match using XOR?

We are able to verify this because whenever the outputs are mismatched (0, 1) or (1, 0), the if loop argument throws a message stating the minterm or maxterms outputs do not match. This is because an XOR truth table only returns a 0 value when the inputs match.

