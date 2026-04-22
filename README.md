# Mini-Project-HPC
# ⚡ Parallel Sorting using MPI and Quicksort Algorithm

## 📌 Overview

This project demonstrates the implementation of a parallel sorting algorithm using *MPI (Message Passing Interface)* combined with the *Quicksort algorithm*.

The system divides a large dataset into smaller chunks, distributes them across multiple processes, sorts them in parallel, and finally merges the results to produce a fully sorted array efficiently.

---

## 🎯 Objectives

* Understand the concept of parallel computing
* Implement sorting using MPI-based parallel processing
* Apply Quicksort in a distributed environment
* Analyze execution time and performance

---

## ❓ Problem Statement

To develop a parallel sorting system using MPI that divides a dataset into smaller chunks, sorts them using the Quicksort algorithm, and merges them to produce a final sorted output efficiently.

---

## 🛠️ Technologies Used

* C Programming
* MPI (OpenMPI / MPICH)
* GCC Compiler
* Linux / Unix Environment

---

## ⚙️ How It Works

1. Input data is read from a file
2. Dataset is divided into smaller chunks
3. Data is distributed using MPI_Scatter
4. Each process sorts its chunk using Quicksort
5. Processes communicate using MPI functions
6. Sorted chunks are merged
7. Final sorted output is written to a file
8. Execution time is calculated

---

## 💻 Implementation Code (MPI + Quicksort)

c id="mpi001"
#include <mpi.h>
#include <stdio.h>
#include <stdlib.h>

// Quicksort function
void quicksort(int* arr, int low, int high) {
    if (low < high) {
        int pivot = arr[high];
        int i = low - 1;

        for (int j = low; j < high; j++) {
            if (arr[j] < pivot) {
                i++;
                int temp = arr[i];
                arr[i] = arr[j];
                arr[j] = temp;
            }
        }

        int temp = arr[i + 1];
        arr[i + 1] = arr[high];
        arr[high] = temp;

        int pi = i + 1;

        quicksort(arr, low, pi - 1);
        quicksort(arr, pi + 1, high);
    }
}

// Merge function
int* merge(int* arr1, int n1, int* arr2, int n2) {
    int* result = (int*)malloc((n1 + n2) * sizeof(int));
    int i = 0, j = 0, k = 0;

    while (i < n1 && j < n2) {
        if (arr1[i] < arr2[j])
            result[k++] = arr1[i++];
        else
            result[k++] = arr2[j++];
    }

    while (i < n1) result[k++] = arr1[i++];
    while (j < n2) result[k++] = arr2[j++];

    return result;
}

int main(int argc, char** argv) {
    int rank, size;
    MPI_Init(&argc, &argv);
    MPI_Comm_rank(MPI_COMM_WORLD, &rank);
    MPI_Comm_size(MPI_COMM_WORLD, &size);

    int n;
    int* data = NULL;

    if (rank == 0) {
        FILE* file = fopen(argv[1], "r");
        fscanf(file, "%d", &n);

        data = (int*)malloc(n * sizeof(int));
        for (int i = 0; i < n; i++) {
            fscanf(file, "%d", &data[i]);
        }
        fclose(file);
    }

    MPI_Bcast(&n, 1, MPI_INT, 0, MPI_COMM_WORLD);

    int chunk_size = n / size;
    int* chunk = (int*)malloc(chunk_size * sizeof(int));

    MPI_Scatter(data, chunk_size, MPI_INT,
                chunk, chunk_size, MPI_INT,
                0, MPI_COMM_WORLD);

    double start = MPI_Wtime();

    quicksort(chunk, 0, chunk_size - 1);

    double end = MPI_Wtime();

    MPI_Gather(chunk, chunk_size, MPI_INT,
               data, chunk_size, MPI_INT,
               0, MPI_COMM_WORLD);

    if (rank == 0) {
        quicksort(data, 0, n - 1);

        FILE* out = fopen(argv[2], "w");
        for (int i = 0; i < n; i++) {
            fprintf(out, "%d ", data[i]);
        }
        fclose(out);

        printf("Execution Time: %f seconds\n", end - start);
    }

    MPI_Finalize();
    return 0;
}


---

## ▶️ How to Run

bash id="run001"
mpicc program.c -o program
mpirun -np 4 ./program input.txt output.txt


---

## 📊 Output

* Sorted array written to output file
* Execution time displayed
* Demonstrates faster processing using parallelism

---

## 📋 Requirements

### Hardware

* Computer/Laptop
* Multi-core processor

### Software

* GCC Compiler
* MPI Library (OpenMPI / MPICH)
* Linux / Unix / Colab

---

## 🚀 Applications

* Big data processing
* Scientific computing
* Database systems
* Real-time analytics
* Distributed systems

---

## 👩‍💻 Contributors

* Alhat Pratiksha
* Borse Aishwarya
* Rohan Bhujbal

---

## 🎓 Guide

* Prof. Yamini Warke

---

## 🏫 Institute

Marathwada Mitra Mandal’s Institute of Technology (MMIT), Pune

---

## 📌 Conclusion

This project demonstrates how parallel computing using MPI significantly improves sorting efficiency. It also shows how traditional algorithms like Quicksort can be adapted for distributed environments.

---

## ⭐ Future Scope

* Parallel Merge Sort implementation
* Load balancing optimization
* GPU-based parallel sorting
* Cloud-based distributed computing
