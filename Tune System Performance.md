***
Chapter 6

This is not so much important chapter, leaving for later
***


A **_signal_** is a software interrupt delivered to a process, signals report events to an executing program.

Events that generate a signal can be an error, an external event (an I/O request or an expired timer), or by the explicit use of a signal-sending command or keyboard sequence. Signals have a short (HUP) and proper (SIGHUP) name.

| Signal       | Name | Definition                                                                                                                                                                                                                                 |
| ------------ | ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1            | HUP  | Hangup : Reports termination of the controlling process of a terminal. Also requests process re-initialization (configuration reload) without termination.                                                                                 |
| 2            | INT  | Keyboard interrupt : Causes program termination. It can be blocked or handled. Sent by pressing the INTR (Interrupt) key sequence (Ctrl+c).                                                                                                |
| 3            | QUIT | Keyboard quit : Similar to SIGINT; adds a process dump at termination. Sent by pressing the QUIT key sequence (Ctrl+\).                                                                                                                    |
| 9            | KILL | Kill, unblockable : Causes abrupt program termination. It cannot be blocked, ignored, or handled; consistently fatal.                                                                                                                      |
| 15 _default_ | TERM | Terminate : Causes program termination. Unlike SIGKILL, it can be blocked, ignored, or handled. The "clean" way to ask a program to terminate; it allows the program to complete essential operations and self-cleanup before termination. |
| 18           | CONT | Continue : Sent to a process to resume if stopped. It cannot be blocked. Even if handled, it always resumes the process.                                                                                                                   |
| 19           | STOP | Stop, unblockable : Suspends the process. It cannot be blocked or handled.                                                                                                                                                                 |
| 20           | TSTP | Keyboard stop : Unlike SIGSTOP, it can be blocked, ignored, or handled. Sent by pressing the suspend key sequence (Ctrl+z).                                                                                                                |
Each signal has a default action, usually one of the following:
- Term : Terminate a program (exit) immediately.
- Core : Save a program's memory image (core dump), and then terminate.
- Stop : Stop a running program (suspend) and wait to continue (resume).
Programs react to the expected event signals by implementing handler routines to ignore, replace, or extend a signal's default action.

Signals can be sent by a key sequence like Ctrl+Z or with the signal-sending command `kill` which you can use to send signals either by name or by number.
**NOTE:** It's advised to use signal names instead of numbers, since numbers may vary between Linux distributions.

```
[root@localhost ~]# ps
    PID TTY          TIME CMD
   7517 pts/3    00:00:00 sudo
   7521 pts/3    00:00:00 bash
   7869 pts/3    00:00:00 ps
[root@localhost ~]# kill -SIGKILL 7517
[root@localhost ~]# Killed
[u1@localhost ~]$

```