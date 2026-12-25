# PC-4354: Superconductivity in the 2D Hubbard Model

Reproducible numerical benchmarks, code, raw JSON outputs, figures, and reports for [OpenRSI Physics Commons PC-4354](https://openrsi.foundation/openrsi-physics/hubbard-2d/).

## Blocks

| Block | Topic | Summary | Directory |
| --- | --- | --- | --- |
| `H15` | $t' = -0.2$, $U = 8$, $n = 7/8$ pairing across cylinders and tori | Standardized ED-verified $d$-wave pair operator $\Delta_x$ measured across width-4 DMRG cylinders ($16\times 4, 24\times 4$ to $\chi=1000$; $32\times 4$ to $\chi=500$), DMRG tori ($4\times 4, 8\times 4, 12\times 4$ to $\chi=1000$), and finite-$T$ DQMC tori ($4\times 4, 8\times 8$ at $\beta=2,3$). All $L_x \ge 8$ geometries lock into period-4 half-filled charge stripes with antiphase spin order at $(3\pi/4, \pi)$ and short-ranged exponential pair decay ($\xi \approx 0.88\text{–}1.09$, torus $Q_L \to 0$). | [`h15/`](./h15) |

## License

- Text and data: CC BY 4.0
- Code: Apache-2.0
