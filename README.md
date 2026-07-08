# Advanced CLI Task Manager

A robust, object-oriented Command Line Interface (CLI) Task Manager written in **C++**. This application allows users to create, view, complete, and delete tasks. It features data persistence, saving your tasks automatically to a local file so you never lose your progress.

## 🚀 Features

- **Full CRUD Functionality**: Add, Read, Update (complete), and Delete tasks easily.
- **Data Persistence**: Tasks are saved to a `tasks.txt` file automatically using custom serialization and parsed back when the app launches.
- **Task Prioritization**: Categorize tasks into *Low*, *Medium*, or *High* priority levels.
- **Robust Input Handling**: Designed to avoid infinite loops on invalid input types.
- **Clean Interface**: Well-formatted console tables for easy readability.

## 🛠️ Tech Stack & Concepts Used

- **Language**: C++11 (or higher)
- **Object-Oriented Programming (OOP)**: Encapsulation, Classes, and Methods.
- **Standard Template Library (STL)**: Utilizes `std::vector`, `std::string`, and lambda functions with `<algorithm>` (`std::find_if`, `std::remove_if`).
- **File I/O**: `<fstream>` handling for seamless data saving and loading.

## 📦 Getting Started

### Prerequisites
Make sure you have a C++ compiler installed (e.g., `g++` or `clang`).

### Compilation
Open your terminal in the project directory and run:
```bash
g++ -std=c++11 main.cpp -o task_manager
