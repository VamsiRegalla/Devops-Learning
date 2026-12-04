# Linux Users, Groups and Permissions

## 1. Introduction

Linux is a multi-user operating system. Multiple users can access the same system, and each user can have different permissions.

Linux uses users, groups and permissions to control access to files, directories and system resources.

These concepts are important in DevOps because servers, applications and services often run under different user accounts.

## 2. Understanding Linux Users

A user account represents an individual or process that interacts with the Linux system.

Every user has a unique User ID (UID).

### Important Commands

**Check the current user**

```bash
whoami
```

Displays the username of the currently logged-in user.

**Display user information**

```bash
id
```

Displays the current user's UID, primary group ID and supplementary groups.

**Check information about root**

```bash
id root
```

Displays information about the root user.

### Root User

The root user is the superuser in Linux. It has administrative privileges and can perform operations that ordinary users cannot.

- Root has UID `0`.
- Root can manage system files and configurations.
- Root can create and delete users.
- Root can change file ownership and permissions.

## 3. Creating and Managing Users

### Create a User

```bash
sudo adduser devuser
```

Creates a new user named `devuser`.

The command interactively asks for a password and optional user information.

### Check User Information

```bash
id devuser
```

Displays the user's UID and group information.

```bash
getent passwd devuser
```

Displays the user's account entry from the system's user database.

### Switch to Another User

```bash
su - devuser
```

Switches to the `devuser` account and starts a login shell.

```bash
whoami
```

Checks the currently active user.

```bash
exit
```

Returns to the previous shell.

### Change a User's Password

```bash
sudo passwd devuser
```

Changes the password of `devuser`.

### Delete a User

```bash
sudo deluser devuser
```

Deletes the user account.

```bash
sudo deluser --remove-home devuser
```

Deletes the user account and its home directory. Use this carefully because the user's home-directory data will be removed.

## 4. Understanding Linux Groups

A group is a collection of users. Groups make it easier to manage permissions for multiple users.

For example, a development team can share access to a project directory through a common group.

### Check Groups

```bash
groups
```

Displays the groups of the current user.

```bash
groups vamsi
```

Displays the groups associated with the user `vamsi`.

```bash
id vamsi
```

Displays the UID, primary group and supplementary groups.

```bash
cat /etc/group
```

Displays group information stored in the system's group file.

### Create a Group

```bash
sudo groupadd developers
```

Creates a group named `developers`.

```bash
getent group developers
```

Checks whether the group exists and displays its information.

### Add a User to a Group

```bash
sudo usermod -aG developers vamsi
```

Adds the user `vamsi` to the supplementary group `developers`.

- `usermod` – Modifies a user account.
- `-a` – Appends the new group without removing existing supplementary groups.
- `-G` – Specifies supplementary groups.
- `developers` – Group name.
- `vamsi` – Username.

**Important:** Use `-aG` rather than `-G` alone when adding a supplementary group, so existing supplementary group memberships are preserved.

A new login session may be needed before the current session recognizes the updated group membership.

## 5. Understanding Linux File Permissions

Linux controls access to files and directories through permissions.

There are three permission categories:

- **User (u):** The owner of the file.
- **Group (g):** Members of the file's group.
- **Others (o):** Everyone else.

There are three basic permissions:

| Permission | Symbol | Numeric Value | Meaning |
|---|---|---:|---|
| Read | r | 4 | Read file contents |
| Write | w | 2 | Modify file contents |
| Execute | x | 1 | Execute a file |

### Understanding ls -l

```bash
ls -l
```

Example output:

```text
-rw-r--r-- 1 vamsi vamsi 1200 Dec 4 notes.txt
```

Permission breakdown:

```text
-rw-r--r--
```

- First character `-`: Regular file.
- `rw-`: Owner has read and write permissions.
- `r--`: Group has read permission.
- `r--`: Others have read permission.

For directories, the first character is `d`.

### File and Directory Permissions

Permissions have slightly different meanings for files and directories.

