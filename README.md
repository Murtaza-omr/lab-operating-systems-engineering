# LAB 77 — Operating Systems Engineering Lab
# مختبر هندسة أنظمة التشغيل

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA ·
MURTAZA ENGINEERING & TECHNOLOGY LABS

- Preview / المعاينة (after publishing / بعد النشر):
  https://murtaza-omr.github.io/lab-operating-systems-engineering/
- Repository / المستودع:
  https://github.com/Murtaza-omr/lab-operating-systems-engineering
- Unified platform / المنصة الموحدة:
  https://murtaza-omr.github.io/murtaza-engineering-labs/
- Developer platform / منصة المطور مرتضى: https://murtaza-omr.github.io/

> **Educational calculation lab / مختبر حسابي تعليمي:** every module
> computes live from inputs you edit. Simplified/educational models are
> explicitly labelled in both languages; defaults are labelled
> educational sample values and the CSV sample is SYNTHETIC (tags switch
> to USER DATA when edited). No real-system measurements are claimed.
> كل قسم يحسب حياً من مدخلات تحرّرها. النماذج المبسّطة/التعليمية موسومة
> صراحة باللغتين، والقيم الافتراضية عيّنات تعليمية موسومة وعيّنة CSV
> اصطناعية SYNTHETIC (تتحول الوسوم إلى بيانات مستخدم عند التحرير).
> لا ادعاء قياسات نظام حقيقي.

## What it does / ماذا يفعل

Ten interactive modules with a prominent live 14-KPI dashboard:
(1) **CPU scheduling** — editable process table (arrival, burst,
priority), FCFS/SJF/SRTF/Round-Robin (quantum)/Priority
(non-preemptive), Gantt chart, average waiting/turnaround/response,
context switches, CPU utilization, idle time, deterministic ties;
(2) **Memory allocation** — First/Best/Worst/Next Fit on editable
blocks/requests, dynamic-split vs fixed whole-block modes,
internal/external fragmentation, allocation map;
(3) **Page replacement** — editable reference string, FIFO/LRU/OPT/Clock,
step table, fault/hit counts and rate, Belady's-anomaly check computed
for FIFO at frames vs frames+1 (the default classic string shows the
anomaly: 9 faults at 3 frames, 10 at 4);
(4) **Virtual memory / TLB** — EAT from TLB hit ratio and
TLB/memory/page-fault service times, page-table levels, offset bits,
virtual-to-physical address translation (VPN/offset/frame);
(5) **Deadlock** — Banker's algorithm with editable Allocation/Max/
Available matrices, Need, safety sequence or unsafe verdict, and a
resource-request grant/wait/deny check;
(6) **Disk scheduling** — editable request queue,
FCFS/SSTF/SCAN/C-SCAN/LOOK/C-LOOK with head start, direction and disk
size, total head movement and a seek chart;
(7) **Synchronization** — step-by-step producer–consumer bounded buffer
you drive with Produce/Consume, empty/full/mutex semaphore values,
honest blocking, plus a deterministic race-condition demo simulating
three load/add/store interleavings;
(8) **File systems** — inode direct/single/double/triple-indirect
maximum file size, contiguous/linked/indexed allocation overhead
comparison, clickable 64-block free-space bitmap with counts and
longest free run;
(9) **Performance** — Amdahl's-law speedup curve, context-switch
overhead efficiency, multiprogramming CPU utilization 1−pⁿ (labelled
simplified model), Little's-law L = λW check;
(10) **Strict OS-trace CSV** — exact header
`timestamp,cpu_pct,mem_pct,io_wait_pct,context_switches`, rejection
reasons (Infinity/NaN, negatives, percentages >100, duplicate or
non-increasing timestamps), 500-row cap, BOM handling,
mean/p50/p95/max, cpu vs io_wait correlation and regression.

Sabouna AI (red ball, eyes follow pointer/touch) answers lab/KPI
questions locally from live data in Arabic and English; general
questions go to the Sabouna site endpoint with an honest failure
message. No API key is ever requested.

