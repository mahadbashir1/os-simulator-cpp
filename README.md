# Multi-Functional OS Simulator

A comprehensive C++ based Operating System simulator that provides a command-line interface with various functionalities, simulated resource management, multi-threading capabilities, and different operational modes (User & Kernel).

## Features

- **Dual Boot Modes**: 
  - **User Mode**: Pre-configured resource limits.
  - **Kernel Mode**: Custom user-defined resource limits (RAM, Hard Disk, Cores).
- **Simulated Resource Management**: Tracks memory allocation for each spawned task and prevents execution if simulated RAM limits are exceeded.
- **Multitasking**: Uses pthreads and process forking to run multiple utilities concurrently without halting the main OS shell.
- **Task Manager**: Displays active tasks and their memory consumption. Ability to free memory resources.
- **Integrated Utilities**:
  - `Calendar`: View system calendar.
  - `Calculator`: A basic calculator utility.
  - `Tic Tac Toe`: Play a game of Tic Tac Toe.
  - `Notepad`: A simple text editor.
  - `Stopwatch`: A time-tracking utility.
- **File System Operations**: 
  - Create, Move, Copy, Delete files and directories.
  - Display file contents.
- **System Time**: View current time.

## Project Structure

All source code files are neatly organized inside the `src/` folder:
- `source.cpp`: The main OS simulation program that acts as a shell.
- Additional `.cpp` files: Each file corresponds to a standalone utility (e.g., `calculator.cpp`, `notepad.cpp`) that is compiled and executed dynamically by the main OS.

## Setup Instructions

### Prerequisites
- A C++ Compiler (`g++`) installed on your system.
- This project utilizes Linux-specific system calls (`unistd.h`, `sys/wait.h`, `xdotool`, `gnome-terminal`). It is best run in a **Linux environment** or **Windows Subsystem for Linux (WSL)**.

### Running the Simulator

1. Clone the repository and navigate to the `src` folder:
   ```bash
   cd src
   ```

2. Compile the main OS file:
   ```bash
   g++ source.cpp -o os
   ```

3. Run the OS executable:
   ```bash
   ./os
   ```

## How It Works

1. When you run `./os`, it starts by displaying a loading screen and prompting you for a boot mode.
2. The `Main_Menu()` function serves as the central shell. 
3. Selecting a utility from the menu triggers a multi-threading process:
   - The OS checks if enough simulated memory is available.
   - If memory permits, it allocates memory to the task and increments the active task counter.
   - It `fork()`s a new process and uses `pthread_create` to spawn the utility.
   - The utility function internally calls `system("g++ <utility>.cpp -o <utility>")` to compile the specific standalone C++ program dynamically and then runs it in a separate `gnome-terminal` window.
4. You can multitask by leaving the terminal windows open or close them and free memory using the OS's built-in Task Manager menu.
