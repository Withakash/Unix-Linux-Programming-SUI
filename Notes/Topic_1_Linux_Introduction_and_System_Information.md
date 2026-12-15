# 🐧 Topic 1: Linux Introduction and System Information

> 🌈 **Student notes | Learn • Observe • Execute • Practice**
>
> 🟦 **Concepts** · 🟩 **Examples** · 🟨 **Remember** · 🟥 **Be careful** · 🟪 **Practical work**

> **Course:** Linux Programming\
> **Level:** Beginner\
> **Topic coverage:** Unix and Linux, distributions, Linux architecture,
> Ubuntu virtual machine orientation, terminal prompt, and basic
> system-information commands.

------------------------------------------------------------------------

## 🎯 Learning outcomes

By the end of this topic, you should be able to:

1.  Explain what an operating system does.
2.  Differentiate Unix, Linux, and a Linux distribution.
3.  Identify common uses of Linux.
4.  Explain the roles of hardware, kernel, shell, and user applications.
5.  Start, log in to, and shut down an Ubuntu virtual machine safely.
6.  Read the parts of a Linux terminal prompt.
7.  Execute basic system-information commands and record their outputs.

------------------------------------------------------------------------

# 1. 🧠 Understanding Operating Systems

## 1.1 What is an operating system?

An **Operating System (OS)** is system software that manages a
computer's hardware and provides services to the programs that run on
it. It also provides ways for users to interact with the computer.

A computer contains physical components such as a CPU, memory, storage,
keyboard, and display. Applications need to use these components, but
they should not have to manage every hardware detail themselves. The
operating system coordinates that work.

### Everyday analogy

Think of a college:

-   **Students and teachers** are like users and applications.
-   **Classrooms, furniture, and equipment** are like computer hardware.
-   **College administration** coordinates access to rooms and
    resources.
-   The **operating system** performs a similar coordinating role for a
    computer.

### What does an operating system manage?

  -----------------------------------------------------------------------
  Responsibility          What it means           Example
  ----------------------- ----------------------- -----------------------
  Process management      Controls running        Running a browser and
                          programs                music player together

  Memory management       Allocates and tracks    Giving a program memory
                          RAM                     while it runs

  File management         Organizes files and     Saving a document in a
                          directories             folder

  Device management       Coordinates hardware    Using a keyboard,
                          devices                 printer, or USB drive

  Security and            Controls access to      Allowing one user to
  permissions             resources               read a file but not
                                                  edit it

  User interface          Provides a way to       Desktop icons or a
                          interact with the       terminal
                          computer                
  -----------------------------------------------------------------------

### Operating-system overview

``` mermaid
flowchart TB
    U[User] --> A[Applications]
    A --> OS[Operating System]
    OS --> H[Computer Hardware]
    H --> OS
    OS --> A
    A --> U
```

The operating system sits between applications/users and the hardware,
coordinating requests and resources.

------------------------------------------------------------------------

# 2. 🐧 Unix, Linux, and Linux Distributions

## 2.1 What is Unix?

**Unix** is an influential family of operating systems that originated
at AT&T Bell Labs in the late 1960s and early 1970s.

Unix introduced ideas that remain important in modern operating systems,
including:

-   **Multiuser operation:** More than one user can use a system.
-   **Multitasking:** Multiple programs can make progress at the same
    time.
-   **Hierarchical file system:** Files are organized in directories and
    subdirectories.
-   **Small command-line tools:** Programs can be combined to perform
    larger tasks.
-   **Permissions:** Access to files and other resources can be
    controlled.

Examples of Unix systems or Unix-derived systems include AIX, HP-UX, and
macOS. macOS is Unix-certified.

## 2.2 What is Linux?

**Linux** is an open-source, Unix-like operating-system family built
around the **Linux kernel**.

The Linux kernel was created by **Linus Torvalds** in 1991. The kernel
is the core part of the operating system that manages hardware and
essential system resources.

Linux follows many ideas associated with Unix, but Linux is not simply a
later version of Unix. It is a separate project that provides a
Unix-like environment.

### ⭐ Why is Linux widely used?

-   **Open source:** Its source code can be inspected, modified, and
    redistributed under its licenses.
-   **Flexible:** It can be used on desktops, servers, embedded devices,
    and many other systems.
