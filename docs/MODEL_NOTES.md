# LAB 77 — Model notes / ملاحظات النموذج

المطور مرتضى / Developer Mortada · MURTAZA ENGINEERING & TECHNOLOGY LABS

## Equations / المعادلات

- CPU scheduling: waiting = completion − arrival − burst;
  turnaround = completion − arrival; response = first start − arrival;
  utilization = busy / makespan (makespan measured from t=0, idle
  before the first arrival counts); context switches = dispatches − 1
  where dispatches are merged non-idle Gantt segments. Ties break by
  arrival time, then table order. SJF and Priority are non-preemptive
  (smaller priority number = higher priority); SRTF preempts on
  strictly smaller remaining time (ties keep arrival/table order);
  Round-Robin arrivals at a quantum boundary join the queue before
  the preempted process is re-queued.
- Memory fit: First = first sufficient block; Best = smallest
  sufficient; Worst = largest; Next = resume from the last successful
  allocation index, wrapping around. Dynamic mode splits the block
  (remainder stays free, internal fragmentation = 0); fixed mode
  allocates the whole block (internal = Σ(block − request)).
  External fragmentation = total free − largest free block.
- Page replacement: FIFO evicts oldest loaded; LRU least recently
  used; OPT farthest next use (never-used first, ties by frame slot
  order in the scan); Clock gives a second chance via one reference
  bit, hand starts at frame 0 and advances past the replaced frame.
  Fault rate = faults / references. Belady check runs FIFO at the
  chosen frame count and at frames+1 and compares fault counts.
- Virtual memory: EAT = h·(t_TLB + t_mem) + (1−h)·(t_TLB + 2·t_mem)
  + faultRate·faultService (labelled simplified additive fault term;
  textbook forms are approximately equivalent). offsetBits =
  log₂(pageSize); VPN = VA ÷ pageSize; offset = VA mod pageSize;
  PA = frame·pageSize + offset; entries per table = pageSize /
  entrySize; levels = ⌈(VA bits − offsetBits) / log₂(entries)⌉.
  VA parsing uses BigInt (decimal or 0x hex, unsigned, must fit the
  chosen VA bit width); PA must stay a safe integer.
- Banker's algorithm: Need = Max − Allocation (Max < Allocation is a
  structural error). Safety: repeatedly finish any process with
  Need[i] ≤ Work, then Work += Allocation[i]; safe iff all finish.
  Request check: request > Need ⇒ protocol error; request >
  Available ⇒ must wait; otherwise tentatively allocate and re-run
  safety — grant iff still safe. The check never mutates the inputs.
- Disk scheduling: movement = Σ|next − current| from the head through
  the service sequence, including end stops (0 / size−1) for SCAN and
  C-SCAN and the C-SCAN return jump; LOOK/C-LOOK turn at the last
  request. SSTF ties go to the lower cylinder. Consecutive duplicate
  stops are merged in the displayed sequence.
- Synchronization: producer wait(empty)/wait(mutex)/insert/
  signal(mutex)/signal(full), consumer mirrored; empty =
  max(0, capacity − items), full = items, mutex = 1 outside the
  instantaneous critical section. Race demo simulates load/add/store
  micro-operations for three named interleavings (sequential,
  lockstep, delayed store) and reports final value and lost updates
  for each; it is not an enumeration of all interleavings.
- File systems: pointers per block P = blockSize / pointerSize;
  max blocks = direct + single·P + double·P² + triple·P³;
  max size = max blocks · blockSize. Allocation overhead comparison
  for an F-block file: contiguous = 2 pointers (start+length);
  linked = ceil(F·blockSize / (blockSize − pointer)) blocks, one
  pointer each; indexed = F + ceil(F/P) blocks, index blocks counted
  as overhead. Bitmap: 64 blocks, used/free counts, longest free
  run, free-space fragmentation = 100·(1 − longestRun/free).
