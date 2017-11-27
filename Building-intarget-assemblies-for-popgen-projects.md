**Introduction:**

This step takes representative assemblies produced by `assemble`, compare each raw assembly against targeted loci, find contigs that best match the targeted loci and build one in-target assembly for each sample, and finally combine these in-target assemblies to choose the best representatives as the final (pseudo)reference genome for alignment, 

**Regarding targeted loci:**

One important assumption by this module is that each targeted locus is unique. That is to say, if you blast all these loci against themselves, each locus should only match itself. If this assumption is violated, this module still works. You can either choose to masking such regions using an option in this module, or deal with them later during raw variant filtering stage. This module by default will produce a list of contigs and sites belonging to non-unique regions. When conducting variant filtering, you can choose to eliminate sites present in this list. These regions act like paralogues, and alignment against such regions are problematic in both phylogenetic and population genetic analyses.

_**Again: making a non-redundant list of target loci will make your downstream processing of sequence capture data A LOT easier!**_