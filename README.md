# python_basics
A collection of beginner-friendly Python programs covering fundamental concepts like loops, conditions, and basic problem-solving.

# Python Basics 🐍

This repository contains basic Python programs for beginners.

## Programs Included:
- Even or Odd
- Prime Number Check
- Palindrome Check
- Fibonacci Series
- Sum of Digits
- Largest in a List

## Author:
David 

Program to Check Even or Odd 
num = int(input("Enter a number: "))
if num % 2 == 0:
    print("Even")
else:
    print("Odd")

Program to check if prime 
num = int(input("Enter a number: "))
if num > 1:
    for i in range(2, num):
        if num % i == 0:
            print("Not Prime")
            break
    else:
        print("Prime")
else:
    print("Not Prime")


Program to check if it is a Palindrome 
num = input("Enter input (number/string): ")
if num == num[::-1]:
    print("Palindrome")
else:
    print("Not Palindrome")

Program to print Fibonacci series 
n = int(input("Enter number of terms: "))
a, b = 0, 1
for i in range(n):
    print(a, end=" ")
    a, b = b, a + b

Program to Find Sum of Digits 
num = input("Enter a number: ")
sum = 0
for i in num:
    sum += int(i)
print("Sum:", sum)
