# Problem

- Should a program commonly used by users (e.g, browser) be able to modify critical components like file system layout?
- Should a program be able to directly access physical RAM? should a browser be able to access the memory space of an email client and accidentally change something that led to the mail client crashing unexpectedly?
=> OS developers must find a way to prevent all of these from happening.
# Solution
- The computer should only allow trusted code to be able to access critical parts.
- CPU separates multiple privilege levels. e.g: user mode and kernel mode.
	- Kernel mode is only used for trusted code, such as OS, to access system's critical components like file system, memory, etc.
	- User mode is used for normal programs. In this mode, the program cannot access system critical components. If a program wants to do a low-level operation, it must call special functions provided by the OS - system calls. The CPU then switches mode to kernel mode -> it jumps to the binaries of that system call and execute the instructions.