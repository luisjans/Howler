# Introduction
Code and programs used for the assembly of the northern brown howler monkey genome (*Alouatta guariba guariba*) using ONT reads.

## Programs

### Basecalling
Dorado

### Remove reads smaller than 1kb
Filtlong

### Assembly 
- **Raven** (v.1.8.3)

`raven -t 64 /scratch/ljm9884/barbadobaiano/filtered.fastq > raven_assembly.fa`

- **Flye** (v.2.9.6-b1802)

`flye --nano-hq  /scratch/ljm9884/barbadobaiano/filtered.fastq -t 64 --asm-coverage 40 --genome-size 3g --out-dir /scratch/ljm9884/barbadobaiano/flye_test`

- **Hifiasm** (v.0.25.0-r726)

`hifiasm -o /scratch/ljm9884/barbadobaiano/hifiasm.asm  --ont -t64 /scratch/ljm9884/barbadobaiano/filtered.fastq`

`awk '/^S/{print ">"$2; print $3}' hifiasm.asm.bp.p_ctg.gfa > hifiasm_assembly.fa`

#### Assembly-stats

### Remove microbial contig contamination <a href="https://github.com/lhauff/Eulemur_genome_assembly">based on Lindsey Hauff's decontamination of a lemur genome</a>
1.**Kraken**(v.2.17.2) DB preparation
`kraken2-build --standard --threads 24 --db $KRAKEN2_DB_DIR`

2. **Kraken Execution**

`kraken2 --db . --threads 24 --use-names --report Aguaribacontamkraken.txt /home/ljm9884/hifiasm_assembly.fa --classified-out Aguariba_classified_out.txt --unclassified-out Aguariba_unclassified_out.txt`

3. **Identification of microbial contigs and removal from the assembly**

`awk '/Bacteria/,/Viruses/' Aguaribacontamkraken.txt | head -n -1 | cut -f 5 > bacteria_taxids.txt`

`grep -f bacteria_taxids.txt -Fw Aguariba_classified_out.txt > contam_contigs.txt`

`cat contam_contigs.txt | cut -d " " -f1 > contam_contigstoremove.txt`

`awk '(NR==FNR) { toRemove[$1]; next } /^>/ { p=1; for(h in toRemove) if ( h ~ $0) p=0 } p' contam_contigstoremove.txt hifiasm_assembly.fa > hifiasm_assembly_filtered.fa`

### Repeatmasking

-**EarlGrey** (v. 7.3.1)

`earlGrey -g /home/ljm9884/hifiasm_assembly_filtered.fa -s alouattaGuariba -o /scratch/ljm9884/earlgrey -d yes -t 64 -q yes`

### Annotation 

1. **Lifton**(v.v1.0.14) <a href="https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_049354715.1/">using the *Callithrix jacchus* T2T assembly</a>

`lifton -g /scratch/ljm9884/barbadobaiano/C_jacchus.gff -o /scratch/ljm9884/lifton.gff3 -copies /home/ljm9884/alouattaGuariba.softmasked_filtered.fasta /scratch/ljm9884/barbadobaiano/C_jacchus.fna`

2. **ANNEVO**(v2.3.3)

`python /scratch/ljm9884/ANNEVO/annotation.py -g /home/ljm9884/alouattaGuariba.softmasked_filtered.fasta -m /scratch/ljm9884/ANNEVO/saved_model/ANNEVO_Mammalia.pt -l Mammalia --overlap_pred -o /scratch/ljm9884/test_annevo/Aguaribaguariba_annevo.gff -t 64 --show_log`

3. **Mikado** (v.2.3.4)

3.1 
mikado configure

3.2
`mikado prepare --json-conf configuration.yaml`

3.3 BLAST of candidate transcripts

3.4 Transdecoder

3.5 
`mikado serialise --json-conf configuration.yaml --xml mikado_prepared.blast.tsv --orfs mikado_prepared.fasta.transdecoder.gff3 --blast_targets uniprot_sprot.fasta `

3.6
`mikado pick --configuration configuration.yaml`

### Annotation completeness
**gffread**(v.0.12.9) and **Compleasm**(0.2.10)

`gffread -y target_proteins.faa -g alouattaGuariba.softmasked_filtered.fasta -S ./mikado/mikado.loci.gff3`

`compleasm protein -p /home/ljm9884/protein_seqs/mikado_prots.faa -l primates -o  /scratch/ljm9844/compleasm`

