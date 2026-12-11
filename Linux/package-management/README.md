# Linux Package Management

## 1. Introduction to Package Management

### 1.1 What is a package?

A package is a collection of files and metadata required to install and manage a software application on a Linux system.

Examples:

- Nginx – Web server and reverse proxy.
- Git – Version control system.
- Python – Programming language.
- Tree – Command-line utility for displaying directory structures.
- Docker – Containerization platform.

A package may contain executable files, configuration files, documentation, libraries and information about other packages it depends on.

### 1.2 What is package management?

Package management is the process of installing, updating, upgrading, configuring and removing software on a Linux system.

Linux uses package management tools to make software installation and maintenance easier.

Without a package manager, administrators would often need to download software manually, find dependencies, configure installation paths and manage updates themselves.

### 1.3 Why is package management important?

1. Installs software easily.
2. Automatically resolves dependencies when using a suitable package manager.
3. Updates and upgrades installed software.
4. Removes unnecessary software.
5. Maintains information about installed packages.
6. Helps maintain consistent environments.
7. Makes server administration easier.

---

## 2. APT and DPKG

Ubuntu is based on Debian and uses two important package-management tools: APT and DPKG.

### 2.1 APT (Advanced Package Tool)

APT is a high-level package-management tool used in Debian-based Linux distributions.

It provides a convenient interface for managing software.

APT handles:

- Package installation.
- Package updates and upgrades.
- Package removal.
- Repository communication.
- Dependency resolution.

Example:

```bash
sudo apt install nginx
```

APT searches the configured repositories, downloads the required packages and handles their dependencies.

### 2.2 DPKG (Debian Package Manager)

DPKG is a lower-level package-management tool used to manage Debian packages.

It works directly with `.deb` package files and the installed package database.

DPKG can:

- Install local `.deb` packages.
- Remove packages.
- Check package installation status.
- List files installed by a package.
- Display package information.

Example:

```bash
dpkg -s nginx
```

This displays information about the Nginx package, including its installation status.

### 2.3 Difference between APT and DPKG

| APT | DPKG |
|---|---|
| High-level package manager | Low-level package manager |
| Works with configured repositories | Works directly with Debian packages |
| Resolves dependencies automatically | Does not automatically resolve dependencies |
| Downloads packages from repositories | Installs and manages package contents |
| Example: `apt install nginx` | Example: `dpkg -i package.deb` |

**Important:** APT uses DPKG to perform lower-level package installation and removal operations.

Think of APT as the tool that manages the overall installation process and DPKG as the tool that handles the actual Debian package operations.

---

## 3. Software Repositories

### 3.1 What is a repository?

A software repository is a location containing software packages and metadata about those packages.

Ubuntu downloads software from configured repositories.

Examples:

```text
archive.ubuntu.com
security.ubuntu.com
```

When you install software using APT, it searches the configured repositories for the requested package.

### 3.2 Ubuntu repository components

Ubuntu repositories contain different categories of software:

- Main – Free and open-source software officially supported by Ubuntu.
- Universe – Free and open-source software maintained by the Ubuntu community.
- Restricted – Software with licensing restrictions, such as certain hardware drivers.
- Multiverse – Software with licensing or other restrictions.

Our Tree installation came from:

```text
http://archive.ubuntu.com/ubuntu
jammy/universe
```

Explanation:

- `archive.ubuntu.com` – Repository server.
- `jammy` – Ubuntu 22.04 release codename.
- `universe` – Repository component.

### 3.3 What is a package index?

A package index contains information about available software packages.

It includes information such as:

- Package names.
- Available versions.
- Package descriptions.
- Dependencies.
- Download locations.

APT downloads and maintains local copies of this information.

This is why we run:

```bash
sudo apt update
```

before installing or upgrading software.

---

## 4. Updating and Upgrading Packages

These two operations are important but have different purposes.

### 4.1 Updating package indexes

Command:

```bash
sudo apt update
```

Purpose:

Refreshes the local package indexes using information from configured repositories.

It does not upgrade installed software.

Command breakdown:

- `sudo` – Runs the command with administrator privileges.
- `apt` – Package-management tool.
- `update` – Refreshes package information.

Why do we need it?

Suppose a newer version of Nginx becomes available in a repository. Your computer needs updated package information to know about that version.

`apt update` refreshes this information.

