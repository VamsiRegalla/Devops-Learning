# Linux Services and systemd

## 1. Introduction to Linux Services

A service is a program that runs in the background and provides functionality to other programs or users.

Services are commonly used in Linux servers to perform tasks continuously without requiring a user to start them manually every time.

Examples of Linux services:

- Nginx – Web server.
- SSH – Remote server access.
- Docker – Container management.
- MySQL – Database management.
- Cron – Scheduled task execution.

In DevOps, managing services is important for deploying applications, maintaining servers and troubleshooting system issues.

## 2. Understanding systemd

`systemd` is a system and service manager used by many Linux distributions, including Ubuntu.

It is responsible for:

- Starting system services.
- Managing background services.
- Starting services during system boot.
- Monitoring service states.
- Managing system startup processes.

It generally runs as the first userspace process with PID 1.

Check the process running with PID 1:

```bash
ps -p 1 -o comm=
```

## 3. Understanding systemctl

`systemctl` is the command-line utility used to communicate with systemd and manage services.

### 3.1 Check Service Status

```bash
sudo systemctl status nginx
```

Displays information about the Nginx service.

Important status information:

- Loaded – Whether the service unit file is loaded.
- Active – Whether the service is currently running.
- Enabled – Whether it is configured to start automatically during boot.
- Main PID – Process ID of the main service process.

### 3.2 Start a Service

```bash
sudo systemctl start nginx
```

Starts the Nginx service.

### 3.3 Stop a Service

```bash
sudo systemctl stop nginx
```

Stops the Nginx service.

### 3.4 Restart a Service

```bash
sudo systemctl restart nginx
```

Stops and starts the service again.

This is commonly used after configuration changes that require a restart.

### 3.5 Reload a Service

```bash
sudo systemctl reload nginx
```

Asks the service to reload its configuration without performing a full restart, if the service supports reloading.

### 3.6 Enable a Service

```bash
sudo systemctl enable nginx
```

Configures the service to start automatically during system boot.

### 3.7 Disable a Service

```bash
sudo systemctl disable nginx
```

Prevents the service from being automatically started during system boot.

### 3.8 Check Whether a Service Is Enabled

```bash
systemctl is-enabled nginx
```

Displays whether the service is enabled.

### 3.9 Enable and Start Together

```bash
sudo systemctl enable --now nginx
```

Enables the service for automatic startup and starts it immediately.

## 4. Difference Between start and enable

These commands perform different tasks.

| Command | Purpose |
|---|---|
| `systemctl start nginx` | Starts Nginx now |
| `systemctl enable nginx` | Configures Nginx to start during boot |
| `systemctl enable --now nginx` | Enables and starts Nginx |
| `systemctl stop nginx` | Stops Nginx now |
| `systemctl disable nginx` | Removes automatic startup configuration |

A service can be running without being enabled, or enabled without currently running.

## 5. Listing Services

### List Running Services

```bash
systemctl list-units --type=service
```

Displays loaded service units, including their current states.

### List All Service Units

```bash
systemctl list-unit-files --type=service
```

Displays installed service unit files and their enablement states.

## 6. Understanding journalctl

`journalctl` is used to view logs collected by the systemd journal.

These logs can contain service events, system messages and diagnostic information.

### 6.1 View Logs of a Specific Service

```bash
sudo journalctl -u nginx
```

Displays journal entries associated with Nginx.

- `journalctl` – Displays journal logs.
- `-u` – Filters logs by systemd unit.
- `nginx` – Service name.

### 6.2 Display Recent Logs

```bash
sudo journalctl -u nginx -n 20
```

Displays the latest 20 journal entries for Nginx.

### 6.3 Follow Logs in Real Time

```bash
sudo journalctl -u nginx -f
```

Continuously displays new journal entries as they arrive.

Press `Ctrl + C` to stop following the logs.

## 7. Difference Between journalctl and Application Log Files

Services can produce different kinds of logs.

For Nginx:

| Log Location | Purpose |
|---|---|
| `journalctl -u nginx` | Displays Nginx service-related journal entries |
| `/var/log/nginx/access.log` | Records HTTP requests received by Nginx |
| `/var/log/nginx/error.log` | Records Nginx errors and diagnostic messages |

View Nginx access logs:

```bash
sudo tail -f /var/log/nginx/access.log
```

View Nginx error logs:

```bash
sudo tail -f /var/log/nginx/error.log
```

Refreshing the Nginx page in a browser can generate new access log entries.

## 8. Practical Implementation: Managing Nginx

Nginx is a web server that receives HTTP requests and serves web content to clients.

It can also act as a reverse proxy, forwarding requests to backend applications.

### Step 1: Update Package Information

```bash
sudo apt update
```

Updates the local package index.

### Step 2: Install Nginx

```bash
sudo apt install nginx -y
```

Installs the Nginx web server.

The `-y` option automatically confirms installation prompts.

### Step 3: Check Nginx Status

```bash
sudo systemctl status nginx
```

Verifies whether the service is running.

The status on my Ubuntu environment showed:

- Loaded: Loaded.
- Active: Active (running).
- Enabled: Enabled.
- Main PID: The process ID of the Nginx master process.

### Step 4: Open Nginx in a Browser

Open the following address:

```text
http://localhost
```

If Nginx is running and accessible, the default Nginx welcome page should appear.

### Step 5: View Nginx Journal Logs

```bash
sudo journalctl -u nginx
```

Displays service-related journal entries.

### Step 6: Follow Nginx Journal Logs

```bash
sudo journalctl -u nginx -f
```

Follows new journal entries in real time.

### Step 7: Monitor Access Logs

```bash
sudo tail -f /var/log/nginx/access.log
```

Keep this command running and refresh `http://localhost` in the browser.

You should see new HTTP request entries appear.

### Step 8: Monitor Error Logs

```bash
sudo tail -f /var/log/nginx/error.log
```

Displays new Nginx error log entries.

## 9. Understanding Nginx Processes

Nginx uses a master-worker process architecture.

### Master Process

- Reads and manages the Nginx configuration.
- Starts and manages worker processes.
- Controls the overall Nginx service.

### Worker Processes

- Handle incoming client requests.
- Serve static files.
- Process requests according to the Nginx configuration.

The master process manages the workers, while the workers handle the actual request processing.

## 10. Real-World DevOps Applications

Linux service management is important for:

- Starting and stopping application services.
- Deploying and restarting web servers.
- Ensuring services start automatically after reboot.
- Monitoring service health.
- Troubleshooting service failures.
- Inspecting application and system logs.
- Maintaining production server availability.

## 11. Key Learnings

- Understanding Linux services.
- Understanding systemd and its role.
- Managing services using systemctl.
- Starting, stopping and restarting services.
- Enabling and disabling services.
- Understanding the difference between start and enable.
- Viewing service logs using journalctl.
- Monitoring logs using tail -f.
- Installing and managing Nginx in Ubuntu.
- Understanding Nginx master and worker processes.