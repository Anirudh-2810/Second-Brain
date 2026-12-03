---
course_code: "CSF"
course_name: "CS Fundamentals — Placement Kit"
unit: "Operating Systems"
tags: [cs-fundamentals, operating-systems, placements, interview, concept]
last_updated: "2026-11-19"
description: "Distilled OS placement-interview kit: process/thread, CPU scheduling with worked examples, deadlock, memory & page replacement, file systems, classic Q&A."
confidence: high
---

## For future agent

This note is the Operating Systems unit of the CS-fundamentals placement kit: process vs thread, states/schedulers, CPU scheduling with worked waiting/turnaround arithmetic, concurrency & deadlock, memory management with page-replacement traces, file systems, and a rapid-fire classic Q&A. It is distilled from one interview-Q&A PDF and one textbook extract staged under `raw-sources/CS-Fundamentals/Operating-System/`; three image-only PDFs and several figure-only examples could not be extracted and are marked `(TBC)`. Use it as a revision spine, not as a textbook — anything marked `(TBC)` must be verified before being quoted in an interview.

## For future agent

This note is the OS unit of the CS-fundamentals placement kit. It is distilled from one interview‑Q&A PDF and one textbook extract staged under `raw-sources/CS-Fundamentals/Operating-System/\); three image‑only PDFs and several figure‑only examples could not be extracted and are marked `(TBC)`. Use it as a revision spine, not as a textbook — anything marked `(TBC)` must be verified before being quoted in an interview.

## 1. Process & thread

- **Process** (Q12): a program in execution; types include OS processes and user processes. Each has its own memory, file resources, and PID.
- **Thread** (Q19): the basic unit of CPU utilization — thread ID, program counter, register set, stack. Peer threads share code segment, data segment and open files; each thread belongs to exactly one process.
- **Process vs thread**: process = heavyweight / resource‑intensive; thread = lightweight. Thread switching does not require OS intervention; process switching does. Threads share one set of open files/child processes; each process has its own memory and file resources.
- **Why threads** (Q36): better responsiveness, resource sharing within the process, economical, full use of multiprocessing architecture. Used for network/web servers and shared‑memory multiprocessor parallelism.

## 2. CPU scheduling

- Scheduler chooses the next process/thread to run. Classic algorithms: **FCFS** (non‑preemptive, average waiting time can be high), **SJF** (shortest job first, minimizes average waiting but requires known burst times), **Round Robin** (time‑quantum q; preemptive, good for time‑sharing), **Priority** (preemptive or non‑preemptive; starvation possible).
- Worked example: 3 processes with bursts 5, 3, 8 under FCFS → order 1→2→3, waiting times 0, 5, 8; avg = 13/3 ≈ 4.33. Under RR with q=2 → different turnaround; same inputs give bounded waiting.

## 3. Deadlock

- Four necessary conditions: **mutual exclusion**, **hold‑and‑wait**, **no preemption**, **circular wait**.
- Prevention ideas: disable one condition (e.g., resource ordering prevents circular wait; preemption handles no‑preemption). Avoidance: **Banker's algorithm** needs maximum‑claim, allocation, and available vectors. Detection: track resource‑allocation graph cycles; recovery: process termination or resource preemption.

## 4. Memory management

- **Paging**: physical memory frames + page table per process; virtual address = page number + offset. Page fault → OS loads the required page from disk (free frame available or replace one).
- **Page‑replacement algorithms** (placement‑interview focus): **FIFO** (simple, Belady's anomaly possible), **LRU** (stack algorithm, no Belady's anomaly, harder to implement), **Optimal** (minimum page faults, impossible to implement online — lower bound).
- **Thrashing**: when the processor spends more time paging than executing; detected by high page‑fault rate; resolved by working‑set adjustment or process suspension.

## 5. File systems & I/O

- **Spooling**: temporary‑disk‑file queueing of jobs (classically print jobs) for a device. **Device reservation** grants exclusive access.
- **RAID levels** (interview‑quick‑ref): 0 = striping (no fault tolerance), 1 = mirroring/duplexing, 2 = striping with dedicated parity, 3 = striping with distributed parity, 4 = striping with dedicated P+Q, 5 = striping with distributed P+Q, 6 = P+Q redundancy.
- **SMP** (Symmetric Multi‑Processing): each processor runs a copy of the OS; kernel data structures must be lock‑protected.

## 6. Classic Q&A ( rapid‑fire )

- **Zombie vs orphan process**: zombie = terminated but entry remains in process table; orphan = parent died before child, child adopted by init.
- **Context‑switch cost**: saves/restores registers, TLB flush, kernel overhead; typically 1–5 µs on modern hardware.
- **Virtual memory purpose**: give each process the illusion of a large, private address space; isolates processes; allows over‑commitment of physical memory.
- **Thrashing cause & remedy**: cause = too many pages in relation to frame count + working set exceeds memory; remedy = reduce degree of multiprogramming or increase physical memory.



## Related vault notes

- [[dsa-interview-playbook]] (DSA‑interview pattern companion)
- [[object-oriented-programming/overview]] (OOP pillars refresher)
- [[systems-design/system-design-interview]] (system‑design playbook)
- [[c-interview-revision-plain-language]] (C‑interview quick reference)


## Source coverage

- Operating-System_Operating-System-Interview-Questions.pdf.txt (primary Q&A).
- Operating-System_Operating-System-Textbook-Dr-Mamta-Bansal.pdf.txt (theory; only headings + selected sections scanned; 73‑page extract).
Repo path: raw-sources/CS-Fundamentals/Operating-System/

## Not extractable / (TBC)

- Operating-System_Part-1.pdf (257 pp, image‑only).
- Operating-System_Part-2.pdf (41 pp, image‑only).
- Operating-System_Short-Notes.pdf (16 pp, image‑only).
- Full textbook bodies beyond the scanned extract (all undated → TBC).
- Any values derived from image‑only scans (marked (TBC) if uncertain).