-   **Multiuser and multitasking:** It supports multiple users and
    running processes.
-   **Networking tools:** It provides strong support for network
    services and administration.
-   **Development environment:** It is widely used for programming,
    automation, and DevOps.
-   **Choice:** Users can select from many distributions and desktop
    environments.

> **Important:** "Open source" does not mean that every Linux
> distribution or every application is automatically free of charge. It
> means the relevant source code is made available under its applicable
> license.

## 2.3 Unix vs Linux

  -----------------------------------------------------------------------
  Unix                                Linux
  ----------------------------------- -----------------------------------
  Originated at Bell Labs             Linux kernel first released in 1991

  A family of operating systems       A Unix-like operating-system family

  Some Unix systems are commercial    Many Linux distributions are
                                      available at no cost

  Examples include AIX and HP-UX      Examples include Ubuntu, Fedora,
                                      and Debian

  Source availability depends on the  Linux kernel source code is openly
  particular Unix system              available
  -----------------------------------------------------------------------

## 2.4 What is a Linux distribution?

A **Linux distribution**, often called a *distro*, is a complete
operating-system package built around the Linux kernel.

A distribution normally combines:

-   The Linux kernel
-   System utilities and libraries
-   A package manager
-   A desktop environment (for desktop editions)
-   Applications and configuration tools
-   Installation and update tools

### Analogy: kernel and distribution

Think of the Linux kernel as the **engine**. A distribution is like a
complete vehicle built around that engine: it includes the body,
controls, seats, and other components needed to use it.

``` mermaid
flowchart TB
    K[Linux Kernel]
    K --> U[System Utilities]
    K --> L[Libraries]
    K --> P[Package Manager]
    K --> D[Desktop Environment]
    U --> DIST[Complete Linux Distribution]
    L --> DIST
    P --> DIST
    D --> DIST
```

### 🌍 Common Linux distributions

  -----------------------------------------------------------------------
  Distribution                        Common use or characteristic
  ----------------------------------- -----------------------------------
  Ubuntu                              Beginner-friendly desktop and
                                      server use

  Debian                              Stability and a large software
                                      repository

  Fedora                              Modern Linux technologies and
                                      developer use

  Linux Mint                          Desktop computing with a familiar
                                      interface

  Kali Linux                          Security testing and cybersecurity
                                      training

  Red Hat Enterprise Linux (RHEL)     Enterprise environments and
                                      commercial support
  -----------------------------------------------------------------------

A distribution is not a different kernel family merely because it has a
different name or desktop appearance. Many distributions use the Linux
kernel but package and configure it differently.

## 2.5 Where is Linux used?

Linux is used in many areas of computing.

  -----------------------------------------------------------------------
  Area                                Example
  ----------------------------------- -----------------------------------
  Web and application servers         Hosting websites and APIs

  Cloud computing                     Virtual machines and cloud
                                      infrastructure

  Mobile devices                      Android uses the Linux kernel

  Cybersecurity                       Security analysis and
                                      penetration-testing labs

  Supercomputing                      High-performance computing systems

  Embedded systems                    Routers, smart devices, and
                                      appliances

  Software development                Compilers, programming tools,
                                      containers, and automation
  -----------------------------------------------------------------------

### Think about it

When you visit a website, your own device runs a browser, while one or
more remote servers process requests and send the website's content
back. Many servers use Linux.

------------------------------------------------------------------------

# 3. 🏗️ Linux Architecture Overview

Linux architecture can be understood by looking at how applications, the
shell, the kernel, and hardware work together.

## 3.1 🧩 Main components

1.  Hardware
2.  Kernel
3.  Shell
4.  User applications

### 🎨 Architecture diagram

``` mermaid
flowchart TB
    APP[User Applications<br/>Browser, Editor, Media Player]
    SH[Shell<br/>Bash, Zsh]
    K[Linux Kernel<br/>Processes, Memory, Filesystems, Devices]
    HW[Hardware<br/>CPU, RAM, Disk, Keyboard, Display]

    APP <--> SH
    SH <--> K
    K <--> HW
```

This is a simplified learning diagram. In a real Linux system,
applications can request kernel services through system calls without
going through an interactive shell. The shell is one way for a user to
enter commands.