### Understanding common output

```text
Hit:1 http://archive.ubuntu.com/ubuntu jammy InRelease
Get:2 http://security.ubuntu.com/ubuntu jammy-security InRelease
Reading package lists... Done
```

Meaning:

- `Hit` – The repository information was already current.
- `Get` – APT retrieved repository information.
- `Reading package lists` – APT processed the package indexes.
- `Done` – The operation completed.

### 4.2 Upgrading installed packages

Command:

```bash
sudo apt upgrade
```

Purpose:

Upgrades eligible installed packages to newer available versions.

Command breakdown:

- `sudo` – Runs with administrator privileges.
- `apt` – Package-management tool.
- `upgrade` – Upgrades installed packages.

Example:

Suppose your installed Git version is older and a newer compatible version is available.

After updating package indexes, running:

```bash
sudo apt upgrade
```

allows APT to upgrade eligible installed packages.

### Difference between update and upgrade

| Command | Purpose |
|---|---|
| `sudo apt update` | Refreshes package indexes |
| `sudo apt upgrade` | Upgrades installed packages |

Remember:

**Update = Refresh package information.**

**Upgrade = Upgrade installed software.**

### 4.3 Checking available upgrades

Command:

```bash
apt list --upgradable
```

Displays installed packages for which upgrades are available.

Breakdown:

- `apt` – Package-management tool.
- `list` – Displays package information.
- `--upgradable` – Filters the list to packages with available upgrades.

### 4.4 Checking package installation problems

Command:

```bash
sudo dpkg --audit
```

Checks the package database for partially installed or inconsistent package states that may require attention.

If it produces no output, DPKG has not reported any issues requiring audit attention.

### 4.5 Full upgrade

Command:

```bash
sudo apt full-upgrade
```

Performs an upgrade that can install new dependencies or remove installed packages when necessary to complete the upgrade.

Difference:

- `apt upgrade` avoids removing installed packages to complete an upgrade.
- `apt full-upgrade` can remove packages if required by dependency changes.

Always review the proposed changes before confirming.

---

## 5. Installing Software

We installed a utility called Tree.

### 5.1 What is Tree?

Tree is a command-line utility that displays files and directories in a hierarchical tree structure.

Without Tree:

```bash
ls
```

Displays directory contents in a list.

With Tree:

```bash
tree
```

Displays directory contents in a tree structure.

### 5.2 Installing Tree

Command:

```bash
sudo apt install tree
```

Breakdown:

- `sudo` – Runs with administrator privileges.
- `apt` – Package-management tool.
- `install` – Requests package installation.
- `tree` – Name of the package.

APT downloads the package, resolves dependencies and uses DPKG for the lower-level installation.

### 5.3 Understanding installation output

Example:

```text
The following NEW packages will be installed:
  tree

0 upgraded, 1 newly installed, 0 to remove and 0 not upgraded.
```

Meaning:

- `0 upgraded` – No existing packages were upgraded.
- `1 newly installed` – One new package will be installed.
- `0 to remove` – No packages will be removed.
- `0 not upgraded` – No other packages were left unupgraded in this operation.

Download information:

```text
Get:1 http://archive.ubuntu.com/ubuntu jammy/universe amd64 tree
Fetched 47.9 kB
```

Meaning:

- `archive.ubuntu.com` – Repository server.
- `jammy` – Ubuntu 22.04 release.
- `universe` – Repository component.
- `amd64` – 64-bit x86 architecture.
- `47.9 kB` – Downloaded package size.

Installation stages:

```text
Selecting previously unselected package tree.
Preparing to unpack ...
Unpacking tree ...
Setting up tree ...
```

Meaning:

- Selecting – DPKG prepares to install the package.
- Preparing to unpack – Prepares the package files.
- Unpacking – Extracts and installs package contents.
- Setting up – Configures the installed package.

### 5.4 Verifying installation

Command:

```bash
tree --version
```

Our output:

```text
tree v2.0.2
```

This confirms that Tree was successfully installed and is executable.

### 5.5 Viewing directory structures

Navigate to the repository:

```bash
cd ~/Devops-Learning
```

Display the directory structure:

```bash
tree
```

Display only two levels:

```bash
tree -L 2
```

Breakdown:

- `tree` – Displays directory contents hierarchically.
- `-L` – Sets the maximum display depth.
- `2` – Displays up to two directory levels.

