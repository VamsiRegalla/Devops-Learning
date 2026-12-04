# Linux Process Management

## 1. Introduction

A process is a program that is currently running in the operating system.

Whenever we execute a command or launch an application, the operating system creates a process to execute it.

Linux manages multiple processes simultaneously and assigns each process a unique Process ID (PID).

Process management is important in DevOps because applications, web servers, databases and background services all run as processes.

## 2. Understanding Programs and Processes

**Program:**

A program is a set of instructions stored in a file.

Example: A Python script named `app.py`.

**Process:**

A process is an executing instance of a program.

For example, when we execute:

```bash
python3 app.py
```

Linux creates a process to run the Python program.

Important terms:

- PID: Unique Process ID assigned to a process.
- PPID: Parent Process ID.
- CPU: Processing resources used by a process.
- Memory: RAM used by a process.
- Foreground process: Runs in the current terminal session.
- Background process: Runs without occupying the terminal.

## 3. Viewing Running Processes

### 3.1 ps Command

The `ps` command displays information about running processes.

```bash
ps
```

Displays processes associated with the current terminal.

```bash
ps aux
```

Displays a detailed list of running processes across the system.

Important options:

- `a` – Displays processes associated with terminals for all users.
- `u` – Displays user-oriented process information.
- `x` – Includes processes without an associated terminal.

### 3.2 Understanding ps aux Output

Common columns:

| Column | Meaning |
|---|---|
| USER | User who owns the process |
| PID | Process ID |
| %CPU | CPU usage |
| %MEM | Memory usage |
| VSZ | Virtual memory size |
| RSS | Resident memory size |
| TTY | Controlling terminal |
| STAT | Process state |
| START | Process start time |
| TIME | CPU time used |
| COMMAND | Command that started the process |

### 3.3 Searching for a Specific Process

```bash
ps aux | grep nginx
```

Searches the process listing for entries containing `nginx`.

The pipe symbol `|` sends the output of one command as input to another command.

Another option:

```bash
pgrep nginx
```

Displays the PIDs of processes matching `nginx`.

## 4. Understanding Foreground and Background Processes

### Foreground Process

A foreground process occupies the terminal while it runs.

Example:

```bash
sleep 100
```

The command waits for 100 seconds and keeps the terminal occupied.

### Background Process

A background process runs without occupying the terminal.

```bash
sleep 100 &
```

The `&` symbol starts the command in the background.

The terminal becomes available for other commands.

### Viewing Background Jobs

```bash
jobs
```

Displays background jobs started from the current shell.

## 5. Process Monitoring Using top

The `top` command provides a real-time view of system processes and resource usage.

```bash
top
```

It displays:

- CPU usage.
- Memory usage.
- Running processes.
- Process IDs.
- User information.
- Process resource consumption.

Useful keys inside `top`:

- `q` – Quit.
- `P` – Sort by CPU usage.
- `M` – Sort by memory usage.
- `k` – Send a signal to a process.

## 6. Terminating Processes Using kill

Sometimes an application becomes unresponsive or consumes excessive resources. Linux provides the `kill` command to send signals to processes.

### 6.1 Normal Termination

```bash
kill PID
```

Sends the default `SIGTERM` signal to the process.

`SIGTERM` requests that the process terminate gracefully.

Example:

```bash
kill 1234
```

Terminates the process with PID `1234`, if permitted and if it responds to the signal.

### 6.2 Forceful Termination

```bash
kill -9 PID
```

Sends the `SIGKILL` signal.

`SIGKILL` immediately terminates the process and cannot be caught or ignored by the process.

Use it only when normal termination does not work.

### Important Signals

| Signal | Number | Purpose |
|---|---:|---|
| SIGTERM | 15 | Requests graceful termination |
| SIGKILL | 9 | Forces immediate termination |
| SIGSTOP | 19 | Stops a process |
| SIGCONT | 18 | Resumes a stopped process |

## 7. Practical Exercise: Managing a Process

### Step 1: Start a Process

```bash
sleep 300 &
```

Starts a background process that waits for 300 seconds.

### Step 2: Find Its PID

```bash
pgrep sleep
```

Displays the PID of the running sleep process.

### Step 3: Inspect the Process

```bash
ps aux | grep sleep
```

Displays information about the sleep process.

### Step 4: Monitor Processes

```bash
top
```

Observe the running processes and resource usage.

Press `q` to exit.

### Step 5: Terminate the Process

Use the PID obtained earlier:

```bash
kill PID
```

Replace `PID` with the actual process ID.

### Step 6: Verify Termination

```bash
pgrep sleep
```

If the process has terminated, this command should not display its PID.

## 8. Real-World DevOps Applications

Process management is useful for:

- Monitoring application processes on servers.
- Identifying applications consuming excessive CPU or memory.
- Troubleshooting unresponsive applications.
- Managing background tasks.
- Checking whether web servers and databases are running.
- Terminating unwanted processes.

## 9. Key Learnings

- Difference between a program and a process.
- Understanding PID and PPID.
- Viewing processes using `ps`.
- Searching processes using `grep` and `pgrep`.
- Understanding foreground and background processes.
- Managing background jobs using `jobs`.
- Monitoring processes using `top`.
- Terminating processes using `kill`, SIGTERM and SIGKILL.