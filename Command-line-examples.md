## Command line examples

In this page, suppose that the masa extension binary is called ./masa-extension. In real scenarios, the binary is called ./masa-cudalign, ./masa-openmp and so on. All MASA extensions share common parameters, but each extension may have specific options. All the command line arguments can be retrieved using the --help parameter. 

### Retrieving only the optimal local score.

```
./masa-extension --stage-1 seq1.fasta seq2.fasta
```
The best score can be found in the ./work.tmp/statistics_01.00 filename

### Retrieving the optimal alignment.

```
./masa-extension --ram-size=100M --disk-size=20M seq1.fasta seq2.fasta
```
In this example, the amount of memory used to store temporary data is restricted to 100MB of RAM memory and 20MB of disk space. The alignment file will be saved as ./work.tmp/alignment.00.txt.