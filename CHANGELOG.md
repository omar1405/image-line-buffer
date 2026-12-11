# Changelog

## 2.0.0 (2026)

- Rewritten as a standalone, parameterized block with the shared streaming
  interface (`s_valid`, `s_sof`, `s_data` in; `m_valid`, `m_sof`, `m_eof` out).
- The 2023 version was a shift register of `2 * IMG_W + 3` pixel registers. This version keeps only nine registers and moves the rest into two RAMs, adds the reflect-101 mode, the frame signals and gap tolerance, and checks every window against a Python model.
- Added the Python model, the self-checking regression (32 configurations),
  a Verilator lint, CI, and Vivado, Quartus and Design Compiler PPA scripts.

## 1.0.0 (2023)

- First version, written for my BEng final-year project at Universiti Teknologi
  Malaysia.
