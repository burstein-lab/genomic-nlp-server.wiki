# :dna: GeNLP
**GeNLP: An interactive web application for microbial gene exploration and prediction**

#### :globe_with_meridians: Visit the [GeNLP website](http://gnlp.bursteinlab.org/)
This repository contains the implementation of *GeNLP*, a user-friendly web server to explore gene relationships!<br>
The server is based on a pre-trained published language model:<br>
"[Deciphering microbial gene function using natural language processing](https://www.nature.com/articles/s41467-022-33397-4)"<br>

Weights and trained model are available on the paper's [GitHub repository](https://github.com/burstein-lab/genomic-nlp).

## Getting started

The application contains two main modes:
- :woman_scientist: [Explanatory mode](https://github.com/burstein-lab/genomic-nlp-server/wiki/Explanatory-mode)
- :microscope: [Predictive mode](https://github.com/burstein-lab/genomic-nlp-server/wiki/Predictive-mode)

## :woman_scientist: Explanatory mode
<img src="https://github.com/burstein-lab/genomic-nlp-server/blob/main/img/image1.png?raw=true" width="840" height="390"> 

<br>
The map in the main display is an interactive map, where each gene is represented by a dot. The map is color-coded by functional group, where unknown proteins are colored in light grey. The map supports zoom-in and zoom-out.<br>
Upon sufficient zoom-in the points are clickable, providing additional information on a given gene family.<br>
<br>
The data points are color-coded based on their functional groups, which have been adapted from the KEGG (Kyoto Encyclopedia of Genes and Genomes) database. A legend depicting these functional groups is located in the bottom left corner of the visualization.
<br>
<img src="https://github.com/burstein-lab/genomic-nlp-server/blob/main/img/image1.1.png?raw=true" width="840" height="390"> 


### Modes information panel
Using the dropdown menu, select an option from the following:
- <u>**KEGG ortholog:**</u> search by KEGG ortholog group identifier (KO).<br><br>
For example, the KO `K07464` (_cas4_):
<br>
<img src="https://github.com/burstein-lab/genomic-nlp-server/blob/main/img/image2.png?raw=true" width="840" height="390">
<br> 
The orange circles mark the location of the highlighted interactive points of _cas4_ representatives.
<br>

- <u>**Functional category:**</u> Highlight specific functional category.
For example, selecting `Bacterial Motility Proteins` will result in all related proteins being highlighted as interactive points:

<img src="https://github.com/burstein-lab/genomic-nlp-server/blob/main/img/image3.png?raw=true" width="840" height="390"> <br> 


- <u>**Gene description:**</u> Highlight genes sharing the same gene description.
For example, selecting `CRISPR system Cascade subunit casB` will result in all related proteins being highlighted as interactive points:

<img src="https://github.com/burstein-lab/genomic-nlp-server/blob/main/img/image4.png?raw=true" width="840" height="390">
 <br> 

- <u>**Gene Name:**</u> Highlight genes according to their gene name.
For example, selecting `cas3` will result in all related proteins being highlighted as interactive points:

<img src="https://github.com/burstein-lab/genomic-nlp-server/blob/main/img/image5.png?raw=true" width="840" height="390">
 <br> 
In this detailed zoom-in resolution, it is important to observe that all points are interactive, and the selected points 
identified as _cas3_ are distinctly highlighted with a white edge color.
<br>

- <u>**Neighbors:**</u> Highlight the 10-closest genes for a selected gene family.
For example, selecting the word `CRISPR` (which corresponds to a CRISPR array identifier will highlight its neighbors as interactive points:

<img src="https://github.com/burstein-lab/genomic-nlp-server/blob/main/img/image6.png?raw=true" width="840" height="390">
 <br> 
Notice: The distance calculations were performed in a 300-dimensional space. As a result, it is possible that the genes closest to each other may appear to be far apart in the two-dimensional projections. A banner noting this appears when entering the web application, and again when performing a search for neighbors.<br>

- <u>**Model word:**</u> search by KEGG ortholog group (KO) sub-cluster or by a hypothetical identifier (used for uncharacterized genes). Multiple selections are supported. The aforementioned description also applies when selecting points in interactive mode. <br>

When selecting a specific word (point), we offer relevant information about the associated gene, which may vary depending on whether the gene is known or unknown. Furthermore, we provide two interactive panels: `NEIGHBORS`, `FUNC PRED`, and `TAX MAP`, offering additional interactive functionalities for further exploration and analysis. <br><br> 

<img src="https://github.com/burstein-lab/genomic-nlp-server/blob/main/img/image7.png?raw=true" width="840" height="390">
 <br> 

For hypothetical proteins, the field `Prediction confidence` denotes whether the prediction assigned by the model is reliable. The score is obtained by the functional classifier, high prediction confidence stands for a score that passed our defined cutoff, whereas low prediction confidence is for scores below the cutoff (for more technical details see the manuscript). <br> 

Upon selecting the `NEIGHBORS` tab, a graph displaying the ten closest gene families will be presented. Clicking on a specific neighbor within the graph will trigger a zoom-in effect on the corresponding neighboring genes, providing a more detailed view.
<br>
<img src="https://github.com/burstein-lab/genomic-nlp-server/blob/main/img/image8.png?raw=true" width="840" height="390">
<br> 

Upon selecting the `FUNC PRED` tab, a graph displaying the prediction score per inspected category will be presented.
<br> 
<img src="https://github.com/burstein-lab/genomic-nlp-server/blob/main/img/image9.png?raw=true" width="840" height="390">
<br>  

<br> 

In the `TAX MAP` tab, a graph showcases the taxonomic distribution at the order level for genes obtained from identified organisms within the database. The top 10 orders are displayed, while the remaining categories are consolidated under 'other.' Additionally, the percentage of genes mapped to a known taxonomy within the entire gene family is provided.
<br> 
<img src="https://github.com/burstein-lab/genomic-nlp-server/blob/main/img/image9.1.png?raw=true" width="840" height="390">
<br>  

You can download all the results by utilizing the designated download button, including gene family sequences, neighbor information, and predictions. Please take into consideration that the functionality prediction feature (`FUNC PRED`) is deactivated for known genes, and the taxonomic mapping (`TAX MAP`) is exclusively accessible for genes that have appeared in the WGS Genomes dataset. 
<br> <br> 

## :microscope: Predictive mode

This mode allows users to submit a sequence query in Fasta format or by directly pasting a protein sequence (with a proceeding `>`).<br>
The web server will provide the predictions for a specific gene or set of genes. 

<img src="https://github.com/burstein-lab/genomic-nlp-server/blob/main/img/image10.png?raw=true" width="840" height="390">

The results will be accessible for download and will be displayed in the information bar on the left. This will encompass essential information about each gene family, along with details regarding the quality of the hit when mapping a sequence to a model word in our database. It is important to note that we only support sequences that exhibit a substantial hit to our database. Sequences that are rare or do not demonstrate a significant hit may not be linked to our resources, as the model was not trained on them.