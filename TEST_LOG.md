# LAB 77 — Test log / سجل الاختبار

المطور مرتضى / Developer Mortada · MURTAZA ENGINEERING & TECHNOLOGY LABS

## Builder self-tests (local, before parent 20-agent test)

- `node --check` on the extracted single `<script>`: PASS.
- Pure-logic run in Node with the exact HTML defaults: KPIs
  [7.75, 14.25, 100, 359, 9, 75, 8130, 5, 331, 2, 4100.003952,
  4.705882, 59.04, 81], no validation errors, warnings exactly the
  intentional ones (Belady's anomaly present in the default classic
  string, synthetic CSV sample label).
- Independent hand/Python verification: SJF Gantt P1 0–8, P2 8–12,
  P4 12–17, P3 17–26 (avg waiting 7.75; FCFS 8.75, SRTF 6.5,
  RR q=2 12.75, Priority 7.75); Best Fit split allocations
  212→block 4, 417→block 2, 112→block 3, 426→block 5, free
  [100, 83, 88, 88, 174], external fragmentation 533−174 = 359 KB;
  paging FIFO 9 / LRU 10 / OPT 7 / Clock 9 at 3 frames, FIFO 10 at
  4 frames (Belady); EAT 0.9·120 + 0.1·220 + 0.001·8 ms = 8130 ns,
  VPN 521122, offset 2844, PA 4197148 (0x400B1C), 4 levels;
  Banker safe sequence P1→P3→P4→P0→P2, request P1 [1,0,2] granted;
  disk FCFS 640 / SSTF 236 / SCAN 331 / C-SCAN 382 / LOOK 299 /
  C-LOOK 322; race sequential 200, lockstep 100, delayed-store 100;
  inode P=1024, max blocks 1,074,791,436, 4100.004 GiB; bitmap
  38 used / 26 free / longest free run 3; Amdahl 4.705882,
  multiprogramming 59.04%, context-switch efficiency 99.9500%;
  CSV cpu mean 52.6875, p50 52, p95 81, correlation −0.979818,
  slope −0.242219, intercept 21.949437, R² 0.960043 — all identical
  between the JS pure logic and the independent calculation.
- DOM-stub simulation in Node (390×844, DPR capped 1.5): page init,
  KPI grid, all ten module renders, global warnings, event log,
  bitmap build (64 buttons), Sabouna welcome and hero/background
  animation frames ran with no errors (5,830 canvas draw ops over
  3 animation frames + charts). Language toggle ar→en→ar re-rendered
  dynamic results in both directions with inputs preserved.
  Producer/consumer driven to full (blocked attempt counted, items
  unchanged), drained to empty (blocked attempt counted), reset to
  the 2-item sample. Bitmap toggle + reset, process add/remove,
  Sabouna local Banker answer with zero fetches, general question
  POSTed once with {message, project, lang, history} and no local KPI
  data in the body, export blocked with a reason while frames=0
  (KPI null, never NaN) and CSV/JSON export succeeding after the fix.
- 55 edge checks in Node: idle-time scheduling, deterministic ties,
  Round-Robin boundary arrivals before re-queue, burst 0 / reserved
  name "idle" / quantum 0 rejection; fixed-mode internal
  fragmentation 559 KB, Next Fit unallocated request, non-numeric and
  zero blocks; classic paging string FIFO 15 / LRU 12 / OPT 9 /
  Clock 14, single-frame hits, frame cap, negative page; EAT at
  100%/0% hit ratio, bad/out-of-range VA, non-power-of-2 page size,
  decimal VA translation; Banker unsafe state, exceeds-Need request,
  Max<Allocation and ragged matrix rejection; LOOK-down movement 208,
  duplicate request at head, cylinder/head out of range; race n=1,
  capacity-shrink warning, capacity 0; direct-only inode, all-free
  and all-used bitmaps; Amdahl p=100%/0%, multiprogramming wait
  100%, inconsistent Little values; strict CSV rejection of
  Infinity, NaN, negatives, >100%, duplicate and non-increasing
  timestamps, space-padded fields, bad header, invalid date,
  offset-normalized duplicate instant, 500-row cap, BOM acceptance;
  garbage inputs to `computeAll` produce 10 errors and all-null KPIs,
  never NaN. All PASS.
- Text checks: Sabouna endpoint string present once, no API-key field
  text, no `eval(`, contact @hd34 / +17633422732 / +447576061496 in
  footer, SYNTHETIC labels, animation v2 markers (living hero canvas,
  DPR ≤ 1.5, pause on hidden/offscreen),
  `prefers-reduced-motion` handling.

## Not tested by builder

- Real iPhone rendering/animation visibility (needs Mortada's verdict
  after publishing).
- Live Sabouna endpoint reply (fetch was stubbed in the DOM test;
  failure path shows the honest bilingual message).
- Parent 20-agent test and live GitHub Pages verification — parent
  runs these (see PUBLISH_NOTES.md).

## 20-agent test (parent) — defects found and fixed

The parent 20-agent test found defects in 14 groups; all were fixed in
`index.html` only (not published by the fixer):

