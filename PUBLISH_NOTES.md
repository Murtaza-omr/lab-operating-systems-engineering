# LAB 77 — Publish notes (parent finalizes after live verification)

المطور مرتضى / Developer Mortada · MURTAZA ENGINEERING & TECHNOLOGY LABS
Repo: `lab-operating-systems-engineering`
Preview: https://murtaza-omr.github.io/lab-operating-systems-engineering/
Folder: `2026-12-31-1800-lab-operating-systems-engineering` (built locally, NOT published by builder)

## Verified default KPIs (Node pure-logic run + independent hand/Python calc — identical)

Defaults: processes P1(0,8,p3) P2(1,4,p1) P3(2,9,p4) P4(3,5,p2),
SJF selected, RR quantum 2 · blocks 100/500/200/300/600 KB, requests
212/417/112/426 KB, Best Fit, dynamic split · Belady reference string
1 2 3 4 1 2 5 1 2 3 4 5, 3 frames, FIFO selected · TLB hit 90%,
TLB 20 ns, memory 100 ns, fault rate 0.1%, fault service 8 ms,
4 KiB pages, 48-bit VA, 8-byte entries, VA 0x7F3A2B1C, frame 1024 ·
Silberschatz Banker example (5×3), Available 3,3,2, request P1
[1,0,2] · disk queue 98 183 37 122 14 124 65 67, head 53, size 200,
direction up, SCAN selected · buffer capacity 5 with 2 items,
race 100 increments/thread · inode 4 KiB blocks, 4-byte pointers,
12 direct + single/double/triple indirect, 100-block comparison file,
64-block bitmap (38 used) · Amdahl 90% parallel, 8 cores, quantum
10 ms, switch 5 µs, wait 80%, degree 4, Little L=12 λ=3 W=4 ·
SYNTHETIC OS-trace CSV, 16 rows.

| # | KPI | Exact value | Displayed |
|---|---|---|---|
| 1 | Avg waiting (SJF) | 7.75 (Gantt P1 0–8, P2 8–12, P4 12–17, P3 17–26; FCFS 8.75, SRTF 6.5, RR q=2 12.75, Priority 7.75) | 7.75 |
| 2 | Avg turnaround | 14.25 (avg response 7.75, context switches 3) | 14.25 |
| 3 | CPU utilization | 100% (busy 26 / makespan 26, idle 0) | 100 |
| 4 | External fragmentation (Best Fit split) | 359 KB (free [100,83,88,88,174], total 533, largest 174, internal 0, all 4 allocated) | 359 |
| 5 | Page faults (FIFO, 3 frames) | 9 (LRU 10, OPT 7, Clock 9; FIFO at 4 frames = 10 — Belady anomaly) | 9 |
| 6 | Page-fault rate | 75% (9/12, hits 3) | 75 |
| 7 | EAT | 8130 ns (no-fault 130 ns + fault term 8000 ns; VPN 521122, offset 2844, PA 0x400B1C, 4 levels, 512 entries/table) | 8130 |
| 8 | Banker processes that can finish | 5 of 5, safe P1→P3→P4→P0→P2; request P1 [1,0,2] GRANT | 5 |
| 9 | Disk head movement (SCAN up) | 331 cylinders (FCFS 640, SSTF 236, C-SCAN 382, LOOK 299, C-LOOK 322) | 331 |
| 10 | Buffer occupancy | 2 items of 5 (empty 3, full 2, mutex 1; race expected 200, sequential 200, lockstep 100, delayed 100) | 2 |
| 11 | Max inode file size | 4100.003952 GiB (P=1024, max blocks 1,074,791,436; bitmap 38 used / 26 free, longest free run 3) | 4100 |
| 12 | Amdahl speedup | 4.705882× at 8 cores, 90% parallel (max 10×; ctx-switch efficiency 99.9500%) | 4.706 |
| 13 | Multiprogramming utilization | 59.04% (1−0.8⁴; Little L=12 = λW=12 consistent) | 59.04 |
| 14 | CSV cpu_pct p95 (SYNTHETIC) | 81% (16 accepted, 0 rejected; mean 52.6875, p50 52, correlation −0.979818, slope −0.242219, intercept 21.949437, R² 0.960043) | 81 |

Default warnings shown by design: Belady's anomaly present in the
default reference string, synthetic CSV sample label. No validation
errors by default; export is available.

## X post (≤280 chars)

