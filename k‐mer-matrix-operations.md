`kmat_tools` is a collection of tools to process text-based k-mer matrices

```
kmtools v0.2

DESCRIPTION
  kmtools - a collection of tools to process text-based k-mer matrices

USAGE
  kmtools <command> <arguments>

COMMANDS
  diff    - difference between two sorted k-mer matrices
  fasta   - output a k-mer matrix in FASTA format
  fafmt   - filter a FASTA file by length and write sequences in single lines
  filter  - filter a k-mer matrix by selecting k-mers that are potentially differential
  merge   - merge two input sorted k-mer matrices
  reverse - reverse complement k-mers in a matrix
  select  - select only a subset of k-mers
  unitig  - build a unitig matrix
  version - print version
```

* 
***
kmtools diff

```
Usage: kmtools diff [options] <matrix_1> <matrix_2>

Difference between two sorted k-mer matrices.
Removes from <matrix_1>, the k-mers in <matrix_2>.

Options:
  -k INT   size of k-mers of input matrices [31]
  -o FILE  write output matrix to FILE [stdout]
  -z       use kmtricks order of nucleotides: A<C<T<G
  -h       print this help message
```