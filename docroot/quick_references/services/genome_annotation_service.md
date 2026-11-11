# Genome Annotation Service

## Overview
The Genome Annotation Service uses the RAST tool kit, [RASTtk](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4322359/), for bacteria and either the [Viral Genome ORF Reader (VIGOR4)](https://github.com/JCVenterInstitute/VIGOR4) or [LowVan](/quick_references/services/lowvan) for viruses. The service accepts a FASTA formatted contig file and an annotation recipe based on taxonomy to provide an annotated genome, to provide annotation of genomic features. Once the annotation process has started by clicking the “Annotate” button, the genome is queued as a “job” for the Annotation Service to process, and will increment the count in the Jobs information box on the bottom right of the page. Once the annotation job has successfully completed, the output file will appear in the workspace, available for use in the BV-BRC comparative tools and/or can be downloaded if desired.

## See also
* [Genome Annotation Service](https://bv-brc.org/app/Annotation)
* [Genome Annotation Service Tutorial](/tutorial/genome_annotation/genome_annotation)

## Using the Genome Annotation Service
The **Annotation** submenu option under the **Services** main menu (Genomics category) opens the Genome Annotation input form (*shown below*). *Note: You must be logged into BV-BRC to use this service.*

![Annotation Menu](../images/bv_services_menu.png)

*Note:* Both RASTtk and VIGOR4 also accommodates the batch submission of genomes and the ability to customize annotation protocols for batch submissions, available via the BV-BRC Command Line Interface (CLI).

![Annotation Input Form](../images/genome_annotation_service/annotation_input_form2.png)

## Input File

### Contigs
The FASTA file of assembled contigs (nucleotide sequences) to annotate. Choose a contigs file already in your workspace from the drop-down list, or click the folder icon next to the field to browse your workspace.

To use a file from your computer, click the folder icon, go to the workspace folder where the file should be saved, and click the upload icon (**Upload to current folder**). Choose the file, set its type to **contigs**, and start the upload. When the upload finishes, select the file and click **OK**. The file must be fully uploaded before it can be used for annotation.

## Organism
We identify the most likely species using genome similarity to reference genomes. You can use the predicted species or specify a different taxonomy. The Taxonomy Name and Taxonomy ID fields always hold the taxonomy that will be submitted.

### Use Predicted Species
The default choice. BV-BRC searches automatically when you choose a contigs file, comparing your input with BV-BRC Reference and Representative genomes using MinHash, the same method used by the [Similar Genome Finder Service](/quick_references/services/similar_genome_finder_service). The search uses the contigs you selected. Both bacterial and viral genomes are searched. If the file is still uploading, the search waits until the upload finishes.

The closest match becomes the predicted species. It is shown with its Taxonomy ID and estimated ANI, and it fills in the Taxonomy Name and Taxonomy ID. The prediction is the genome's species, not the reference genome's strain.

Click **View similar genomes** to see the results: the 5 closest genomes, or every genome at 90% Est. ANI or higher when there are more than 5 of those. Clicking a different row (or its radio button) makes it the prediction instead. **Search again** reruns the search, for example after an error. The search results and your choice are saved with the job.

If no result reaches 92% Est. ANI, a message says so. Use the prediction only if you are confident it is the right species, or specify a different taxonomy.

The results table shows the same values as the Similar Genome Finder Service:

**Distance:** Mash distance, an estimate of the mutation rate between your input and the genome, calculated from shared k-mers. Smaller numbers indicate a closer relationship; 0 means the sketches are identical.

**P value:** The probability of seeing this distance by chance. Lower values are more confident and are often rounded down to 0.

**K-mer Counts:** The number of sampled k-mers (out of 1,000) that your input shares with the genome. Higher numbers indicate a closer relationship.

**Est. ANI:** Estimated average nucleotide identity, calculated as (1 − Distance) × 100. Mash distance was designed to approximate 1 − ANI, and the estimate is most reliable above about 90% ANI. An estimated ANI of 92% or higher indicates the same species. The commonly used species boundary is about 95% ANI; in our testing, 92% still identified the species accurately, so BV-BRC uses the more lenient value before it starts limiting results. This is an estimate: the organism check that runs during annotation (see below) aligns the sequences and may report a slightly different ANI.

### Specify a Different Taxonomy
Choose this to annotate the genome as an organism you name yourself rather than the prediction, for example when you already know the strain or the prediction is weak. Enter the organism in **Taxonomy Name** or **Taxonomy ID**; filling in one fills in the other. Typing a taxonomy other than the prediction selects this option automatically. You can switch back to **Use predicted species** at any time, and the prediction is filled in again.

### Taxonomy Name
The name of the organism. Start typing and choose from the list. If the species or strain is not listed, choose the most specific accurate level available. The taxon must be at the genus level or below to get the latest protein family predictions. The name is also used in the Output Name.

### Taxonomy ID
The NCBI Taxonomy ID of the organism. Entering an ID fills in the Taxonomy Name.

### The Organism Check After You Submit
After you submit, a second prediction runs during the job. BV-BRC compares the contigs with BV-BRC Reference and Representative bacterial genomes using skani, which aligns the sequences to measure ANI. This check is more precise than the MinHash search on the form. What happens when it disagrees with the taxonomy depends on which Organism option you chose:

**Use predicted species:** The genome is annotated as the species found by the check, or as the genus (written "*Genus* sp.") when the species cannot be resolved. Your label is kept in the genome name, and the Taxonomy ID and genetic code follow the check.

**Specify a different taxonomy:** The taxonomy you entered is always kept. If that Taxonomy ID is not a valid NCBI Taxonomy ID, the job stops with an explanation rather than substituting the predicted organism.

The check and the form agree when one taxon contains the other. For example, a genus-level prediction agrees with any species in that genus. Closely related species often cannot be told apart by this method, so a disagreement does not necessarily mean the taxonomy is wrong. The MinHash results, the check's result and the final organism are recorded in the job's log.

## Parameters

### Annotation Recipe
The annotation method, based on the type of organism. **Bacteria / Archaea** uses RASTtk; **Viruses - VIGOR4 annotation** and **Viruses - Lowvan annotation** use VIGOR4 or LowVan; **Bacteriophages** uses the phage annotation. The recipe is set automatically to Bacteria / Archaea or Bacteriophages when the taxonomy is one of those; for other viruses, choose VIGOR4 or LowVan. *Note:* You must select a recipe or the job may fail.

### My Label
A name you choose to identify this annotation, such as a sample or isolate name. Slashes are not allowed.

### Output Name
The Taxonomy Name followed by My Label. It is filled in automatically and is the name the annotated genome will have in your workspace.

### Output Folder
The workspace folder where the results will be placed.

## Buttons

**Reset:** Resets the input form to default values

**Annotate:** Launches the annotation job. A message will appear below the box to indicate that the job is now in the queue.

![Job Launch Message](../images/job_launch_message.png)

## Output Results
Clicking on the Jobs indicator at the bottom of the BV-BRC page open the Jobs Status page that displays all current and previous service jobs and their status. 

![Jobs Indicator Bar](../images/jobs_indicator_bar.png)

Once the job has completed, selecting the job by clicking on it and clicking the "View" button on the green vertical Action Bar on the right-hand side of the page displays the results files.

![Job Status Page](../images/job_status_page.png)

The results page will consist of a header describing the job and a list of output files,
as shown below.

![Annotation Service Results Page](../images/genome_annotation_service/annotation_service_results_page.png)

The Genome Annotation Service generates several files that are deposited in the Private Workspace in the designated Output Folder. These include

* **.aln** - alignment of predicted protein(s) to reference, and reference protein to genome
* **.cds** - fasta file of predicted CDSs
* **contigs.fasta** - contains the assembled contigs of the genome in DNA FASTA format.
* **embl** - contains an EMBL dump of the annotated genome.
* **feature_dna.fasta** - contains all the feature sequences of the genome in DNA FASTA format.
* **feature_protein.fasta** - contains all the protein sequences of the genome in protein FASTA format.
* **features.txt** - is a tab-delimited text file listing all the features of the genome. For each feature, it contains the BV-BRC ID, the location string, the feature type, the functional assignment, any alternated IDs found, and (for protein-coding genes) the protein MD5 checksum.
* **.gb** - contains the annotated genome in GENBANK format.
* **.genome** - contains a special "Genome Typed Object (GTO)" JSON-format file that encapsulates all the data from the annotated genome.
See [Extracting and Mining Genome Typed Objects](cli_extracting_and_mining) for more information.
* **.gff** - lists all the features of the genome in General Feature Format.
* **.gff3** - lists all the features of the genome in General Feature Format (GFF3 is the most recent version of GFF)
* **.pep** - a fasta file of predicted proteins
* **.rpt** - a summary file of program results
* **GenomeReport.html** - contains summary report of the genome quality, described in [Analyzing Genome Quality](/tutorial/genome_quality_report/genome_quality_report). Also contains a link to the genome in the BV-BRC Genome Browser.
* **.tar.gz** - a compressed tarfile of the SEED form of the exported genome
* **.txt** - plain text form of the features in the genome
* **.tbl** - predicted features in GenBank tbl format
* **.xls** - Excel tabular form of the features in the genome
* **load_files** - folder containing the data files as imported into the backend Solr database
* **quality.json** - result of the genome quality analysis in JSON format.

### Action buttons
After selecting one of the output files by clicking it, a set of options becomes available in the vertical green Action Bar on the right side of the table.  These include

* **Hide/Show:** Toggles (hides) the right-hand side Details Pane.
* **Guide** Link to the corresponding Quick Reference Guide.
* **Download:**  Downloads the selected item.
* **View** Displays the content of the file, typically as plain text or rendered html, depending on filetype.
* **Delete** Deletes the file.
* **Rename** Allows renaming of the file.
* **Copy:** Copies the selected items to the clipboard.
* **Move** Allows moving of the file to another folder.
* **Edit Type** Allows changing of the type of the file in terms of how BV-BRC interprets the content and uses it in other services or parts of the website.  Allowable types include unspecified, contigs, nwk, reads, differential expression input data, and differential expression input metadata.

More details are available in the [Action Bar](/quick_references/action_bar) Quick Reference Guide.

## References
1. Brettin T, Davis JJ, Disz T, Edwards RA, Gerdes S, Olsen GJ, Olson R, Overbeek R, Parrello B, Pusch GD, Shukla M, Thomason JA 3rd, Stevens R, Vonstein V, Wattam AR, Xia F. (2015). RASTtk: a modular and extensible implementation of the RAST algorithm for building custom annotation pipelines and annotating batches of genomes. Scientific reports 5: 8365.
2.	https://github.com/JCVenterInstitute/VIGOR4 