| Permission | File | Directory |
|---|---|---|
| Read (r) | Read contents | List directory entries |
| Write (w) | Modify contents | Create, delete or rename entries |
| Execute (x) | Run the file as a program or script | Enter or traverse the directory |

## 6. Changing Permissions Using chmod

The `chmod` command changes file and directory permissions.

### Symbolic Method

```bash
chmod u+x script.sh
```

Adds execute permission for the owner.

```bash
chmod o-w notes.txt
```

Removes write permission from others.

```bash
chmod a+r notes.txt
```

Adds read permission for everyone.

```bash
chmod u=rwx,g=rx,o=r file.txt
```

Sets exact permissions for the owner, group and others.

### Numeric Method

Permissions can also be represented using numbers.

- Read = 4
- Write = 2
- Execute = 1

Examples:

| Number | Permission | Meaning |
|---|---|---|
| 7 | rwx | Read, write and execute |
| 6 | rw- | Read and write |
| 5 | r-x | Read and execute |
| 4 | r-- | Read only |
| 0 | --- | No permissions |

### Common Permission Combinations

**755**

```bash
chmod 755 script.sh
```

- Owner: 7 = rwx
- Group: 5 = r-x
- Others: 5 = r-x

**644**

```bash
chmod 644 notes.txt
```

- Owner: 6 = rw-
- Group: 4 = r--
- Others: 4 = r--

**700**

```bash
chmod 700 private.sh
```

Only the owner has read, write and execute permissions.

**600**

```bash
chmod 600 secret.txt
```

Only the owner has read and write permissions.

## 7. Changing Ownership Using chown

The `chown` command changes the owner and optionally the group of a file or directory.

### Change Owner

```bash
sudo chown devuser notes.txt
```

Changes the owner of `notes.txt` to `devuser`.

### Change Owner and Group

```bash
sudo chown devuser:developers notes.txt
```

Changes the owner to `devuser` and group to `developers`.

### Change Ownership Recursively

```bash
sudo chown -R devuser:developers project/
```

Changes ownership of the directory and its contents recursively.

## 8. Understanding sudo

`sudo` stands for Superuser Do.

It allows an authorized user to execute a command with elevated privileges.

Examples:

```bash
sudo apt update
sudo adduser devuser
sudo groupadd developers
sudo systemctl status nginx
```

### Difference Between whoami and sudo whoami

```bash
whoami
```

Displays the current username.

```bash
sudo whoami
```

Displays `root` because the command runs with elevated privileges.

Using `sudo` does not permanently change the current user.

### sudo vs su

| Command | Purpose |
|---|---|
| `sudo command` | Runs one command with elevated privileges |
| `su - devuser` | Switches to another user |
| `sudo -i` | Opens a root login shell |
| `exit` | Exits the current shell |

## 9. Practical Example: Shared Project Directory

Suppose a development team needs a shared directory.

Create a group:

```bash
sudo groupadd developers
```

Add your user to the group:

```bash
sudo usermod -aG developers vamsi
```

Create a project directory:

```bash
sudo mkdir /opt/myapp
```

Assign the group:

```bash
sudo chown root:developers /opt/myapp
```

Set permissions:

```bash
sudo chmod 775 /opt/myapp
```

Check the result:

```bash
ls -ld /opt/myapp
```

The directory owner is `root`, the group is `developers`, and the permissions allow the owner and group to read, write and enter the directory.

Start a new login session before testing the updated group membership.

## 10. Real-World DevOps Applications

Linux users, groups and permissions are important for:

- Managing access to production servers.
- Restricting access to sensitive configuration files.
- Allowing developers to share project directories.
- Running applications under dedicated service accounts.
- Securing deployment directories.
- Controlling access to application logs and scripts.

## 11. Key Learnings

- Linux users and the root account.
- User IDs and group IDs.
- Creating, modifying and deleting users.
- Creating groups and adding users to groups.
- Understanding read, write and execute permissions.
- Reading permissions using `ls -l`.
- Changing permissions using `chmod`.
- Changing ownership using `chown`.
- Running administrative commands using `sudo`.