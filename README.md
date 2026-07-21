# Longest Valid Parentheses

## Problem Statement

Given a string containing only '(' and ')',
return the length of the longest valid
(well-formed) parentheses substring.

### Examples

Input: "(()"
Output: 2

Input: ")()())"
Output: 4

Input: ""
Output: 0

## Approach

I used a Stack-based approach.

1. Push -1 initially as a base index.
2. For every '(' push its index into the stack.
3. For every ')' pop from the stack.
4. If the stack becomes empty, push the current index as a new base.
5. Otherwise calculate the valid substring length using:
   
  [ currentIndex - stack.peek() ]

6. Keep track of the maximum length found.

## Time Complexity :

O(n)

## Space Complexity :

O(n)

## Programming Language :

Java