1. SRTF freeze / RR blow-up: burst < 0.001 rejected bilingually;
   Round-Robin total slices capped at 10,000 with a bilingual error
   (normal textbook cases unaffected).
2. Prototype names: `__proto__`/`constructor`/`toString` accepted via
   `Object.create(null)` maps (seen/rem/first/completion/arrived/colorOf);
   true duplicates still rejected.
3. Add-process reuses the smallest unused `P{n}` (delete P2 → Add = P2).
4. VPN kept as exact BigInt string; single-level table entries/bytes
   exact strings; frame error states the 0–4294967295 bound.
5. Inode max blocks/bytes exact BigInt strings; GiB labelled approx.
   when huge (scientific), KPI numeric unchanged/saturating.
6. Bitmap buttons refresh on every recompute, even on module-8 error.
7. Produce/consume with invalid capacity log a capacity error and do
   not increment blocked counters; reset clamps to `min(2, capacity)`
   with accurate wording (capacity 1 → 1 item).
8. CSV: rejected-row reasons render even when all rows are rejected;
   non-zero literals underflowing to 0 (e.g. `1e-999`) rejected;
   `context_switches` leading zeros rejected consistently;
   `csvCell` trims leading spaces before the formula check and also
   prefixes `|`/`%`.
9. CSV export prepends BOM; KPI 14 name is dynamic
   (synthetic vs user data) in dashboard, Sabouna and export; CSV/JSON
   metric/KPI names and units are bilingual; formula safety kept.
10. Bilingual leftovers fixed: status spans stored as {ar,en} and
    re-rendered on toggle; added-row delete + per-row aria-labels flip;
    allocation "Block N" bilingual; Gantt idle tooltip + descriptive
    Gantt/buffer aria-labels; OPT/Clock options bilingual; bitmap
    group and Sabouna input aria-labels; tags single-language;
    Sabouna Banker status translated; Arabic line added to all 10
    `.eq` blocks; event-log timestamps stored as Date and reformatted.
11. Animation: KPI bars render at previous width then transition;
    dashboard chart tweens ~600 ms from previous values (reduced-motion
    respected); IntersectionObserver toggles `.offscreen` on
    sections/hero; particle link pass skipped when hero+dash offscreen,
    particle cap lowered, scrollHeight cached, canvas realloc only on
    size change; `#mzGlow` wired to pointer; particle canvas moved
    behind content (z-index 0).
12. Mobile/a11y: bitmap cells ≥44 px on mobile inside a horizontal
    scroll wrapper; process-table inputs/delete ≥44 px and 16 px font
    on mobile; Sabouna input label; event log `tabindex=0`; Sabouna
    button inert + Tab trap while panel open; safe-area inset;
    panel max-height `dvh` with `vh` fallback.
13. Minor: chart6/9/10 cleared on module error; `aria-invalid` on the
    errored module's inputs; blocked-export status clears after the
    fix; perf quantum/switch sane minimums (quantum ≥0.001 ms) so
    subnormal inputs cannot yield Infinity dispatches.
14. C-SCAN wrap convention stated explicitly in module-6 limits and
    the model section (both languages): wraps end-to-end and counts
    the return jump even with no requests on the other side.

### Verification after fixes (headless, local)

- `node --check` on the extracted script: PASS.
- Defaults unchanged, all 14 KPIs: [7.75, 14.25, 100, 359, 9, 75,
  8130, 5, 331, 2, 4100.003952, 4.705882, 59.04, 81]; Banker sequence
  P1→P3→P4→P0→P2; buffer 2/5.
- Burst `0.0000000001` rejected in ~2 ms (no freeze); burst 0.001
  accepted; RR 12×1,000,000 at q=1 rejected by the slice cap;
  default RR q=2 waiting still 12.75.
- `__proto__`, `constructor`, `toString` processes accepted;
  duplicate `__proto__` still rejected.
- VPN exact: 64-bit VA `0xFFFFFFFFFFFFFFFF`, 1 KiB page →
  `18014398509481983`; single-level entries `18014398509481984`,
  bytes `144115188075855872`.
- Inode extreme (65536 KiB block, 1-byte pointer, direct 64,
  indirect 4/4/4): exact max blocks `1208925837629027952623680`,
  exact bytes `81129639623532519324820984299520`.
- CSV: all-rejected input keeps both rejection reasons and renders
  them; `1e-999` rejected as underflow (`0e-999` accepted);
  ctx `00100` rejected, `0` accepted.
- DOM-stub run: init, language toggles ar↔en (statuses, delete
  button, tags re-render), produce/consume invalid capacity without
  blocked increments, reset at capacity 1 → 1 item, delete-P2/Add→P2,
  bitmap refresh under module-8 error, export BOM (`0xFEFF`) +
  bilingual header + dynamic KPI-14 (synthetic → user data),
  blocked-export status clearing after fix, Sabouna button inert
  while panel open — all PASS.
- Still not tested by the fixer: real iPhone rendering/animation and
  live publishing (parent/Mortada verdict).
