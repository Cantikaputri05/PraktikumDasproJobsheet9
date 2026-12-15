# JOBSHEET 9 – ONE-DIMENSIONAL ARRAYS (ARRAY 1 DIMENSI)

## Identitas Mahasiswa:

* **Nama:** Cantika Putri Fauzan
* **NIM:** 264107020237
* **Kelas / No. Presensi:** 1I / 05

## 1: TUJUAN PRAKTIKUM

The following are the objectives of this practical session:

1. Students are able to understand the concept of one-dimensional arrays and how to declare, initialize, and access their elements in Java.
2. Students are able to write programs that use one-dimensional arrays to store and process data, including the use of `for` and `foreach` loops.
3. Students are able to apply arithmetic operations to array elements, such as calculating the total, average, highest value, and lowest value.

## 3: PERCOBAAN 1 – DECLARING, INITIALIZING, FILLING, AND DISPLAYING ARRAY ELEMENTS

**File:** `NumberArray05.java`

### Kode Program

```
import java.util.Arrays;

public class NumberArray05 {
    public static void main(String[] args) { 
        int[] numbers = new int[4];
        numbers[0] = 5;
        numbers[1] = 13;
        numbers[2] = -7;
        numbers[3] = 17;

        for (int i = 0; i < numbers.length; i++) {
            System.out.println("numbers[" + i + "] = " + numbers[i]);
        }

        for (int number : numbers) {
            System.out.println(number);
        }

        System.out.println(Arrays.toString(numbers));
    }
}
```

### Hasil Output

<img width="308" height="242" alt="Screenshot 2026-12-14 193435" src="https://github.com/user-attachments/assets/335ed874-b171-4071-9c36-fe9af9b0ad77" />


### Jawaban Pertanyaan

1. **If the elements of the `numbers` array are changed to 5.0, 12867, 7.5, 2000000, what happens? Why?**

   Jawaban: <img width="478" height="361" alt="Screenshot 2026-12-14 194154" src="https://github.com/user-attachments/assets/2fd67234-e8e1-4cff-854a-016e86697ee3" />


The program fails to compile and shows the error `Unresolved compilation problems: Type mismatch: cannot convert from double to int`. The error appears twice because two of the values, `5.0` and `7.5`, are of type `double` (decimal numbers), while the `numbers` array is declared as `int[]`, which can only store whole numbers.

Java does not automatically convert a `double` to an `int`, because the decimal part would be lost. 
The values `12867` and `2000000` are whole numbers, so they do not cause an error.
To fix it, the array type must be changed to `double[]`.


2. **Initialize the array elements at the same time the array is declared.**

   Jawaban + kode:
import java.util.Arrays;

public class NumberArray05 {
    public static void main(String[] args) {
        int[] numbers = {5, 13, -7, 17};

        for (int i = 0; i < numbers.length; i++) {
            System.out.println("numbers[" + i + "] = " + numbers[i]);
        }

        for (int number : numbers) {
            System.out.println(number);
        }

        System.out.println(Arrays.toString(numbers));
    }
}
The array size automatically matches the number of values inside the curly braces, 
which is 4. The output is the same as the original program.

3. **Output and meaning of `numbers[i] + ", doubled = " + (numbers[i] * 2)`.**

   Jawaban: Meaning of the statement: `System.out.println("numbers[" + i + "] = " + numbers[i] + ", doubled = " + (numbers[i] * 2));` displays the index, the value of the element at that index, and the value of that element multiplied by 2. The expression `(numbers[i] * 2)` is placed in parentheses so that it is calculated first as a multiplication, and then the result is concatenated with the rest of the text. The loop repeats this for every element of the array.

   <img width="669" height="263" alt="Screenshot 2026-12-14 195228" src="https://github.com/user-attachments/assets/6cc36f0f-592c-40a9-acf6-e93a8337f650" />


4. **Output if the loop condition is changed to `i <= 4`. Why?**

   Jawaban: <img width="629" height="181" alt="Screenshot 2026-12-14 195354" src="https://github.com/user-attachments/assets/baae8e83-e6ce-479a-86c1-1037d0c09159" />

