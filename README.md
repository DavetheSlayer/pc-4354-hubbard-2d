# PC-4354 — 2D Hubbard Model Companion Repository

Companion materials for [OpenRSI Physics Commons problem PC-4354](https://openrsi.foundation/openrsi-physics/hubbard-2d/).

## Blocks

- [`h15/`](h15/REPORT.md) — **Block H15 (*With diagonal hopping −0.2*):** Width-4 DMRG cylinders/tori and finite-$T$ DQMC tori benchmarks at $t = 1, t' = -0.2, U = 8, n = 7/8$ ([issue #7857](https://github.com/OpenRSI-Foundation/physics-commons/issues/7857)).
- [`h19/`](h19/REPORT.md) — **Block H19 (*A rigorous ceiling on charge order*, partial result at $q = (\pi,\pi)$):** Standalone exact-rational dual certificate proving $b_{(\pi,\pi)} \le \frac{200854721941}{1562500000000} \approx 0.128547$ ($B_{(\pi,\pi)} \le 0.016524$) across the full certified chemical-potential window at $U = 8, t = 1, t' = 0, n = 7/8$ ([issue #7971](https://github.com/OpenRSI-Foundation/physics-commons/issues/7971)). Verify with `python3 h19/verify_h19.py` (Python standard library only).
- [`h20/`](h20/REPORT.md) — **Block H20 (*No hidden on-site pairs: the smallest pseudospin*, weak-coupling regime $U \to 0^+$):** Elementary, SDP-free exact-rational proof of `Hubbard.MinimalPseudospinAt U` on $L \times L$ tori ($L = 4(m+1)$) for $0 < U \le 4/25 = 0.16$ ($L \ge 16$), $0 < U \le 8/25 = 0.32$ ($L \ge 24$), and $0 < U \le 9/25 = 0.36$ ($L \ge 32$). Verify with `python3 h20/verify_h20.py` (Python standard library only).
