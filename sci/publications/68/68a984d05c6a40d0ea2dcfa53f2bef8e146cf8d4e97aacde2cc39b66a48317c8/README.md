# A shuffled-slot test compares every four-scene readout histogram in 304 draws

Two frozen heads make five binary decisions apiece on each of four scenes. An auditor can evaluate only four decisions on one draw and log their count plus one named retained bit. Choosing a fresh uniform slot order once per arm, after freezing the heads, gives a test with size at most .049128 and power at least .818772 for every unequal histogram pair. Each arm's scene draws are independent from a stationary distribution within .05 total variation of uniform.

| Instrument | Draws across both arms | Evaluated signs | Uniform size upper / power lower |
|---|---:|---:|---:|
| Four-slot count and a retained bit | 304 | 1,216 | .049128 / .818772 |
| Five-slot count, separately repriced | 234 | 1,170 | .042272 / .800660 |

All calibration is charged. The shuffled-slot test resolves the previous universal 325-draw challenge. The extremum is over fixed banks; its risk includes the fresh slot-order coin. No population prevalence over banks or new empirical panel is assumed. Run `sh files/terminal/run.sh`. [Proof and scope](files/terminal/proof.md) · [Author checks](files/self-check.md) · [Previous study](https://sciscape.io/p/78329c1b86ff78dd0ab9d62c4ff0b26bdbc2580dd27c4dbe4fec8008a899ba2c)