This happens because the array has 4 elements, so the valid indexes are only 0 to 3. With the condition `i <= 4`, the loop still runs when `i = 4` and tries to access `numbers[4]`, which does not exist. This is a *runtime error*: the program compiles successfully, but it terminates while running.

5. **Difference between `for`, `foreach`, and `Arrays.toString()`. When to use each?**

Jawaban: 
| Technique | Characteristics | Use when |
|-----------|-----------------|----------|
| `for` loop | Has an index `i`, so it can read and modify elements, and compare an element with another element | You need the index, need to modify the array contents, or need to compare elements with each other |
| `foreach` loop | More concise, but it does not provide the index and cannot be used to modify the array contents | You only need to read or display every element |
| `Arrays.toString()` | Displays the entire array on one line in the format `[a, b, c]` without writing a loop | You want to quickly check the contents of an array |

For example, in this program the `for` loop prints each element together with its index (`numbers[0] = 5`), the `foreach` loop prints only the values (one per line), and `Arrays.toString()` prints the whole array at once as `[5, 13, -7, 17]`.

## 3.2 : PERCOBAAN 2 – SIAKAD CASE STUDY: STUDENT SCORES AND PASS/FAIL STATUS

**File:** `ScoreArray05.java`

### Kode Program

```
import java.util.Scanner;

public class ScoreArray05 {
    public static void main(String[] args) {
        int[] finalScores = new int[10];
        Scanner input = new Scanner(System.in);

        for (int i = 0; i < finalScores.length; i++) {
            System.out.print("Enter the score for student #" + (i + 1) + ": ");
            finalScores[i] = input.nextInt();
        }

        for (int i = 0; i < finalScores.length; i++) {
            String status = (finalScores[i] > 70) ? "PASS" : "FAIL";
            System.out.println("Student #" + (i + 1) + ": " + finalScores[i] + " (" + status + ")");
        }
    }
}
```

### Hasil Output

<img width="272" height="140" alt="Screenshot 2026-12-14 200559" src="https://github.com/user-attachments/assets/fb167dde-fa3e-496d-a3e4-db9596de93a3" />

### Jawaban Pertanyaan

1. **Meaning of the condition `i < finalScores.length`.**

   Jawaban: The condition means that the loop keeps running as long as the value of `i` is smaller than the length of the `finalScores` array. Since the array has a capacity of 10 elements, `finalScores.length` is 10, so `i` takes the values 0 to 9, which are exactly the valid indexes of the array (index 0 to length − 1). When `i` reaches 10, the condition becomes false and the loop stops, so the program never tries to access an index outside the array (which would cause an `ArrayIndexOutOfBoundsException`).
Using `finalScores.length` instead of writing the number 10 directly also makes the code more flexible: if the array size is changed later, the loop automatically follows the new size without any other change.

2. **Display only students who passed (score > 70) and explain the program flow.**

   Jawaban + kode:
   import java.util.Scanner;

public class ScoreArray05 {
    public static void main(String[] args) {
        int[] finalScores = new int[10];
        Scanner input = new Scanner(System.in);

        for (int i = 0; i < finalScores.length; i++) {
            System.out.print("Enter the score for student #" + (i + 1) + ": ");
            finalScores[i] = input.nextInt();
        }

        for (int i = 0; i < finalScores.length; i++) {
    if (finalScores[i] > 70) {
        System.out.println("Student #" + (i + 1) + ": " + finalScores[i] + " (PASS)");
    }

        }
    }
}
<img width="281" height="149" alt="Screenshot 2026-12-14 201254" src="https://github.com/user-attachments/assets/b69b67b0-b0d9-4c06-8fea-ef88819f6a85" />

