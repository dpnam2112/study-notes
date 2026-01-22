## Motivation
Some problems regarding program execution that developers must solve when designing an OS kernel:
- Isolation: When using a computer, a user may use multiple softwares, programs in parallel. When executing these programs, a kernel must ensure these executions are isolated from each other. Imaging that a program execution were able to interfere the work of another, that would cause a chaos!
- A process should not know much about how the kernel interacts with other low-level components like memory, disk storage, etc on behalf of it. There could be misuses from application programmers. The kernel should provide a generic interface as much as possible, regardless of varying low-level hardware specifications.
## What is a process?
- A program is just an executable binary file.
- A process is a program in execution along with execution state.
- What is an execution state? Execution state is about:
	- What is the instruction being executed by the CPU?
	- What is the current function being called?
	- What is the value a variable is holding during the execution?