## 3.2 Hardware

**Hardware** means the physical parts of a computer.

Examples:

-   **CPU:** Executes instructions.
-   **RAM:** Holds data and instructions currently in use.
-   **Storage:** Keeps files and programs when power is off.
-   **Keyboard and mouse:** Provide user input.
-   **Display:** Shows visual output.
-   **Network adapter:** Connects the computer to a network.

Hardware provides the physical resources that the operating system
manages.

## 3.3 Kernel

The **kernel** is the core of the operating system. It runs with special
privileges and manages important system resources.

### ⚙️ Main responsibilities of the kernel

  -----------------------------------------------------------------------
  Responsibility          Explanation             Simple example
  ----------------------- ----------------------- -----------------------
  Process management      Creates, schedules, and Sharing CPU time
                          manages processes       between programs

  Memory management       Tracks and allocates    Providing RAM to an
                          memory                  application

  Device management       Coordinates access to   Communicating with a
                          hardware through        USB device
                          drivers                 

  File-system support     Provides file-system    Opening or saving a
                          operations              file

  Networking              Provides networking     Sending and receiving
                          functionality           network data

  Security and access     Enforces permissions    Checking whether a user
  control                 and other restrictions  can access a file
  -----------------------------------------------------------------------

### Example: opening an application

When you open a browser:

1.  You request that the browser start.
2.  The operating system starts a process for it.
3.  The kernel helps allocate memory and CPU time.
4.  The browser may request files and network access.
5.  The kernel coordinates the relevant system resources.

## 3.4 Shell

A **shell** is a program that provides a command-line interface. It
reads commands, interprets them, and starts programs or requests
services as needed.

Popular shells include:

  Shell   Description
  ------- ------------------------------------------------------
  Bash    Common on Linux systems and widely used in scripting
  Zsh     An interactive shell with customization features
  Fish    A shell designed to be user-friendly

Example command:

``` bash
pwd
```

The shell interprets the command and runs the program that prints the
current working directory.

> 🟦 **Remember:** A terminal is the application or window in which you
> interact with a shell. The shell is the command interpreter running
> inside it. They are related, but they are not the same thing.

## 3.5 User applications

User applications are programs that help people perform tasks.

Examples:

-   Firefox or another web browser
-   Visual Studio Code
-   Text editors
-   Media players
-   Office applications
-   Programming tools

Applications use operating-system services to access files, memory,
networks, and devices.

## 3.6 Quick comparison

  Component           Main role
  ------------------- --------------------------------------------
  Hardware            Physical computer resources
  Kernel              Manages hardware and core system resources
  Shell               Interprets commands entered by the user
  User applications   Help users perform tasks

### Check your understanding

**Question:** Is Bash the Linux kernel?

**Answer:** No. Bash is a shell. The Linux kernel is the core system
component that manages resources and hardware.

------------------------------------------------------------------------

# 4. 💻 Ubuntu Virtual Machine Orientation

## 4.1 🟠 What is Ubuntu?

**Ubuntu** is a Linux distribution based on Debian. It is available in
desktop and server editions and is commonly used for learning Linux,
software development, and server administration.

Ubuntu provides both:

-   A **Graphical User Interface (GUI)**, with windows, menus, icons,
    and a desktop.
-   A **Command-Line Interface (CLI)**, where users enter commands in a
    terminal.

## 4.2 🖥️ What is a virtual machine?

A **Virtual Machine (VM)** is a software-based computer that runs inside
a physical computer.

The physical computer is called the **host machine**. The virtual
computer is called the **guest machine**.

For example:

-   Host machine: Your physical laptop running macOS or Windows.
-   Virtualization software: Oracle VirtualBox.
-   Guest machine: Ubuntu running inside VirtualBox.

``` mermaid
flowchart TB
    subgraph HOST["Physical Computer (Host)"]
        OS[Host Operating System<br/>macOS / Windows / Linux]
        V[Virtualization Software<br/>VirtualBox]
        subgraph GUEST["Virtual Machine (Guest)"]
            UB[Ubuntu Linux]
            APPS[Terminal and Linux Applications]
            UB --> APPS
        end
        OS --> V
        V --> GUEST
    end
```

