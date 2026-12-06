# Nested Lists

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow)

## Problem

The provided code stub will read in a dictionary containing key/value pairs of name:\[marks\] for a list of students.  Print the average of the marks array for the student name provided, showing 2 places after the decimal.  

**Example**  
$\text{marks key:value pairs are}$  
$\text{'alpha': [20, 30, 40]}$  
$\text{'beta': [30, 50, 70]}$  
$\text{query_name = 'beta'}$  

The **query_name** is 'beta'.  beta's average score is $(30+50+70)/3 = 50.0$.

**Input Format**

The first line contains the integer $n$, the number of students' records. The next $n$ lines contain the names and marks obtained by a student, each value separated by a space. The final line contains **query_name**, the name of a student to query.

**Constraints**

+ $2 \le n \le 10$  
+ $0 \le marks[i] \le 100$  
+ $\text{length of marks arrays} = 3$  

**Output Format**

Print one line: The average of the marks obtained by the particular student correct to 2 decimal places.

## Solution

**Language:** Python  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-06T02:27:03.513Z  

```py

if __name__ == '__main__':
    students = []

    for _ in range(int(input())):
        name = input()
        score = float(input())
        students.append([name, score])

    grades = sorted(set(student[1] for student in students))

    second_lowest = grades[1]

    names = []

    for student in students:
        if student[1] == second_lowest:
            names.append(student[0])

    names.sort()

    for name in names:
        print(name)

```

---

[View on HackerRank](https://www.hackerrank.com/challenges/finding-the-percentage/problem)