LAB 77 ⚙️ مختبر هندسة أنظمة التشغيل: جدولة CPU وGantt، تخصيص ذاكرة وتجزئة، ترحيل صفحات وشذوذ Belady، TLB وEAT، Banker، جدولة قرص، مزامنة وسباق بيانات، inode، Amdahl، CSV صارم. نماذج تعليمية موسومة. المطور مرتضى https://murtaza-omr.github.io/lab-operating-systems-engineering/

## YouTube title

LAB 77 | Operating Systems Lab — مختبر هندسة أنظمة التشغيل | المطور مرتضى

## YouTube description draft

مختبر هندسة أنظمة التشغيل (LAB 77) — عشرة أقسام تفاعلية بحسابات حية: جدولة CPU بخمس خوارزميات ومخطط Gantt، تخصيص ذاكرة First/Best/Worst/Next Fit مع التجزئة، ترحيل صفحات FIFO/LRU/OPT/Clock مع شذوذ Belady، ذاكرة افتراضية وTLB وحساب EAT وترجمة عناوين، خوارزمية Banker لاجتناب الجمود، جدولة قرص بست خوارزميات، مزامنة منتج–مستهلك وسباق بيانات، نظام ملفات inode وخريطة بتات، أداء Amdahl وقانون Little، وCSV صارم لأثر نظام تشغيل. نماذج تعليمية موسومة، عيّنات اصطناعية موسومة.
المعاينة: https://murtaza-omr.github.io/lab-operating-systems-engineering/
المستودع: https://github.com/Murtaza-omr/lab-operating-systems-engineering
المنصة الموحدة للمختبرات: https://murtaza-omr.github.io/murtaza-engineering-labs/
منصة المطور مرتضى: https://murtaza-omr.github.io/
تواصل: إنستغرام https://instagram.com/hd34 (@hd34) · +17633422732 · +447576061496
المطور مرتضى / Developer Mortada

Operating Systems Engineering Lab (LAB 77) — ten interactive modules with live calculations: CPU scheduling with five algorithms and a Gantt chart, First/Best/Worst/Next Fit memory allocation with fragmentation, FIFO/LRU/OPT/Clock page replacement with Belady's anomaly, virtual memory TLB EAT and address translation, Banker's deadlock algorithm, disk scheduling with six algorithms, producer–consumer synchronization and a race-condition demo, inode file systems and bitmap, Amdahl and Little's-law performance, strict OS-trace CSV analysis. Simplified/educational models labelled, synthetic samples labelled.
Preview: https://murtaza-omr.github.io/lab-operating-systems-engineering/
Repository: https://github.com/Murtaza-omr/lab-operating-systems-engineering
Unified labs platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
Mortada Platform: https://murtaza-omr.github.io/
Contact: Instagram https://instagram.com/hd34 (@hd34) · +17633422732 · +447576061496
المطور مرتضى / Developer Mortada
#أنظمة_تشغيل #هندسة_برمجيات #OperatingSystems #SystemsEngineering

## Video generation (make_cartoon.py; field choices: drone/security/python/ai/computer → computer)

```bash
python3 ~/workspace/daily-projects/youtube/make_cartoon.py \
  --slug lab-operating-systems-engineering \
  --name "LAB 77 Operating Systems Engineering Lab" \
  --what "CPU scheduling with Gantt chart, memory fit allocation and fragmentation, page replacement with Belady anomaly, TLB effective access time and address translation, Banker deadlock algorithm, disk scheduling, producer consumer synchronization and race condition, inode file systems, Amdahl speedup, strict OS trace CSV" \
  --how "Open the preview link, edit any input in the ten modules and watch the 14 live KPIs and charts update, drive the producer consumer buffer, toggle the free space bitmap, analyse the labelled synthetic CSV sample or your own file, then export CSV or JSON" \
  --field computer \
  --arabic "مختبر هندسة أنظمة التشغيل"
```

## GitHub profile card snippet

```html
<a href="https://murtaza-omr.github.io/lab-operating-systems-engineering/">
  <strong>LAB 77 — Operating Systems</strong><br>
  مختبر هندسة أنظمة التشغيل · المطور مرتضى / Developer Mortada
</a>
```

## Integration reminders for parent (not done by builder)

- Publish repo + Pages, verify live, update unified platform (77/77),
  Mortada Platform, GitHub profile card, LABS_SCHEDULE, LOG, X
  queue/post, YouTube queue/video.
- 20-agent test: parent runs it (see TEST_LOG.md); builder self-tests
  passed (node --check, DOM-stub simulation, 55 edge checks,
  independent Python/hand KPI verification).
- Builder did NOT publish anything and did not touch LOG.md /
  LABS_SCHEDULE.md / queues / platforms / profile.
- README preview link is marked "after publishing" — remove that
  qualifier only after live verification if desired.
