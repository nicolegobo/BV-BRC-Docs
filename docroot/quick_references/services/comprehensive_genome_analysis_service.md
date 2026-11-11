# Comprehensive Genome Analysis Service

## Overview
The bacterial Comprehensive Genome Analysis Service provides a streamlined analysis **"meta-service"** that accepts raw reads and performs a comprehensive analysis including assembly, annotation, identification of nearest neighbors, a basic comparative analysis that includes a subsystem summary, phylogenetic tree, and the features that distinguish the genome from its nearest neighbors.

## See also
  * [Comprehensive Genome Analysis Service](https://bv-brc.org/app/ComprehensiveGenomeAnalysis)
  * [Comprehensive Genome Analysis Service Tutorial](/tutorial/comprehensive_genome_analysis/comprehensive_genome_analysis)
  * [Genome Assembly Service Quick Reference Guide](/quick_references/services/genome_assembly_service)
  * [Genome Annotation Service Quick Reference Guide](/quick_references/services/genome_annotation_service)
  * [Phylogenetic Tree Building Service Quick Reference Guide](/quick_references/services/phylogenetic_tree_building_service)


## Using the Comprehensive Genome Analysis Service
The **Comprehensive Genome Analysis** submenu option under the **Services** main menu (Genomics category) opens the Comprehensive Genome Analysis input form (shown below). *Note: You must be logged into BV-BRC to use this service.*

![Comprehensive Genome Analysis Menu](../images/bv_services_menu.png)

## Options
![Comprehensive Genome Analysis Input Form](../images/genome_analysis_input_form.png)

## Start with
The service can accept either read files or assembled contigs. If the "Read Files" option is selected, the Assembly Service will be invoked automatically to assemble the reads into contigs before invoking the Annotation Service. If the "Assembled Contigs" option is chosen, the Annotation Service will automatically be invoked, bypassing the Assembly Service.

## Read Input File
Depending on the option chosen above (Read File or Assembled Contigs), the Input File section will request read files or assembled contigs, respectively.

Fill in a paired read library, a single read library, an SRA run accession, or any combination, then click the **Send to Selected Libraries** arrow at the top of the Input File box to add them all to Selected libraries. Anything already in Selected libraries is skipped, so you can keep a field filled in and add more.

### Paired read library
**Read File 1 & 2:**  Many paired read libraries are given as file pairs, with each file containing half of each read pair. Paired read files are expected to be sorted such that each read in a pair occurs in the same Nth position as its mate in their respective files. These files are specified as READ FILE 1 and READ FILE 2. For a given file pair, the selection of which file is READ 1 and which is READ 2 does not matter.

### Single read library
**Read File:** The fastq file containing the reads.

### SRA run accession
Allows direct upload of read files from the [NCBI Sequence Read Archive](https://www.ncbi.nlm.nih.gov/sra) to the BV-BRC Assembly Service. Entering the SRR accession number and clicking the **Send to Selected Libraries** arrow will add the run to the selected libraries box for use in the assembly. SRA runs cannot be used to predict the species on the form yet; see **SRA Run Accessions and the Organism** under Organism.

## Selected libraries
Read files placed here will contribute to a single assembly.

## Contigs
Shown when **Assembled Contigs** is selected under Start with.

The FASTA file of assembled contigs (nucleotide sequences) to annotate. Choose a contigs file already in your workspace from the drop-down list, or click the folder icon next to the field to browse your workspace.

To use a file from your computer, click the folder icon, go to the workspace folder where the file should be saved, and click the upload icon (**Upload to current folder**). Choose the file, set its type to **contigs**, and start the upload. When the upload finishes, select the file and click **OK**. The file must be fully uploaded before it can be used for analysis.

## Organism
We identify the most likely species using genome similarity to reference genomes. You can use the predicted species or specify a different taxonomy. The Taxonomy Name and Taxonomy ID fields always hold the taxonomy that will be submitted.

### Use Predicted Species
The default choice. BV-BRC searches automatically when you choose a contigs file or add the first workspace read file to Selected libraries, comparing your input with BV-BRC Reference and Representative genomes using MinHash, the same method used by the [Similar Genome Finder Service](/quick_references/services/similar_genome_finder_service). The search uses the contigs, or for read input the first read file in Selected libraries (for paired reads, Read File 1). SRA run accessions cannot be searched yet; see **SRA Run Accessions and the Organism** below. Both bacterial and viral genomes are searched. The search can take a few minutes for large read files. If the file is still uploading, the search waits until the upload finishes.

The closest match becomes the predicted species. It is shown with its Taxonomy ID and estimated ANI, and it fills in the Taxonomy Name and Taxonomy ID. The prediction is the genome's species, not the reference genome's strain.

Click **View similar genomes** to see the results: the 5 closest genomes, or every genome at 90% Est. ANI or higher when there are more than 5 of those. Clicking a different row (or its radio button) makes it the prediction instead. **Search again** reruns the search, for example after an error. The search results and your choice are saved with the job.

If no result reaches 92% Est. ANI, a message says so. Use the prediction only if you are confident it is the right species, or specify a different taxonomy.

The results table shows the same values as the Similar Genome Finder Service:

**Distance:** Mash distance, an estimate of the mutation rate between your input and the genome, calculated from shared k-mers. Smaller numbers indicate a closer relationship; 0 means the sketches are identical.

**P value:** The probability of seeing this distance by chance. Lower values are more confident and are often rounded down to 0.

**K-mer Counts:** The number of sampled k-mers (out of 1,000) that your input shares with the genome. Higher numbers indicate a closer relationship.

**Est. ANI:** Estimated average nucleotide identity, calculated as (1 − Distance) × 100. Mash distance was designed to approximate 1 − ANI, and the estimate is most reliable above about 90% ANI. An estimated ANI of 92% or higher indicates the same species. The commonly used species boundary is about 95% ANI; in our testing, 92% still identified the species accurately, so BV-BRC uses the more lenient value before it starts limiting results. Read files can show slightly lower values than assembled contigs, because sequencing errors add k-mers that are not in the reference. This is an estimate: the organism check that runs during annotation (see below) aligns the sequences and may report a slightly different ANI.

### Specify a Different Taxonomy
Choose this to annotate the genome as an organism you name yourself rather than the prediction, for example when you already know the strain or the prediction is weak. Enter the organism in **Taxonomy Name** or **Taxonomy ID**; filling in one fills in the other. Typing a taxonomy other than the prediction selects this option automatically. You can switch back to **Use predicted species** at any time, and the prediction is filled in again.

### Taxonomy Name
The name of the organism. Start typing and choose from the list. If the species or strain is not listed, choose the most specific accurate level available. The taxon must be at the genus level or below to get the latest protein family predictions. The name is also used in the Output Name.

### Taxonomy ID
The NCBI Taxonomy ID of the organism. Entering an ID fills in the Taxonomy Name.

### The Organism Check After You Submit
After you submit, a second prediction runs during the job. BV-BRC compares the assembled contigs (for read input, after assembly) with BV-BRC Reference and Representative bacterial genomes using skani, which aligns the sequences to measure ANI. This check is more precise than the MinHash search on the form. What happens when it disagrees with the taxonomy depends on which Organism option you chose:

**Use predicted species:** The genome is annotated as the species found by the check, or as the genus (written "*Genus* sp.") when the species cannot be resolved. Your label is kept in the genome name, and the Taxonomy ID and genetic code follow the check.

**Specify a different taxonomy:** The taxonomy you entered is always kept. If that Taxonomy ID is not a valid NCBI Taxonomy ID, the job stops with an explanation rather than substituting the predicted organism.

The check and the form agree when one taxon contains the other. For example, a genus-level prediction agrees with any species in that genus. Closely related species often cannot be told apart by this method, so a disagreement does not necessarily mean the taxonomy is wrong. The MinHash results, the check's result and the final organism are recorded in the job's log.

### SRA Run Accessions and the Organism
SRA run accessions cannot be searched for a predicted species yet. When Selected libraries includes an SRA run accession, a note appears in the Organism box and the taxonomy becomes optional. If you leave it empty, the check described above predicts the species from the assembled contigs during the job, and that species is used for annotation. You can still specify a taxonomy if you know it. If Selected libraries also includes workspace read files, the search still runs on the first of them, and the note names that file. If the check cannot identify the organism even at genus level and no taxonomy was given, the job stops and asks you to resubmit with a taxonomy.

## Parameters

### Assembly Parameters
Shown when **Read File** is selected under Start with.

### Strategy

#### auto
  * Uses Canu if only long reads are submitted
  * Uses Unicycler if long and short reads, as or short reads alone are submitted

#### Unicycler
Unicycler is an assembly pipeline that can assemble Illumina-only read sets where it functions as a SPAdes-optimizer. It can also assemble long-read-only sets (PacBio or Nanopore) where it runs a miniasm plus Racon pipeline. For the best possible assemblies, provide both Illumina reads and long reads and it will conduct a hybrid assembly. Unicycler builds an initial assembly graph from short reads using the de novo assembler and then uses a novel semi-global aligner to align long reads to it.

#### SPAdes
SPAdes is an assembler that is designed to assemble small genomes, such as those from bacteria, and uses a multi-sized De Bruijn graph to guide assembly.

#### Canu
Canu is a long-read assembler which works on both third and fourth generation reads. It is a successor of the old Celera Assembler that is specifically designed for noisy single-molecule sequences. It supports nanopore sequencing, halves depth-of-coverage requirements, and improves assembly continuity. It was designed for high-noise single-molecule sequencing, such as the PacBio RS II/Sequel or Oxford Nanopore MinION.

#### metaSPAdes
The metaSPAdes software combines new algorithmic ideas with proven solutions from the SPAdes toolkit to address various challenges of metagenomic assembly.

#### plasmidSPAdes
The plasmidSPAdes algorithm is a software tool for assembling plasmids from whole genome sequencing data and benchmarks its performance on a diverse set of bacterial genomes. 

#### Single-cell
SPAdes is an assembler for both single-cell and standard (multicell) assembly, and it improves on the recently released E+V−SC assembler (specialized for single-cell data). 

### Estimated Genome Size
Shown for strategies that use it. Your estimate of how large the genome will be once assembled, in megabases (M) or kilobases (K).

### Advanced
Click **Advanced** to show these options.

#### Normalize Illumina Reads
Apply BBNorm to reduce depth variation along the genome, down-sampling peaks of dense coverage to approximately the target coverage.

#### Trim Short Reads
Trim reads using TrimGalore to remove any recognized Illumina adapters and low-quality 5' ends.

#### Filter Long Reads
Use FiltLong to down-sample Nanopore or PacBio reads to the target size (target genome coverage × estimated genome size).

#### Genome Coverage
The target depth of reads mapped to the genome, used when normalizing and filtering reads. 200X coverage is usually very good for assembling individual genomes.

#### Genome Size
Your estimate of the assembled genome size, used with Genome Coverage to down-sample reads.

#### Racon and Pilon Iterations
The BV-BRC Assembly Service also allows for the correction of assembly errors (or “polish) using Racon and/or Pilon. Both Racon and Pilon take the contigs and the reads mapped to those contigs, and look for discrepancies between the assembly and the majority of the reads. Where there is a discrepancy, Racon or Pilon will correct the assembly if the majority of the reads call for that. Racon is for long reads (PacBio or Nanopore) and Pilon is for shorter reads (Illumina or Ion Torrent). Once the assembly has been corrected with the reads, it is still possible to do another iteration to further improve the assembly, but each one takes time. BV-BRC allows for 0 to 4 Racon or Pilon iterations.

#### Min. Contig Length and Coverage
The assembly service also provides the ability to change the minimum contig length and coverage.

### Annotation Parameters

#### Annotation Recipe
The annotation method. This service annotates bacteria and archaea using RASTtk.

#### My Label
A name you choose to identify this analysis, such as a sample or isolate name. Slashes are not allowed.

#### Output Name
The Taxonomy Name followed by My Label. It is filled in automatically and is the name the results will have in your workspace.

#### Output Folder
The workspace folder where the results will be placed.

## Output Results
![Comprehensive Genome Analysis Output Files](../images/cga_service_output_files.png)

The Comprehensive Genome Analysis Service generates several files that are deposited in the Private Workspace in the designated Output Folder. These include

 * **FullGenomeReport.html** - A web-browser-viewable report that summarizes the results of the service including
   * Summary information - genome name, quality,
   * Genome assembly information - contigs, GC content, plasmids, L50, genome length, chromosomes
   * Genome annotation information - taxonomy, CDS, tRNA, rRNA, partial CDS, misc RNA, repeat regions, protein feature summary, circular view with annotations
   * Specialty genes - antibiotic resistance, drug targets, transporters, virulence factors
   * Subsystem analysis - summary
   * Phylogenetic analysis - phylogenetic tree generated using the analyzed genome and the closest Reference and Representative genomes
   * References - citations to all tools used by the service
 * **annotated.genome** - A special "Genome Typed Object (GTO)" JSON-format file that encapsulates all the data from the annotated genome. See Extracting and Mining Genome Typed Objects for more information.
 * **annotation** - The Annotation sub-job that was run as part of the CGA Service. Double-clicking this item will display the Annotation job results. Note that sub-jobs are indicated by the "checkered flag" icon beside the name.
 * **assembly** - The Assembly sub-job that was run as part of the CGA Service. Double-clicking this item will display the Assembly job results. Note that sub-jobs are indicated by the "checkered flag" icon beside the name.
 * **circos.svg** - SVG-format rendering of the circular genome view used in the FullGenomeReport.html file.
 * **circos.png** - PNG-format rendering of the circular genome view used in the FullGenomeReport.html file.
 * **codonTree.nex** - NEXUS-format file containing the phylogenetic tree generated by the CGA Service.
 * **codonTree.nwk** - Newick-format file containing the phylogenetic tree generated by the CGA Service.
 * **codonTree.stats** - File containing the statistics on the phylogenetic tree generated by the CGA Service.
 * **codonTree.svg** - SVG-format rendering of the phylogenetic tree used in the FullGenomeReport.html file.
 * **subsystem_colors.json** - JSON-format file used for rendering colors in the Subsystem pie chart displayed in the FullGenomeReport.html file.
 * **tree_ingroup.txt** - File containing the closely related genomes used in building the ingroup for the phylogenetic tree generated by the CGA Service.

## References
1. Wick, R.R., et al., Unicycler: resolving bacterial genome assemblies from short and long sequencing reads. PLoS computational biology, 2017. 13(6): p. e1005595.
2. Bankevich, A., et al., SPAdes: a new genome assembly algorithm and its applications to single-cell sequencing. Journal of computational biology, 2012. 19(5): p. 455-477.
3. Koren, S., et al., Canu: scalable and accurate long-read assembly via adaptive k-mer weighting and repeat separation. Genome research, 2017. 27(5): p. 722-736.
4. Nurk, S., et al., metaSPAdes: a new versatile metagenomic assembler. Genome research, 2017. 27(5): p. 824-834.
5. Antipov, D., et al., plasmidSPAdes: assembling plasmids from whole genome sequencing data. bioRxiv, 2016: p. 048942.
6. Krueger, F., Trim Galore: a wrapper tool around Cutadapt and FastQC to consistently apply quality and adapter trimming to FastQ files, with some extra functionality for MspI-digested RRBS-type (Reduced Representation Bisufite-Seq) libraries. URL http://www. bioinformatics. babraham. ac. uk/projects/trim_galore/.(Date of access: 28/04/2016), 2012.
7. Vaser, R., et al., Fast and accurate de novo genome assembly from long uncorrected reads. Genome research, 2017. 27(5): p. 737-746.
8. Walker, B.J., et al., Pilon: an integrated tool for comprehensive microbial variant detection and genome assembly improvement. PloS one, 2014. 9(11): p. e112963.
9. Brettin, T., et al., RASTtk: a modular and extensible implementation of the RAST algorithm for building custom annotation pipelines and annotating batches of genomes. Scientific reports, 2015. 5: p. 8365.
10. Davis, J.J., et al., PATtyFams: Protein families for the microbial genomes in the PATRIC database. 2016. 7: p. 118.
11. Overbeek, R., et al., The SEED and the Rapid Annotation of microbial genomes using Subsystems Technology (RAST). Nucleic Acids Res, 2014. 42(Database issue): p. D206-14.
12. Ondov, B.D., et al., Mash: fast genome and metagenome distance estimation using MinHash. Genome biology, 2016. 17(1): p. 132.
13. Davis, J.J., et al., PATtyFams: Protein Families for the Microbial Genomes in the PATRIC Database. Front Microbiol, 2016. 7: p. 118.
14. Edgar, R.C., MUSCLE: multiple sequence alignment with high accuracy and high throughput. Nucleic acids research, 2004. 32(5): p. 1792-1797.
15. Stamatakis, A., RAxML version 8: a tool for phylogenetic analysis and post-analysis of large phylogenies. Bioinformatics, 2014. 30(9): p. 1312-1313.
