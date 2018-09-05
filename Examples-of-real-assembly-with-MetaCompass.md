# Reference-guided assembly with known reference genomes (no reference selection).

The output will be in the specified folder example1_output:
```
$ls -1 tutorial_example1/*
intermediate_files
metacompass_logs
metacompass_output

$ls -1 tutorial_example1/*

tutorial_example1
tutorial_example1/metacompass_logs:
thao2000.0.bowtie2map.log
genomes_coverage.log
thao2000.0.buildcontig.log
thao2000.0.samtools.log
thao2000.0.pilon.map.log
thao2000.0.pilon.log
thao2000.0.megahit.log


tutorial_example1/metacompass_output:
metacompass_assembly_stats.tsv
metacompass.final.ctg.fa
metacompass_summary.tsv
```

metacompass_logs folder has log files with alignment, reference-guided assembly,  referece-guided error correction and de novo assembly resuts:
```
$cat tutorial_example1/metacompass_logs/thao2000.0.bowtie2map.log
200000 reads; of these:
  200000 (100.00%) were unpaired; of these:
    0 (0.00%) aligned 0 times
    199189 (99.59%) aligned exactly 1 time
    811 (0.41%) aligned >1 times
100.00% overall alignment rate
```


$ls -1 tutorial_example1_k/*
intermediate_files
metacompass_logs
metacompass_output

$ls -1 tutorial_example1_k/*

tutorial_example1
tutorial_example1/metacompass_logs:
thao2000.0.bowtie2map.log
genomes_coverage.log
thao2000.0.buildcontig.log
thao2000.0.samtools.log
thao2000.0.pilon.map.log
thao2000.0.pilon.log
thao2000.0.megahit.log


tutorial_example1/metacompass_output:
metacompass_assembly_stats.tsv
metacompass.final.ctg.fa
metacompass_summary.tsv
```

metacompass_logs folder has log files with alignment, reference-guided assembly,  referece-guided error correction and de novo assembly resuts:
```
$cat tutorial_example1/metacompass_logs/thao2000.0.bowtie2map.log
200000 reads; of these:
  200000 (100.00%) were unpaired; of these:
    0 (0.00%) aligned 0 times
    199189 (99.59%) aligned exactly 1 time
    811 (0.41%) aligned >1 times
100.00% overall alignment rate
```




