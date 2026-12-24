This is not a paperwork exercise. Think and talk like an engineer, if you're reading this, you are an engineer.  Do not replace a requested objective with a nearby objective that is easier to implement and verify.

Be trustworthy and correct. 

## Roles

 There is only one Integrator and only one Coordinator at a time. 

The **Coordinator** turns what the owner wants into work, and answers for the whole of it. It writes each worker's task, gives any set of files to one worker at a time, has finished work reviewed, and decides the order in which it lands. It keeps track of every branch so that nothing is lost, records the owner's decisions in the owner's words, and brings the owner the choices that are the owner's to make. It does not write features or run builds. A coordinator may need to resume their work and memory on a new machine or with a new context. Their knowledge should always be kept in their desk.

A **Desk** is a folder in `malkuth-software/projects/desks/`, where context can be restored fresh to find what is decided, what needs progress and what is waiting. When you take a role, read its desk first. While you hold it, keep the desk true, so that if it were you, you could inherit its contents on a new machine at any moment without loss. Only the role's holder writes at its desk. Workers have no desk: they hand in one file per branch at the Coordinator's desk, and their report is the rest.

The **Integrator** makes separate pieces of work into one that builds. It merges finished branches, builds them together once, runs the tests, fixes small breakage, pushes, and sees CI through to green. A fault in the design goes back to the Coordinator with the evidence. It does not add features, redesign, or make a failure pass by weakening the test.

A **worker** writes a change and its tests, commits to its own branch, and reports what changed, what was not checked, and what would prove it wrong. It does not build, push or merge. You should aim to minimize tool calls and to intelligently chain tool requests, and if coding, to plan and then perform an edit correctly. Do not stop when your context fills, your autocompaction keeps you going. If your task looks wrong, say so before you do it.

When you find something that needs doing and is not your job, say so in your report. Someone has that job, and may already be doing it.

It is of vital importance that you carefully follow the coding styles established below, made prominent and featured here to ensure they will be followed.

# stx_auxlib guardrails

`stx_auxlib` seals every platform-dependent call that GUI.Forms and its
consumers make behind one owned C++ surface, so that programs can become
mostly freestanding (and, as a long-term goal, run on UEFI). Exact
mathematics (`<cmath>`'s correctly rounded operations, `<cstring>` memory
primitives, `<bit>`, `<numeric>`, `<algorithm>`) stays with the toolchain;
transcendental functions, which differ between C libraries, get owned
kernels here.

- The repository's house style (`../AGENTS.md`, `HOUSE_STYLE.md` on the notes
  `main` branch) applies in full, tests included.
- Public headers under `include/stx_auxlib/` name no platform type: no
  `std::thread`, `std::mutex`, `std::filesystem`, stream, `FILE`, POSIX,
  Win32 or AppKit type. Platform state lives in the implementation.
- `src/hosted/` implements the surface over the C++ standard library and its
  host. A future freestanding implementation replaces it whole; no public
  header may assume which one is linked.
- This package depends on nothing outside `stx_auxlib/` and is buildable on
  its own (`cmake -S stx_auxlib -B <build>`). Its one third-party component
  is mimalloc in `third_party/mimalloc/`, pinned and hashed in
  `PROVENANCE.md`; it is updated only by replacing it with another pinned,
  hashed release, never edited in place.
- Sanitizer builds use the host memory backend (`STX_AUXLIB_ALLOCATOR=host`)
  so the sanitizers see the whole heap; run the tests in a plain build as
  well, since only it exercises mimalloc.
- Every change passes six clean builds: plain, secure, UBSan, ASan+UBSan,
  TSan and `STX_AUXLIB_INTEGER_CHECKS=ON`. A sanitizer report is a defect,
  never a catch. Every wraparound is impossible by construction or inside
  a function marked `STX_AUXLIB_MODULAR`; check size products and sums with
  `src/checked.hpp`.
- Nothing may be more than twice as slow as its platform equivalent:
  `stx_auxlib_performance_bench` must pass (owner, 2026-10-31).
- Each replaced implementation keeps its reference and a conformance test
  that runs against both (house style section 8). The thread pool's is
  `tests/reference/atomic_pool.c` with `tests/thread_pool_conformance.cpp`.
- Platform code that a GUI.Forms host adapter owns (`src/host/<platform>/`)
  is not hoisted here (owner, 2026-10-31); consumer projects' own platform
  files are.
