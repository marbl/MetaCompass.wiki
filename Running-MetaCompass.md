# Running MetaCompass
MetaCompass is run via the script: 'go_metacompass.py' found in the base installation directory.

Usage info is as follows:
```
usage: go_metacompass.py [-h] [-c [CONFIG]] [-S [SAMPLES]] [-P [PAIRED]]
                         [-U [UNPAIRED]] [-d [DB]] [-i [ITERATIONS]]
                         [-r [REF]] [-p [PICKREF]] [-m [MINCOV]]
                         [-g [MINCTGLEN]] [-l [READLEN]] [-f FILTER] [-b] -o
                         [OUTDIR] [-e [SAMPLEID]] [-v] [-k] [-t [THREADS]]
                         [-q [QSUB]] [-F] [-u]

snakemake and metacompass params

optional arguments:
  -h, --help            show this help message and exit

required:
  -c [CONFIG], --config [CONFIG]
                        config (json) file, set read length etc
  -S [SAMPLES], --Samples [SAMPLES]
                        Provide file with fq reads (1 file per line)
  -P [PAIRED], --paired [PAIRED]
                        Provide comma separated list of paired reads
                        (r1.1.fq,r1.2.fq)
  -U [UNPAIRED], --unpaired [UNPAIRED]
                        Provide comma separated list of unpaired reads
                        (r1.fq,r2.fq,r3.fq)

metacompass:
  -d [DB], --db [DB]    marker gene database directory
  -i [ITERATIONS], --iterations [ITERATIONS]
                        num iterations
  -r [REF], --ref [REF]
                        reference genomes
  -p [PICKREF], --pickref [PICKREF]
                        depth or breadth
  -m [MINCOV], --mincov [MINCOV]
                        min coverage to assemble
  -g [MINCTGLEN], --minctglen [MINCTGLEN]
                        min contig length
  -l [READLEN], --readlen [READLEN]
                        max read length
  -f FILTER, --filter FILTER
                        filter recruited genomes with mash (experimental)

output:
  -b, --clobber         clobber output directory (if exists?)
  -o [OUTDIR], --outdir [OUTDIR]
                        output directory? (cwd default)
  -e [SAMPLEID], --sampleid [SAMPLEID]
                        sample id (fq prefix is default)
  -v, --verbose         verbose
  -k, --keepoutput      keep all output generated (default is to delete all
                        but final fasta files)

performance:
  -t [THREADS], --threads [THREADS]
                        num threads
  -q [QSUB], --qsub [QSUB]

snakemake:
  -F, --Force           force snakemake to rerun
  -u, --unlock          unlock snakemake locks
```
There are three library types:

* Paired reads:

* * RF: first read (/1) of fragment pair is sequenced as anti-sense (reverse(R)), and second read (/2) is in the sense strand (forward(F)); typical of the dUTP/UDG sequencing method.
* * FR: first read (/1) of fragment pair is sequenced as sense (forward), and second read (/2) is in the antisense strand (reverse)

* Unpaired (single) reads:

* * F: the single read is in the sense (forward) orientation
* * R: the single read is in the antisense (reverse) orientation

* Paired reads and Unpaired reads

# A typical MetaCompass command