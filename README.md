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
4. Students are able to apply simple searching and sorting algorithms to one-dimensional arrays.
5. Students are able to apply one-dimensional arrays to solve case studies relevant to campus life and everyday situations.

## 2: PERCOBAAN 1 – DECLARING, INITIALIZING, FILLING, AND DISPLAYING ARRAY ELEMENTS

**File:** `NumberArray05.java`

### Langkah Kerja

(tulis langkah yang kamu lakukan)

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

   Jawaban:

2. **Initialize the array elements at the same time the array is declared.**

   Jawaban + kode:

3. **Output and meaning of `numbers[i] + ", doubled = " + (numbers[i] * 2)`.**

   Jawaban:

4. **Output if the loop condition is changed to `i <= 4`. Why?**

   Jawaban:

5. **Difference between `for`, `foreach`, and `Arrays.toString()`. When to use each?**

   Jawaban:

## 3: PERCOBAAN 2 – SIAKAD CASE STUDY: STUDENT SCORES AND PASS/FAIL STATUS

**File:** `ScoreArray05.java`

### Langkah Kerja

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
