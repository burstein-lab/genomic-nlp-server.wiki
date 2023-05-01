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

![](https://github.com/burstein-lab/genomic-nlp-server/blob/53de660c76220ca569ddd8b6b4cf8889e1a9932a/img/img_1.png)

The map in the main display is an interactive map that supports
zoom-in and zoom-out. Upon sufficient zoom-in the points are clickable, providing additional information on a given gene family.

Using the dropdown menu, select an option from the following:
- <u>**Space:**</u> search by KEGG ortholog group identifier (KO).<br>
For example, the KO K07464 (_cas4_):

![](https://github.com/burstein-lab/genomic-nlp-server/blob/53de660c76220ca569ddd8b6b4cf8889e1a9932a/img/img_2.png) <br> 
Green circles mark the location of the highlighted interactive points of _cas4_ representatives.


- <u>**KO/ Hypo:**</u> search by KEGG ortholog group identifier (KO) or by a hypothetical identifier (used for uncharacterized genes).<br> 
Multiple selections are supported.<br>
By clicking on an interactive point two panels appear:`Closet Neighbors` and `Gene Predictions`. <br><br> 
Above the panels we provide some information about the gene, this information may change for known\ unknown genes.<br> 

<img width="484" alt="image" src="https://user-images.githubusercontent.com/21245005/229501916-21c9a614-22d6-45f7-9179-12e0c739d467.png">
<br> 
For hypothetical proteins the field `Trusted prediction` denotes whether the prediction assigned by the model is reliable.<br> 
<img width="550" alt="image" src="https://user-images.githubusercontent.com/21245005/229503143-6c5dee99-cc1f-4a49-a04b-a04d48539f01.png">

<br> <br> 

Notice that for known genes `Gene Predictions` is disabled. 
<br> <br> 

- <u>**Label:**</u> filter the space to highlight specific function.
For example, the label "Bacterial Motility Proteins":

![](https://github.com/burstein-lab/genomic-nlp-server/blob/53de660c76220ca569ddd8b6b4cf8889e1a9932a/img/img_3.png)

Bacterial Motility proteins are highlighted as interactive points.

- <u>**Gene:**</u> search by gene name.
- <u>**Neighbors:**</u>	given gene family identifier and a number k, highlight the k-closest gene families in the space.   

## :microscope: Predictive mode

This mode allows users to submit a sequence query in Fasta format or by direct pasting a protein sequence.<br>
The web server will provide the predictions for a specific gene or set of genes. 

![](https://github.com/burstein-lab/genomic-nlp-server/blob/53de660c76220ca569ddd8b6b4cf8889e1a9932a/img/img_4.png)