# 🧵 INE5410 - Concurrent Programming (UFSC 2026.1)

This repository contains my studies, implementations, and exercise solutions for the **INE5410** course at the Federal University of Santa Catarina (UFSC).

The goal of this course is to understand the principles of multiprogramming and develop skills to create software that explores concurrent execution safely and efficiently.

---

## 📑 Syllabus

The repository is organized according to the following teaching units:

### 1. Introduction and Fundamentals
* Concepts of Multiprogramming and Multitasking.
* Concurrent vs. Parallel execution.
* Process and thread creation and management (Pthreads/Java).

### 2. Synchronization and Mutual Exclusion
* Shared resources and critical regions.
* Implementation of **Semaphores** and **Monitors**.
* Thread coordination and condition variables.

### 3. Communication and Modeling
* Message passing and communication primitives.
* Object-oriented concurrent programming.
* Introduction to modeling with **Petri Nets**.

### 4. Classical and Advanced Problems
* **Deadlock** management and prevention.
* Readers-Writers, Dining Philosophers, and Producer-Consumer problems.
* Modern concurrent computing models.

---

## 🛠️ Technologies Used
* **Primary Languages:** C (with POSIX Threads libraries) and Java.
* **Tools:** GCC, GDB, Valgrind (for race condition detection).
* **Modeling:** Petri Net modeling software.

---

## 📂 Repository Structure
* `/exercises`: Exercises performed to solidify knowledge.
* `/theory`: Study notes based on Tanenbaum and Rauber references.
* `/practice`: Laboratory practices conducted during class.

---

## 📚 Main Bibliography
* TANENBAUM, Andrew S. *Modern Operating Systems*.
* RAUBER, Thomas; RÜNGER, Gudula. *Parallel Programming for Multicore and Cluster Systems*.

---
> "Understanding concurrency is fundamental to the development of modern high-performance systems."