A VM has virtual hardware such as virtual CPU cores, RAM, storage, and
network devices. The virtualization software connects these virtual
resources to the host computer's resources.

### Why use a VM for learning Linux?

-   Practice Linux without replacing your main operating system.
-   Create and delete practice environments.
-   Experiment with commands in an isolated guest system.
-   Learn system administration safely when using a disposable VM.
-   Run a Linux environment on a computer that uses another operating
    system.

> 🟥 **Safety note:** A virtual machine is not automatically risk-free. Commands can still
> delete guest data, and shared folders or network access can connect
> the VM to the host. Always check commands before running them.

## 4.3 ▶️ Starting an Ubuntu VM

The exact screens may differ slightly depending on the VirtualBox
version and VM configuration.

1.  Open VirtualBox.
2.  Select the Ubuntu virtual machine.
3.  Click **Start**.
4.  Wait for Ubuntu to boot.
5.  If a login screen appears, select your account and enter the
    password.

## 4.4 Logging in to Ubuntu

A user account usually has:

-   A username
-   A password
-   A home directory
-   Permissions that determine what the account can access

After successful login, Ubuntu displays the desktop.

## 4.5 Getting familiar with the Ubuntu desktop

Common desktop elements include:

  Element                     Purpose
  --------------------------- ----------------------------------------------------
  Top bar                     Displays system status and controls
  Activities / Applications   Helps locate and launch applications
  Dock                        Provides shortcuts to frequently used applications
  File Manager                Browses files and directories
  Settings                    Configures system preferences
  Terminal                    Opens a command-line session

## 4.6 Opening the Terminal

A common Ubuntu shortcut is:

``` text
Ctrl + Alt + T
```

You can also search for **Terminal** in the application launcher.

The terminal is where you will enter Linux commands throughout this
course.

## 4.7 ⏻ Shutting down Ubuntu safely

When you finish working:

1.  Save your open files.
2.  Close applications.
3.  Open the system menu.
4.  Select **Power Off / Log Out**.
5.  Choose **Power Off** and confirm if prompted.

You can also shut down Ubuntu from the terminal:

``` bash
sudo shutdown now
```

This requests an immediate system shutdown. Ubuntu may ask for your
password because `sudo` runs the command with administrator privileges.

### Shutdown, restart, and suspend

  -----------------------------------------------------------------------
  Action                              Meaning
  ----------------------------------- -----------------------------------
  Shut down                           Turns off the guest operating
                                      system

  Restart                             Shuts down and starts the guest
                                      operating system again

  Suspend                             Pauses the VM's current state,
                                      depending on the virtualization
                                      software
  -----------------------------------------------------------------------

Do not simply close the VM window without understanding the option
selected. VirtualBox may offer to save the machine state, send a
shutdown signal, or power off the VM.

------------------------------------------------------------------------

# 5. ⌨️ Understanding the Linux Terminal Prompt

When you open a Linux terminal, you may see a prompt similar to:

``` text
akash@ubuntu:~$
```

The exact text depends on your username, computer name, shell
configuration, and current directory.

## 5.1 🧭 Parts of the prompt

``` text
akash @ ubuntu : ~ $
  |      |       | |
  |      |       | +-- Prompt symbol
  |      |       +---- Current directory
  |      +------------ Hostname
  +------------------- Username
```

  -----------------------------------------------------------------------
  Part                    Example                 Meaning
  ----------------------- ----------------------- -----------------------
  Username                `akash`                 The account currently
                                                  using the shell

  Hostname                `ubuntu`                The computer's
                                                  network/system name

  Current directory       `~`                     The directory in which
                                                  commands will run by
                                                  default

  Prompt symbol           `$`                     Commonly indicates a
                                                  regular-user shell
  -----------------------------------------------------------------------

## 5.2 What does `~` mean?

The tilde (`~`) is shorthand for the current user's home directory.

For example, if the username is `akash`, the home directory may be:

``` text
/home/akash
```

So, when the prompt shows:

``` text
akash@ubuntu:~$
```

the current directory is likely `/home/akash`.

You can confirm it using:

``` bash
pwd
```

## 5.3 Difference between `$` and `#`

You may see two common prompt symbols:

``` text
akash@ubuntu:~$
```

This commonly represents a regular-user shell.

``` text
root@ubuntu:~#
```