Our repository structure at the time:

```text
.
├── Linux
│   ├── basics
│   ├── networking
│   ├── process-management
│   ├── services
│   ├── shell-scripting
│   └── users-and-permissions
└── README.md
```

Tree reported:

```text
7 directories, 1 file
```

This describes the entries displayed at the selected depth.

---

## 6. Searching for Packages

Sometimes we know which software we need but don't know its exact package name.

APT provides a search command.

### 6.1 Search for a package

Command:

```bash
apt search nginx
```

This searches package information for matches related to Nginx.

Examples of matching packages:

- `elpa-nginx-mode` – Editor support for editing Nginx configuration files.
- `fcgiwrap` – Runs CGI applications through FastCGI.
- `nginx` – Nginx web server package.
- Other packages may appear because their descriptions contain the search term.

Important:

Searching for `nginx` does not mean every result is the actual Nginx web server. Results can include related packages and packages whose descriptions contain the search term.

### 6.2 Limiting search output

Command:

```bash
apt search nginx | head -n 15
```

Breakdown:

- `apt search nginx` – Searches package information.
- `|` – Pipe operator.
- `head` – Displays the beginning of the input.
- `-n 15` – Displays the first 15 lines.

The pipe passes the output of one command as input to another command.

### 6.3 Search using APT Cache

Command:

```bash
apt-cache search nginx
```

This is another way to search the local APT package indexes.

`apt-cache` is a command-line tool for querying APT's package metadata.

---

## 7. Inspecting Package Information

Before installing software, it is useful to inspect its package information.

### 7.1 Show package details

Command:

```bash
apt show nginx
```

Displays information such as:

- Package name.
- Version.
- Architecture.
- Description.
- Dependencies.
- Package size.
- Installation status.

### 7.2 Understanding package output

Example:

```text
elpa-nginx-mode/jammy 1.1.9-2 all
```

Breakdown:

- `elpa-nginx-mode` – Package name.
- `jammy` – Ubuntu release.
- `1.1.9-2` – Package version.
- `all` – Architecture-independent package.

Another example:

```text
fcgiwrap/jammy 1.1.0-12 amd64
```

Here, `amd64` indicates the 64-bit x86 package architecture.

### 7.3 Understanding Nginx's description

Nginx is a high-performance web server and reverse proxy.

It can be used in two important ways.

**Web server**

Nginx delivers static content such as:

- HTML.
- CSS.
- JavaScript.
- Images.

**Reverse proxy**

Nginx receives client requests and forwards them to backend application servers.

For example:

```text
Browser
   |
   v
Nginx
   |
   v
Node.js / Python Backend
   |
   v
Database
```

This architecture is commonly used in web application deployment.

### 7.4 Display all available package records

Command:

```bash
apt show -a nginx
```

The `-a` option requests all available package records instead of only the selected candidate.

This is useful when inspecting different available package versions.

---

## 8. Checking Installed Packages Using DPKG

DPKG provides commands to inspect packages already installed on the system.

### 8.1 List packages

Command:

```bash
dpkg -l
```

Displays package information known to DPKG.

The output includes:

- Desired package state.
- Current package status.
- Package name.
- Package version.
- Architecture.
- Description.

The first three characters in the output represent package status information.

For example:

```text
ii  tree  2.0.2-1  amd64  displays an indented directory tree
```

Here:

- First `i` – Installation is desired.
- Second `i` – Package is installed.
- `tree` – Package name.
- `2.0.2-1` – Package version.
- `amd64` – Architecture.

### 8.2 Check a specific package

Command:

```bash
dpkg -s tree
```

Displays detailed information about the Tree package.

It can show:

- Package name.
- Version.
- Architecture.
- Installation status.
- Dependencies.
- Description.

This is useful for verifying whether software is installed.

### 8.3 List files installed by a package

Command:

```bash
dpkg -L tree
```

Displays the files installed by the Tree package.

This can include:

- Executables.
- Documentation.
- Manual pages.
- Other package files.

It helps administrators discover where software places its files.

### 8.4 Find which package owns a file

Command:

```bash
dpkg -S /usr/bin/tree
```

Displays the package that owns the specified file, if it is registered in the DPKG database.

This is useful when you find an executable or system file and want to know which package installed it.

### 8.5 List installed packages using APT

