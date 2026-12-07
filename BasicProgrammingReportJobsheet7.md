# JOBSHEET 7 - LOOPS 1

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Loops_1-blue)
![Jobsheet](https://img.shields.io/badge/Jobsheet-7-success)
![Class](https://img.shields.io/badge/Class-TI__1I-purple)

## Student Identity

- **Name:** Raul Ibrahim Hernov
- **NIM:** 264107020258
- **Study Program:** D-IV Informatics Engineering
- **Class:** TI_1I

---

## 1. OBJECTIVE

The practical work in this chapter focuses on:

1. Explaining the syntax for writing loop programs (`for`, `while`, and `do-while`).
2. Implementing loop flowcharts using the Java programming language.

> [!NOTE]
> Every output shown in this report comes from an actual run of the program.

---

## 2. LABS & ACTIVITIES

### 2.1 Experiment 1: Student Grades Case Study in SIAKAD - FOR Loop

In the Academic Information System (SIAKAD), a lecturer enters the grades of the Programming Fundamentals Practicum course taken by students. The lecturer wants to find the highest and lowest quiz scores among 10 students in one class. The lecturer must enter the score of each student, and then the program determines and displays the highest and lowest scores.

> [!NOTE]
> A `for` loop is used because the number of repetitions is known in advance (10 students).

#### 2.1.1 Program Code Java

```java
package jobsheet7;
import java.util.Scanner;

public class SiakadFor25 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        double score, highest = 0, lowest = 100;

        for (int i = 1; i <= 10; i++) {
            System.out.print("Enter score for student " + i + ": ");
            score = sc.nextDouble();
            if (score > highest) {
                highest = score;
            }
            if (score < lowest) {
                lowest = score;
            }
        }

        System.out.println("Highest score: " + highest);
        System.out.println("Lowest score: " + lowest);
        sc.close();
    }
}
```

> [!TIP]
> The two `if` statements are separate (not `else if`), because one score can be checked against both `highest` and `lowest`, for example the very first score.

#### 2.1.2 Execution Result / Screenshot Output

```diff
  Enter score for student 1: 76.5
  Enter score for student 2: 82.3
  Enter score for student 3: 62.1
  Enter score for student 4: 88.4
  Enter score for student 5: 65.9
  Enter score for student 6: 67.9
  Enter score for student 7: 90.1
  Enter score for student 8: 55.3
  Enter score for student 9: 73.7
  Enter score for student 10: 78.6
+ Highest score: 90.1
- Lowest score: 55.3
```

The program is run with the input from the jobsheet. The highest score is 90.1 (student 7) and the lowest score is 55.3 (student 8), which matches the verification figure in the jobsheet.

> [!WARNING]
> The scores are read with `sc.nextDouble()`. Entering text instead of a number throws an `InputMismatchException`.

#### 2.1.3 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **Identify and indicate each component of the FOR loop in the program code of Experiment 1!**

$\color{#1a7f37}{\textbf{Answer:}}$ The FOR loop in the program is:

```java
for (int i = 1; i <= 10; i++) {
    // loop body
}
```

| Component | Code | Function |
|---|---|---|
| Initialization | `int i = 1` | Creates the counter variable `i` and sets its start value to 1. It runs only once, before the first iteration. |
| Condition | `i <= 10` | Checked before every iteration. The loop continues while it is `true` and stops when it becomes `false`. |
| Update (increment) | `i++` | Runs after every iteration and increases `i` by 1, so the loop moves toward its stopping condition. |
| Loop body | The statements inside `{ }` (input the score and the two `if` statements) | The statements that are repeated on every iteration. |

The loop runs for `i = 1, 2, ..., 10`, so it repeats exactly 10 times, once for each student.

$\color{#0969da}{\textbf{Question 2:}}$ **Why is the variable highest initialized to 0 and the variable lowest initialized to 100? What happens if highest is initialized to 100 and lowest is initialized to 0?**

$\color{#1a7f37}{\textbf{Answer:}}$ A score is always in the range 0 to 100. The initial values are chosen so that the very first score always replaces them:

- `highest = 0` is the smallest possible score, so any score entered is greater than or equal to it and can become the new highest.
- `lowest = 100` is the largest possible score, so any score entered is smaller than or equal to it and can become the new lowest.

If the initial values are swapped (`highest = 100`, `lowest = 0`), the comparisons never become true for valid scores. `score > highest` means `score > 100` and `score < lowest` means `score < 0`, and neither is possible. The variables are never updated, so the program prints the wrong result. This was tested with the same input as the experiment:

```diff
  Enter score for student 1: 76.5
  Enter score for student 2: 82.3
  ...
  Enter score for student 10: 78.6
- Highest score: 100.0
- Lowest score: 0.0
```

> [!CAUTION]
> This is a logic error, not a compile error. The program compiles and runs normally, but the highest and lowest scores shown (100.0 and 0.0) are only the initial values and not the real data.

$\color{#0969da}{\textbf{Question 3:}}$ **Explain the function and workflow of the following code snippet!**

```java
if (score > highest) {
    highest = score;
}
if (score < lowest) {
    lowest = score;
}
```

$\color{#1a7f37}{\textbf{Answer:}}$ The snippet keeps track of the highest and lowest score seen so far. The workflow on every iteration:

1. `score > highest`: if the new score is greater than the current highest, `highest` is replaced by the new score. Otherwise nothing changes.
2. `score < lowest`: if the new score is smaller than the current lowest, `lowest` is replaced by the new score. Otherwise nothing changes.

Trace with the first three scores of the experiment:

| Iteration | score | highest (after) | lowest (after) |
|---|---|---|---|
| Initial | - | 0 | 100 |
| 1 | 76.5 | 76.5 | 76.5 |
| 2 | 82.3 | 82.3 | 76.5 |
| 3 | 62.1 | 82.3 | 62.1 |

After the loop finishes, `highest` holds the biggest score and `lowest` holds the smallest score of all 10 students.

$\color{#0969da}{\textbf{Question 4:}}$ **Modify the program to count how many students pass and how many students fail, based on the passing threshold (minimum score of 60). Display the number of students who pass and fail after displaying the highest and lowest scores!**

$\color{#1a7f37}{\textbf{Answer:}}$ Two counters (`passCount` and `failCount`) are added. Inside the loop, an `if-else` checks whether the score reaches the threshold of 60. The counts are displayed after the highest and lowest scores.

```java
package jobsheet7;
import java.util.Scanner;

public class SiakadFor25 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        double score, highest = 0, lowest = 100;
        int passCount = 0, failCount = 0;

        for (int i = 1; i <= 10; i++) {
            System.out.print("Enter score for student " + i + ": ");
            score = sc.nextDouble();
            if (score > highest) {
                highest = score;
            }
            if (score < lowest) {
                lowest = score;
            }
            if (score >= 60) {
                passCount++;
            } else {
                failCount++;
            }
        }

        System.out.println("Highest score: " + highest);
        System.out.println("Lowest score: " + lowest);
        System.out.println("Students who pass: " + passCount);
        System.out.println("Students who fail: " + failCount);
        sc.close();
    }
}
```

Execution result with the same input:

```diff
  Enter score for student 1: 76.5
  Enter score for student 2: 82.3
  Enter score for student 3: 62.1
  Enter score for student 4: 88.4
  Enter score for student 5: 65.9
  Enter score for student 6: 67.9
  Enter score for student 7: 90.1
  Enter score for student 8: 55.3
  Enter score for student 9: 73.7
  Enter score for student 10: 78.6
  Highest score: 90.1
  Lowest score: 55.3
+ Students who pass: 9
- Students who fail: 1
```

Only student 8 (55.3) is below 60, so 9 students pass and 1 student fails.

$\color{#0969da}{\textbf{Question 5:}}$ **Commit and push the program code to GitHub**

$\color{#1a7f37}{\textbf{Answer:}}$ The program is committed and pushed to the repository `programming-fundamentals-jobsheet7` with these commands:

```bash
git add SiakadFor25.java
git commit -m "Add Experiment 1: SIAKAD FOR loop"
git push origin main
```

---

### 2.2 Experiment 2: Student Grades Case Study in SIAKAD - WHILE Loop

A lecturer wants to enter the scores of several students into SIAKAD in order to determine their letter grades. The program prompts the lecturer to enter the score of each student. If the lecturer enters an invalid score (negative or greater than 100), the program ignores the input and asks the lecturer to re-enter it. Valid scores are classified into letter grades:

| Score range | Grade |
|---|---|
| 80 < score <= 100 | A |
| 73 < score <= 80 | B+ |
| 65 < score <= 73 | B |
| 60 < score <= 65 | C+ |
| 50 < score <= 60 | C |
| 39 < score <= 50 | D |
| score <= 39 | E |

> [!NOTE]
> A `while` loop is used because the number of students is entered by the user, and an invalid score must be repeated without moving to the next student.

#### 2.2.1 Program Code Java

```java
package jobsheet7;
import java.util.Scanner;

public class SiakadWhile25 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int score, studentCount, i = 0;

        System.out.print("Enter the number of students: ");
        studentCount = sc.nextInt();

        while (i < studentCount) {
            System.out.print("Enter score for student " + (i + 1) + ": ");
            score = sc.nextInt();

            if (score < 0 || score > 100) {
                System.out.println("Invalid score. Please enter a valid score!");
                continue;
            }

            if (score > 80 && score <= 100) {
                System.out.println("The grade of student " + (i + 1) + " is A");
            } else if (score > 73 && score <= 80) {
                System.out.println("The grade of student " + (i + 1) + " is B+");
            } else if (score > 65 && score <= 73) {
                System.out.println("The grade of student " + (i + 1) + " is B");
            } else if (score > 60 && score <= 65) {
                System.out.println("The grade of student " + (i + 1) + " is C+");
            } else if (score > 50 && score <= 60) {
                System.out.println("The grade of student " + (i + 1) + " is C");
            } else if (score > 39 && score <= 50) {
                System.out.println("The grade of student " + (i + 1) + " is D");
            } else {
                System.out.println("The grade of student " + (i + 1) + " is E");
            }
            i++;
        }
        sc.close();
    }
}
```

> [!TIP]
> `i` starts at 0, so the loop condition uses `<` (not `<=`). The student number shown to the user is `i + 1`.

#### 2.2.2 Execution Result / Screenshot Output

```diff
  Enter the number of students: 5
  Enter score for student 1: 85
+ The grade of student 1 is A
  Enter score for student 2: 63
+ The grade of student 2 is C+
  Enter score for student 3: 101
- Invalid score. Please enter a valid score!
  Enter score for student 3: 23
+ The grade of student 3 is E
  Enter score for student 4: -15
- Invalid score. Please enter a valid score!
  Enter score for student 4: 70
+ The grade of student 4 is B
  Enter score for student 5: 55
+ The grade of student 5 is C
```

The output matches the verification figure in the jobsheet. When an invalid score (101 and -15) is entered, the program shows an error and asks for the same student again, because `continue` skips `i++`.

> [!WARNING]
> The score is read with `sc.nextInt()`, so decimal input such as `85.5` throws an `InputMismatchException`.

#### 2.2.3 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **In the following code snippet, determine the meaning and purpose of the following syntax:**

```java
if (score < 0 || score > 100) {
    System.out.println("Invalid score. Please enter a valid score!");
    continue;
}
```

**a. `score < 0 || score > 100`**

**b. `continue`**

$\color{#1a7f37}{\textbf{Answer:}}$

- **a. `score < 0 || score > 100`** is the validation condition. It uses the OR operator (`||`), so it is `true` if the score is negative or greater than 100. A valid score must be in the range 0 to 100, so this condition is `true` exactly when the score is invalid.
- **b. `continue`** ends the current iteration immediately and jumps back to the loop condition (`i < studentCount`). The rest of the loop body (the grade classification and `i++`) is skipped. Because `i++` is skipped, `i` does not change, so the program asks for the score of the same student again.

$\color{#0969da}{\textbf{Question 2:}}$ **Why is the i++ statement written at the end of the WHILE loop? What happens if it is written at the beginning of the WHILE loop?**

$\color{#1a7f37}{\textbf{Answer:}}$ `i++` is written at the end because `i` is the counter of **valid** students that have been processed. It should increase only after a valid score has been graded. Placing it at the end also lets `continue` skip it when the score is invalid, so the same student is asked again.

If `i++` is written at the beginning of the loop:

- Every iteration increases `i`, including iterations with an invalid score, because `i++` already ran before the validation. An invalid score then uses up one student slot, and fewer students than `studentCount` are graded. For example, with 5 students and one invalid input, only 4 students receive a grade.
- The student number displayed with `(i + 1)` is shifted. The first student is shown as "student 2", and the last one as "student 6" (when 5 students are entered).
- The same student number is not asked again after an invalid input, which breaks the re-enter behavior of the program.

> [!IMPORTANT]
> The position of `i++` decides what is counted. At the end of the loop (after `continue`), only valid inputs are counted.

$\color{#0969da}{\textbf{Question 3:}}$ **If the number of students entered is 19, how many times will the WHILE loop run?**

$\color{#1a7f37}{\textbf{Answer:}}$ The loop runs **19 times** for valid inputs, with `i` going from 0 to 18. The condition `i < 19` becomes false when `i` reaches 19, and the loop stops. If some scores are invalid, each invalid score adds one extra iteration (because `i` is not increased), so the total number of iterations is 19 plus the number of invalid entries. The number of **valid** scores processed is always 19.

$\color{#0969da}{\textbf{Question 4:}}$ **Modify the program so that, if a student receives grade A, the program displays an additional message "Well done, keep up the good work!"**

$\color{#1a7f37}{\textbf{Answer:}}$ An extra `System.out.println` is added inside the branch of grade A. Only that branch is changed:

```java
if (score > 80 && score <= 100) {
    System.out.println("The grade of student " + (i + 1) + " is A");
    System.out.println("Well done, keep up the good work!");
} else if (score > 73 && score <= 80) {
    System.out.println("The grade of student " + (i + 1) + " is B+");
}
// the other branches stay the same
```

Execution result:

```diff
  Enter the number of students: 3
  Enter score for student 1: 85
+ The grade of student 1 is A
+ Well done, keep up the good work!
  Enter score for student 2: 63
+ The grade of student 2 is C+
  Enter score for student 3: 90
+ The grade of student 3 is A
+ Well done, keep up the good work!
```

The additional message appears only for students who receive grade A.

$\color{#0969da}{\textbf{Question 5:}}$ **Commit and push the program code to GitHub**

$\color{#1a7f37}{\textbf{Answer:}}$

```bash
git add SiakadWhile25.java
git commit -m "Add Experiment 2: SIAKAD WHILE loop"
git push origin main
```

---

### 2.3 Experiment 3: Cafe Transaction Case Study - DO-WHILE Loop

At a cafe, a cashier wants to process the transactions of several customers. A customer may buy more than one item (coffee at Rp 12,000, tea at Rp 7,000, and bread at Rp 20,000), and the cashier keeps entering the purchase quantities for each customer. If the cashier enters "cancel" as the customer name, the cashier stops entering transactions and the program terminates.

> [!NOTE]
> A `do-while` loop is used because the program must ask for a customer name at least once before it decides whether to stop.

#### 2.3.1 Program Code Java

```java
package jobsheet7;
import java.util.Scanner;

public class CafeDoWhile25 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int coffee, tea, bread, totalPrice;
        String customerName;
        int coffeePrice = 12000, teaPrice = 7000, breadPrice = 20000;

        do {
            System.out.print("Enter customer name (type 'cancel' to exit): ");
            customerName = sc.nextLine();
            if (customerName.equalsIgnoreCase("cancel")) {
                System.out.println("Transaction canceled.");
                break;
            }
            System.out.print("Coffee quantity: ");
            coffee = sc.nextInt();
            System.out.print("Tea quantity: ");
            tea = sc.nextInt();
            System.out.print("Bread quantity: ");
            bread = sc.nextInt();
            totalPrice = (coffee * coffeePrice) + (tea * teaPrice) + (bread * breadPrice);
            System.out.println("Total amount to pay: Rp " + totalPrice);
            sc.nextLine();
        } while (true);

        System.out.println("All transactions completed.");
        sc.close();
    }
}
```

> [!TIP]
> `sc.nextLine()` after printing `totalPrice` clears the newline character left in the input buffer by `nextInt()`. Without it, the next `nextLine()` for the customer name would read an empty line.

#### 2.3.2 Execution Result / Screenshot Output

```diff
  Enter customer name (type 'cancel' to exit): Rena
  Coffee quantity: 3
  Tea quantity: 0
  Bread quantity: 1
+ Total amount to pay: Rp 56000
  Enter customer name (type 'cancel' to exit): Yuni
  Coffee quantity: 1
  Tea quantity: 4
  Bread quantity: 2
+ Total amount to pay: Rp 80000
  Enter customer name (type 'cancel' to exit): CANCEL
- Transaction canceled.
  All transactions completed.
```

Calculation check:

| Customer | Coffee | Tea | Bread | Calculation | Total |
|---|---|---|---|---|---|
| Rena | 3 | 0 | 1 | 3 x 12,000 + 0 x 7,000 + 1 x 20,000 | Rp 56,000 |
| Yuni | 1 | 4 | 2 | 1 x 12,000 + 4 x 7,000 + 2 x 20,000 | Rp 80,000 |

> [!NOTE]
> `equalsIgnoreCase("cancel")` makes `cancel`, `Cancel`, and `CANCEL` all stop the program.

#### 2.3.3 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **In this DO-WHILE loop, if the first customer name entered is "cancel", how many times is the loop executed?**

$\color{#1a7f37}{\textbf{Answer:}}$ The loop body is executed **once**. A `do-while` always runs the body at least one time before any condition is checked. On that first run the name is "cancel", so the program prints `Transaction canceled.` and leaves the loop with `break`. No quantity is asked and no transaction is processed.

```diff
  Enter customer name (type 'cancel' to exit): cancel
- Transaction canceled.
  All transactions completed.
```

$\color{#0969da}{\textbf{Question 2:}}$ **State the stopping condition used in this DO-WHILE loop!**

$\color{#1a7f37}{\textbf{Answer:}}$ The stopping condition is `customerName.equalsIgnoreCase("cancel")`. When the entered customer name is "cancel" (in any letter case), the `if` becomes true and the `break` statement stops the loop. The condition in `while (true)` is not the real stopping condition, because it is always true.

$\color{#0969da}{\textbf{Question 3:}}$ **What is the function of using the value true in the DO-WHILE condition?**

$\color{#1a7f37}{\textbf{Answer:}}$ `while (true)` creates an infinite loop on purpose. The condition is always true, so the loop never stops by itself and keeps accepting new customers. The number of customers is not known in advance, so the program cannot use a counter. The loop stops only when the cashier types "cancel" and `break` is executed.

> [!CAUTION]
> A `while (true)` loop must always have a way out, such as `break`. Without it, the program would run forever.

$\color{#0969da}{\textbf{Question 4:}}$ **Why does this DO-WHILE loop still run even though it has no initialization and update components?**

$\color{#1a7f37}{\textbf{Answer:}}$ Initialization and update are needed only in a loop that is controlled by a counter, such as the `for` loop in Experiment 1, where a variable must move toward the limit. This loop is controlled by an event (the cashier typing "cancel"), not by a counter. The condition `true` never changes, so no update is needed, and the loop is ended by `break`. A `do-while` also runs its body first before checking the condition, so it does not need an initial value to start.

---

## 3. ASSIGNMENT

The following tasks are performed in this Jobsheet:

1. Create a cinema ticket sales program with discounts and input validation using a loop.
2. Implement the parking fee flowchart as a Java program.

> [!NOTE]
> Task 1 uses a `while` loop with `break` and `continue`. Task 2 uses a `do-while` loop that follows the flowchart.

### 3.1 Assignment 1: Cinema Ticket Sales

A cinema manager wants a program to calculate the total ticket sales in one day. A ticket costs Rp 50,000. The program calculates the total number of tickets sold and the total revenue for the day with these rules:

| Tickets bought by one customer | Discount |
|---|---|
| 1 - 4 | 0% |
| More than 4 (5 - 10) | 10% |
| More than 10 | 15% |

An invalid (negative) quantity is ignored and must be re-entered. Entering `0` finishes the input for the day.

#### 3.1.1 Program Code Java

```java
package jobsheet7;
import java.util.Scanner;

public class Task1CinemaTickets25 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        final int TICKET_PRICE = 50000;
        int totalTickets = 0;
        long totalRevenue = 0;
        int customerNo = 0;

        System.out.println("--- Cinema Ticket Sales ---");
        System.out.println("Enter the number of tickets per customer (0 to finish).");

        while (true) {
            System.out.print("Customer " + (customerNo + 1) + " - number of tickets: ");
            int quantity = sc.nextInt();

            if (quantity < 0) {
                System.out.println("Invalid quantity. Please enter a valid number!");
                continue;
            }
            if (quantity == 0) {
                break;
            }

            int discountPercent;
            if (quantity > 10) {
                discountPercent = 15;
            } else if (quantity > 4) {
                discountPercent = 10;
            } else {
                discountPercent = 0;
            }

            long price = (long) quantity * TICKET_PRICE;
            long discountAmount = price * discountPercent / 100;
            long payment = price - discountAmount;

            System.out.println("  Discount : " + discountPercent + "%");
            System.out.println("  Payment  : Rp " + payment);

            totalTickets += quantity;
            totalRevenue += payment;
            customerNo++;
        }

        System.out.println("Total tickets sold : " + totalTickets);
        System.out.println("Total revenue      : Rp " + totalRevenue);
        sc.close();
    }
}
```

The program works as follows:

1. The `while (true)` loop asks for the ticket quantity of each customer.
2. `quantity < 0` is invalid, so the program prints an error and `continue` asks again. `customerNo` is not increased, so the same customer is asked again.
3. `quantity == 0` ends the day with `break`.
4. For a valid quantity, the discount is chosen by checking the larger limit first (`> 10`), then `> 4`. The order matters, because 12 tickets are also more than 4.
5. The payment is added to `totalRevenue`, and the quantity is added to `totalTickets`.

> [!IMPORTANT]
> The condition `quantity > 10` must be checked before `quantity > 4`. If it is reversed, a customer with 12 tickets would only get 10%.

#### 3.1.2 Execution Result / Screenshot Output

Run 1 (with one invalid input):

```diff
  --- Cinema Ticket Sales ---
  Enter the number of tickets per customer (0 to finish).
  Customer 1 - number of tickets: 3
    Discount : 0%
    Payment  : Rp 150000
  Customer 2 - number of tickets: -2
- Invalid quantity. Please enter a valid number!
  Customer 2 - number of tickets: 5
    Discount : 10%
    Payment  : Rp 225000
  Customer 3 - number of tickets: 12
    Discount : 15%
    Payment  : Rp 510000
  Customer 4 - number of tickets: 4
    Discount : 0%
    Payment  : Rp 200000
  Customer 5 - number of tickets: 0
+ Total tickets sold : 24
+ Total revenue      : Rp 1085000
```

Run 2 (boundary values 10 and 11):

```diff
  --- Cinema Ticket Sales ---
  Enter the number of tickets per customer (0 to finish).
  Customer 1 - number of tickets: 10
    Discount : 10%
    Payment  : Rp 450000
  Customer 2 - number of tickets: 11
    Discount : 15%
    Payment  : Rp 467500
  Customer 3 - number of tickets: 0
+ Total tickets sold : 21
+ Total revenue      : Rp 917500
```

Summary of the test cases:

| Tickets | Price before discount | Discount | Payment |
|---|---|---|---|
| 3 | Rp 150.000 | 0% | Rp 150.000 |
| 4 | Rp 200.000 | 0% | Rp 200.000 |
| 5 | Rp 250.000 | 10% | Rp 225.000 |
| 10 | Rp 500.000 | 10% | Rp 450.000 |
| 11 | Rp 550.000 | 15% | Rp 467.500 |
| 12 | Rp 600.000 | 15% | Rp 510.000 |

Total for Run 1: 3 + 5 + 12 + 4 = 24 tickets, and 150.000 + 225.000 + 510.000 + 200.000 = Rp 1.085.000.

> [!NOTE]
> The boundary values 4, 5, 10, and 11 show that "more than 4" starts at 5 tickets and "more than 10" starts at 11 tickets.

---

### 3.2 Assignment 2: Parking Fee Calculation

A parking lot operator wants to calculate the total parking fees of several vehicles. The parking rate is Rp 3,000 per hour for cars and Rp 2,000 per hour for motorcycles. The program keeps asking for input as long as the input is not 0.

#### 3.2.1 Flowchart Explanation

| Flowchart element | Java implementation |
|---|---|
| Initialize variables: `type`, `duration`, `total = 0` | `int type, duration, total = 0;` |
| Input vehicle type (1 = Car, 2 = Motorcycle, 0 = Exit) | `type = sc.nextInt();` |
| Decision `(type == 1) \|\| (type == 2)` | `if (type == 1 \|\| type == 2)` |
| Input duration | `duration = sc.nextInt();` |
| Decision `type == 1`: true `total += duration * 3000`, false `total += duration * 2000` | `if (type == 1) {...} else {...}` |
| Loop `while (type != 0)` (true goes back to the input) | `} while (type != 0);` |
| Output total | `System.out.println("Total parking fee: Rp " + total);` |

> [!TIP]
> In the flowchart the loop condition is checked at the bottom (after one full pass), which is exactly the structure of a `do-while` loop.

#### 3.2.2 Program Code Java

```java
package jobsheet7;
import java.util.Scanner;

public class Task2Parking25 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int type, duration, total = 0;

        do {
            System.out.print("Input vehicle type (1=Car, 2=Motorcycle, 0=Exit): ");
            type = sc.nextInt();

            if (type == 1 || type == 2) {
                System.out.print("Input duration (hours): ");
                duration = sc.nextInt();
                if (type == 1) {
                    total += duration * 3000;
                } else {
                    total += duration * 2000;
                }
            }
        } while (type != 0);

        System.out.println("Total parking fee: Rp " + total);
        sc.close();
    }
}
```

> [!IMPORTANT]
> A vehicle type other than 0, 1, or 2 (for example 5) makes the outer decision false, so the program skips the duration and goes straight back to asking for the vehicle type, as in the flowchart.

#### 3.2.3 Execution Result / Screenshot Output

```diff
  Input vehicle type (1=Car, 2=Motorcycle, 0=Exit): 1
  Input duration (hours): 3
  Input vehicle type (1=Car, 2=Motorcycle, 0=Exit): 2
  Input duration (hours): 4
  Input vehicle type (1=Car, 2=Motorcycle, 0=Exit): 5
- Input vehicle type (1=Car, 2=Motorcycle, 0=Exit): 1
  Input duration (hours): 2
  Input vehicle type (1=Car, 2=Motorcycle, 0=Exit): 0
+ Total parking fee: Rp 23000
```

Calculation check:

| Input | Calculation | Fee |
|---|---|---|
| Car, 3 hours | 3 x 3,000 | Rp 9,000 |
| Motorcycle, 4 hours | 4 x 2,000 | Rp 8,000 |
| Type 5 (invalid) | skipped, asked again | Rp 0 |
| Car, 2 hours | 2 x 3,000 | Rp 6,000 |
| Total | 9,000 + 8,000 + 6,000 | Rp 23,000 |

---

## 4. CONCLUSION

The practical work demonstrates how the three loop statements in Java are used to repeat a process.

The `for` loop is suitable when the number of repetitions is known, such as entering the scores of 10 students. Its initialization, condition, and update are written in one line. The `while` loop checks the condition before every iteration and fits cases where the number of repetitions depends on input, such as the number of students typed by the user. The `do-while` loop runs its body at least once before checking the condition, so it fits processes that must be done first, such as the cashier and the parking input. The statements `break` and `continue` control the flow inside a loop: `break` leaves the loop completely, and `continue` skips the rest of the current iteration, which is useful to repeat an invalid input without moving to the next item.

| Loop | Condition checked | Minimum runs | Suitable when |
|---|---|---|---|
| `for` | Before each iteration | 0 | The number of repetitions is known |
| `while` | Before each iteration | 0 | The number of repetitions depends on a condition or input |
| `do-while` | After each iteration | 1 | The body must run at least once |

> [!IMPORTANT]
> Key takeaway: choose the loop by how the repetition ends. Use `for` for a known count, `while` for a condition checked first, and `do-while` when the first pass must always happen.
