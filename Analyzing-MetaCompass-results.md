# Analyze results
MetaCompass output folder provides four results:

```
metacompass_assembly_stats.tsv   - Assembly statistics 
metacompass.final.ctg.fa         - Assembled contigs in fasta format
metacompass.geonmes.coverage.txt - Coverage per genome(Breadth by Default)
metacompass_summary.tsv          - De novo and Reference-guided assembly contigs list
```

"metacompass_assembly_stats.tsv" header is as follows:

```
File	# Contigs	Total Size(Kbp)	Min Size	Max Size(Kbp)	Average Size	Median Size	N50	# N50 contigs	Size at 1Mbp (Kbp)	Number @ 1Mbp	Size at 2Mbp (Kbp)	Number @ 2Mbp	Size at 4Mbp (Kbp)	Number @ 4Mbp	Size at 10Mbp (Kbp)	Number @ 10Mbp	GC content [%]
```
These headers are further described in the table below:
```
| __Header__ | __Description__ | __Example__ |
|-------------|------------|------------|
| File | Soccer     | Apple      |
| # Contigs         | Basketball | Orange     |
```
|Total Size(Kbp)|||
|Min Size|||
|Max Size(Kbp)|||
|Average Size|||
|Median Size|||
|N50|||
|# N50 contigs|||
|Size at 1Mbp (Kbp)|||
|Number @ 1Mbp|||
|Size at 2Mbp (Kbp)|||
|Number @ 2Mbp|||
|Size at 4Mbp (Kbp)|||
|Number @ 4Mbp|||
|Size at 10Mbp (Kbp)|||
|Number @ 10Mbp|||
|GC content [%]|||

```
==> metacompass.final.ctg.fa <==
```
>NC_018417.1_0_pilon
```

==> metacompass.genomes_coverage.txt <==
```
Ref_id	bases	Ref_length	coverage
```
==> metacompass_summary.tsv <==
```
contig ID	contig size	reference genome	position start	position end	genome name
```

## Reference-guided Contigs
## De novo contigs unassembled reads
## Combined contigs
## Assembly Coverage
## Assembly statistics