- Performance: Amdahl S(n) = 1/((1−p) + p/n), S(∞) = 1/(1−p)
  (∞ when p = 100%); context-switch efficiency =
  quantum/(quantum + switch cost); multiprogramming utilization =
  1 − p_waitⁿ (labelled simplified, independent processes);
  Little's law check compares L with λ·W (consistent within 1%),
  implied W = L/λ, implied λ = L/W.
- CSV: exact header
  `timestamp,cpu_pct,mem_pct,io_wait_pct,context_switches`;
  nearest-rank percentile rank = ⌈p/100·n⌉ (p50 is that rank, not an
  interpolated median); Pearson r and OLS slope =
  Σ(x−x̄)(y−ȳ)/Σ(x−x̄)² for io_wait on cpu, intercept = ȳ − slope·x̄,
  R² = r².

## Limits / الحدود

All models are labelled educational simplifications: single CPU with
burst times known in advance, no I/O in scheduling, priority without
aging (starvation possible), no context-switch cost inside the
schedule (cost modelled in module 9); memory fit without coalescing,
compaction or later frees; OPT is a theoretical lower bound, Clock
has one reference bit and no dirty-bit/write-back cost; EAT's fault
term is additive and translation assumes the page is resident in the
supplied frame (no page-table walk, huge pages, ASIDs or multi-level
TLB); Banker's algorithm needs Max in advance and fixed process/
resource counts, and "unsafe" means deadlock is possible, not
certain; disk movement is cylinders only (no rotational latency,
transfer time or controller reordering; SSDs differ); synchronization
is one semaphore step per button press with no real threads/timing,
and the race interleavings are computed samples; the inode is the
classic UFS/ext2 style (modern systems use extents/trees) and the
bitmap is a 64-block teaching model; Amdahl assumes no coordination
overhead, 1−pⁿ assumes independent equal-probability waiting, and
Little's law relates long-run averages in a stable system; CSV
correlation/regression are descriptive only and prove no causality,
and the default CSV sample is labelled SYNTHETIC, not a real-system
measurement. Defaults everywhere are labelled educational sample
values. CSV caps: 500 rows, percentages 0–100, context_switches an
integer ≤1,000,000,000; UTC offsets within ±14:00 with minutes <60;
duplicate/ordering checks normalize Z/offsets to an instant and a
timestamp with no offset is treated as UTC; a leading BOM is stripped.

كل النماذج تبسيطات تعليمية موسومة: معالج واحد واندفاع معلوم مسبقاً بلا
إدخال/إخراج في الجدولة وأولوية بلا شيخوخة؛ ملاءمة ذاكرة بلا دمج أو
ضغط أو تحرير؛ OPT حد أدنى نظري وClock ببت مرجع واحد؛ حد خطأ الصفحة
في EAT خطي والترجمة تفترض صفحة مقيمة بالإطار المدخل؛ Banker يحتاج
Max مسبقاً و«غير آمن» يعني إمكان الجمود لا يقينه؛ حركة القرص
أسطوانات فقط؛ المزامنة خطوة إشارة لكل ضغطة والتداخلات عيّنات
محسوبة؛ inode كلاسيكي والحديث extents؛ Amdahl بلا عبء تنسيق
و1−pⁿ يفترض استقلالاً وLittle متوسطات مستقرة؛ ارتباط CSV وصفي لا
سببي والعيّنة الافتراضية اصطناعية موسومة. القيم الافتراضية عيّنات
تعليمية موسومة.

## References / المراجع

Silberschatz, Galvin & Gagne — Operating System Concepts;
Tanenbaum & Bos — Modern Operating Systems; Stallings — Operating
Systems: Internals and Design Principles; Belady, Nelson & Shedler
(1969), "An anomaly in space-time characteristics of certain
programs running in a paging machine"; Dijkstra (1965), cooperating
sequential processes (semaphores); Amdahl (1967); Little (1961),
"A proof for the queuing formula L = λW".