This commonly represents the root user's shell.

The **root user** is the administrator account on a Linux system and has
extensive privileges.

> 🟥 **Important:** The `$` and `#` characters are prompt symbols. Do not
> type them when copying a command from notes unless they are explicitly
> part of the command.

## 5.4 🧱 Basic command structure

A typical command follows this pattern:

``` text
command [options] [arguments]
```

-   **Command:** The program or operation to run.
-   **Option:** Changes or controls how the command behaves.
-   **Argument:** Supplies information or identifies the target.

Square brackets in this notation mean that an item is optional; do not
type the brackets themselves.

### Example 1: Command without an option or argument

``` bash
pwd
```

`pwd` prints the current working directory.

### Example 2: Command with an option

``` bash
ls -l
```

-   `ls` is the command.
-   `-l` is an option that requests long-format output.

### Example 3: Command with an argument

``` bash
ls /home
```

-   `ls` is the command.
-   `/home` is the directory whose contents should be listed.

### Example 4: Command with an option and an argument

``` bash
ls -l /home
```

-   `ls` is the command.
-   `-l` is the option.
-   `/home` is the argument.

## 5.5 Commands are case-sensitive

Linux command names and file names are generally case-sensitive.

For example:

``` bash
pwd
```

is a valid command, while:

``` bash
PWD
```

is not the same command.

Similarly, these can be three different file names:

``` text
notes.txt
Notes.txt
NOTES.txt
```

------------------------------------------------------------------------

# 6. 🔎 Basic System-Information Commands

In this practical section, you will execute five commands to learn about
the current Linux system and user session:

1.  `whoami`
2.  `hostname`
3.  `date`
4.  `uname -a`
5.  `pwd`

Run each command separately and observe the output.

## 6.1 👤 `whoami` --- Display the current username

### Purpose

The `whoami` command displays the username associated with the current
effective user identity.

### Syntax

``` bash
whoami
```

### Example

``` bash
whoami
```

Possible output:

``` text
akash
```

### Explanation

The output tells you which user account is currently being used by the
shell.

**Try it:** Log in to Ubuntu and run `whoami`. Record the username
displayed.

------------------------------------------------------------------------

## 6.2 🖥️ `hostname` --- Display the computer name

### Purpose

The `hostname` command displays the system's configured hostname.

A hostname is a name used to identify a computer on a network or within
the system.

### Syntax

``` bash
hostname
```

### Example

``` bash
hostname
```

Possible output:

``` text
ubuntu
```

Your output may be different because the hostname depends on your VM
configuration.

**Try it:** Run `hostname` and record the name displayed.

------------------------------------------------------------------------

## 6.3 🕒 `date` --- Display the current date and time

### Purpose

The `date` command displays the system's current date and time.

### Syntax

``` bash
date
```

### Example

``` bash
date
```

Possible output:

``` text
Tue Dec 15 10:30:00 IST 2026
```

The displayed value is only an example. Your actual output depends on
the system clock, timezone, and date format.

### Why is this command useful?

-   Checking the system date and time.
-   Checking whether a VM has the expected timezone.
-   Recording when a task was performed.
-   Using timestamps in scripts and logs.

**Try it:** Run `date` and record the complete output.

------------------------------------------------------------------------

## 6.4 ⚙️ `uname -a` --- Display detailed kernel and system information

### Purpose

The `uname` command displays information about the system. The `-a`
option requests all information supported by that implementation.

### Syntax

``` bash
uname -a
```

### Example output

``` text
Linux ubuntu 6.8.0-xx-generic #xx-Ubuntu SMP x86_64 GNU/Linux
```

The values above are illustrative. Your kernel version and other details
will differ.

### Understanding the output

  Field                Meaning
  -------------------- ----------------------------------------
  `Linux`              Kernel name
  `ubuntu`             Hostname
  `6.8.0-xx-generic`   Example kernel release
  Build information    Details about the kernel build
  `x86_64`             Example machine architecture
  `GNU/Linux`          Operating-system identification string

The exact fields and formatting can vary by system.

### Other useful `uname` options

  Command      Information displayed
  ------------ ----------------------------------
  `uname`      Kernel name
  `uname -s`   Kernel name
  `uname -r`   Kernel release
  `uname -v`   Kernel version/build information
  `uname -m`   Machine hardware architecture
  `uname -n`   Network node hostname
  `uname -a`   All available system information

