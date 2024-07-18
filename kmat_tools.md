`kmat_tools` is a collection of tools mainly thought to process text-based k-mer matrices.
It is exploited by the main pipelines to build unitig matrices.

```
kmat_tools v0.2

DESCRIPTION
  kmat_tools - a collection of tools to process text-based k-mer matrices

USAGE
  kmat_tools <command> <arguments>

COMMANDS
  convert  - convert ggcat jsonl color output into a csv unitig matrix
  diff     - difference between two sorted k-mer matrices
  fasta    - output a k-mer matrix in FASTA format
  fafmt    - filter a FASTA file by length and write sequences in single lines
  filter   - filter a text k-mer matrix by selecting k-mers that are potentially differential
  ktfilter - filter a kmtricks matrix by selecting k-mers that are potentially differential
  merge    - merge two input sorted k-mer matrices
  reverse  - reverse complement k-mers in a matrix
  select   - select only a subset of k-mers
  unitig   - build a unitig matrix
  version  - print version
```

## kmat_tools convert

```
Usage: kmat_tools convert [options] <color_names_dump.jsonl> <query_output.jsonl>

Converts the jsonl output of ggcat into an unitig matrix in csv format.

Options:
  -p      if you want the matrix to be absence/presence (i.e. 0/1) and not
           with k-mer presence ratios.
  -m float minimum value to set the presence to 1 [0.8]
  -o FILE  write unitig matrix to FILE [stdout]
  -h       print this help message
```

## kmat_tools diff

```
Usage: kmat_tools diff [options] <matrix_1> <matrix_2>

Difference between two sorted k-mer matrices.
Removes from <matrix_1>, the k-mers in <matrix_2>.

Options:
  -k INT   size of k-mers of input matrices [31]
  -o FILE  write output matrix to FILE [stdout]
  -z       use kmtricks order of nucleotides: A<C<T<G
  -h       print this help message
```

## kmat_tools fasta

```
Usage: kmat_tools fasta [options] <in.mat>

Outputs k-mers of a k-mer matrix in FASTA format.
k-mer size is inferred from the first non-empty line.

Options:
  -o FILE  output FASTA file of k-mers to FILE [stdout]
  -h       print this help message
```

## kmat_tools fafmt

```
Usage: kmat_tools fafmt [options] <input.fa>

Filter a fasta file by length and writes its sequences in single lines

Options:
  -l INT   minimum sequence length [0]
  -o FILE  output FASTA file of k-mers to FILE [stdout]
  -h       print this help message
```

## kmat_tools filter
```
Usage: kmat_tools filter [options] <in.mat>

Filter a matrix by selecting k-mers that are potentially differential.

Options:
  -a INT    min abundance to define a k-mer as present in a sample [1]
  -n INT    min number of samples for which a k-mer should be absent [10]
  -f FLOAT  fraction of samples for which a k-mer should be absent (overrides -n)
  -N INT    min number of samples for which a k-mer should be present [10]
  -F FLOAT  fraction of samples for which a k-mer should be present (overrides -N)
  -o FILE   output filtered matrix to FILE [stdout]
  -v        verbose output
  -h        print this help message
```

## kmat_tools ktfilter

```
Usage: kmat_tools ktfilter [options] <kmtricks_run_dir>

Filter a kmtricks matrix by selecting k-mers that are potentially differential.

Options:
  -a INT    min abundance to define a k-mer as present in a sample [1]
  -n INT    min number of samples for which a k-mer should be absent [10]
  -f FLOAT  fraction of samples for which a k-mer should be absent (overrides -n)
  -N INT    min number of samples for which a k-mer should be present [10]
  -F FLOAT  fraction of samples for which a k-mer should be present (overrides -N)
  -o FILE   output filtered matrix to FILE [stdout]
  -t INT    number of threads [stdout]
  -w PATH   working directory for temporary files ["<kmtricks_run_dir>/matrices_filtered"]
  -h        print this help message
```

## kmat_tools merge
```
Usage: kmat_tools merge [options] <matrix_1> <matrix_2>

Merge two input kmer-sorted matrices.

Options:
  -k INT   size of k-mers of input matrices [31]
  -o FILE  write output matrix to FILE [stdout]
  -z       use kmtricks order of nucleotides: A<C<T<G
  -h       print this help message
```

## kmat_tools reverse 
```
Usage: kmat_tools reverse [options] <in.mat>

Reverse-complement all k-mers in a k-mer matrix file.

Options:
  -k INT   k-mer size [31]
  -o FILE  output reverse-complement matrix to FILE [stdout]
  -h       print this help message
```

## kmat_tools select

```
Usage: kmat_tools select [options] <matrix_1> <matrix_2>

Select lines from <matrix_2> corresponding to k-mers belonging to <matrix_1>.
Input matrices are assumed to be sorted by k-mer.

Options:
  -k INT   size of k-mers in the input matrices [31]
  -o FILE  output matrix to FILE [stdout]
  -v       select k-mers that DO NOT belong to <matrix_1>
  -z       use kmtricks order of nucleotides: A<C<T<G
  -h       print this help message
```

## kmat_tools unitig
```
Usage: kmat_tools unitig [options] <unitigs.fasta> <kmer_matrix>

Creates a unitig matrix.

Options:
  -k INT   k-mer size (must be <= 63) [31]
  -m INT   minimizer length (must be < k) [15]
  -o FILE  write unitig matrix to FILE [stdout]
  -t INT   number of threads [1]
  -s       write the unitig sequence as first column instead of the identifier
  -h       print this help message
```


