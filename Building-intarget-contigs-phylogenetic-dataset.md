****Introduction:****

This step takes individual assemblies produced by `assemble`, compare each raw assembly against targeted loci, find contigs that best match the targeted loci and build one intarget assembly for each sample. 

**Targeted loci:**

One important assumption by this module is that each targeted locus is unique. That is to say, if you blast all these loci against themselves, each locus should only match itself. If a locus or part of the locus matches a locus besides itself, the assembled contigs that matches both targeted loci will be eliminated from the final assemblies. 
