# Construction of an abundance unitig matrix

The main utility of the kmat_tools suite is the module `kmtools pipeline` that produces abundance unitig matrices from an input set of FASTA/FASTQ files or an input k-mer matrix produced with `kmtricks`

````
Usage : kmtools pipeline [-s] [-k KMER-SIZE] [-t NUM-THREADS] [-u MIN-UTG-SIZE] [-c MIN-COUNT] [-o OUT-DIR] [-r MIN-REC] [-m MINIMIZER-LENGTH] [-a KMAT-ABUNDANCE] [-n MIN-ZERO-COLUMNS | -f FRAC-SAMPLES-ABSENT] [-N MIN-NONZERO-COLUMNS | -F FRAC-SAMPLES-PRESENT] <input_seqfile>

kmtools pipeline produces an abundance unitig matrix from a set of FASTA/FASTQ files

Arguments:
     -h              print this help and exit
     -s              skip the matrix construction step (Step 1)
     -k              k-mer size for ggcat and kmtricks (default: 31)
     -t              number of cores (default: 4)
     -u              minimum size of the unitigs to be retained in the final matrix (default: 100)
     -c              minimum count of k-mers to be retained (default: 1)
     -o              output directory (default: output)
     -r              minimum recurrence to keep a k-mer (default: 3)
     -m              length of the minimizer  (default: 15)
     -a              minimum abundance for kmtool (default: 1)
     -n              minimum number of zero columns for each k-mer or min number of samples for which a k-mer should be absent (mutually exclusive with -f)
     -f              fraction of samples in which a k-mer should be absent (default: 0.1, mutually exclusive with -n)
     -N              minimum number of non-zero columns for each k-mer or min number of samples for which a k-mer should be present (mutually exclusive with -F)
     -F              fraction of samples in which a k-mer should be present (default: 0.1, mutually exclusive with -N)

Positional arguments:
     <input_file>         input seqfile (fof)

For options -n and -f, if neither is provided, -f with its default value is used. 
For options -N and -F, if neither is specified, -F with its default value is used.
````

## I have FASTA/FASTQ files as input

If you don't have a k-mer matrix ready make sure you create an fof file which is a file with one sample per line, with an ID and a list of files:

**Input data:**

` <Sample ID> : <1.fastq.gz> ; ... ; <N.fastq.gz> !`

You could produce this input fof if you have a folder containing many input files in the following manner:

```
ls -1 folder/*  | sort -n -t/ -k 2 |awk '{print ++count" : "$1}' > fof.txt
```

Then simply run:

```
kmtools pipeline fof.txt
```

## I have a k-mer matrix as input
We recommend you run `kmtools pipeline` with the flag `-s` if you are familiar with `kmtricks`and/or have already produced a k-mer matrix on your own. Since this is a lengthy step, if you want to run the pipeline without doing the matrix creation, you should use this flag. 

If you already have your k-mer matrix, make sure you used `kmtricks` following these guidelines:
  - Run `kmtricks pipeline` with an appropriate value of `--kmer-size` and `--hard-min`. Use parameter `--mode kmer:count:bin` to build a count matrix, `kmer:pa:bin` for a presence-absence matrix. 
  - Consider using the `--cpr` parameter to reduce space usage during computation.
  - Merging and sorting kmtricks partitions can be done simply with the command `kmtricks aggregate` with parameters `--matrix kmer --format text --cpr-in --sorted`. By default, the output is printed on stdout, so you **MUST** set the `--output` parameter to output the sorted text matrix to a file called sorted_matrix.txt. Ex: `kmtricks aggregate --matrix kmer --format text --cpr-in --sorted --output $output_dir/sorted_matrix --run-dir $output_dir`

Then the way to run the pipeline should be:

```
kmtools pipeline -s <input_fof.txt>
```
