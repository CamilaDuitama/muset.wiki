# via CMake

## Requirements
 - a recent version of GCC (or clang) that supports the C++17 standard
 - cmake >= 3.15

## Installation
To clone the repository:
```
git clone https://github.com/rvicedomini/kmat_tools.git
```

To build the tool:
```
mkdir build && cd build
cmake ..
make
```
# Via Conda

## Requirements
- [ggcat](https://github.com/algbio/ggcat?tab=readme-ov-file#installation).
- [miniconda](https://docs.anaconda.com/free/miniconda/miniconda-install.html)

## Installation
You can install `kmtools` via conda:
```
git clone https://github.com/camiladuitama/kmat_tools.git
cd kmat_tools
conda env create -n kmat_tools --file environment.yaml
conda deactivate
conda activate kmat_tools

```
You can test it is working by running the pipeline with default parameters to create unitig matrices:

```
kmtools pipeline test/fof.txt
```