<img width="308" height="242" alt="Screenshot 2026-12-14 193435" src="https://github.com/user-attachments/assets/48432b63-7740-4f23-bf10-2bad40e554ba" />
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

   Jawaban:<img width="308" height="242" alt="Screenshot 2026-12-14 193435" src="https://github.com/user-attachments/assets/b4da10d1-54a6-4e8b-9db8-c413862561e6" />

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

   <img width="308" height="242" alt="Screenshot 2026-12-14 193435" src="https://github.com/user-attachments/assets/dd1e8661-3479-4838-a5ea-bf6e7c1417f8" />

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

```java
// tempel kode ScoreArray05.java di sini
```

### Hasil Output

![Output Percobaan 2](images/percobaan2.png)

### Jawaban Pertanyaan

1. **Meaning of the condition `i < finalScores.length`.**

   Jawaban:

2. **Display only students who passed (score > 70) and explain the program flow.**

   Jawaban + kode:

3. **Convert the loops in steps 4 and 5 to `foreach`. Can all parts be converted?**

   Jawaban:

4. **Display the number of students who passed and failed.**

   Jawaban + kode:

## 4: PERCOBAAN 3 – TOTAL, AVERAGE, HIGHEST AND LOWEST SCORES

**File:** `AverageScoreArray05.java`

### Langkah Kerja

### Kode Program

```java
// tempel kode AverageScoreArray05.java di sini
```

### Hasil Output

![Output Percobaan 3](images/percobaan3.png)

### Jawaban Pertanyaan

1. **Display the number of students who passed (> 70).**

   Jawaban + kode:

2. **Accept the number of array elements from user input.**

   Jawaban + kode:

3. **Why use `(double) total / studentScores.length` instead of `total / studentScores.length`?**

   Jawaban:

## 5: PERCOBAAN 4 – SIMPLE SEARCHING AND SORTING

### Part A – Linear Search

**File:** `ScoreSearch05.java`

```java
// tempel kode ScoreSearch05.java di sini
```

![Output Linear Search](images/percobaan4a.png)

### Part B – Bubble Sort

**File:** `ScoreSort05.java`

```java
// tempel kode ScoreSort05.java di sini
```

![Output Bubble Sort](images/percobaan4b.png)

### Jawaban Pertanyaan

1. **Meaning of the `break;` statement in Part A.**

   Jawaban:

2. **Accept the array size, contents, and key from user input, then print the index.**

   Jawaban + kode:

3. **Display a more informative message when the key is not found.**

   Jawaban + kode:

4. **Explain step by step how bubble sort works using `{78, 65, 90, 55, 88, 72}`.**

   | Pass | Kondisi Array |
   |------|---------------|
   | Awal | 78, 65, 90, 55, 88, 72 |
   | 1 | |
   | 2 | |
   | 3 | |
   | 4 | |
   | 5 | |

5. **Modify Part B to sort in descending order.**

   Jawaban + kode:

## 6: TUGAS 1 – MANAGING STUDENT SCORES

### Deskripsi Tugas

Program menyimpan dan mengelola nilai mahasiswa dengan fitur: input jumlah nilai, input tiap nilai, hitung rata-rata, tampilkan nilai tertinggi dan terendah, serta tampilkan semua nilai beserta status PASS / FAIL.

### Kode Program

```java
// tempel kode Tugas 1 di sini
```

### Hasil Output

![Output Tugas 1](images/tugas1.png)

## 7: TUGAS 2 – CAMPUS CAFÉ ORDERING APPLICATION

### Deskripsi Tugas

Program mengelola pesanan kafe kampus dengan fitur: pencarian menu (linear search), pemesanan dengan validasi menu dan array pesanan terpisah, perhitungan total biaya, serta tampilan daftar pesanan yang rapi.

### Kode Program

```java
// tempel kode Tugas 2 di sini
```

### Hasil Output

![Output Tugas 2](images/tugas2.png)

## 8: KESIMPULAN

(tulis 3–5 kalimat tentang apa yang kamu pelajari dari jobsheet ini)