Because of the `if` statement, only students who passed are displayed, and the original student numbers are kept (for example #1, #3, #4), since the number is taken from `i + 1`.

3. **Convert the loops in steps 4 and 5 to `foreach`. Can all parts be converted?**

   Jawaban:
   **Experiment A: both loops converted to foreach**
   ```java
    import java.util.Scanner;

public class ScoreArray05 {
    public static void main(String[] args) {
        int[] finalScores = new int[10];
        Scanner input = new Scanner(System.in);

        int no = 1;
        for (int score : finalScores) {
            System.out.print("Enter the score for student #" + no + ": ");
            score = input.nextInt();
            no++;
        }

        no = 1;
        for (int score : finalScores) {
            String status = (score > 70) ? "PASS" : "FAIL";
            System.out.println("Student #" + no + ": " + score + " (" + status + ")");
            no++;
        }
    }
}
    ```
    !<img width="275" height="160" alt="Screenshot 2026-12-14 201943" src="https://github.com/user-attachments/assets/4928fa71-c691-4d07-b515-b9843929e517" />

**Experiment B: only the display loop converted to foreach**
```java
import java.util.Scanner;

public class ScoreArray05 {
    public static void main(String[] args) {
        int[] finalScores = new int[10];
        Scanner input = new Scanner(System.in);

        for (int i = 0; i < finalScores.length; i++) {
            System.out.print("Enter the score for student #" + (i + 1) + ": ");
            finalScores[i] = input.nextInt();
        }

        int no = 1;
        for (int score : finalScores) {
            String status = (score > 70) ? "PASS" : "FAIL";
            System.out.println("Student #" + no + ": " + score + " (" + status + ")");
            no++;
        }
    }
}
```

!<img width="296" height="130" alt="Screenshot 2026-12-14 202254" src="https://github.com/user-attachments/assets/4b7aea94-b9fb-48f5-ad42-3fade2642c35" />

4. **Display the number of students who passed and failed.**

   Jawaban + kode:
```java
   import java.util.Scanner;

public class ScoreArray05 {
    public static void main(String[] args) {
        int[] finalScores = new int[10];
        Scanner input = new Scanner(System.in);

        for (int i = 0; i < finalScores.length; i++) {
            System.out.print("Enter the score for student #" + (i + 1) + ": ");
            finalScores[i] = input.nextInt();
        }

        int passCount = 0;
        int failCount = 0;

        for (int i = 0; i < finalScores.length; i++) {
            String status;
            if (finalScores[i] > 70) {
                status = "PASS";
                passCount++;
            } else {
                status = "FAIL";
                failCount++;
            }
            System.out.println("Student #" + (i + 1) + ": " + finalScores[i] + " (" + status + ")");
        }

        System.out.println("Number of students who passed: " + passCount);
        System.out.println("Number of students who failed: " + failCount);
    }
}
```

!<img width="260" height="128" alt="Screenshot 2026-12-14 202710" src="https://github.com/user-attachments/assets/b1285de0-2dac-4298-9f5f-b4abe9a8c6c5" />

Explanation: two counter variables, `passCount` and `failCount`, are declared and set to 0 before the display loop. Inside the loop, each score is checked with an `if` statement. If the score is greater than 70, the status is set to PASS and `passCount` is increased by 1. Otherwise, the status is set to FAIL and `failCount` is increased by 1. After the loop finishes, both counters are displayed. With the sample data (85, 60, 72, 90, 45, 78, 66, 95, 50, 71), 6 students passed and 4 students failed

## 3.3: PERCOBAAN 3 – TOTAL, AVERAGE, HIGHEST AND LOWEST SCORES

**File:** `AverageScoreArray05.java`
### Kode Program

```java
import java.util.Scanner;

public class AverageScoreArray05 {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Enter the number of students: ");
        int numberOfStudents = scanner.nextInt();
        int[] studentScores = new int[numberOfStudents];

        int total = 0;
        for (int i = 0; i < studentScores.length; i++) {
            System.out.print("Enter the score for student #" + (i + 1) + ": ");
            studentScores[i] = scanner.nextInt();
            total += studentScores[i];
        }

        int highest = studentScores[0];
        int lowest = studentScores[0];
        for (int i = 1; i < studentScores.length; i++) {
            if (studentScores[i] > highest) {
                highest = studentScores[i];
            }
            if (studentScores[i] < lowest) {
                lowest = studentScores[i];
            }
        }

        double average = (double) total / studentScores.length;
        System.out.println("Total score: " + total);
        System.out.println("Average score: " + average);
        System.out.println("Highest score: " + highest);
        System.out.println("Lowest score: " + lowest);

        scanner.close();
    }
}
```

### Hasil Output

!<img width="256" height="136" alt="Screenshot 2026-12-14 203340" src="https://github.com/user-attachments/assets/8a1c645d-a75e-4d14-836e-13f9bac8e213" />


### Jawaban Pertanyaan

1. **Display the number of students who passed (> 70).**

   Jawaban + kode:
       ```java
     import java.util.Scanner;

public class AverageScoreArray05 {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Enter the number of students: ");
        int numberOfStudents = scanner.nextInt();
        int[] studentScores = new int[numberOfStudents];

        int passCount = 0;
        int total = 0;
        for (int i = 0; i < studentScores.length; i++) {
            System.out.print("Enter the score for student #" + (i + 1) + ": ");
            studentScores[i] = scanner.nextInt();
            total += studentScores[i];
        if (studentScores[i] > 70) {
            passCount++;
        }
    }

        int highest = studentScores[0];
        int lowest = studentScores[0];
        for (int i = 1; i < studentScores.length; i++) {
            if (studentScores[i] > highest) {
                highest = studentScores[i];
            }
            if (studentScores[i] < lowest) {
                lowest = studentScores[i];
            }
        }

        double average = (double) total / studentScores.length;
        System.out.println("Total score: " + total);
        System.out.println("Average score: " + average);
        System.out.println("Highest score: " + highest);
        System.out.println("Lowest score: " + lowest);

        System.out.println("Number of students who passed: " + passCount);
        scanner.close();
    }
}
        ```
   !<img width="280" height="131" alt="Screenshot 2026-12-14 204359" src="https://github.com/user-attachments/assets/3a9d7ff8-392c-4804-b667-26029ea16912" />

Explanation: a counter variable `passCount` is declared with the initial value 0. Inside the loop that reads the scores, an `if (studentScores[i] > 70)` statement checks each score right after it is entered. If the score is greater than 70, `passCount` is increased by 1. After the loop finishes, the program displays the value of `passCount`. With the sample data (85, 60, 72, 90, 45, 78, 66, 95, 50, 71), 6 students passed.

2.. **Accept the number of array elements from user input.**

   Jawaban + kode:
   ```java
    import java.util.Scanner;

public class AverageScoreArray05 {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Enter the number of students: ");
        int numberOfStudents = scanner.nextInt();
        int[] studentScores = new int[numberOfStudents];

        int passCount = 0;
        int total = 0;
        for (int i = 0; i < studentScores.length; i++) {
            System.out.print("Enter the score for student #" + (i + 1) + ": ");
            studentScores[i] = scanner.nextInt();
            total += studentScores[i];
        if (studentScores[i] > 70) {
            passCount++;
        }
    }

        int highest = studentScores[0];
        int lowest = studentScores[0];
        for (int i = 1; i < studentScores.length; i++) {
            if (studentScores[i] > highest) {
                highest = studentScores[i];
            }
            if (studentScores[i] < lowest) {
                lowest = studentScores[i];
            }
        }

        double average = (double) total / studentScores.length;
        System.out.println("Total score: " + total);
        System.out.println("Average score: " + average);
        System.out.println("Highest score: " + highest);
        System.out.println("Lowest score: " + lowest);

        System.out.println("Number of students who passed: " + passCount);
        scanner.close();
    }
}
```
!<img width="271" height="131" alt="Screenshot 2026-12-14 204730" src="https://github.com/user-attachments/assets/af95f226-e9dd-41cb-af0f-9ee6831afc7a" />

Explanation: the program first asks the user for the number of students and stores it in the variable `numberOfStudents`. The array is then created with that size using `new int[numberOfStudents]`, so its capacity is no longer fixed at 10. All of the loops and calculations use `studentScores.length` instead of the number 10, so they automatically follow the size entered by the user. This is why the total, average, highest value, and lowest value are still calculated correctly for any number of students. For example, with 5 students and the scores 80, 65, 90, 55, 75, the program displays a total of 365, an average of 73.0, a highest score of 90, and a lowest score of 55.

3. **Why use `(double) total / studentScores.length` instead of `total / studentScores.length`?**

   Jawaban:    Explanation: both `total` and `studentScores.length` are of type `int`, so `total / studentScores.length` is an **integer division**. Java discards the decimal part (it does not round), so the result loses its fractional value before it is ever stored in the `double` variable `average`. For example, with a total of 712 and 10 students, `712 / 10` gives `71`, which is then stored as `71.0`, not `71.2`.

Using `(double) total / studentScores.length` fixes this. The cast `(double) total` converts `total` into a `double` first. Because one operand is now a `double`, Java automatically promotes the other operand (`studentScores.length`) to `double` as well, so the division becomes a **decimal division** and gives the accurate result `71.2`.
 Note that the cast must be placed **before** the division. Writing `(double) (total / studentScores.length)` is still wrong, because the integer division has already happened inside the parentheses.

## 3.4: PERCOBAAN 4 – SIMPLE SEARCHING AND SORTING

### Part A – Linear Search

**File:** `ScoreSearch05.java`

```java
public class ScoreSearch05 {
    public static void main(String[] args) {
        int[] scores = {78, 65, 90, 55, 88, 72};
        int key = 90;
        boolean found = false;

        for (int i = 0; i < scores.length; i++) {
            if (scores[i] == key) {
                System.out.println("Score " + key + " was found at index " + i);
                found = true;
                break;
            }
        }
        if (!found) {
            System.out.println("Score " + key + " was not found.");
        }
    }
}
```

!<img width="304" height="134" alt="Screenshot 2026-12-14 205600" src="https://github.com/user-attachments/assets/ec042400-b517-4a6a-a338-bae204de1d4a" />

### Part B – Bubble Sort

**File:** `ScoreSort05.java`

```java
import java.util.Arrays;

public class ScoreSort05 {
    public static void main(String[] args) {
        int[] scores = {78, 65, 90, 55, 88, 72};

        for (int i = 0; i < scores.length - 1; i++) {
            for (int j = 0; j < scores.length - 1 - i; j++) {
                if (scores[j] > scores[j + 1]) {
                    int temp = scores[j];
                    scores[j] = scores[j + 1];
                    scores[j + 1] = temp;
                }
            }
        }
        System.out.println(Arrays.toString(scores));
    }
}
```

!<img width="258" height="110" alt="Screenshot 2026-12-14 205857" src="https://github.com/user-attachments/assets/6c6aaefe-fdab-4fcf-a8a8-88e7c3b23f67" />

### Jawaban Pertanyaan

1. **Meaning of the `break;` statement in Part A.**

   Jawaban: `break;` immediately terminates the loop that contains it. In Part A, once `scores[i] == key` is true, the program has already found what it is looking for, so there is no reason to keep checking the remaining elements. Without `break`, the loop would continue to the end of the array, which wastes time and, if the key appears more than once, would print a message for every occurrence instead of only the first one. With `break`, the search stops at the first match (for `key = 90`, it stops at index 2 and never checks 55, 88, and 72)

2. **Accept the array size, contents, and key from user input, then print the index.**

   Jawaban + kode:
   ```java
   import java.util.Scanner;

   public class ScoreSearchInput05 {
       public static void main(String[] args) {
           Scanner input = new Scanner(System.in);

           System.out.print("Enter the number of scores: ");
           int n = input.nextInt();
           int[] scores = new int[n];

           for (int i = 0; i < scores.length; i++) {
               System.out.print("Enter score #" + (i + 1) + ": ");
               scores[i] = input.nextInt();
           }

           System.out.print("Enter the score to search for: ");
           int key = input.nextInt();
           boolean found = false;

           for (int i = 0; i < scores.length; i++) {
               if (scores[i] == key) {
                   System.out.println("Score " + key + " was found at index " + i);
                   found = true;
                   break;
               }
           }
           if (!found) {
               System.out.println("Score " + key + " was not found.");
           }
       }
   }
   ```
Explanation: the program first reads the number of elements `n` and creates the array with `new int[n]`, so its size is decided by the user. The first loop fills the array, then the user enters the `key`. The second loop is the same linear search as before, comparing each element with `key` and printing the index of the first match. Because the loop uses `scores.length`, it works for any array size.

3. **Display a more informative message when the key is not found.**

   Jawaban + kode:
   ```java
   import java.util.Arrays;
   import java.util.Scanner;

   public class ScoreSearchInfo05 {
       public static void main(String[] args) {
           Scanner input = new Scanner(System.in);

           System.out.print("Enter the number of scores: ");
           int n = input.nextInt();
           int[] scores = new int[n];

           for (int i = 0; i < scores.length; i++) {
               System.out.print("Enter score #" + (i + 1) + ": ");
               scores[i] = input.nextInt();
           }

           System.out.print("Enter the score to search for: ");
           int key = input.nextInt();
           boolean found = false;

           for (int i = 0; i < scores.length; i++) {
               if (scores[i] == key) {
                   System.out.println("Score " + key + " was found at index " + i
                           + " (student #" + (i + 1) + ").");
                   found = true;
                   break;
               }
           }
           if (!found) {
               System.out.println("The value you are looking for was not found.");
               System.out.println("Searched value : " + key);
               System.out.println("Data checked   : " + Arrays.toString(scores));
               System.out.println("Total elements : " + scores.length);
           }
       }
   }
   ```
Explanation: the `found` flag stays `false` if the loop finishes without any match. In that case the program prints more than a simple "not found" line: the value that was searched for, the full array that was checked, and the number of elements. This helps the user see whether they typed the wrong value or searched in the wrong data.

4. **Explain step by step how bubble sort works using `{78, 65, 90, 55, 88, 72}`.**

Explanation: bubble sort repeatedly compares two **adjacent** elements (`scores[j]` and `scores[j + 1]`) and swaps them if the left one is larger. After each pass, the largest remaining value "bubbles up" to its final position at the end of the array. The outer loop (`i`) counts the passes, and the inner loop (`j`) does the comparisons. The inner loop stops at `scores.length - 1 - i` because the last `i` elements are already sorted.

   Test data: `{78, 65, 90, 55, 88, 72}`

   **Pass 1 (i = 0, j = 0 to 4)**

   | j | Compare | Swap? | Array after |
   |---|---------|-------|-------------|
   | 0 | 78 > 65 | Yes | 65, 78, 90, 55, 88, 72 |
   | 1 | 78 > 90 | No  | 65, 78, 90, 55, 88, 72 |
   | 2 | 90 > 55 | Yes | 65, 78, 55, 90, 88, 72 |
   | 3 | 90 > 88 | Yes | 65, 78, 55, 88, 90, 72 |
   | 4 | 90 > 72 | Yes | 65, 78, 55, 88, 72, **90** |

     **Pass 2 (i = 1, j = 0 to 3)**

   | j | Compare | Swap? | Array after |
   |---|---------|-------|-------------|
   | 0 | 65 > 78 | No  | 65, 78, 55, 88, 72, 90 |
   | 1 | 78 > 55 | Yes | 65, 55, 78, 88, 72, 90 |
   | 2 | 78 > 88 | No  | 65, 55, 78, 88, 72, 90 |
   | 3 | 88 > 72 | Yes | 65, 55, 78, 72, **88, 90** |

   **Pass 3 (i = 2, j = 0 to 2)**

   | j | Compare | Swap? | Array after |
   |---|---------|-------|-------------|
   | 0 | 65 > 55 | Yes | 55, 65, 78, 72, 88, 90 |
   | 1 | 65 > 78 | No  | 55, 65, 78, 72, 88, 90 |
   | 2 | 78 > 72 | Yes | 55, 65, 72, **78, 88, 90** |

**Pass 4 (i = 3, j = 0 to 1):** 55 > 65 is false and 65 > 72 is false, so there are no swaps.

**Pass 5 (i = 4, j = 0):** 55 > 65 is false, so there are no swaps.

Final result: `[55, 65, 72, 78, 88, 90]`. The outer loop runs `length - 1 = 5` times because once 5 elements are in place, the last one is automatically in the right position. The three lines `temp = scores[j]; scores[j] = scores[j + 1]; scores[j + 1] = temp;` perform the swap, and the temporary variable `temp` is needed so that one value is not overwritten before it is copied.

5. **Modify Part B to sort in descending order.**

   Jawaban + kode:

   ```java
   import java.util.Arrays;

   public class ScoreSortDesc05 {
       public static void main(String[] args) {
           int[] scores = {78, 65, 90, 55, 88, 72};

           for (int i = 0; i < scores.length - 1; i++) {
               for (int j = 0; j < scores.length - 1 - i; j++) {
                   if (scores[j] < scores[j + 1]) {   // changed from > to <
                       int temp = scores[j];
                       scores[j] = scores[j + 1];
                       scores[j + 1] = temp;
                   }
               }
           }
           System.out.println(Arrays.toString(scores));
       }
   }
   ```
Explanation: the only change is the comparison operator in the `if` condition, from `>` to `<`. Now two adjacent elements are swapped when the left one is **smaller** than the right one, so the smallest value bubbles to the end of the array in each pass instead of the largest. Output: `[90, 88, 78, 72, 65, 55]`.
   

## 4: TUGAS 1 – MANAGING STUDENT SCORES

### Deskripsi Tugas

Program menyimpan dan mengelola nilai mahasiswa dengan fitur: input jumlah nilai, input tiap nilai, hitung rata-rata, tampilkan nilai tertinggi dan terendah, serta tampilkan semua nilai beserta status PASS / FAIL.

### Kode Program

```java
import java.util.Scanner;

public class StudentScores05 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        // Enter the number of scores (must be at least 1)
        int n;
        do {
            System.out.print("Enter the number of students: ");
            n = input.nextInt();
            if (n < 1) {
                System.out.println("The number of students must be at least 1.");
            }
        } while (n < 1);

        int[] scores = new int[n];
        int total = 0;

        // Enter each score one by one
        for (int i = 0; i < scores.length; i++) {
            System.out.print("Enter the score for student #" + (i + 1) + ": ");
            scores[i] = input.nextInt();
            total += scores[i];
        }

        // Average
        double average = (double) total / scores.length;

        // Highest and lowest
        int highest = scores[0];
        int lowest = scores[0];
        for (int i = 1; i < scores.length; i++) {
            if (scores[i] > highest) highest = scores[i];
            if (scores[i] < lowest) lowest = scores[i];
        }

        // Display all scores with PASS / FAIL status
        System.out.println();
        System.out.println("===== STUDENT SCORES =====");
        for (int i = 0; i < scores.length; i++) {
            String status = (scores[i] > 70) ? "PASS" : "FAIL";
            System.out.println("Student #" + (i + 1) + ": " + scores[i] + " (" + status + ")");
        }

        System.out.println();
        System.out.println("Total score   : " + total);
        System.out.println("Average       : " + average);
        System.out.println("Highest score : " + highest);
        System.out.println("Lowest score  : " + lowest);
    }
}
```

### Hasil Output

!<img width="256" height="176" alt="Screenshot 2026-12-14 211414" src="https://github.com/user-attachments/assets/19a785e4-0111-4d68-96ba-f861b388db23" />

Explanation: the program first asks for the number of students and repeats the question until the value is at least 1 (an array of size 0 would make `scores[0]` fail later). The array is created with `new int[n]`, so its size follows the user's input. The first loop fills the array and accumulates `total` at the same time. The average uses `(double) total / scores.length` so the decimal part is kept. The highest and lowest values are found by starting with `scores[0]` and comparing it with the remaining elements. The last loop displays every score with its status: `PASS` if the score is greater than 70, otherwise `FAIL`.

## 5: TUGAS 2 – CAMPUS CAFÉ ORDERING APPLICATION

### Deskripsi Tugas

Program mengelola pesanan kafe kampus dengan fitur: pencarian menu (linear search), pemesanan dengan validasi menu dan array pesanan terpisah, perhitungan total biaya, serta tampilan daftar pesanan yang rapi.

### Kode Program

```java
import java.util.Scanner;

public class CafeOrder05 {

    // Linear search: returns the index of the item, or -1 if not found
    static int searchMenu(String[] menu, String name) {
        for (int i = 0; i < menu.length; i++) {
            if (menu[i].equalsIgnoreCase(name)) {
                return i;
            }
        }
        return -1;
    }

    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        String[] menu = {"Fried Rice", "Fried Noodles", "Toast", "French Fries",
                         "Pulled Tea", "Cappuccino", "Chocolate Ice"};
        int[] prices = {15000, 13000, 10000, 12000, 8000, 18000, 20000};

        // Display the menu
        System.out.println("===== CAMPUS CAFE MENU =====");
        for (int i = 0; i < menu.length; i++) {
            System.out.printf("%-15s Rp %,d%n", menu[i], prices[i]);
        }

        // Part 1: menu search feature
        System.out.println();
        System.out.println("--- Menu Search (type 'done' to continue to ordering) ---");
        while (true) {
            System.out.print("Search menu: ");
            String keyword = input.nextLine().trim();
            if (keyword.equalsIgnoreCase("done")) {
                break;
            }
            int index = searchMenu(menu, keyword);
            if (index != -1) {
                System.out.printf("%s is available. Price: Rp %,d%n", menu[index], prices[index]);
            } else {
                System.out.println("Sorry, \"" + keyword + "\" is not available on the menu.");
            }
        }

        // Part 2: ordering feature
        System.out.println();
        int count;
        do {
            System.out.print("How many items do you want to order? ");
            count = Integer.parseInt(input.nextLine().trim());
            if (count < 1) {
                System.out.println("The number of items must be at least 1.");
            }
        } while (count < 1);

        String[] orders = new String[count];   // separate array for ordered items
        int total = 0;

        for (int i = 0; i < orders.length; i++) {
            int index;
            do {
                System.out.print("Enter menu name for item #" + (i + 1) + ": ");
                String name = input.nextLine().trim();
                index = searchMenu(menu, name);   // validation using linear search
                if (index == -1) {
                    System.out.println("Menu \"" + name + "\" is not available. Please try again.");
                }
            } while (index == -1);

            orders[i] = menu[index];
            total += prices[index];
        }

        // Part 3: display the order list and total cost
        System.out.println();
        System.out.println("========== ORDER LIST ==========");
        for (int i = 0; i < orders.length; i++) {
            int index = searchMenu(menu, orders[i]);
            System.out.printf("%2d. %-15s Rp %,10d%n", (i + 1), orders[i], prices[index]);
        }
        System.out.println("--------------------------------");
        System.out.printf("%-19s Rp %,10d%n", "TOTAL", total);
        System.out.println("================================");
    }
}
```

### Hasil Output

!<img width="368" height="306" alt="Screenshot 2026-12-14 211915" src="https://github.com/user-attachments/assets/c0cd2991-0a00-4389-98a4-b79721f3790c" />

## 6: KESIMPULAN

In this lab, I learned how to use one-dimensional arrays in Java to store and process data of the same type, including declaring them, accessing elements by index, and using `.length` and loops (`for`, foreach, and `Arrays.toString()`).

I applied arrays to calculate the total, average, highest, and lowest values, and to determine PASS/FAIL status. I also practiced linear search and bubble sort, and combined everything in two programs: a student score manager and a campus café ordering application. Overall, arrays are a fundamental way to organize data, and loops, searching, and sorting are the core techniques for processing it.
