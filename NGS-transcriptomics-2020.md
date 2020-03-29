**Practical NGS processing and Analysis The aim of this practical is to extend the hands-on to the comparison of brain and liver. Use the same R wrappers and similar commands used in the hands-on and follow these steps:**

**1.Perform differential expression analysis between brain and liver using the EdgeR. Present results using a heatmap with hierarchical clustering in rows and columns and colored classification of differentially expressed genes (DEGs), i.e. overexpressed in brain versus liver and the other way around.**

The first step of this project has been to perform a differential expression analysis between brain and liver using the package EdgeR. To do this I used the code of the Hands On (reported in the read me .txt) with a change in the coefficient (3 instead of 2, meaning the comparison between brain and liver and not brain and heart). So, we obtained from this first step 118 genes overexpressed in brain compared to liver and 107 overexpressed genes in liver compared to brain. Now, we use this data to run an heatmap. In the plot we can perfectly distinguish how the genes overexpressed in liver are, instead, low expressed in brain and viceversa. The clustering is made dividing the genes by the tissues. 

![Schermata 2020-03-29 alle 16 35 08](https://user-images.githubusercontent.com/62135962/77860102-964d2180-720d-11ea-9530-c1ce763b899e.png)

Another consideration could be done looking at the gene type of the overexpression in both tissues, for example, in the case of the brain there is an heterogeneous presence of gene types while in the liver we can see basically protein-coding with a little presence of sense intronic and unprocessed pseudogenes. 

**2. Perform gene ontology enrichment analysis of the two sets of DEGs using the command line wrapper of GOstats R package for biological processes. Plot results using any graphical representation and discuss results.**

The second step is to perform an enrichment analysis using GOstas R package and then looking at the major pathways by using REVIGO online tool. Well, in this case we have to consider only the biological process, so let’s start with the genes overexpressed in brain. In this case we obtain a high number of biological process associated with these genes, (131).
Using REVIGO we can visualize these pathways to simplify the analysis:

![Schermata 2020-03-29 alle 17 18 28](https://user-images.githubusercontent.com/62135962/77860159-e1673480-720d-11ea-83ba-eb59d255ab29.png)

As you can see, is quite difficult considering all the pathways so using the tree map we can visualize the major pathways divided into different colors and sizes because represent the different cluster in which the pathways are divided; bigger the squares higher the number of pathways forming the cluster. As we can expected, the main pathways involved are clustered as head development and central nervous system development; another important issue could be the retina development in camera-type eye (GO:0060041)  that, searching in genome browser is described as “The process whose specific outcome is the progression of the retina over time, from its formation to the mature structure. The retina is the innermost layer or coating at the back of the eyeball, which is sensitive to light and in which the optic nerve terminates”. Moving on the others cluster (the violet) we can see that the 5% is represented by GO:0006355 (regulation of transcription DNA template) that includes 4 pathways: regulation of RNA biosynthetic process, regulation of nucleobase-containing compound metabolic process, regulation of macromolecule metabolic process and regulation of biosynthetic process; all pathways are involved in the extent of RNA biosynthetic process. Another enriched term is the regulation of nucleic acid-templated transcription that includes all the biological process of the activation of nucleic acid, up-regulation of nucleic acid and so on. Of interest could be the green square representing the GO:0006725 – cellular aromatic compound metabolic process. This pathway is quite interesting because it includes all the possible substances such as also drugs that could interfere with gene expression in brain; there are a lot of papers about the exposure to drugs of abuse leads to short and long term adaptative changes in the brain main of which are thought to involve the regulation of gene expression. Obviously, there is also enriched term of behavior, that is the response to stimulus and that is strongly correlated to the brain gene expression. Finally, we can conclude that the gene expression of brain is related to a very-mixed process; as we could imagine. Let’s now perform the GO enrichment of liver overexpressed genes and visualize the results with REVIGO:

![Schermata 2020-03-29 alle 17 17 32](https://user-images.githubusercontent.com/62135962/77860184-0d82b580-720e-11ea-8ac2-fb79634c76f7.png)

Well, in this case we have obtained 119 pathways of genes overexpressed in liver, using the treemap we can better visualize them. Also, in this case we have the cluster and at the first glance we noticed that the main “color” of the plot is the green, in which we can see the first three pathways described: negative regulation of hemostasis, negative regulation of coagulation and negative regulation of wound healing. The negative homeostasis includes any process that stops, prevents or reduces the frequency of hemostasis. This is an expected enriched term considering that we are working of overexpressed liver’s genes. In fact, many papers describe the strong relationship between the homeostasis and liver; in fact, liver produces secretes bile that is involved in metabolism of proteins, carbohydrates and fats; stores glycogen, vitamins and other substances; so, is easy to think that all these process involved a lot of genes that have to be overexpressed in this organ. Another negative regulation is the one of coagulation, “The liver plays a central role in the clotting process, and acute and chronic liver diseases are invariably associated with coagulation disorders due to multiple causes: decreased synthesis of clotting and inhibitor factors, decreased clearance of activated factors, quantitative and qualitative platelet defects, hyperfibrinolysis, and accelerated intravascular coagulation”, Coagulation disorders in liver disease; Amitrano L. et al. Other pathways involved in metabolism are the fatty acid metabolism, the steroid metabolism and so on. An interesting enriched term could be the response to the stress; defined by QuickGo as any process that results in a change in state or activity of a cell or an organism as a results of a disturbance in organismal r cellular homeostasis, usually, but not necessarily, exogenous (temperature, humidity and so on).  So, we can conclude that all the process in which the liver gene expression are involved are related to the metabolism, this is quite intuitive if we think at the liver functions. 



**3.Analyze differential splicing using SUPPA between brain and liver for skipping exon, intron retention, mutually exclusive exon and alternative first exon. Plot top results using heatmaps. Different thresholds may be chosen for each event type.**

Well, in this step we have to analyze differential splicing using SUPPA between brain and liver for skipping exon (SE), intron retention (RI), mutually exclusive exon (MX) and alternative first exon (AF); then we have to plot using heatmap the results changing the values of PSI and p-value (if needed). The PSI is defined as the percent-spliced-in and represents the significance of splicing event; so, higher the value (0 to 1) more meaning is the change in the splice event. 
Let’s see what we have obtained: in the case of SE and AF we used a PSI of 0.5 and a p-value of 0.05, obtaining 11 and 16 splicing events respectively.

![Schermata 2020-03-29 alle 18 30 05](https://user-images.githubusercontent.com/62135962/77860229-53d81480-720e-11ea-983b-072c5fd77a99.png)
![Schermata 2020-03-29 alle 18 30 21](https://user-images.githubusercontent.com/62135962/77860231-563a6e80-720e-11ea-9cf6-6a314fa0d889.png)

While, in the case of the MX and RI, we had to use a PSI of 0.3 because with a PSI of 0.5 we didn’t obtain any splicing event. With the PSI at 0.3 and the p-value at 0.05 we obtained 

![Schermata 2020-03-29 alle 18 34 51](https://user-images.githubusercontent.com/62135962/77860266-926dcf00-720e-11ea-8b78-4fe3ae76464e.png)
![Schermata 2020-03-29 alle 18 35 09](https://user-images.githubusercontent.com/62135962/77860269-939efc00-720e-11ea-8af2-1b5648d2012d.png)

**4.Find H3K4me3 peaks shared by brain and liver and the ones exclusively found in each tissue using the narrow peaks found in /tutorial/results using bedtools intersect. Show results using a bar plot colored by the color code used during the hands-on. Palette is availables at /tutorial/palettes/palTissue.txt. Any color may be chosen for shared peaks.** 

In this step we want to look at the H3K4me3 peaks in three different conditions: shared peaks, brain-specific peaks and liver-specific peaks. In the case of brain, we obtained 4813 peaks, in the liver 7114 and the common are 19357. Let’s visualize this data: 

![Schermata 2020-03-29 alle 18 47 52](https://user-images.githubusercontent.com/62135962/77860285-b29d8e00-720e-11ea-91b0-f183ccef1e7a.png)


**5.Create a BED file of 200bp up/downstream TSS of genes and overlap DEGs (step 1) with the 3 sets of H3K4me3 peaks classified in the previous step (4). Show three examples in the UCSC genome browser, including RNA-seq, ChIP-seq and ATAC-seq tracks. Ideally, one example of each peak set (i.e. shared peak, peak exclusively called in brain and peak exclusively called in liver). Discuss the integration of the three datasets in the TSS of the selected cases.**

Well, the aim of this step is to use the BED file of 200bp up/downstream TSS of genes created with the code of the hands on and then, using the DEGs of brain and liver, looking for the coordinates of TSS that correspond to our overexpressed genes. Then, we have to use the BED files of the H3K4me3 peaks that we have generated in the previous step and using the bedtools intersect we want to check how genes are overexpressed and have H3K4me3 peaks with specific-tissues and common tissue too. So, we have to compare TSS overexpressed in brain with H3K4me3 peaks of brain, TSS overexpressed in liver and H3K4me3 peaks of liver and both TSS (liver and brain) with H3K4me3 common peaks (totally we obtain four files). Then, we have to use UCSC to investigate the including RNA-seq, ChIP-seq and ATAC-seq tracks using one example of shared peak, peak exclusively called in brain and peak exclusively called in liver. Let’s see: 

__1-In the case of overexpressed genes in liver with specific H3K4me3 in that tissue we chose the Sex hormone-binding globulin__

![UCSC1](https://user-images.githubusercontent.com/62135962/77860328-ebd5fe00-720e-11ea-9fed-58a2675681e0.png)

     In this case we can clearly see that in the RNAseq we have tracks only in the case of liver (overexpressed in liver) while in the brain in totally absent, as we expected. In the case of ChiP-seq instead, we see that there are tracks in both tissues, this is due to the fact that H3K4me3 in present in both tissues. However, in ATAC-seq (open chromatin regions) also if the tracks are present in both tissues, we can notice that is more constant in the liver, explaining why we have the expression in liver and not in brain 

__2-G protein-gated K+ channel subunit 3 GIRK3 to explain the TSS of overexpressed genes in brain and the H3K4me3 peaks in the same tissue:__

![UCSC2](https://user-images.githubusercontent.com/62135962/77860350-0b6d2680-720f-11ea-9637-8e991afcb385.png)

Also in this case we can see how the peak is present in RNAseq only in the tissue of interest while in the liver is absent. The CHIPseq peak in this case is much more consistent in the brain (tissue of interest) while in the liver is less powerful. The ATACseq, instead, shows peak in both tissue too. 

__3-The last example we use overexpressed genes in liver with common peaks in both tissues. In this case we use the Carboxypeptidase N catalytic chain to illustrate the example:__

![UCSC3](https://user-images.githubusercontent.com/62135962/77860370-28095e80-720f-11ea-8ac4-d41b7a9b353c.png)

In this case we can see how, considering RNAseq, the peak is absent in the brain while is resent in liver. In the case of CHIPseq the peak is present and constant in both tissues, as we could expect because we’re looking at the common peaks. Also in ATACseq the tracks are present in both cases  but in liver appear to be more representative (this cuould be related to the fact that is a overexpressed gene of liver). 

**6.Show two examples of alternative first exons in the UCSC genome browser, including RNA-seq, ChIP-seq and ATAC-seq tracks. Discuss the integration of the three datasets in the TSS of the selected cases.
 Alternative splicing (AS) contributes significantly to protein diversity, by selectively using different combinations of exons of the same gene under certain circumstances. One particular type of AS is the use of alternative first exons (AFEs), which can have consequences far beyond the fine-tuning of protein functions. For example, AFEs may change the N-termini of proteins and thereby direct them to different cellular compartments**

Protein Mpv17  is an example of protein in which there is an AF splicing event. 


![UCSC4](https://user-images.githubusercontent.com/62135962/77860387-466f5a00-720f-11ea-9c79-345a38d743e0.png)


We can see that this protein has 7 different isoforms but we can see the peaks in the same region for both tissues; suggesting that the expression in correlated to a main isoform of the protein. In the brain we can see that the track is more constant and in fact, also in the case of the ATACseq the peaks are higher than the liver and this could mean that there is main expression in brain than in liver. In the case of the CHIPseq the peaks are quite similar. 
A second example: Synaptojanin-2-binding protein

![UCSC5](https://user-images.githubusercontent.com/62135962/77860416-699a0980-720f-11ea-95a0-4bf1940e382d.png)