عشرة أقسام تفاعلية مع لوحة 14 مؤشراً حية بارزة: (1) جدولة CPU بجدول
عمليات قابل للتحرير وخمس خوارزميات ومخطط Gantt ومتوسطات انتظار/إنجاز/
استجابة وتبديلات سياق واستغلال وخمول صريح؛ (2) تخصيص ذاكرة بأربع
سياسات ملاءمة ووضعي تقسيم/ثابت وتجزئة داخلية/خارجية وخريطة تخصيص؛
(3) ترحيل صفحات FIFO/LRU/OPT/Clock بجدول خطوي وفحص شذوذ Belady محسوب
(الافتراضي يظهره: 9 أخطاء عند 3 إطارات و10 عند 4)؛ (4) ذاكرة افتراضية
وTLB وحساب EAT وترجمة عناوين ومستويات جدول صفحات؛ (5) خوارزمية Banker
بمصفوفات قابلة للتحرير وNeed وتسلسل سلامة وفحص طلب موارد؛ (6) جدولة
قرص بست خوارزميات وحركة رأس ورسم بحث؛ (7) مزامنة منتج–مستهلك خطوة
بخطوة تقودها بنفسك مع قيم empty/full/mutex وحجب صريح وسباق بيانات
بثلاثة تداخلات محسوبة؛ (8) نظام ملفات inode وأكبر حجم ملف ومقارنة
طرق تخصيص وخريطة بتات 64 كتلة قابلة للنقر؛ (9) أداء Amdahl وكلفة
تبديل السياق واستغلال تعدد البرمجة 1−pⁿ (مبسّط موسوم) وقانون Little؛
(10) CSV صارم لأثر نظام تشغيل بترويسة دقيقة وأسباب رفض وسقف 500 صف
ومعالجة BOM وإحصاءات وارتباط وانحدار.

صابونة AI (كرة حمراء، عيون تتبع المؤشر/اللمس) تجيب عن أسئلة
المختبر/المؤشرات محلياً من البيانات الحية بالعربية والإنجليزية،
والأسئلة العامة تذهب إلى نقطة موقع صابونة مع رسالة عدم توفر صادقة
عند الفشل. لا يُطلب أي مفتاح API أبداً.

## How to use (English)

1. Open the preview link (after publishing) or `index.html` locally.
2. Read the 14-KPI dashboard at the top — every KPI is computed live.
3. Edit any module input (process table, blocks/requests, reference
   string, TLB values, Banker matrices, disk queue, buffer capacity,
   inode values, performance values, CSV) and watch results, tables
   and charts update immediately. In module 7, press Produce/Consume
   to drive the bounded buffer; in module 8, click bitmap blocks.
4. Structural validation errors show explicitly, the affected KPI
   displays — (never NaN), and export is blocked with a reason.
   Semantic results (unsafe Banker state, Belady's anomaly, blocked
   producer/consumer, unallocated requests) are real results shown as
   warnings and do not block export.
5. In module 10, paste CSV with the exact header
   `timestamp,cpu_pct,mem_pct,io_wait_pct,context_switches`, upload a
   file, or restore the labelled synthetic sample.
6. Export results as CSV or JSON from the dashboard.
7. Toggle Arabic RTL / English LTR with the top button — inputs are
   preserved. Ask Sabouna AI (red ball) about KPIs or any module.

## طريقة الاستخدام (عربي)

1. افتح رابط المعاينة (بعد النشر) أو `index.html` محلياً.
2. اقرأ لوحة 14 مؤشراً في الأعلى — كل مؤشر محسوب حياً.
3. عدّل أي مدخل (جدول العمليات، الكتل/الطلبات، سلسلة المراجع، قيم
   TLB، مصفوفات Banker، طابور القرص، سعة المخزن، قيم inode، قيم
   الأداء، CSV) وستتحدث النتائج والجداول والرسوم فوراً. في القسم 7
   اضغط إنتاج/استهلاك لقيادة المخزن، وفي القسم 8 انقر كتل خريطة
   البتات.
4. أخطاء التحقق البنيوية تظهر صراحة والمؤشر المتأثر «—» أبداً لا NaN،
   والتصدير يُمنع مع ذكر السبب. النتائج الدلالية (حالة Banker غير
   آمنة، شذوذ Belady، حجب منتج/مستهلك، طلبات غير مخصصة) نتائج حقيقية
   تُعرض كتحذيرات ولا تمنع التصدير.
5. في القسم 10 الصق CSV بالترويسة الدقيقة
   `timestamp,cpu_pct,mem_pct,io_wait_pct,context_switches` أو ارفع
   ملفاً أو استعد العيّنة الاصطناعية الموسومة.
6. صدّر النتائج CSV أو JSON من لوحة التحكم.
7. بدّل عربي RTL / إنجليزي LTR بالزر العلوي — المدخلات محفوظة. واسأل
   صابونة AI (الكرة الحمراء) عن المؤشرات أو أي قسم.

## Equations, references & limits / المعادلات والمراجع والحدود

See the § section inside the lab and `docs/MODEL_NOTES.md`.
References: Silberschatz, Galvin & Gagne (Operating System Concepts),
Tanenbaum & Bos (Modern Operating Systems), Stallings, Belady, Nelson
& Shedler (1969), Dijkstra (1965), Amdahl (1967), Little (1961).
انظر قسم § داخل المختبر و`docs/MODEL_NOTES.md`.

## Contact / التواصل

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) ·
  [+447576061496](tel:+447576061496)

**المطور مرتضى / Developer Mortada** · MURTAZA ENGINEERING &
TECHNOLOGY LABS · LAB 77 · MIT License (see `LICENSE`).
