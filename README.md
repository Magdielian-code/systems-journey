# Systems Journey

From zero C to contributing to the Linux kernel and building database engines. Eleven stages, every resource free, paced for about 6 hours a week on Ubuntu (about 2½ years; closer to 2 at 8 hours a week).

**Interactive version with progress bars:** https://magdielian-code.github.io/systems-journey/

Tick boxes here by editing this file (`- [ ]` → `- [x]`) and committing, so the history records your progress.

## How to work through it

- **Weekly rhythm (6 h):** two weekday evenings of 1.5 h for reading and small exercises, one 3 h weekend block for the stage project.
- **Type everything yourself.** Use AI and forums to explain errors, never to write the thing you are learning.
- **Struggle for 30 minutes** before you look anything up, and write down what you tried.
- **Compile strictly from day one:** `gcc -Wall -Wextra -Werror -g -fsanitize=address,undefined`, then confirm with `valgrind`.
- **Keep a LOG.md:** date, what you learned, what broke.
- **Textbooks are not read cover to cover** unless the note says so. Each note lists the chapters for that stage.
- **Do not skip a "Done when".** If you can't pass it, stay on the stage.

## The route

| # | Stage | Track | Weeks |
|---|---|---|---|
| 0 | [Ubuntu, the shell and git](#stage-0) | Foundations and systems | 3 |
| 1 | [Learn C properly](#stage-1) | Foundations and systems | 10 |
| 2 | [How the computer actually runs your C](#stage-2) | Foundations and systems | 10 |
| 3 | [Data structures and your own allocator](#stage-3) | Foundations and systems | 10 |
| 4 | [Processes, files, signals and threads](#stage-4) | Foundations and systems | 12 |
| 5 | [Sockets, event loops and mini-redis](#stage-5) | Foundations and systems | 8 |
| 6 | [Inside a real kernel with xv6](#stage-6) | Foundations and systems | 14 |
| 7 | [How data survives power loss, in C](#stage-7) | Databases | 16 |
| 8 | [Choose: learn Rust, or go deeper into C concurrency](#stage-8) | Rust or C | Rust 10 / C 8 |
| 9 | [LSM trees and your first database contribution](#stage-9) | Rust or C | Rust 14 / C 16 |
| 10 | [From your first module to an accepted patch](#stage-10) | Linux kernel | 16 |

After stage 6, stages 7 to 10 can be reordered. Stages 8 and 9 each have a Rust path and a C path: pick one.

<a id="stage-0"></a>

## Stage 0: Ubuntu, the shell and git

*Foundations and systems · 3 weeks at ~6 h/week*

Every later stage happens in a terminal. Being slow here makes everything after it feel harder than it is.

### What to learn

- Shell navigation, pipes, redirection, grep, find, xargs
- Reading man pages instead of searching first
- Bash scripts with variables, loops and exit codes
- A terminal editor (vim or nano) plus VS Code
- Git: commit, branch, merge, rebase, push, writing good commit messages

### Read and watch (all free)

- [MIT Missing Semester](https://missing.csail.mit.edu/): Watch 2026 lectures 1 to 5 (shell, command-line environment, development tools, debugging, git). Then the 2020 edition's lectures on shell tools and scripting, editors (vim) and data wrangling, still on the same site under /2020/.
- [The Linux Command Line (William Shotts)](https://linuxcommand.org/tlcl.php): Free PDF. Part 1 (learning the shell) and part 2 (configuration and environment) now. Part 3 (common tasks) skim. Part 4 (writing shell scripts) when you write your backup script.
- [Pro Git, chapters 1 to 3](https://git-scm.com/book/en/v2): Free book. Branching (ch. 3) matters for the kernel's workflow later.
- [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/): A game played over SSH that drills the commands. Aim for level 20.

### Build and push

- [ ] Install the toolchain: `sudo apt install build-essential gdb valgrind git make clang manpages-dev strace`
- [ ] Create the `systems-journey` repo with the layout above and a LOG.md
- [ ] Reach Bandit level 20
- [ ] Write a bash script that backs up a folder into a dated .tar.gz and keeps only the last 5

**Done when:**

- [ ] You can chain grep, sort, uniq and wc to answer a question about a log file, write a 20-line script, and branch, commit and push without looking anything up.

<a id="stage-1"></a>

## Stage 1: Learn C properly

*Foundations and systems · 10 weeks at ~6 h/week*

You said you're new to C, so this stage replaces Gemini's "shake off rust". Pointers, arrays and the heap must feel ordinary before anything else on this page makes sense.

### What to learn

- Types, operators, control flow, functions
- Arrays, strings and why C strings end in `\0`
- Pointers, pointer arithmetic, pointers to pointers
- Stack vs heap, malloc, free, and leaks
- Structs, header files, multiple .c files, Makefiles
- File I/O with fopen, fread, fgets
- gdb breakpoints and backtraces, valgrind, AddressSanitizer

### Read and watch (all free)

- [CS50x, weeks 1 to 5 (Harvard)](https://cs50.harvard.edu/x/): C, arrays, algorithms, memory, data structures. Free lectures and problem sets. Do the problem sets on your Ubuntu machine.
- [Beej's Guide to C Programming, ch. 1 to 12](https://beej.us/guide/bgc/): Gemini's reading, kept. Read ch. 1 to 12 alongside CS50 (Hello World through Manual Memory Allocation). Later chapters are reference: Multifile Projects and The C Preprocessor in this stage, Bitwise Operations in stage 2, Signal Handling, Threads and Atomics in stage 4.
- [Dive into Systems, ch. 1 to 3](https://diveintosystems.org/book/): Free textbook. Read ch. 1, 2 and 3 in full: C basics, a deeper dive into C, and debugging with gdb and valgrind.
- [Exercism C track](https://exercism.org/tracks/c): Free graded exercises with mentor feedback. Do 2 or 3 a week.
- [Makefile Tutorial](https://makefiletutorial.com/): Enough make to build every project from here on.

### Build and push

- [ ] Finish CS50 problem sets for weeks 1 to 5
- [ ] `mycat`, `mywc` and `mygrep` (substring match, -n and -i flags) that read files or stdin
- [ ] A `linked-list` library (push, pop, insert, remove, reverse) in its own .c/.h with a test file and a Makefile

**Done when:**

- [ ] Your linked list builds with -Wall -Wextra -Werror, its tests pass under -fsanitize=address,undefined, valgrind reports 0 bytes lost, and you can explain on paper what every pointer points to.

<a id="stage-2"></a>

## Stage 2: How the computer actually runs your C

*Foundations and systems · 10 weeks at ~6 h/week*

Kernel code and storage engines are written by people who think in bytes, registers and cache lines. Gemini's plan skips this layer completely.

### What to learn

- Binary, hex, two's complement, bit operations, endianness
- Floating point and why 0.1 + 0.2 is not 0.3
- CPU basics: registers, instructions, the fetch-execute cycle
- x86-64 assembly: mov, arithmetic, jumps, calls, the stack frame
- Memory hierarchy: caches, locality, why access order matters
- Compiling, linking, object files and ELF basics

### Read and watch (all free)

- [Dive into Systems, ch. 4, 5, 6, 7, 10, 11](https://diveintosystems.org/book/): Read these chapters in full: 4 (binary and data representation), 5 (architecture), 6 and 7 (assembly, x86-64), 10 (key assembly takeaways), 11 (storage and the memory hierarchy). Skip ch. 8 (32-bit) and 9 (ARM).
- [CMU 15-213 Introduction to Computer Systems (slides)](https://www.cs.cmu.edu/~213/schedule.html): The schedule page links every lecture's slides publicly; the lecture recordings are for CMU students only, so pair the slides with Dive into Systems. Here: Overview, Bits Bytes and Integers, Machine Programming I to IV, Linking, The Memory Hierarchy, Cache Memories. Stage 3: Dynamic Memory Allocation (basic and advanced). Stage 4: Processes, Exceptional Control Flow, System Level I/O, Virtual Memory, Concurrent Programming, Synchronization. Stage 5: Network Programming I and II.
- [CS:APP labs, self-study handouts](https://csapp.cs.cmu.edu/3e/labs.html): Free official labs used in stages 2 to 5. On each lab, use its `Self-Study Handout` link. The full lab tarballs need an instructor account, but you don't need them.
- [Compiler Explorer](https://godbolt.org/): Paste C, see the assembly line by line. Use it constantly.
- [Optional: Nand2Tetris, part 1](https://www.nand2tetris.org/): Build a computer from logic gates. Great if you enjoy it, not required.

### Build and push

- [ ] `Data Lab`: bit puzzles with a restricted set of operators
- [ ] `Bomb Lab`: defuse it using only gdb and the disassembly
- [ ] `Cache Lab` part A: a cache simulator in C

**Done when:**

- [ ] You can read objdump -d output for a function you wrote and point to its prologue, its locals on the stack and its return, and explain why looping over a 2D array by rows is faster than by columns.

<a id="stage-3"></a>

## Stage 3: Data structures and your own allocator

*Foundations and systems · 10 weeks at ~6 h/week*

This is Gemini's Phase 1, now that you have the base for it. Hash tables, trees and free lists are the raw parts of both Redis and databases.

### What to learn

- Amortised growth of dynamic arrays
- Hashing, collisions (chaining vs open addressing), load factor and resizing
- Binary search trees and a binary heap (priority queue)
- Big-O by measuring, not just on paper
- How malloc works: free lists, splitting, coalescing, fragmentation
- sbrk and mmap system calls

### Read and watch (all free)

- [Open Data Structures](https://opendatastructures.org/): Free textbook. Read ch. 1 (introduction), 2 (array-based lists), 3 (linked lists), 5 (hash tables), 6 (binary trees), 10 (heaps), 11 (sorting). Skip 7 to 9 and 12 to 13 for now. Come back for ch. 14 (B-trees) before stage 7 and ch. 4 (skiplists) before Mini-LSM.
- [Algorithms (Jeff Erickson)](https://jeffe.cs.illinois.edu/teaching/algorithms/): Free textbook. Read ch. 1 (recursion), 2 (backtracking), 5 (basic graph algorithms), 6 (depth-first search). Ch. 3 (dynamic programming) is optional. Skip the rest unless you want interview prep.
- [OSTEP ch. 14 Memory API and ch. 17 Free-Space Management](https://pages.cs.wisc.edu/~remzi/OSTEP/): Read both chapters in full before writing the allocator.
- [CS:APP Malloc Lab](https://csapp.cs.cmu.edu/3e/labs.html): Use the Malloc Lab self-study handout; it includes a test driver for your allocator.

### Build and push

- [ ] `dynamic-array`: an IntVector using malloc and realloc, with push, pop, get, set, insert and tests (your current Gemini task)
- [ ] `hash-table`: string keys to int values, collisions handled, resizes past a load factor
- [ ] `heap`: a binary min-heap used as a priority queue (you'll reuse it for TTLs in mini-redis)
- [ ] `custom-allocator`: my_malloc and my_free on top of mmap or sbrk with a free list and coalescing; benchmark it against malloc

**Done when:**

- [ ] All four pass their tests under ASan and valgrind, your allocator passes the Malloc Lab driver, and you can explain why a hash table resizes and what external fragmentation is.

<a id="stage-4"></a>

## Stage 4: Processes, files, signals and threads

*Foundations and systems · 12 weeks at ~6 h/week*

Before networking or kernels, you need to know what the kernel offers user space: processes, file descriptors and threads.

### What to learn

- Processes: fork, execve, waitpid, exit codes
- File descriptors, open, read, write, pipe, dup2
- Signals and safe signal handlers
- Virtual memory as the OS presents it, mmap
- Threads with pthreads: mutexes, condition variables, deadlock
- strace, ltrace and ThreadSanitizer

### Read and watch (all free)

- [OSTEP: Virtualization and Concurrency parts](https://pages.cs.wisc.edu/~remzi/OSTEP/): Read ch. 4 to 7 (the process, process API, limited direct execution, scheduling intro), 13 (address spaces), 15 (address translation), 18 and 19 (paging, TLBs), then 26 to 32 (concurrency intro, thread API, locks, locked data structures, condition variables, semaphores, concurrency bugs). Skim 8 to 10, 16 and 20 to 23.
- [Linux man pages](https://man7.org/linux/man-pages/): fork(2), execve(2), pipe(2), dup2(2), signal(7), mmap(2), pthreads(7). Read the real docs.
- [Beej's Guide to Interprocess Communication](https://beej.us/guide/bgipc/): Short guide, read it all: pipes, FIFOs, signals, shared memory, message queues.
- [Dive into Systems, ch. 13 and 14](https://diveintosystems.org/book/): Read ch. 13 (the operating system) and 14 (shared memory and pthreads) in full.
- [CS:APP Shell Lab](https://csapp.cs.cmu.edu/3e/labs.html): A job-control shell with a test harness, a good warm-up before your own.

### Build and push

- [ ] `unix-shell`: runs commands with fork and execvp, supports pipes, < and > redirection, cd and exit, and survives Ctrl-C
- [ ] `thread-pool` in C: a bounded work queue with a mutex and condition variables
- [ ] Trace your shell with strace and explain every system call in one run in LOG.md

**Done when:**

- [ ] Your shell correctly runs ls -l | grep .c | wc -l > out.txt, and your thread pool passes a stress test under -fsanitize=thread with no reported races.

<a id="stage-5"></a>

## Stage 5: Sockets, event loops and mini-redis

*Foundations and systems · 8 weeks at ~6 h/week*

This is Gemini's Phase 2 server. epoll-style event loops sit under Redis, Nginx, Node.js and many databases' network layers.

### What to learn

- TCP and UDP sockets, ports, byte order
- Blocking vs non-blocking I/O
- poll and epoll event loops
- Framing a protocol and parsing requests safely
- Timers and expiry with a heap

### Read and watch (all free)

- [Beej's Guide to Network Programming, ch. 1 to 7](https://beej.us/guide/bgnet/): Gemini's reading, kept. Read ch. 1 to 7 in full. The later chapters are reference.
- [Build Your Own Redis with C/C++](https://build-your-own.org/redis/): Free on the web. Read every chapter in order; it is one continuous project. Write it in C using your own hash table and heap. Also read OSTEP ch. 33 (event-based concurrency) here.
- [epoll(7)](https://man7.org/linux/man-pages/man7/epoll.7.html): Read the man page, including the edge-triggered vs level-triggered section.
- [Optional: CS:APP Proxy Lab](https://csapp.cs.cmu.edu/3e/labs.html): A caching, concurrent HTTP proxy.

### Build and push

- [ ] `tcp-echo`: a blocking version, then a poll version
- [ ] `http-server`: serves static files over HTTP/1.0 with correct status codes
- [ ] `mini-redis`: epoll event loop, GET, SET, DEL, and TTL expiry using your heap

**Done when:**

- [ ] mini-redis serves hundreds of concurrent clients from your own load-test script, survives clients disconnecting mid-request, and expires keys on time.

<a id="stage-6"></a>

## Stage 6: Inside a real kernel with xv6

*Foundations and systems · 14 weeks at ~6 h/week*

Writing a Linux module without knowing what a trap, a page table or a buffer cache is leads to cargo-cult code. xv6 is small enough to read fully, and its file-system and crash-recovery parts lead straight into databases.

### What to learn

- System calls and traps from the inside
- Page tables and copy-on-write
- Interrupts, locks and scheduling in a kernel
- File system layers, the buffer cache, logging for crash recovery
- Running and debugging a kernel under QEMU with gdb

### Read and watch (all free)

- [MIT 6.1810 Operating System Engineering](https://pdos.csail.mit.edu/6.1810/): Free xv6 book, code and labs (util, syscall, pgtbl, traps, cow, net, lock, fs, mmap). Read the xv6 book in full, one chapter before each lab, as the schedule assigns it.
- [6.S081 Fall 2020 lecture videos](https://pdos.csail.mit.edu/6.828/2020/schedule.html): The current course has no public videos. The Fall 2020 schedule links a video for every lecture by the same teachers on the same xv6, and the labs barely changed.
- [OSTEP: Persistence part](https://pages.cs.wisc.edu/~remzi/OSTEP/): Read ch. 36 (I/O devices), 37 (hard disk drives), 39 (files and directories), 40 (file system implementation), 42 (crash consistency: FSCK and journaling), 43 (log-structured file systems), 44 (flash SSDs), 45 (data integrity). Ch. 42 and 45 matter most for databases. Skip 38 (RAID) and 41 (FFS).

### Build and push

- [ ] xv6 labs: `util` and `syscall`
- [ ] xv6 labs: `pgtbl` and `traps`
- [ ] xv6 labs: `cow` (copy-on-write fork)
- [ ] xv6 labs: `lock` and `fs`

**Done when:**

- [ ] You have added a system call to xv6, implemented copy-on-write fork, and can trace a read() from user space through the trap, the file system and the buffer cache to the disk driver and back.

<a id="stage-7"></a>

## Stage 7: How data survives power loss, in C

*Databases · 16 weeks at ~6 h/week*

Gemini's Phase 3, plus the parts that make it real: SQLite's own design documents, CMU's projects with an autograder, and the small amount of C++ those projects need.

### What to learn

- Pages, the pager and the buffer pool
- B-trees and B+ trees on disk
- Tokenising and parsing SQL into a bytecode VM
- Write-ahead logging, fsync, checksums and recovery
- Query execution, joins and indexes
- Enough C++ for BusTub: classes, references, RAII, smart pointers, templates

### Read and watch (all free)

- [Let's Build a Simple Database (cstack)](https://cstack.github.io/db_tutorial/): A SQLite clone in C: REPL, parser, pager, B-tree. Do every part in order.
- [CMU 15-445 Intro to Database Systems](https://15445.courses.cs.cmu.edu/): Watch the Fall 2025 lectures on YouTube in order, from the relational model through logging and recovery, timed with the projects. The distributed-database lectures at the end are optional. BusTub projects are public, and the FAQ gives non-CMU students a Gradescope entry code.
- [learncpp.com](https://www.learncpp.com/): Free. Not the whole site: skim chapters 1 to 10, then read ch. 11 (function templates), 12 (references and pointers), 14 and 15 (classes), 16 (std::vector), 22 (move semantics and smart pointers) and 26 (class templates). Roughly 2 to 3 weeks.
- [SQLite: Database File Format, Atomic Commit, WAL](https://www.sqlite.org/fileformat.html): Three short pages, read them all: fileformat.html, atomiccommit.html and wal.html on sqlite.org.
- [Architecture of a Database System](https://www.cs.cmu.edu/~15721-f25/papers/DBMS_Architecture.pdf): Free PDF. Read sections 1 (introduction), 2 (process models), 5 (storage management) and 6 (transactions, concurrency control and recovery). Skim 3, 4 and 7.

### Build and push

- [ ] `sqlite-clone`: finish the cstack tutorial, then add a DELETE statement it doesn't cover
- [ ] `wal-kv-store`: append-only log, CRC32 per record, fsync, replay on startup, compaction
- [ ] A script that kill -9s the WAL store mid-write 1,000 times and checks for corruption
- [ ] BusTub projects 0 (C++ primer), 1 (buffer pool) and 2 (B+ tree index) passing Gradescope

**Done when:**

- [ ] Your WAL store survives the 1,000-crash test with no lost acknowledged writes, and BusTub projects 1 and 2 pass the autograder.

<a id="stage-8"></a>

## Stage 8: Choose: learn Rust, or go deeper into C concurrency

*Rust · Rust path 10 weeks, C path 8 weeks*

Two ways through this stage; pick one. The Rust path opens Turso and Rust kernel drivers, and after a year of C you will see exactly which bugs its compiler stops. The C path skips Rust and goes deep on atomics and lock-free code, which the kernel uses everywhere. Your choice here also decides your path in stage 9.

### Option A: Rust path

#### What to learn

- Ownership, borrowing and lifetimes
- Enums, pattern matching, Result-based error handling
- Traits and generics
- Send, Sync, Arc, Mutex and channels
- Atomics and memory ordering
- unsafe Rust and calling C (FFI)

#### Read and watch (all free)

- [The Rust Programming Language](https://doc.rust-lang.org/book/): Read all 21 chapters in order; it is written to be read whole. Ch. 17 (async) can be skimmed the first time, and ch. 18 (OOP) and 19 (patterns) go quickly. Ch. 21 builds the multithreaded web server.
- [Rustlings](https://rustlings.rust-lang.org/): Do all of them, each set after its matching chapter of the book.
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/): Reference only. Don't read it through; look things up when the book isn't enough.
- [Rust Atomics and Locks (Mara Bos)](https://mara.nl/atomics/): Free online. Read all 10 chapters after the Rust Book. It builds spin locks, channels and Arc from scratch, and ch. 7 (processors) and 8 (OS primitives) tie back to stages 2 and 4.

#### Build and push

- [ ] Finish the Rust Book and Rustlings
- [ ] `thread-pool-server`: the book's final project, extended with graceful shutdown and keep-alive
- [ ] `hash-table-rs`: your Stage 3 hash table in Rust, no crates
- [ ] `wal-kv-rs`: port your WAL store and rerun the kill -9 test

**Done when:**

- [ ] Your Rust WAL store passes the same 1,000-crash test, and you can explain why Rc can't cross threads but Arc can.

### Option B: C path

#### What to learn

- C11 atomics with stdatomic.h and compare-and-swap
- Memory ordering: relaxed, acquire, release, seq_cst
- Spinlocks, ticket locks and how a mutex is built on futex
- Lock-free queues and the ABA problem
- Cache lines and false sharing
- The idea behind RCU

#### Read and watch (all free)

- [Beej's Guide to C: Multithreading and Atomics chapters](https://beej.us/guide/bgc/): Read both chapters in full.
- [Is Parallel Programming Hard? (Paul McKenney)](https://www.kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook.html): Read the chapters Hardware and its Habits, Counting, Locking, Deferred Processing and Memory Ordering. Stage 10 then reuses them.
- [An introduction to lockless algorithms (LWN)](https://lwn.net/Articles/844224/): Paolo Bonzini's series on acquire/release and the kernel's own primitives. Read every part.
- [Preshing on Programming](https://preshing.com/archives/): Free blog; use the archive. Read An Introduction to Lock-Free Programming, Memory Barriers Are Like Source Control Operations, and Acquire and Release Semantics.
- [futex(2) and OSTEP ch. 28 (Locks)](https://man7.org/linux/man-pages/man2/futex.2.html): Reread OSTEP ch. 28's futex section before building your mutex.

#### Build and push

- [ ] `spinlock` and `ticket-lock` with stdatomic.h, benchmarked at 1 to 8 threads
- [ ] `futex-mutex`: a mutex that sleeps in the kernel instead of spinning
- [ ] `spsc-ring`: a lock-free single-producer, single-consumer ring buffer
- [ ] `mpmc-queue` (Michael-Scott) or a reader-writer lock, all run under ThreadSanitizer

**Done when:**

- [ ] Your SPSC ring buffer passes a 10-million-item stress test under ThreadSanitizer, and you can explain acquire/release with a message-passing example and why your futex mutex doesn't burn CPU while waiting.

<a id="stage-9"></a>

## Stage 9: LSM trees and your first database contribution

*Databases · Rust path 14 weeks, C path 16 weeks*

Gemini only covered B-trees. Most modern write-heavy engines (RocksDB, and the storage under TiDB and CockroachDB) are LSM trees. Follow the same path you chose in stage 8. Both end with a merged contribution to a real database.

### Option A: Rust path

#### What to learn

- Memtables, SSTables, Bloom filters, compaction
- MVCC and transaction isolation
- Deterministic simulation testing (how Turso tests itself)
- Reading a large Rust codebase
- Open-source etiquette: issues, small PRs, reviews

#### Read and watch (all free)

- [Mini-LSM: LSM in a Week](https://skyzh.github.io/mini-lsm/): Free tutorial with starter code and tests. Three "weeks" of chapters; expect about 10 weeks at your pace.
- [CMU 15-721 Advanced Database Systems (Spring 2020)](https://15721.courses.cs.cmu.edu/spring2020/schedule.html): Use the Spring 2020 edition: it covers the storage-engine topics, and every lecture has a video. Watch: MVCC design decisions, MVCC protocols, MVCC garbage collection, OLTP indexes (B+Tree), storage models and data layout, recovery protocols. Skip the query compilation, vectorisation and optimiser lectures for now.
- [Readings in Database Systems (the Red Book)](http://www.redbook.io/): Free, short essays. Read the chapters Background, Traditional RDBMS Systems, Techniques Everyone Should Know, New DBMS Architectures, and Weak Isolation and Distribution. Skip the rest.
- [Turso Database on GitHub](https://github.com/tursodatabase/turso): Glauber Costa and Pekka Enberg's rewrite of SQLite in Rust. Read CONTRIBUTING.md first: outside contributors are asked to report bugs as well-documented issues rather than send fixes (you're credited in the fixing commit), while pull requests for features are welcome, kept small and with regression tests.

#### Build and push

- [ ] Mini-LSM week 1: storage format and engine skeleton
- [ ] Mini-LSM week 2: compaction and persistence (week 3 MVCC is a stretch goal)
- [ ] Read Turso's pager and B-tree code next to your cstack clone; write the comparison in LOG.md
- [ ] One accepted contribution to a database project: for Turso, a well-documented bug report with a reproduction or a small feature PR with tests; or a test, docs or bug fix to PostgreSQL or DuckDB

**Done when:**

- [ ] Mini-LSM week 2 tests pass, and you have one accepted contribution to a real database project.

### Option B: C path

#### What to learn

- Memtables, SSTables, Bloom filters, compaction
- MVCC and transaction isolation
- Writing your own test harness, since nothing is provided
- Fuzzing with libFuzzer to compare your engine against a simple model
- PostgreSQL's or Valkey's contribution process

#### Read and watch (all free)

- [Mini-LSM: LSM in a Week, as a design guide](https://skyzh.github.io/mini-lsm/): Read the chapters for their explanations and diagrams, then write the C code and tests yourself. Takes longer than the Rust path.
- [LevelDB implementation notes](https://github.com/google/leveldb/blob/main/doc/impl.md): Short design doc from the engine that started the modern LSM family. Read it all, plus table_format.md in the same folder.
- [CMU 15-721 Advanced Database Systems (Spring 2020)](https://15721.courses.cs.cmu.edu/spring2020/schedule.html): Same lectures as the Rust path: the three MVCC lectures, OLTP indexes (B+Tree), storage models, recovery protocols.
- [Readings in Database Systems (the Red Book)](http://www.redbook.io/): Same chapters as the Rust path.
- [PostgreSQL: Submitting a Patch](https://wiki.postgresql.org/wiki/Submitting_a_Patch): Postgres is written in C. Patches go to the pgsql-hackers mailing list and into a CommitFest, like the kernel's email workflow. The page asks new contributors to start by reviewing others' patches.
- [Valkey on GitHub](https://github.com/valkey-io/valkey): The open-source fork of Redis, in C. It continues your mini-redis work. Read CONTRIBUTING.md first.

#### Build and push

- [ ] `lsm-c` part 1: skiplist memtable (Open Data Structures ch. 4), SSTable format with a block index
- [ ] `lsm-c` part 2: Bloom filters, reuse your stage 7 WAL, compaction
- [ ] A test suite plus a libFuzzer target that checks lsm-c against a simple in-memory map
- [ ] One merged contribution to PostgreSQL or Valkey: a test, a docs fix or a bug fix

**Done when:**

- [ ] lsm-c passes your kill -9 test and an hour of fuzzing with no mismatches, and you have one merged contribution to a real database project.

<a id="stage-10"></a>

## Stage 10: From your first module to an accepted patch

*Linux kernel · 16 weeks at ~6 h/week*

Gemini stopped at insmod. Contributing means building and booting your own kernel, finding something real to fix, and getting a patch accepted through the mailing lists. The kernel is still overwhelmingly C, so your C stages pay off here; Rust drivers are a growing second door.

### What to learn

- Kernel modules, kernel APIs and memory allocation (kmalloc, GFP flags)
- Character devices, ioctl, procfs and sysfs
- Kernel locking and RCU
- Configuring, building and booting a kernel in QEMU
- The patch workflow: checkpatch.pl, get_maintainer.pl, git format-patch, git send-email, b4
- Reading lore.kernel.org threads and replying properly

### Read and watch (all free)

- [The Linux Kernel Module Programming Guide](https://sysprog21.github.io/lkmpg/): Gemini's reading, kept. Short; read it all, typing every example.
- [Linux Kernel Teaching (labs)](https://linux-kernel-labs.github.io/): Do these labs: introduction, kernel modules, kernel API, character device drivers, I/O access and interrupts, deferred work. Block devices and file systems are optional, but useful if you lean toward storage.
- [LFD103: A Beginner's Guide to Linux Kernel Development](https://training.linuxfoundation.org/training/a-beginners-guide-to-linux-kernel-development-lfd103/): Free Linux Foundation course by Shuah Khan, 12 to 16 hours. Do all of it.
- [Kernel docs: development process and submitting patches](https://docs.kernel.org/process/submitting-patches.html): Read these three in full: submitting-patches, development-process and coding-style. Also read Pro Git ch. 5 (Distributed Git), which covers format-patch and send-email.
- [KernelNewbies: First Kernel Patch](https://kernelnewbies.org/FirstKernelPatch): Step-by-step first patch.
- [Bootlin docs and Elixir](https://bootlin.com/docs/): Use the Linux kernel and driver development training slides as reference, not cover to cover. Use elixir.bootlin.com to browse the kernel source by symbol.
- [Is Parallel Programming Hard? (Paul McKenney)](https://www.kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook.html): Free, but very large. Read only the chapters Introduction, Hardware and its Habits, Counting, Locking and Deferred Processing (RCU). Memory Ordering is for later.
- [Rust for Linux](https://rust-for-linux.com/): For writing drivers in Rust once you're comfortable.
- [Optional: Writing an OS in Rust (Phil Oppermann)](https://os.phil-opp.com/): Gemini's blog-os project. Fun and educational, but optional: it doesn't lead to Linux contributions.

### Build and push

- [ ] `hello-module`: load with insmod, read output in dmesg, remove with rmmod. If Ubuntu has Secure Boot on, unsigned modules are rejected: use the guide's QEMU setup in devtools/, or sign your module
- [ ] `chardev`: a /dev device with read, write and ioctl, plus a sysfs entry
- [ ] Build a kernel from Linus's tree and boot it in QEMU (virtme-ng makes this quick)
- [ ] Finish LFD103
- [ ] Send your first patch with git send-email to the list get_maintainer.pl names (a cleanup in drivers/staging is the usual start)
- [ ] Respond to review and send a v2

**Done when:**

- [ ] A patch of yours is accepted into a maintainer's tree. Then apply to the LFX Linux Kernel Mentorship, which expects LFD103 done before you apply.

## After stage 10: choose one subsystem and stay with it

The kernel is split into subsystems, each with its own maintainers, mailing list and habits. Pick one and go deep.

| Subsystem | What it covers | Why it fits | How to start |
|---|---|---|---|
| Filesystems (ext4, XFS, btrfs; linux-fsdevel list) **★ Best fit for both goals** | How files, directories and metadata are stored on disk, and what fsync really guarantees. | Databases trust the filesystem for durability. Journaling and crash consistency from stages 6 and 7 are daily work here. | Run [xfstests](https://git.kernel.org/pub/scm/fs/xfs/xfstests-dev.git) against ext4 or XFS in QEMU, then chase a failing test or an open [syzbot](https://syzkaller.appspot.com/upstream) bug in fs/. |
| Block layer and io_uring (linux-block and io-uring lists) **★ Best fit for both goals** | The path from a read or write down to the disk, and io_uring, Linux's fast asynchronous I/O interface. | Modern database engines use io_uring for disk and network I/O, so this sits exactly between your two goals. | Work through the examples and tests in [liburing](https://github.com/axboe/liburing) (on GitHub, accepts pull requests), add io_uring to mini-redis or your WAL store, then fix liburing tests. |
| Memory management (linux-mm list) | Page allocation, the page cache, reclaim, huge pages. | Continues your allocator work, and the page cache decides much of a database's read speed. | One of the hardest places to land patches. Read the [mm docs](https://docs.kernel.org/mm/), run the mm selftests and review patches on the list for months before sending your own. |
| Networking (netdev list) | TCP/IP, sockets, network drivers. | Continues stage 5 and mini-redis. Huge and very active. | Read the [netdev maintainer FAQ](https://docs.kernel.org/process/maintainer-netdev.html) first (it has strict rules), then fix or add tests in tools/testing/selftests/net. |
| BPF (bpf list) | Small verified programs that run inside the kernel for tracing, networking and security. | Lets you watch a database and the kernel live. One of the fastest-growing parts of the kernel. | Build tools from [libbpf-bootstrap](https://github.com/libbpf/libbpf-bootstrap), then fix or extend tools/testing/selftests/bpf. |
| Scheduler and sched_ext (sched_ext is in Linux since 6.12) | Which thread runs on which CPU, and when. | Uses the concurrency of stages 4 and 8. sched_ext lets you write your own scheduler as a BPF program without patching the core. | Run and modify the examples in tools/sched_ext (see the [sched_ext docs](https://docs.kernel.org/scheduler/sched-ext.html)). Core scheduler patches are hard to land. |
| Drivers: staging and IIO (linux-staging and linux-iio lists) | Drivers being cleaned up for mainline, and Industrial I/O drivers for sensors and converters. | The easiest door for first patches. Little to do with databases, so a common start before moving on. | KernelNewbies keeps an [IIO tasks page](https://kernelnewbies.org/IIO_tasks) written for newcomers and GSoC/Outreachy applicants, using a dummy driver that needs no hardware. |
| Testing: kselftest, KUnit, syzbot (linux-kselftest list) | The kernel's own test suites and its automatic bug-finding fuzzer. | Every subsystem needs tests, and maintainers welcome them. It is a respected way into any of the areas above. | Read the [kselftest docs](https://docs.kernel.org/dev-tools/kselftest.html), add or fix a test in the subsystem you like, or reproduce and fix a syzbot bug. |
| Rust for Linux (rust-for-linux list) | Safe Rust abstractions over kernel APIs and drivers written in Rust. | Only if you took the Rust path in stage 8. Young, so there is a lot of open work. | Follow [rust-for-linux.com](https://rust-for-linux.com/), read the Rust abstractions for one subsystem, and help with their review and testing. |

**A common route:** land your first two or three patches in staging or IIO to learn the workflow, then move to filesystems or block and io_uring and enter through tests and syzbot bugs there. Read a list's archive on [lore.kernel.org](https://lore.kernel.org/) for a few weeks before sending code to it.

Once you have patches accepted, apply to the [Linux Kernel Mentorship Program](https://wiki.linuxfoundation.org/lkmp), which expects LFD103 done first.