**Try it:** Execute `uname -a`. Identify the kernel name, release, and
machine architecture in your output.

------------------------------------------------------------------------

## 6.5 📂 `pwd` --- Print the current working directory

### Purpose

The `pwd` command prints the absolute path of the current working
directory.

A **working directory** is the directory that the shell currently treats
as the starting location for relative paths.

### Syntax

``` bash
pwd
```

### Example

``` bash
pwd
```

Possible output:

``` text
/home/akash
```

### Understanding the path

``` text
/       home       akash
|         |          |
Root   Home folder  User folder
```

This means:

-   `/` is the root of the Linux file-system hierarchy.
-   `/home` contains users' home directories on a typical Ubuntu
    installation.
-   `/home/akash` is the home directory for the user `akash`.

Your actual username and path may differ.

**Try it:** Run `pwd` and record the full path.

------------------------------------------------------------------------

# 7. 🧪 Combined Practical: Linux System Information Report

Now combine the commands into one short practical activity.

## 7.1 🎯 Objective

To identify the current user, computer name, date and time, kernel
information, and current working directory of an Ubuntu system.

## 7.2 📝 Procedure

1.  Start the Ubuntu virtual machine.
2.  Log in to your user account.
3.  Open the Terminal.
4.  Execute each command below.
5.  Observe and record the actual output.
6.  Prepare the system-information report.

### Commands to execute

``` bash
whoami
```

``` bash
hostname
```

``` bash
date
```

``` bash
uname -a
```

``` bash
pwd
```

### Optional: Run all five commands together

You can also execute them in one line by separating commands with
semicolons:

``` bash
whoami; hostname; date; uname -a; pwd
```

The shell runs the commands from left to right. A semicolon separates
commands; it does not require the previous command to succeed before the
next one runs.

## 7.3 📋 Report template

Copy this table into your practical notebook and fill in the values from
your own Ubuntu system.

    S. No. Information required            Command      Your observed output
  -------- ------------------------------- ------------ ----------------------
         1 Current username                `whoami`     
         2 Computer hostname               `hostname`   
         3 Current date and time           `date`       
         4 Kernel and system information   `uname -a`   
         5 Current working directory       `pwd`        

## 7.4 ✅ Expected learning

After completing this practical, you should be able to:

-   Identify the user account currently running the shell.
-   Find the hostname of your Ubuntu VM.
-   Check the system date and time.
-   Identify the Linux kernel and machine architecture.
-   Find the current working directory.

------------------------------------------------------------------------

# 8. 🛠️ Common Mistakes and Troubleshooting

  --------------------------------------------------------------------------
  Problem                    Possible reason         What to do
  -------------------------- ----------------------- -----------------------
  `command not found`        Command is misspelled   Check spelling and
                             or unavailable          capitalization

  `PWD: command not found`   Linux commands are      Use lowercase `pwd`
                             case-sensitive          

  Output differs from the    Different username,     Record your actual
  example                    hostname, time, or      output
                             kernel                  

  Terminal window does not   Shortcut or desktop     Search for Terminal in
  open                       environment differs     Applications

  VM does not start          VM configuration or     Check the VM settings
                             virtualization issue    and available host
                                                     resources

  Password characters do not Linux terminal hides    Type the password and
  appear                     password input          press Enter
  --------------------------------------------------------------------------

### Important terminal behavior

When entering a password in a Linux terminal, characters may not appear
on the screen---not even dots or asterisks. This is normal. Type the
password carefully and press Enter.

------------------------------------------------------------------------

# 9. ✍️ Practice Questions

## A. Short-answer questions

1.  What is an operating system?
2.  What is Unix?
3.  What is Linux?
4.  Who created the Linux kernel, and in which year was it first
    released?
5.  What is a Linux distribution?
6.  Write the names of any four Linux distributions.
7.  Mention four common areas where Linux is used.
8.  What is the Linux kernel?
9.  What is a shell?
10. What is the difference between a terminal and a shell?
11. What is a virtual machine?
12. Differentiate between a host machine and a guest machine.
13. What does the `~` symbol represent in a Linux prompt?
14. What is the difference between `$` and `#` in a typical Linux
    prompt?
