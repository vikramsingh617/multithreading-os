# Multithreading OS Simulator

A visual, interactive **Operating System multithreading simulator** built with Python and Tkinter. It demonstrates how an OS manages threads — their states, CPU scheduling, and synchronization with semaphores and monitors — with a real-time graphical interface, making core OS multitasking concepts easy to see and understand.

## ✨ Features

- **Thread management**
  - Create and simulate 1–10 threads (5 by default).
  - Color-coded thread boxes showing each thread's state: **Ready, Running, Blocked, Terminated**.
  - Selectable threading models: **Many-to-One, One-to-Many, Many-to-Many**.
- **CPU scheduling**
  - **Round Robin** (2-second time quantum) and **FCFS**, switchable from the UI.
  - Live CPU display plus a visual Ready Queue.
  - *(SJF / Priority scheduling are mentioned as future work in the original README — not present in the current code.)*
- **Synchronization**
  - **Semaphore** (initial value 2) with `wait()` / `signal()` buttons and a blocked-threads list.
  - **Monitor** with owner-lock mechanism and a lock/unlock indicator showing which thread is inside.
- **GUI visualization (Tkinter)**
  - Real-time simulation loop with Start/Stop control.
  - Separate panels for Thread Pool, CPU Scheduling, Semaphore, and Monitor.
  - Thread animations and state transitions as the simulation runs.

## 🛠️ Tech Stack

- **Language:** Python 3.x
- **GUI:** Tkinter / ttk (standard library — no external dependencies)
- **Concurrency:** Python `threading`, `collections.deque`, `enum`

## 📁 Project Structure

```text
multithreading-os/
├── README.md
└── python code    # Main simulator script (Python source, no .py extension)
```

## 🚀 How to Run

**Prerequisites:** Python 3.x with Tkinter (included with most Python installations).

```bash
# 1. Clone the repository
git clone https://github.com/vikramsingh617/multithreading-os.git
cd multithreading-os

# 2. Run the simulator
python "python code"
```

> Tip: renaming `python code` to `main.py` (or `simulator.py`) would make it easier to run and edit — then simply `python main.py`.

Once the window opens: pick a threading model, scheduling algorithm, and thread count, press **Start**, and use the semaphore `wait()` / `signal()` and monitor controls to watch threads block, unblock, and move through the ready queue.

## 👤 Author

**Vikram Singh**
- GitHub: https://github.com/vikramsingh617
- LinkedIn: http://www.linkedin.com/in/vikramsingh617
