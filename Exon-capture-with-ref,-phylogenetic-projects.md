**Introduction:**

**Probe design:**

Exon captures can be designed using an pre-existing reference. For phylogenetic projects, however, it is generally believed that probes should be designed based on ortholgous exons from multiple species. Species chosen should be representative to the phylogenetics tree of interest (e.g. representative species from major clades). For projects targeting on a shallow phylogenetic breath (e.g. <2% in sequence divergence), few or even one species could be sufficient as a reference for probe design. Because the reference genomes are companioned with gff/gtf, selection of exons for each gene can be a relatively easy task (though filtering is never easy). 

One orthologous exon should be chose per gene per species. If multiple exons are chosen per gene, they must be joined by Ns (e.g. 39Ns). However it is really unnecessary to pick more than one exon per gene. The key is to use as many independent markers as possible. 

For example if 3 species (sp1, sp2 and sp3) are used for probe design, then in combined targeted loci fasta file the sequences present should be looking like below:

    (seqCapture) $ less combined_ref.fa

    \>sp1_marker1
    ATGCATGC......

    \>sp2_marker1
    ATGCATCC......

    \>sp3_marker1
    ATGCATTC......

    \>sp1_marker2
    GCANNNGC......

    \>sp2_marker2
    GCATAGGC......

    \>sp3_marker2
    GCATTCGC......

    ............

In the above example, sp1_marker1, sp2_marker1 and sp3_marker1 are orthologous to each other; sp1_marker2, sp2_marker2 and sp3_marker2 are orthologous to each other, and so forth. Note that orthologous exonic markers from different species (e.g. sp1_marker1, sp2_marker1 and sp3_marker1) should have the exactly same length. If, their length differs by codon indels then Ns should be filled in.  

From this combined targeted loci, a species-specific targeted loci fasta file should be created:

    (seqCapture) $ less sp1_ref.fa

    \>sp1_marker1
     ATGCATGC......

    \>sp1_marker2
     GCATTTGC......

    ......


    (seqCapture) $ less sp2_ref.fa

    \>sp2_marker1
    ATGCATCC......

    \>sp2_marker2
    GCATAGGC......

    ......

**Prepare input for the run:**

1. Targeted loci in multi-fasta format:

There can be various ways of making a targeted loci reference file. Overall, I suggest use one of the species-specific targeted loci refernece (sp1_ref.fa, sp2_ref.fa OR sp3_ref.fa) for all samples to simplify this process.  Alternatively you can combine markers (e.g. pick the orthologous copy of each exon containing least amount of missing data) from these species-specific reference to make a custom reference like below:

    (seqCapture) $ less final_ref.fa

    \>sp1_marker1
    ATGCATGC......

    \>sp2_marker2
    GCATAGGC......

    ......

When phylogenetic depth among samples is very deep and the references sp1, sp2 and sp3 representing three distinctly distant clades, then you way wish to use different reference targeted loci reference for different groups of samples. For example, sp1 is derived from clade1 and can be used as a refernece for the rest samples in clade1. You can run this step for each groups respectively and then combine output files afterwards. 

In the below demo I only show examples of using one of the species-specific reference, and in most cases, it is sufficient for searching targets from assembled contigs.

2. A folder ("raw_assemblies_dir") with raw assemblies for each sample:

     (seqCapture) $ ls raw_assemblies_dir/
     Sample1.fasta Sample2.fasta ....... SampleN.fasta


**Usage examples:**

Using sp1_ref.fa as a targeted loci reference file (`-t sp1_ref.fa`); assuming individual cds markers ( `-e 2` ); In each individual raw assembly, eliminating any contigs shorter then 150bp (`-L 150`); only considering a match if a contig and a targeted locus shared at 80% sequencing similarity (`-p 75`); retaining 500bp+/- flanking regions around each targeted locus (`-f 500`); using 20 threads in blast search and cd-hit-est clustering (`-T 20`). 

    (seqCapture) $ seqCapture intarget -t sp1_ref.fa -t /path/to/raw_assemblies_dir -L 150 -p 75 -d 20  -e 4 -f 500 


**Output:**

A diretory named "In_target" is created in "raw_assemblies_dir". And under "In_target" two subdirectories are created: "bed" and "fasta"

In diretory "fasta", in-target assemblies in fasta format are available for each sample: 

    (seqCapture) $ ls fasta/
    Sample1_targetedRegionAndFlanking.fasta
    Sample2_targetedRegionAndFlanking.fasta
    ......
    SampleN_targetedRegionAndFlanking.fasta

The contigs in XXX_targetedRegionAndFlanking.fasta are simply named as "Contig1", "Contig2"... "ContigN". If you want to link these names back to those in the original target ("HyRAD_markers.fa"), you can go to this file "HyRAD_markers.fa_rename_compared.txt" which can be found in the same diretory where "HyRAD_markers.fa" is located. But, how the original targeted loci are named does not seem to be very important. 

In diretory "bed", a few different bed files are provided for each sample

    (seqCapture) $ ls bed/
    Sample1_allcontig.bed
    Sample1_flanking_ONLY.bed
    Sample1_sites_to_remove.txt
    Sample1_targeted_region_and_flanking.bed
    Sample1_targeted_region.bed
    Sample1_targetedRegionforExonCapEval.bed
    [...files for other samples...]

* "Sample1_targeted_region_and_flanking.bed" defines targeted and flanking regions (+-500bp around each target in the above usage example) in each assembled in-target contig; 

* "Sample1_flanking_ONLY.bed" defines flanking regions (+-500bp around each target in the above usage example) in each assembled in-target contig;

* "Sample1_targeted_region.bed" defines flanking regions (+-500bp around each target in the above usage example) in each assembled in-target contig;

* "Sample1_targetedRegionforExonCapEval.bed" also defines targeted and flanking regions like "Sample1_targeted_region_and_flanking.bed" does. However, it is not filtered.  This file should only be used for evaluating enrichment efficiency (later in `evaluation` step);

* "Sample1_sites_to_remove.txt" contains regions that are not unique in each intarget assemblies. Contigs and sites listed in this file can be removed in `snpcleaner` step;

* "Sample1_allcontig.bed" defines start (basically 0) and end (basically the total length) of each contig. Not very useful for downstream analysis. I probably will get rid of it in a later version.
  