15. Why are Linux commands considered case-sensitive?

## B. Command-based questions

Write the command for each task.

  Task                                    Your command
  --------------------------------------- --------------
  Display the current username            
  Display the computer hostname           
  Display the current date and time       
  Display detailed kernel information     
  Display the current working directory   
  Display only the kernel release         
  Display the machine architecture        

## C. Practical assignment

**Assignment: Prepare a Linux System Information Report**

1.  Start your Ubuntu VM.
2.  Log in using your assigned user account.
3.  Open the terminal.
4.  Execute all five commands:
    -   `whoami`
    -   `hostname`
    -   `date`
    -   `uname -a`
    -   `pwd`
5.  Record the actual output of each command.
6.  Identify the kernel release and machine architecture from
    `uname -a`.
7.  Submit the completed report with screenshots of your terminal.

------------------------------------------------------------------------

# 10. 📌 Quick Revision

  -----------------------------------------------------------------------
  Term / Command                      Remember
  ----------------------------------- -----------------------------------
  Operating System                    Manages hardware and provides
                                      services to applications

  Unix                                An influential operating-system
                                      family

  Linux                               An open-source, Unix-like
                                      operating-system family built
                                      around the Linux kernel

  Distribution                        A complete operating-system package
                                      built around the Linux kernel

  Kernel                              Core component that manages system
                                      resources

  Shell                               Program that interprets commands

  Terminal                            Application/window used to interact
                                      with a shell

  Virtual Machine                     Software-based computer running on
                                      a host

  `whoami`                            Displays the current username

  `hostname`                          Displays the computer's hostname

  `date`                              Displays the current date and time

  `uname -a`                          Displays detailed kernel/system
                                      information

  `pwd`                               Displays the current working
                                      directory

  `~`                                 Current user's home directory

  `$`                                 Typical regular-user prompt symbol

  `#`                                 Typical root-user prompt symbol
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 🌟 Final takeaway

Linux is an operating-system family built around the Linux kernel. A
Linux distribution such as Ubuntu combines the kernel with utilities,
applications, and tools to provide a usable system.

The terminal gives users a powerful way to interact with Linux. Before
learning file management, permissions, scripting, and administration,
become comfortable with the terminal prompt and the five basic commands
covered in this topic.

**Practice these commands until you can explain what each one does and
interpret its output without looking at the notes.**


---

# 11. 🧾 Final Command Summary — All Commands Used in This Topic

Use this table as a quick reference whenever you revise Topic 1. Commands are shown exactly as they should be typed in the terminal.

| Command | Purpose | Example / What to remember |
|---|---|---|
| `whoami` | Displays the current effective username | `whoami` |
| `hostname` | Displays the computer's hostname | `hostname` |
| `date` | Displays the current system date and time | `date` |
| `uname` | Displays the kernel name | `uname` |
| `uname -a` | Displays all available system information | `uname -a` |
| `uname -s` | Displays the kernel name | `uname -s` |
| `uname -r` | Displays the kernel release | `uname -r` |
| `uname -v` | Displays kernel version/build information | `uname -v` |
| `uname -m` | Displays the machine hardware architecture | `uname -m` |
| `uname -n` | Displays the network node hostname | `uname -n` |
| `pwd` | Prints the current working directory | `pwd` |
| `sudo shutdown now` | Requests an immediate system shutdown with administrator privileges | Save your work before running it |
| `whoami; hostname; date; uname -a; pwd` | Runs all five basic information commands in sequence | Semicolons separate commands |

## Quick command practice

Run these commands one at a time and explain the output in your own words:

```bash
whoami
hostname
date
uname -a
pwd
```

Then try the combined command:

```bash
whoami; hostname; date; uname -a; pwd
```

### 🟩 What should you remember?

- Commands are generally written in lowercase and are case-sensitive.
- Type only the command—not the terminal prompt such as `$` or `#`.
- Your output may be different from the examples because your username, hostname, date, kernel, and directory can be different.
- Read a command before executing it, especially if it can shut down the system or change files.

> 🎓 **Topic 1 complete!** You can now identify your Linux user and computer, check the system date, inspect basic kernel information, and find your current working directory.
