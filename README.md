# Image line buffer with 3x3 window and border padding

[![ci](https://github.com/omar1405/image-line-buffer/actions/workflows/ci.yml/badge.svg)](https://github.com/omar1405/image-line-buffer/actions/workflows/ci.yml) ![Verilog-2005](https://img.shields.io/badge/Verilog-2005-blue) ![License: MIT](https://img.shields.io/badge/license-MIT-green)

A streaming 3x3 window generator in Verilog. It turns a raster pixel stream into one padded 3x3 window per pixel, using two RAM delay lines and nine registers.

![The three border modes on a 5 x 4 image](docs/img/padding.png)

*The three border modes. The blue box is the image; the grey ring is what the window sees past the edge.*

## Features

- One pixel per clock, any image size from 4 x 2 up, set by parameters.
- Three border modes: zero, replicate, and reflect-101.
- Frame signals in and out (`sof`, `eof`), and input gaps of any length.
- Plain Verilog-2005 with no vendor primitives. Tested with Icarus Verilog and lint-clean under Verilator `-Wall`.
- Self-checking regression against a Python model: 32 configurations.
- Post-route results on AMD UltraScale+ and Altera Agilex 3, and ASAP7 synthesis results.

## How it works

![Block diagram](docs/img/architecture.png)

A 3x3 filter needs the pixel, its row above and its row below. The block keeps
a raster delay line: three registers for the newest pixels (`t0` to `t2`), a RAM
that delays them by `IMG_W - 3` cycles, three registers for the previous row (`tw0`
to `tw2`), a second RAM, and three registers for the row before that (`tv0` to
`tv2`). Every input pixel shifts the line by one position.

Counters track the column and row of the window centre. At the image border, the
pad logic replaces the window pixels that fall outside the image, using one of
three modes:

| `PAD` | Mode | Outside pixel takes the value of |
|---|---|---|
| 0 | zero | 0 |
| 1 | replicate | the nearest edge pixel (clamp) |
| 2 | reflect-101 | the mirror image, without repeating the edge (OpenCV `BORDER_REFLECT_101`) |

The two RAMs have one read and one write port each, so FPGA tools map them to
distributed RAM or block RAM. The window output is registered.

Window order, with `m_window[k*DW +: DW] = wk`:

```
w0 w1 w2
w3 w4 w5     w4 is the centre pixel
w6 w7 w8
```

## Interface

### Parameters

| Parameter | Default | Description |
|---|---|---|
| `DW` | 8 | Pixel width in bits. |
| `IMG_W` | 256 | Image width in pixels, 4 or more. |
| `IMG_H` | 256 | Image height in pixels, 2 or more. |
| `PAD` | 1 | Border mode: 0 zero, 1 replicate, 2 reflect-101 (see [image-line-buffer](https://github.com/omar1405/image-line-buffer)). |
| `FLUSH_GAP` | 0 | Idle cycles between flush steps at the end of a frame. Set it to K - 1 when the next block takes one window every K cycles, as the [stochastic filters](https://github.com/omar1405/stochastic-sobel-edge-detection) do. |

### Ports

| Port | Direction | Width | Description |
|---|---|---|---|
| `clk` | in | 1 | Clock. |
| `rst_n` | in | 1 | Asynchronous reset, active low. |
| `s_valid` | in | 1 | Input pixel is valid. Gaps of any length are allowed. |
| `s_sof` | in | 1 | With `s_valid`: this is the first pixel of a frame. |
| `s_data` | in | `DW` | Pixel, in raster order (left to right, top to bottom). |
| `m_valid` | out | 1 | Output is valid. |
| `m_sof` | out | 1 | First output of the frame, pixel (0, 0). |
| `m_eof` | out | 1 | Last output of the frame. |
| `m_window` | out | `9*DW` | The padded 3x3 window, `w0` in the low bits. |

### Timing

- **Throughput:** one window per input pixel, one per clock cycle at most.
- **Latency:** the window centred on pixel *n* is valid one cycle after pixel
  *n* + `IMG_W` + 1 is accepted. For pixel (0, 0) with continuous input, that is
  `IMG_W + 2` cycles after it goes in.
- **Frame gap:** after the last pixel of a frame, the block runs `IMG_W + 1` flush
  steps by itself to emit the windows of the last row, one every `FLUSH_GAP + 1`
  cycles. Leave at least `(IMG_W + 1) * (FLUSH_GAP + 1)` idle input cycles before
  the next `s_sof`. The testbench checks this rule.
- **No back-pressure:** there is no ready signal. The next block must take one
  window per cycle whenever `m_valid` is high.

### Example

```verilog
line_buffer_3x3 #(.DW(8), .IMG_W(640), .IMG_H(480), .PAD(1)) u_line_buffer_3x3 (
    .clk(clk), .rst_n(rst_n),
    .s_valid(pix_valid), .s_sof(pix_sof), .s_data(pix_in),
    .m_valid(out_valid), .m_sof(out_sof), .m_eof(out_eof), .m_window(window)
);
```

## Results

Post-route FPGA and post-synthesis ASIC results for the configurations in
[`ppa/configs.txt`](ppa/configs.txt), produced by the scripts in [`ppa/`](ppa/)
on the CMC Microsystems VCAD cloud. Each row is one image width and border mode. Note the RAM column: the delay lines map to LUTRAM or block RAM instead of flip-flops.

![PPA summary](docs/img/ppa.png)

<!-- PPA-TABLE:BEGIN -->
| Config | Parameters | Vivado LUT | Vivado FF | Vivado Fmax (MHz) | Agilex 3 ALM | Agilex 3 FF | Agilex 3 Fmax (MHz) | ASAP7 area (µm²) | ASAP7 Fmax (MHz) | ASAP7 power (µW) |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| `w256_pad1` | DW=8, IMG_W=256, IMG_H=256, PAD=1 | 186 (64 as RAM) | 189 | 556 | 154, 1 M20K | 235 | 275 | 2,309.6 | 3,004 | 17,417.9 |
| `w640_pad0` | DW=8, IMG_W=640, IMG_H=480, PAD=0 | 134, 1 BRAM | 180 | 518 | 154, 1 M20K | 236 | 262 | 5,998.5 | 2,892 | 42,686.0 |
| `w640_pad1` | DW=8, IMG_W=640, IMG_H=480, PAD=1 | 143, 1 BRAM | 180 | 470 | 170, 1 M20K | 251 | 299 | 5,688.8 | 2,931 | 42,746.0 |
| `w640_pad2` | DW=8, IMG_W=640, IMG_H=480, PAD=2 | 120, 1 BRAM | 180 | 558 | 166, 1 M20K | 238 | 298 | 6,090.0 | 2,931 | 42,822.7 |
| `w1920_pad1` | DW=8, IMG_W=1920, IMG_H=1080, PAD=1 | 146, 1 BRAM | 186 | 510 | 188, 2 M20K | 275 | 245 | 16,762.9 | 2,562 | 126,904.0 |

- **Vivado**: Vivado 2025.2, part `xczu7ev-ffvc1156-2-e`, out-of-context, placed and routed. Fmax = 1 / (clock period − WNS), capped by the clock pulse-width limit.
- **Agilex 3**: Quartus Pro 26.1.0 Build 110, part `A3CU135BB23CE6S`, all ports except the clock as virtual pins, restricted Fmax from the timing analyzer.
- **ASAP7**: Design Compiler `compile_ultra`, ASAP7 7.5T RVT TT 0.7V 25C predictive 7 nm library. Synthesis only (no placement or wires), so the Fmax is optimistic. Power uses the tool's default switching activity, so treat it as a relative figure.
- n/a means the run is missing or failed. Raw reports stay on the VM; the CSV files are in [`ppa/results/`](ppa/results/).
<!-- PPA-TABLE:END -->

## Verification

`scripts/run_tests.py` compiles each configuration with Icarus Verilog and
streams random frames through it. The input has random gaps (25 % of cycles by
default, plus one run with no gaps and one with 40 %). The testbench writes every
output, and the script compares each value and the `sof`/`eof` flags with the
Python model in [`scripts/img_model.py`](scripts/img_model.py).

The regression covers image sizes from 4 x 2 to 64 x 48, all three border modes,
and 8-bit and 10-bit pixels, each with `FLUSH_GAP` = 0 and 3: **32 configurations, all passing**. CI
runs it on every push, together with a Verilator `-Wall` lint that has no
warnings.

```bash
make test                                    # full regression
python scripts/run_tests.py line_buffer_3x3 --quick   # short subset
```

## Getting started

You need Python 3.10 or later with `numpy`, `pillow` and `matplotlib`,
[Icarus Verilog](https://github.com/steveicarus/iverilog) 12, and
[Verilator](https://www.veripool.org/verilator/) 5 for the lint. The
[OSS CAD Suite](https://github.com/YosysHQ/oss-cad-suite-build) has all three tools.

```bash
git clone https://github.com/omar1405/image-line-buffer.git
cd image-line-buffer
pip install numpy pillow matplotlib
make lint test
```

On Windows, run the scripts directly, for example
`python scripts/run_tests.py line_buffer_3x3`.

## Repository layout

```
rtl/        synthesizable Verilog-2005
tb/         self-checking testbench (reads and writes hex files)
scripts/    Python model, regression, demo, PPA report
ppa/        Vivado, Quartus and Design Compiler scripts, parsed results
docs/img/   diagrams and pictures used in this README
```

## Related repositories

| Repository | Role |
|---|---|
| **image-line-buffer** (this repo) | 3x3 window generator with border padding (the shared front end) |
| [median-filter-3x3](https://github.com/omar1405/median-filter-3x3) | salt-and-pepper noise removal |
| [gaussian-filter-3x3](https://github.com/omar1405/gaussian-filter-3x3) | smoothing with a configurable symmetric kernel |
| [sobel-filter-3x3](https://github.com/omar1405/sobel-filter-3x3) | gradient magnitude or binary edge map |
| [image-filter-pipeline](https://github.com/omar1405/image-filter-pipeline) | any chain of the three filters |
| [stochastic-sobel-edge-detection](https://github.com/omar1405/stochastic-sobel-edge-detection) | my BEng thesis: binary vs stochastic-computing edge detection |

## History

The first version was part of my BEng final-year project at Universiti Teknologi
Malaysia (UTM) in 2023, which compared binary and stochastic-computing image
filters. The thesis code is kept as it was in
[stochastic-sobel-edge-detection](https://github.com/omar1405/stochastic-sobel-edge-detection).

In 2026 I rewrote it as a standalone block with the same streaming interface as its
siblings, so the filters can be used alone or cascaded. The 2023 version was a shift register of `2 * IMG_W + 3` pixel registers. This version keeps only nine registers and moves the rest into two RAMs, adds the reflect-101 mode, the frame signals and gap tolerance, and checks every window against a Python model. See
[CHANGELOG.md](CHANGELOG.md).

The 2023 code is still in this repository under the tag [`v1.0-utm-2023`](https://github.com/omar1405/image-line-buffer/tree/v1.0-utm-2023).

## License

MIT. See [LICENSE](LICENSE).

---

Omar Elsayed · [omarelsayed1.com](https://omarelsayed1.com)
