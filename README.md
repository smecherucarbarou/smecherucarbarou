<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
  <img alt="Ungureanu Mihai-Leon — Open-Source Contributor in Emulation, Systems Engineering, and GPU Architecture" src="./assets/header-light.svg" width="100%" />
</picture>

<p>
  <a href="https://smecherucarbarou.github.io"><img src="https://img.shields.io/badge/Portfolio-smecherucarbarou.github.io-1f2937?style=flat-square&logo=githubpages&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/leon-ungureanu"><img src="https://img.shields.io/badge/LinkedIn-leon--ungureanu-0a66c2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>

Aspiring open-source contributor based in Romania, focused on **console emulation, systems engineering, GPU architecture, graphics APIs, and low-level runtime internals**. My contributions center on diagnosing root causes with reproducible test cases and landing targeted, regression-tested fixes across shader translators, GPU command layers, and asynchronous runtime services.

---

### Technical Focus

| Area | Demonstrated Work |
| :--- | :--- |
| **Shader IR & Translation** | SSA constant propagation through cyclic `Phi` nodes, branch-outcome/Phi edge correlation, and unaligned GFX10 global halfword load assembly |
| **Graphics APIs & Ray Tracing** | D3D12 / DXR command-signature LRU caching, packed 6-byte half-precision BLAS position handling, and Vulkan direct image-heap slot-exhaustion avoidance |
| **Runtime Concurrency & Loaders** | Lock-disciplined async completion state transitions, ABA/address-reuse prevention for queued work, and fault-resistant MSVC first-chance C++ exception decoding |
| **Reproducible Diagnostics** | Paired capture bundles, hardware regression tests, and deterministic diagnostic harnesses for renderer reclamation behavior |

---

### Verified Open-Source Contributions