Command:

```bash
apt list --installed
```

Displays packages that APT considers installed.

This is another way to inspect installed software.

---

## 9. Removing Software

APT provides different ways to remove installed packages.

### 9.1 Remove a package

Command:

```bash
sudo apt remove tree
```

Removes the package while generally retaining its system configuration files.

Use this when you want to uninstall software but may want to retain its configuration.

### 9.2 Completely remove package configuration

Command:

```bash
sudo apt purge tree
```

Removes the package and its system configuration files managed by the package manager.

### Difference between remove and purge

| Remove | Purge |
|---|---|
| Removes package software | Removes package software |
| Generally retains system configuration | Removes package-managed system configuration |
| Useful for ordinary uninstallation | Useful for a cleaner removal |

Neither command guarantees deletion of every file the application may have created in user directories.

### 9.3 Remove unnecessary dependencies

Command:

```bash
sudo apt autoremove
```

Removes automatically installed packages that are no longer required as dependencies.

For example, if an application installed additional dependencies and those dependencies are no longer needed by other packages, APT may suggest removing them.

Always inspect the proposed removal list before confirming.

### 9.4 Clean downloaded package files

Command:

```bash
sudo apt clean
```

Removes downloaded package files from APT's local package cache.

This can free disk space.

Another command:

```bash
sudo apt autoclean
```

Removes downloaded package files that can no longer be downloaded from repositories.

These commands do not uninstall installed applications.

---

## 10. Installing Local Debian Packages

Sometimes software is downloaded as a `.deb` file instead of being installed directly from a repository.

### 10.1 Install using DPKG

Command:

```bash
sudo dpkg -i package.deb
```

Breakdown:

- `sudo` – Administrator privileges.
- `dpkg` – Debian package-management tool.
- `-i` – Install option.
- `package.deb` – Local Debian package file.

DPKG installs the package but does not automatically resolve missing dependencies.

If dependencies are missing, APT can help repair the package installation.

### 10.2 Repair missing dependencies

Command:

```bash
sudo apt --fix-broken install
```

Attempts to correct broken package dependencies and complete interrupted package-management operations.

Review the proposed actions before confirming.

### 10.3 Remove using DPKG

Command:

```bash
sudo dpkg -r package-name
```

Removes the specified package but generally retains configuration files.

DPKG can also purge package configuration:

```bash
sudo dpkg -P package-name
```

APT is generally more convenient for normal package installation and removal because it handles dependency resolution.

---

## 11. Common Warnings During Installation and Upgrades

During our package installation and upgrade, we encountered several messages.

### 11.1 Debconf Dialog warning

Example:

```text
debconf: unable to initialize frontend: Dialog
```

Explanation:

The Dialog interface requires a terminal with sufficient screen dimensions.

Our terminal was too small, so Ubuntu switched to another interface:

```text
debconf: falling back to frontend: Readline
```

This is generally harmless. It does not automatically mean installation failed.

### 11.2 Snap service messages

Example:

```text
snapd.failure.service is a disabled or a static unit not running, not starting it.
```

Explanation:

Some Snap-related services are disabled or configured as static units.

This message does not automatically indicate an APT upgrade failure.

### 11.3 Processing triggers

Example:

```text
Processing triggers for man-db
Processing triggers for libc-bin
```

Explanation:

After installing or upgrading packages, Ubuntu may need to perform additional maintenance tasks.

Examples include:

- Updating manual-page indexes.
- Updating shared library caches.
- Updating certificate information.

These tasks are called triggers.

---

## 12. Complete Package Management Workflow

A typical workflow for installing software on Ubuntu:

### Step 1: Refresh package indexes

```bash
sudo apt update
```

Updates local package information.

### Step 2: Search for software

```bash
apt search nginx
```

Finds packages related to Nginx.

### Step 3: Inspect package information

```bash
apt show nginx
```

Displays package details.

### Step 4: Install software

```bash
sudo apt install nginx
```

Installs Nginx and handles dependencies.

### Step 5: Verify installation

```bash
dpkg -s nginx
```

Checks installation status.

### Step 6: Inspect installed files

```bash
dpkg -L nginx
```

Displays package-installed files.

### Step 7: Check the service

```bash
sudo systemctl status nginx
```

Checks whether the Nginx service is running.

This workflow connects package management with service management.

