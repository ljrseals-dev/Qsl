# QSL Kernel (Unrealistic Engine module)
Header-only C++17 implementation of the joint mean-energy/variance quantum speed limit,
used as a rate limiter for LOD, morph and texture cross-fades.

    cmake -S . -B build && cmake --build build && ctest --test-dir build

* `include/qsl/` core and transition helper
* `shaders/qsl.hlsl` GPU version (needs the table from `make_lut`; not yet compiled or tested)
* `docs/` math, corrections, master prompt

The physics use here is a heuristic. No performance or visual benefit has been measured.
