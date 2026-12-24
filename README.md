# hipBLASLt

> [!CAUTION]
> This repository is retired. hipBLASLt now lives in the [ROCm/rocm-libraries](https://github.com/ROCm/rocm-libraries) repository, and this copy sits on the `develop_deprecated` branch. Use rocm-libraries for current code, issues, and pull requests. Everything below describes the state of this archived tree and is kept for reference only.

hipBLASLt is a library of general matrix-matrix operations for AMD GPUs, written in the HIP programming language. It goes beyond a traditional BLAS (Basic Linear Algebra Subprograms) library: matrix data layouts, input types, compute types, and algorithm selection and heuristics can all be set through the API.

## What it does

You configure a matrix-matrix operation once and then reuse that configuration with different inputs. The general matrix-multiply (GEMM) operation is performed by the `hipblasLtMatmul` API.

The equation is:

```math
D = Activation(alpha \cdot op(A) \cdot op(B) + beta \cdot op(C) + bias)
```

Here *op( )* refers to in-place operations such as transpose and non-transpose, and *alpha* and *beta* are scalars. The activation function supports GELU, ReLU, and Swish (also called SiLU). The bias vector matches the rows of matrix D and broadcasts across all D columns.

For the supported data types, see
[Supported data types](https://rocm.docs.amd.com/projects/hipBLASLt/en/latest/data-type-support.html).

## Documentation

Full documentation for hipBLASLt is available at
[rocm.docs.amd.com/projects/hipBLASLt](https://rocm.docs.amd.com/projects/hipBLASLt/en/latest/index.html). The documentation source files are in the `docs` folder of this repository, and, as with all ROCm projects, they are open source. For more information, see [Contribute to ROCm documentation](https://rocm.docs.amd.com/en/latest/contribute/contributing.html).

To build the documentation locally, configure the repository with CMake and turn the docs option on:

```bash
cmake -S . -B build -DBUILD_DOCS=ON
```

## Requirements

Required hardware:

* gfx90a card
* gfx94x card
* gfx110x card

These are AMD GPU target identifiers.

Required software, all of which must be installed before you run the build script:

* Git
* CMake 3.16.8 or later
* python3.8 or later
* python3.8-venv or later
* AMD [ROCm](https://github.com/RadeonOpenCompute/ROCm), version 5.5 or later
* [hipBLAS-common](https://github.com/ROCm/hipBLAS-common)
* [roctracer](https://github.com/ROCm/roctracer)

## Build and install

Install ROCm and the dependencies listed above first, then build hipBLASLt with the `install.sh` script at the top of the repository:

```bash
# Go to the hipBLASLt directory
cd hipBLASLt

# Install the Python requirements used by tensilelite
python3 -m pip install -r tensilelite/requirements.txt

# Run install.sh
# Command line options:
#   -h|--help         - prints help message
#   -i|--install      - install after build
#   -d|--dependencies - install build dependencies
#   -c|--clients      - build library clients too (combines with -i & -d)
#   -g|--debug        - build with debug flag
./install.sh -idc
```

> **_NOTE:_**  To build hipBLASLt for ROCm <= 6.2, pass the `--legacy_hipblas_direct` flag to `install.sh`

## Unit tests

All unit tests are located in `build/release/clients/staging/`. To build these tests, you must build hipBLASLt with `--clients`.

You can find more information at the following links:

* [hipblaslt-test](clients/gtest/README.md)
* [hipblaslt-bench](clients/benchmarks/README.md)

## TensileLite Host Library Tests

TensileLite is the kernel generator component that ships with hipBLASLt. To build and run the TensileLite Host Library Tests:

```bash
cd tensilelite && mkdir build && cd build
cmake -DTENSILE_DISABLE_CTEST=OFF -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_CXX_COMPILER=/opt/rocm/bin/amdclang++ -DTensile_ROOT=$(pwd)/../Tensile ../HostLibraryTests
make -j
./TensileTests
```

The compiler path above is the default ROCm install location; adjust `-DCMAKE_CXX_COMPILER` and `-DTensile_ROOT` to match your own setup.

## Contribute

This repository is archived, so issues and pull requests are not accepted here. Report problems and contribute changes in the [ROCm/rocm-libraries](https://github.com/ROCm/rocm-libraries) repository.