---

## 13. Practical Exercises

These exercises help develop actual Linux administration skills.

### Exercise 1: Install and verify Tree

```bash
sudo apt update
sudo apt install tree
tree --version
```

Expected result: Tree is installed and displays its version.

### Exercise 2: Inspect your repository

```bash
cd ~/Devops-Learning
tree -L 2
```

Expected result: Your repository structure is displayed.

### Exercise 3: Search for Nginx

```bash
apt search nginx
```

Observe the different packages returned.

### Exercise 4: Inspect Nginx

```bash
apt show nginx
```

Identify its version, description, architecture and dependencies.

### Exercise 5: Inspect installed Nginx

```bash
dpkg -s nginx
dpkg -L nginx
```

Observe the package status and installed files.

### Exercise 6: Identify package ownership

```bash
dpkg -S /usr/bin/tree
```

Find which package owns the Tree executable.

### Exercise 7: Check available upgrades

```bash
apt list --upgradable
```

Find out whether any installed packages have available upgrades.

### Exercise 8: Inspect package database health

```bash
sudo dpkg --audit
```

Check whether DPKG reports any package installation problems.

### Exercise 9: Practise package removal

Use a disposable test package only after you understand the removal commands.

```bash
sudo apt remove tree
```

Verify its status:

```bash
dpkg -s tree
```

If you want to practise reinstalling:

```bash
sudo apt install tree
```

Do not remove Nginx, because we will continue using it in later practical exercises.

---

## 14. Importance of Package Management in DevOps

Package management is a fundamental Linux administration skill.

### Linux server administration

Installing software such as:

- Nginx.
- Git.
- Python.
- Docker.
- Monitoring tools.

### Docker

Installing required software and dependencies inside Docker images.

### CI/CD

Installing build tools and application dependencies in automated pipelines.

### Cloud infrastructure

Configuring software on Linux virtual machines hosted on AWS and other cloud platforms.

### Automation

Using scripts and configuration-management tools to install and configure software consistently across multiple servers.

---

## 15. Commands Reference

| Command | Purpose |
|---|---|
| `sudo apt update` | Refresh package indexes |
| `sudo apt upgrade` | Upgrade installed packages |
| `sudo apt full-upgrade` | Upgrade packages with dependency changes |
| `sudo apt install tree` | Install Tree |
| `apt search nginx` | Search package information |
| `apt-cache search nginx` | Search package indexes |
| `apt show nginx` | Display package information |
| `apt show -a nginx` | Display all available package records |
| `apt list --upgradable` | List packages with available upgrades |
| `apt list --installed` | List installed packages |
| `sudo apt remove tree` | Remove a package |
| `sudo apt purge tree` | Remove package and configuration |
| `sudo apt autoremove` | Remove unnecessary dependencies |
| `sudo apt clean` | Clear downloaded package cache |
| `sudo apt autoclean` | Remove obsolete cached package files |
| `dpkg -l` | List package information |
| `dpkg -s tree` | Inspect package status |
| `dpkg -L tree` | List package-installed files |
| `dpkg -S /usr/bin/tree` | Find package owning a file |
| `sudo dpkg -i package.deb` | Install a local Debian package |
| `sudo dpkg -r package-name` | Remove a package |
| `sudo dpkg -P package-name` | Purge a package |
| `sudo dpkg --audit` | Check package database consistency |
| `sudo apt --fix-broken install` | Attempt to repair broken dependencies |
| `tree` | Display directory structure |
| `tree -L 2` | Display directory structure up to two levels |

---

## 16. Key Learnings

After completing this topic, I should be able to:

1. Explain package management and why Linux needs it.
2. Explain the difference between APT and DPKG.
3. Understand software repositories and package indexes.
4. Differentiate between updating and upgrading packages.
5. Install and verify software.
6. Search for packages and inspect their details.
7. Check installed packages and their files.
8. Identify which package owns a particular file.
9. Remove software and unnecessary dependencies.
10. Understand common package installation warnings.
11. Install local `.deb` packages.
12. Explain how package management is used in DevOps.

**Learning environment:** Ubuntu 22.04.5 LTS running on WSL2.

**Packages used in practice:** Tree and Nginx.

**Documentation note:** Commands listed in the reference sections are not all necessarily practised yet. Mark an exercise as completed only after executing and verifying it.
