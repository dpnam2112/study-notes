# What is it?
- A means to communicate between two processes
- It's literally analogous to a pipe in the real world: it has two ends, but there is a subtle difference: In a real-world pipe, you can pour water into either ends, but with OS pipes, you can only write into one endpoint and read from at the other.
- Technically, the kernel provides processes two file descriptors: one for reading data and one is for writing data. 
- Question: Why does an OS pipe not use only one file descriptor for both read and write?
	- If implemented in this way, a process could not distinguish whether the data read came from itself or the other process.  