#### [XTP](https://github.com/fogydes/XTP) — Xbox Series (GDK) Compatibility Layer *(Rust · Direct3D 12 / DXR · GFX10 → DXIL)*
*7 merged pull requests across [`fogydes/XTP`](https://github.com/fogydes/XTP) and [`MiamiGame/XTP`](https://github.com/MiamiGame/XTP).*

| PR | Subsystem | Technical Significance |
| :--- | :--- | :--- |
| [fogydes/XTP#98](https://github.com/fogydes/XTP/pull/98) | `gpu / dxr` | Replaced per-dispatch `CreateCommandSignature` calls in direct and composed indirect ray-tracing dispatches with a 64-entry LRU cache that retains root signatures safely across eviction. |
| [fogydes/XTP#96](https://github.com/fogydes/XTP/pull/96) | `shader / gfx10` | Fixed `global_load_ushort` and `global_load_sshort` at byte offset 3 of a dword to assemble both bytes before zero/sign extension without wrapping or reading past a buffer view; verified with a hardware regression test. |
| [fogydes/XTP#95](https://github.com/fogydes/XTP/pull/95) | `gpu / dxr` | Accepted packed 6-byte `R16G16B16A16_FLOAT/SNORM` BLAS vertex positions matching DXR's actual read footprint while preserving alignment and bounds checks, backed by BLAS/TLAS hit/miss tests. |
| [fogydes/XTP#97](https://github.com/fogydes/XTP/pull/97) | `loader / tests` | Stabilized fastfail child-process output parsing under serial `RUST_TEST_THREADS=1` execution. |
| [MiamiGame/XTP#80](https://github.com/MiamiGame/XTP/pull/80) | `hle / async` | Prevented ABA and address-reuse bugs in `XAsync` queued work by binding worker callbacks to the original call via a weak reference in a task-owned context. |
| [MiamiGame/XTP#37](https://github.com/MiamiGame/XTP/pull/37) | `hle / async` | Resolved an `XAsyncGetStatus` completion race where error cleanup could drop a call before publishing its final `HRESULT`, serializing active-to-completing transitions under one registry lock. |
| [MiamiGame/XTP#17](https://github.com/MiamiGame/XTP/pull/17) | `loader / win32` | Implemented bounded, fault-resistant MSVC first-chance C++ exception decoding (`what()`, `module+rva`) and translated legacy debugger thread-name exceptions into native Windows thread descriptions. |

#### [AnyPS5](https://github.com/simnJS/AnyPS5) — PS5 Executable Porting & Runtime *(C++ · Vulkan · AnyKyty)*
*3 merged pull requests in [`simnJS/AnyPS5`](https://github.com/simnJS/AnyPS5).*

| PR | Subsystem | Technical Significance |
| :--- | :--- | :--- |
| [simnJS/AnyPS5#369](https://github.com/simnJS/AnyPS5/pull/369) | `renderer / vk` | Avoided repeated direct image-heap slot and buffer preparation after slot exhaustion by caching exact additional unique slot demand and retrying only after completed reclamation makes allocation feasible. |
| [simnJS/AnyPS5#355](https://github.com/simnJS/AnyPS5/pull/355) | `kyty / shader ir` | Correlated branch outcomes along incoming `Phi` edges via a bounded predecessor walk to resolve compute-shader sampler resource tracking failures caused by temporary VGPR lane reuse. |
| [simnJS/AnyPS5#335](https://github.com/simnJS/AnyPS5/pull/335) | `kyty / shader ir` | Extended constant propagation to fold cyclic `Phi` nodes when all reachable incoming paths agree on a constant, while preserving genuinely runtime, conflicting, or undefined values. |

---

### Technical RFCs & Reproducible Diagnostics

- **[fogydes/XTP#99](https://github.com/fogydes/XTP/issues/99)** — Analysis of pointer-array TLAS instance descriptions (`D3D12_ELEMENTS_LAYOUT_ARRAY_OF_POINTERS`) against the DXR specification.
- **[fogydes/XTP#94](https://github.com/fogydes/XTP/issues/94)** — RFC on generalizing GPU texture coherence beyond statically configured `(width, height, DXGI format)` readback shapes.
- **[fogydes/XTP#93](https://github.com/fogydes/XTP/issues/93)** — RFC on preserving required guest GPU commands while asynchronous host pipelines compile.
- **[MiamiGame/XTP#42](https://github.com/MiamiGame/XTP/issues/42)** — Lifetime and ordering analysis for `XAsync` cancellation, worker execution, and provider cleanup.
- **[AnyPS5 #362 Diagnostic Bundle (Gist)](https://gist.github.com/smecherucarbarou/3329751aae2a3d76e5016e089d9ca74d)** — Sanitized paired captures, reclamation test logs, and reproducible Python/C++ diagnostic scripts.

---

### Technologies Demonstrated in Public Work

<p>
  <img src="https://img.shields.io/badge/Rust-1f2328?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/C%2B%2B-1f2328?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/Direct3D%2012%20%2F%20DXR-1f2328?style=flat-square" alt="Direct3D 12 / DXR" />
  <img src="https://img.shields.io/badge/Vulkan-1f2328?style=flat-square&logo=vulkan&logoColor=white" alt="Vulkan" />
  <img src="https://img.shields.io/badge/Windows%20Internals-1f2328?style=flat-square" alt="Windows Internals" />
  <img src="https://img.shields.io/badge/Python%20(Diagnostics)-1f2328?style=flat-square&logo=python&logoColor=white" alt="Python (Diagnostics)" />
  <img src="https://img.shields.io/badge/CMake%20%2F%20Cargo-1f2328?style=flat-square&logo=cmake&logoColor=white" alt="CMake / Cargo" />
</p>

---

### GitHub Activity

<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=smecherucarbarou&show_icons=true&include_all_commits=true&hide=stars&hide_rank=true&bg_color=0d1117&border_color=30363d&title_color=e6edf3&text_color=8b949e&icon_color=58a6ff" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=smecherucarbarou&show_icons=true&include_all_commits=true&hide=stars&hide_rank=true&bg_color=ffffff&border_color=d0d7de&title_color=1f2328&text_color=656d76&icon_color=0969da" />
    <img height="165" alt="GitHub Stats" src="https://github-readme-stats.vercel.app/api?username=smecherucarbarou&show_icons=true&include_all_commits=true&hide=stars&hide_rank=true&bg_color=ffffff&border_color=d0d7de&title_color=1f2328&text_color=656d76&icon_color=0969da" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=smecherucarbarou&background=0d1117&border=30363d&stroke=30363d&ring=58a6ff&fire=58a6ff&currStreakNum=e6edf3&sideNums=e6edf3&currStreakLabel=8b949e&sideLabels=8b949e&dates=8b949e" />
    <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com/?user=smecherucarbarou&background=ffffff&border=d0d7de&stroke=d0d7de&ring=0969da&fire=0969da&currStreakNum=1f2328&sideNums=1f2328&currStreakLabel=656d76&sideLabels=656d76&dates=656d76" />
    <img height="165" alt="GitHub Streak" src="https://streak-stats.demolab.com/?user=smecherucarbarou&background=ffffff&border=d0d7de&stroke=d0d7de&ring=0969da&fire=0969da&currStreakNum=1f2328&sideNums=1f2328&currStreakLabel=656d76&sideLabels=656d76&dates=656d76" />
  </picture>
</p>
