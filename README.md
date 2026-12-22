# palomar-c3c-v3

Palomar-ready Lean 4.36.0 + Mathlib formalization of `C_3c_v3` (`PalomarBase.C_3c_v3.c3c_v3_certified_bound`) for Terence Tao's Problem 3c (`teorth/optimizationproblems` `constants/3c.md`).

The single compared theorem `PalomarBase.C_3c_v3.c3c_v3_certified_bound` certifies in the pure Lean 4 kernel (`0` `sorry`, `0` `native_decide`, standard axioms `[propext, Classical.choice, Quot.sound]` only):
- Support sizes `law0.length = 101`, `law1.length = 99`
- Positivity of all atom weights and both multiplicities `mult0`, `mult1`
- Exact normalization at common integer scale `W_total = 10^180`
- Exact central symmetry `(x, y, w) -> (-x, -y, w)` on both laws
- Point uniqueness (`Nodup` on `(x, y)`) and strict `x - y` injectivity on both laws
- Carry-free base-256 bounds `|x|, |y|, |x+y|, |x+2y|, |x-y| < 128` on every atom of both laws
- Exact 83-digit real Shannon entropy ratio lower bound `CLAIMED_LB < H_diff / max (max H_x H_y) (max H_xy H_x2y)`
