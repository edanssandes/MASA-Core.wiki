In this page, the masa extension binary will be called ./masa-extension, but in real scenarios, the binary is called ./masa-cudalign, ./masa-openmp and so on. All MASA extensions share common parameters. To see the command line arguments, use the --help parameter. 

### Retrieving only the optimal local score.

```
./masa-extension --stage-1 seq1.fasta seq2.fasta
```
The best score can be found in the ./work.tmp/statistics_01.00 filename

### Retrieving the optimal local alignment.

```
./masa-extension --ram-size=100M --disk-size=20M seq1.fasta seq2.fasta
```
In this example, the amount of memory used to store temporary data is restricted to 100MB of RAM memory and 20MB of disk space. The alignment file will be saved as ./work.tmp/alignment.00.txt.

### Retrieving the optimal global alignment.
```
./masa-extension --ram-size=50M --alignment-edges=++ seq1.fasta seq2.fasta
```
In this example, the alignment will contains all the character of sequences 1 and 2. Only 50M of RAM memory will be used to store temporary data. 

### Retrieving the optimal semi-global alignment.

```
./masa-extension --ram-size=50M --alignment-edges=33 seq1.fasta seq2.fasta
```

The --alignment-edges parameter defines where the alignment can start or end. Option '33' allows the alignment to start and end in any of the sequences edges. See below 25 allowed combinations. 

```
--alignment-edges=[*|1|2|3|+][*|1|2|3|+] (start,end)
              -    *: any location.
              -    1: start/end of sequence 1.                       
              -    2: start/end of sequence 2.                       
              -    3: start/end of sequences 1 or 2.                 
              -    +: start/end of sequences 1 and 2.
```


### Disabling Block-Pruning optimization.
```
./masa-extension --ram-size=50M --no-block-pruning seq1.fasta seq2.fasta
```
Block pruning optimization is able to reduce execution time in more than 50% in some situations. This optimization is enabled by default. If you want to check the effect of disabling it, use the --no-block-pruning parameter.

