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

In this practicum, I learn:

1. How to write loop programs with `for`, `while`, and `do-while`.
2. How to change a loop flowchart into a Java program.

> [!NOTE]
> All outputs in this report come from real runs of my programs.

---

## 2. LABS & ACTIVITIES

### 2.1 Experiment 1: Student Grades Case Study in SIAKAD - FOR Loop

In SIAKAD, a lecturer enters the quiz scores of 10 students in one class. The program must find the highest score and the lowest score. The lecturer enters the score of each student, then the program shows the highest and the lowest score.

> [!NOTE]
> I use a `for` loop because we already know how many times the loop must run, which is 10 times.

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
> The two `if` statements are separated. They are not `else if`, because one score can change both `highest` and `lowest`, for example the first score.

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

I run the program with the input from the jobsheet. The highest score is 90.1 and the lowest score is 55.3. This is the same as the figure in the jobsheet.

> [!WARNING]
> The program reads the score with `sc.nextDouble()`. If we type a letter, the program gives an `InputMismatchException` error.

#### 2.1.3 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **Identify and indicate each component of the FOR loop in the program code of Experiment 1!**

$\color{#1a7f37}{\textbf{Answer:}}$ This is the FOR loop in the program:

```java
for (int i = 1; i <= 10; i++) {
    // loop body
}
```

| Component | Code | Function |
|---|---|---|
| Initialization | `int i = 1` | Makes variable `i` and gives it the first value 1. It runs only one time, before the loop starts. |
| Condition | `i <= 10` | Checked before every loop. If it is `true`, the loop continues. If it is `false`, the loop stops. |
| Update (increment) | `i++` | Runs after every loop and adds 1 to `i`. So the loop goes closer to the end. |
| Loop body | Statements inside `{ }` | The code that is repeated every loop. Here it is the input of the score and the two `if` statements. |

The value of `i` goes from 1 to 10. So the loop runs 10 times, one time for each student.

$\color{#0969da}{\textbf{Question 2:}}$ **Why is the variable highest initialized to 0 and the variable lowest initialized to 100? What happens if highest is initialized to 100 and lowest is initialized to 0?**

$\color{#1a7f37}{\textbf{Answer:}}$ A score is always between 0 and 100. So the first values are chosen to make sure the first score can replace them.

- `highest = 0` is the smallest score. Every score is bigger than or equal to 0, so the score can become the new highest.
- `lowest = 100` is the biggest score. Every score is smaller than or equal to 100, so the score can become the new lowest.

If we change them to `highest = 100` and `lowest = 0`, the `if` conditions are never true. `score > highest` means `score > 100`, and `score < lowest` means `score < 0`. Both are not possible for a valid score. So the values never change and the result is wrong. I tested it with the same input:

```diff
  Enter score for student 1: 76.5
  Enter score for student 2: 82.3
  ...
  Enter score for student 10: 78.6
- Highest score: 100.0
- Lowest score: 0.0
```

> [!CAUTION]
> This is a logic error, not a compile error. The program can run, but the answer is wrong because it only shows the first values.

$\color{#0969da}{\textbf{Question 3:}}$ **Explain the function and workflow of the following code snippet!**

```java
if (score > highest) {
    highest = score;
}
if (score < lowest) {
    lowest = score;
}
```

$\color{#1a7f37}{\textbf{Answer:}}$ This code saves the highest score and the lowest score until now. The steps in every loop are:

1. `score > highest`: if the new score is bigger than `highest`, then `highest` is changed to the new score. If not, nothing changes.
2. `score < lowest`: if the new score is smaller than `lowest`, then `lowest` is changed to the new score. If not, nothing changes.

Example with the first three scores:

| Loop | score | highest (after) | lowest (after) |
|---|---|---|---|
| Start | - | 0 | 100 |
| 1 | 76.5 | 76.5 | 76.5 |
| 2 | 82.3 | 82.3 | 76.5 |
| 3 | 62.1 | 82.3 | 62.1 |

After the loop is finished, `highest` is the biggest score and `lowest` is the smallest score from all 10 students.

$\color{#0969da}{\textbf{Question 4:}}$ **Modify the program to count how many students pass and how many students fail, based on the passing threshold (minimum score of 60). Display the number of students who pass and fail after displaying the highest and lowest scores!**

$\color{#1a7f37}{\textbf{Answer:}}$ I add two counter variables, `passCount` and `failCount`. In the loop, I use `if-else` to check if the score is 60 or more. If yes, `passCount` is added. If not, `failCount` is added. The counts are shown after the highest and lowest score.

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

Result with the same input:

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

Only student 8 (55.3) has a score under 60. So 9 students pass and 1 student fails.

$\color{#0969da}{\textbf{Question 5:}}$ **Commit and push the program code to GitHub**

$\color{#1a7f37}{\textbf{Answer:}}$ I commit and push the program to the repository `programming-fundamentals-jobsheet7` with these commands:

```bash
git add SiakadFor25.java
git commit -m "Add Experiment 1: SIAKAD FOR loop"
git push origin main
```

---

### 2.2 Experiment 2: Student Grades Case Study in SIAKAD - WHILE Loop

A lecturer wants to enter student scores in SIAKAD to get the letter grade of each student. The program asks the lecturer to enter the score of every student. If the score is not valid (less than 0 or more than 100), the program ignores it and asks again. A valid score is changed to a letter grade like this:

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
> I use a `while` loop because the number of students is typed by the user. Also, when the score is not valid, the program must ask the same student again.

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
> `i` starts from 0, so the loop condition uses `<` and not `<=`. The student number for the user is `i + 1`.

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

The output is the same as the figure in the jobsheet. When I enter 101 and -15, the program shows an error message and asks for the same student again. This happens because `continue` skips `i++`.

> [!WARNING]
> The program reads the score with `sc.nextInt()`. If we type a decimal number like `85.5`, the program gives an `InputMismatchException` error.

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

- **a. `score < 0 || score > 100`** is the condition to check the score. The `||` means OR. It is `true` if the score is less than 0 or more than 100. A valid score must be from 0 to 100, so this condition is `true` when the score is not valid.
- **b. `continue`** stops the current loop and goes back to the loop condition `i < studentCount`. The code after it (the grade check and `i++`) is skipped. Because `i++` is skipped, the value of `i` does not change. So the program asks the same student again.

$\color{#0969da}{\textbf{Question 2:}}$ **Why is the i++ statement written at the end of the WHILE loop? What happens if it is written at the beginning of the WHILE loop?**

$\color{#1a7f37}{\textbf{Answer:}}$ `i++` is at the end because `i` counts the students who already have a valid score. It must be added only after the grade is shown. Also, when the score is not valid, `continue` skips `i++`, so the same student is asked again.

If `i++` is at the beginning of the loop:

- `i` is added in every loop, even when the score is not valid. So one invalid score uses one place of a student. For example, with 5 students and 1 invalid score, only 4 students get a grade.
- The student number from `(i + 1)` is wrong. The first student is shown as "student 2", and with 5 students the last one is "student 6".
- The program does not ask the same student again after an invalid score. So the idea of re-entering the score is broken.

> [!IMPORTANT]
> The place of `i++` decides what we count. At the end of the loop, we count only valid inputs.

$\color{#0969da}{\textbf{Question 3:}}$ **If the number of students entered is 19, how many times will the WHILE loop run?**

$\color{#1a7f37}{\textbf{Answer:}}$ The loop runs **19 times** if all scores are valid. The value of `i` goes from 0 to 18. When `i` is 19, the condition `i < 19` is false, so the loop stops. If there are invalid scores, each invalid score adds one more loop, because `i` does not increase. So the total loops are 19 plus the number of invalid scores. But the number of valid scores is always 19.

$\color{#0969da}{\textbf{Question 4:}}$ **Modify the program so that, if a student receives grade A, the program displays an additional message "Well done, keep up the good work!"**

$\color{#1a7f37}{\textbf{Answer:}}$ I add one more `System.out.println` in the branch for grade A. Only this part is changed:

```java
if (score > 80 && score <= 100) {
    System.out.println("The grade of student " + (i + 1) + " is A");
    System.out.println("Well done, keep up the good work!");
} else if (score > 73 && score <= 80) {
    System.out.println("The grade of student " + (i + 1) + " is B+");
}
// the other branches stay the same
```

Result:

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

The extra message only appears for students with grade A.

$\color{#0969da}{\textbf{Question 5:}}$ **Commit and push the program code to GitHub**

$\color{#1a7f37}{\textbf{Answer:}}$

```bash
git add SiakadWhile25.java
git commit -m "Add Experiment 2: SIAKAD WHILE loop"
git push origin main
```

---

### 2.3 Experiment 3: Cafe Transaction Case Study - DO-WHILE Loop

A cashier in a cafe wants to process the transactions of many customers. A customer can buy coffee (Rp 12,000), tea (Rp 7,000), and bread (Rp 20,000). The cashier keeps entering the quantity of each item for every customer. If the cashier types "cancel" as the customer name, the program stops.

> [!NOTE]
> I use a `do-while` loop because the program must ask for the customer name at least one time before it can decide to stop.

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
> `sc.nextLine()` after the total price is used to clear the new line character in the input buffer after `nextInt()`. If we do not use it, the next `nextLine()` reads an empty line as the customer name.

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

Checking the calculation:

| Customer | Coffee | Tea | Bread | Calculation | Total |
|---|---|---|---|---|---|
| Rena | 3 | 0 | 1 | 3 x 12,000 + 0 x 7,000 + 1 x 20,000 | Rp 56,000 |
| Yuni | 1 | 4 | 2 | 1 x 12,000 + 4 x 7,000 + 2 x 20,000 | Rp 80,000 |

> [!NOTE]
> `equalsIgnoreCase("cancel")` does not care about big or small letters. So `cancel`, `Cancel`, and `CANCEL` all stop the program.

#### 2.3.3 Answers to Questions / Reflection Questions

$\color{#0969da}{\textbf{Question 1:}}$ **In this DO-WHILE loop, if the first customer name entered is "cancel", how many times is the loop executed?**

$\color{#1a7f37}{\textbf{Answer:}}$ The loop runs **one time**. A `do-while` loop always runs the body at least one time before it checks any condition. In the first run, the name is "cancel", so the program shows `Transaction canceled.` and leaves the loop with `break`. The program does not ask for any quantity.

```diff
  Enter customer name (type 'cancel' to exit): cancel
- Transaction canceled.
  All transactions completed.
```

$\color{#0969da}{\textbf{Question 2:}}$ **State the stopping condition used in this DO-WHILE loop!**

$\color{#1a7f37}{\textbf{Answer:}}$ The stopping condition is `customerName.equalsIgnoreCase("cancel")`. When the customer name is "cancel" (big or small letters), the `if` is true and `break` stops the loop. The `while (true)` is not the real stopping condition, because it is always true.

$\color{#0969da}{\textbf{Question 3:}}$ **What is the function of using the value true in the DO-WHILE condition?**

$\color{#1a7f37}{\textbf{Answer:}}$ `while (true)` makes an infinite loop on purpose. The condition is always true, so the loop never stops by itself and the cashier can enter many customers. We do not know how many customers will come, so we cannot use a counter. The loop only stops when the cashier types "cancel" and `break` runs.

> [!CAUTION]
> A `while (true)` loop must have a way to stop, for example `break`. If not, the program runs forever.

$\color{#0969da}{\textbf{Question 4:}}$ **Why does this DO-WHILE loop still run even though it has no initialization and update components?**

$\color{#1a7f37}{\textbf{Answer:}}$ Initialization and update are needed only when the loop uses a counter, like the `for` loop in Experiment 1. This loop does not use a counter. It stops because of an event, which is when the cashier types "cancel". The condition `true` never changes, so we do not need an update. The loop ends with `break`. Also, a `do-while` runs the body first and checks the condition later, so it does not need a starting value.

---

## 3. ASSIGNMENT

In this jobsheet, I do two tasks:

1. Make a cinema ticket sales program with discount and input check using a loop.
2. Make the parking fee flowchart into a Java program.

> [!NOTE]
> Task 1 uses a `while` loop with `break` and `continue`. Task 2 uses a `do-while` loop like in the flowchart.

### 3.1 Assignment 1: Cinema Ticket Sales

A cinema manager wants a program to calculate the total ticket sales in one day. One ticket costs Rp 50,000. The program calculates the total tickets sold and the total money from sales. The rules are:

| Tickets bought by one customer | Discount |
|---|---|
| 1 - 4 | 0% |
| More than 4 (5 - 10) | 10% |
| More than 10 | 15% |

If the quantity is not valid (negative), the program ignores it and asks again. The jobsheet does not say how to stop the program, so I use `0` to finish the input for the day.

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

How the program works:

1. The `while (true)` loop asks for the number of tickets of each customer.
2. If `quantity < 0`, the program shows an error and `continue` asks again. `customerNo` does not increase, so the same customer is asked again.
3. If `quantity == 0`, `break` stops the loop and the day is finished.
4. For a valid quantity, the program checks the discount. It checks `> 10` first, then `> 4`.
5. The payment is added to `totalRevenue` and the quantity is added to `totalTickets`.

> [!IMPORTANT]
> The condition `quantity > 10` must be before `quantity > 4`. If we change the order, a customer who buys 12 tickets only gets 10% discount, because 12 is also more than 4.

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

Run 2 (test the border values 10 and 11):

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

Total of Run 1: 3 + 5 + 12 + 4 = 24 tickets, and 150.000 + 225.000 + 510.000 + 200.000 = Rp 1.085.000.

> [!NOTE]
> The border values 4, 5, 10, and 11 show that "more than 4" starts from 5 tickets and "more than 10" starts from 11 tickets.

---

### 3.2 Assignment 2: Parking Fee Calculation

A parking lot operator wants to calculate the total parking fee of many vehicles. The fee is Rp 3,000 per hour for a car and Rp 2,000 per hour for a motorcycle. The program keeps asking for input as long as the input is not 0.

#### 3.2.1 Flowchart Explanation

| Flowchart element | Java code |
|---|---|
| Initialize variables: `type`, `duration`, `total = 0` | `int type, duration, total = 0;` |
| Input vehicle type (1 = Car, 2 = Motorcycle, 0 = Exit) | `type = sc.nextInt();` |
| Decision `(type == 1) \|\| (type == 2)` | `if (type == 1 \|\| type == 2)` |
| Input duration | `duration = sc.nextInt();` |
| Decision `type == 1`: true `total += duration * 3000`, false `total += duration * 2000` | `if (type == 1) {...} else {...}` |
| Loop `while (type != 0)` (true goes back to input) | `} while (type != 0);` |
| Output total | `System.out.println("Total parking fee: Rp " + total);` |

> [!TIP]
> In the flowchart, the loop condition is checked at the bottom, after one full run. This is the same as a `do-while` loop.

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
> If the vehicle type is not 0, 1, or 2 (for example 5), the first decision is false. The program skips the duration and asks for the vehicle type again, like in the flowchart.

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

Checking the calculation:

| Input | Calculation | Fee |
|---|---|---|
| Car, 3 hours | 3 x 3,000 | Rp 9,000 |
| Motorcycle, 4 hours | 4 x 2,000 | Rp 8,000 |
| Type 5 (not valid) | skipped, asked again | Rp 0 |
| Car, 2 hours | 2 x 3,000 | Rp 6,000 |
| Total | 9,000 + 8,000 + 6,000 | Rp 23,000 |

---

## 4. CONCLUSION

From this practicum, I learn how to use three loops in Java to repeat a process.

The `for` loop is good when we know how many times the loop runs, like entering the scores of 10 students. Its initialization, condition, and update are written in one line. The `while` loop checks the condition before every loop. It is good when the number of loops depends on the input, like the number of students typed by the user. The `do-while` loop runs the body at least one time before it checks the condition. It is good when the process must be done first, like the cafe cashier and the parking input. The `break` and `continue` statements help us control the loop. `break` stops the loop, and `continue` skips the rest of the current loop. It is useful to ask again when the input is not valid.

| Loop | When the condition is checked | Minimum runs | Good for |
|---|---|---|---|
| `for` | Before each loop | 0 | We know the number of loops |
| `while` | Before each loop | 0 | The number of loops depends on a condition or input |
| `do-while` | After each loop | 1 | The body must run at least one time |

> [!IMPORTANT]
> Main point: choose the loop based on how the repeating ends. Use `for` when the number is known, `while` when the condition is checked first, and `do-while` when the first run must always happen.
